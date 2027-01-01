## Chapter 7 Synthesis: Automation on the Floor: Bottlenecks, Flexibility and People

The chapter comes down to one question: **does this change help the whole line ship more good units, at an acceptable cost, even on a bad day?**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    NEED["Is the job needed at all?"] --> TASK["Split the line into tasks"]
    TASK --> VAR["Task variability<br/>unit-to-unit differences"]
    TASK --> MIX["Product mix<br/>designs, volumes, switches"]

    VAR --> EXC["Exception rate e"]
    EXC --> COST["Cost per good unit"]
    MIX --> CHOICE["Manual, flexible or dedicated"]
    CHOICE --> COST
    MIX --> CO["Changeover time"]
    CO --> CAP["Station capacity"]
    CO --> BATCH["Pressure for bigger batches"]
    BATCH --> WIP["Work in progress"]

    UP["Station uptimes"] --> LINE["Line output"]
    CAP --> BN["Bottleneck"]
    BN --> LINE
    BUF["Buffers and bypasses"] --> LINE
    BUF -->|buffers add| WIP
    WIP -->|"Little's law: T = I / R"| TIME["Time inside"]
    LINE -->|sets R| TIME

    EXC --> PEOPLE["People handle exceptions"]
    PEOPLE --> CATCH["Visible, noticed,<br/>recognised, acted on"]
    RARE["Rare faults, little practice"] -->|weakens| CATCH
    CATCH --> REC["Recovery time"]
    REC --> UP
    REC --> COST
    LINE --> VERDICT["Automate, simplify,<br/>keep manual or delete"]
    COST --> VERDICT
    TIME --> VERDICT
```

Follow the loop near the bottom. Automation changes what people practise, practice affects recovery time, and recovery time affects uptime.

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when... | Use the second when... | Failure if you mix them up |
| --- | --- | --- | --- |
| **Task variability** vs **product variety** | Units differ in ways that change the motion, even within one design | You make several designs and must switch between them | You buy quick changeover but still cannot handle a bent or tangled part |
| **Station uptime** vs **line uptime** | Judging one machine | Judging a series of machines (multiply if stops are independent and there are no buffers) | You promise far more output than the line can ship |
| **Multiply uptimes** vs **take the slowest average station** | There are no buffers | Buffers are ample enough to absorb stops | You underestimate or overestimate line output |
| **Bottleneck** vs **non-bottleneck** improvement | You want more output and there is demand and supply for it | You have another goal, such as safety or quality | You pay for speed that ships nothing extra |
| **Buffer** vs **bypass** | You want to stop one station's halt from spreading | You want the stopped station's work to continue another way | A buffer empties or fills during a long stop, or a bypass has nobody able to run it |
| **Throughput** vs **time inside** | Asking how many finish per hour | Asking how long each unit stays | A bigger batch looks like pure gain while waiting gets longer |
| $R$ in **Little's law** vs $R$ in **exception cost** | $R$ is units per unit of time | $R$ is the cost of one rescue | You put a cost into a flow equation, or a rate into a cost |
| **Safe hold** vs **manual fallback** | Continuing would be unsafe or would make bad units | People can safely do the work at a known rate | "We'll do it by hand" turns out to be impossible |
| **Another screen** vs **independent view** | You only need to display the same data more clearly | You need to catch a wrong sensor or model | Both views agree and both are wrong |

### Interleaved Practice Set

Try each one before opening the answer.

> [!question] 1. The faster robot  
> Three stations run in series with no buffers. Their stops are independent and all units are good.
>
| Station | Speed when running | Uptime |
| --- | --- | --- |
| A | 40 units/h | 95% |
| B | 30 units/h | 80% |
| C | 50 units/h | 90% |
>
> You can fund one change:
>
> - **Option 1:** raise C's speed to 80 units/h.
> - **Option 2:** add a manual bypass at B that runs at half B's speed whenever B is down.
>
> Which gives more output? What must be true for your answer to hold on the floor?

> [!check]- Answer & Why  
> **Today:** line uptime is $0.95 \times 0.80 \times 0.90 = 0.684$. B is the slowest, so output is $30 \times 0.684 = 20.5$ units/h.
>
> **Option 1:** still 20.5 units/h. C was never setting the pace, and its uptime has not changed.
>
> **Option 2:** B's effective uptime becomes $0.80 + 0.20 \times 0.5 = 0.90$. Output is $30 \times (0.95 \times 0.90 \times 0.90) = 23.1$ units/h, about 12.5% more.
>
> **What must be true:** someone is available, can notice the stop, knows the manual method and can start it promptly. Any delay in starting reduces the gain.

> [!question] 2. The bigger batch  
> A cell takes 4 minutes per unit and 1 hour per changeover. It has plenty of orders.
>
> - With batches of 30, average work in progress is 40 units.
> - With batches of 60, average work in progress is 72 units.
>
> Find the throughput and average time inside for each. Would your advice change if demand were only 9 units/h?

> [!check]- Answer & Why
>
| Batch | Time per batch | Throughput | Time inside, $T = I/R$ |
| --- | --- | --- | --- |
| 30 | 2 h running + 1 h changeover | 10 units/h | $40/10 = 4$ h |
| 60 | 4 h running + 1 h changeover | 12 units/h | $72/12 = 6$ h |
>
> Bigger batches give 20% more output, but each unit stays 50% longer. The choice depends on which matters more.
>
> **At 9 units/h of demand:** batches of 30 already have enough capacity. Bigger batches cannot create more orders, so they are likely to add only stock and waiting. Keep the smaller batch.
>
> Do not reuse 72 units in that case. Work in progress would need to be measured again.

> [!question] 3. The robot that almost pays  
> A robot costs 20¢ per unit to run. Each rescue costs 800¢, and 5% of units need one. A person costs 50¢ per unit and needs no one-time investment.
>
> Standardised trays would cut the rescue rate to 2%. The robot and trays together cost USD 42,000.
>
> 1. Does the robot ever break even without the trays?
> 2. With the trays, what volume does it need?
> 3. What new people risk does the improvement bring?

> [!check]- Answer & Why
>
> 1. **No.** $v_r + eR = 20 + 0.05 \times 800 = 60$¢, which is above 50¢. More volume cannot fix a loss on every unit.
> 2. **300,000 units.** The new running cost is $20 + 0.02 \times 800 = 36$¢, saving 14¢ per unit. USD 42,000 ÷ USD 0.14 = 300,000.
> 3. **Rarer faults can weaken noticing and practice.** At a 2% rescue rate, the running-cost saving disappears if a rescue reaches $(50 - 20)/0.02 = 1{,}500$¢. Plan practice and measure real recovery cost.

> [!question] 4. Thirty minutes down  
> Boxes reach a robot palletiser at 60 per hour. It stops for 30 minutes. A trained person can palletise 40 per hour, starting immediately. After restart, the robot can run at 66 per hour.
>
> 1. How long does it take to clear the backlog?
> 2. What if nobody can do the job by hand?
> 3. A digital twin reads the same gripper sensor as the robot. Can it confirm that a box is really held?

> [!check]- Answer & Why
>
> 1. The backlog grows by $(60 - 40) \times 0.5 = 10$ boxes. After restart, only $66 - 60 = 6$ boxes/h are spare capacity. Recovery takes $10/6 = 1.67$ h, or **100 minutes**.
> 2. The backlog is 30 boxes, so recovery takes $30/6 =$ **5 hours**. This assumes boxes keep arriving and there is room to hold them.
> 3. **Not independently.** If the sensor is wrong, the twin can repeat the error. Use a separate check, such as a camera or a person looking directly where it is safe to do so.

### Novel Transfer Challenge

> [!question] The hotel laundry pitch  
> A laundry washes, dries and folds hotel sheets. Ample trolleys buffer the stations.
>
| Station | Speed when running | Uptime |
| --- | --- | --- |
| Washing | 500 sheets/h | 98% |
| Drying | 400 sheets/h | 95% |
| Hand folding | 450 sheets/h | treat as 100% |
| Proposed folding robot | 600 sheets/h | 90% |
>
> A vendor says: "Our robot folds 33% faster, so you will ship more and need no folders."
>
> - 80% of sheets are flat and 20% are fitted.
> - The robot costs 2¢ per sheet to run, and each rescue costs 150¢.
> - It needs a rescue for 0.5% of flat sheets and 10% of fitted sheets.
> - Hand folding costs 6¢ per sheet.
>
> Answer these:
>
> 1. Will the line ship more?
> 2. Which sheets should the robot fold?
> 3. You keep one folder who can fold 150 sheets/h and you send only flat sheets to the robot. What happens during a 1-hour robot stop, and how long is recovery?

> [!check]- Answer & Why  
> **1. No.** With ample buffers, the slowest average station sets the rate. Drying averages $400 \times 0.95 = 380$ sheets/h. Both hand folding (450) and the robot ($600 \times 0.90 = 540$) are already faster.
>
> **2. Flat sheets only.**
>
| Sheet type | Robot running cost | Hand cost | Better choice |
| --- | --- | --- | --- |
| Flat | $2 + 0.005 \times 150 = 2.75$¢ | 6¢ | Robot |
| Fitted | $2 + 0.10 \times 150 = 17$¢ | 6¢ | Hand |
>
> Giving the robot everything averages 5.6¢, which looks slightly cheaper than 6¢. Splitting the work averages **3.4¢**. The single average hides a task that loses money.
>
> These figures exclude the robot's purchase cost. You still need to check that the volume repays it.
>
> **3. A backlog builds quickly.** Flat sheets arrive at $0.8 \times 380 = 304$/h and fitted sheets at 76/h. After doing the fitted sheets, the folder has $150 - 76 = 74$/h spare. The flat-sheet backlog grows by $304 - 74 = 230$ in one hour.
>
> After restart, the robot has about $540 - 304 = 236$/h spare, so recovery takes about **an hour**.
>
> **Verdict:** reject "ship more" and "no folders". Consider a split cell, provided the savings repay the investment, there is room for the backlog, and the folder has a practised restart and fallback routine. If the real goal is more output, look at drying first.
