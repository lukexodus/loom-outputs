## Chapter 3 Synthesis: Loops and Lags

This chapter in one line: **a result can travel back to its own cause, and the time it takes changes what you should do about it.**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    W["Waiting work (the pile)"]
    T["Waiting time"]
    R["Timeouts and repeats"]
    U["Rushing"]
    F["Failed checks"]
    H["Extra hours or capacity"]
    D["Feedback delay"]
    O["Overshoot and oscillation"]
    A["Admission limit"]
    G["Shape on a graph"]
    X["Test the loop: what would count against it?"]

    W -->|"same (+)"| T
    T -->|"same (+) after timeout"| R
    R -->|"same (+)"| W
    W -->|"same (+)"| U
    U -->|"same (+)"| F
    F -->|"same (+)"| W
    W -->|"same (+)"| H
    H -->|"opposite (−)"| W
    D -.->|"makes correction late"| H
    H -.->|"late and strong"| O
    A -.->|"caps the pile"| W
    W -.->|"track over time"| G
    O -.->|"appears as swings"| G
    G -.->|"suggests a hypothesis"| X
```

**How to read it**

- **Two reinforcing loops** start and end at the pile: one through repeats, one through rushing and failed checks.
- **One balancing loop** runs through extra hours or capacity.
- **Delay** can make that balancing loop overshoot.
- **What the pile does** depends on the relative strength of all the loops acting on it.

### Side-by-Side Discrimination Table

| Confusable pair | It is A when | It is B when | What goes wrong if you mix them up |
| --- | --- | --- | --- |
| **A:** Reinforcing loop **B:** Balancing loop | A nudge comes back in the **same** direction | A nudge comes back in the **opposite** direction | You push a loop that grows your push, or wait for a runaway to settle |
| **A:** + link **B:** "Good" effect | The effect moves the same way as its cause | You are judging whether people want the result | You read "+" as helpful, even on "errors → rework" |
| **A:** Delayed balancing loop **B:** Swings in outside demand | Your own late corrections keep the swing going | The swing follows changes coming from outside | You blame customers for swings your rule creates, or the reverse |
| **A:** Lag **B:** Full swing length | Time from a change until you see its effect | Time from one peak to the next | You badly overestimate the delay |
| **A:** Reinforcing loop **B:** Steady outside growth | The level itself feeds further change | Something else adds to it, whatever its level | You hunt for a loop that is not there |
| **A:** Ordinary overload, $\lambda > C$ **B:** Retry trap, $\lambda < C < \lambda \times a$ | New work alone is more than you can handle | New work fits, but repeats push attempts over capacity | You add a little capacity when the repeats are the problem |
| **A:** Admission limit **B:** Longer queue | Excess work is refused quickly and cheaply | Excess work is accepted and waits | Accepted work goes stale, and people send it again |
| **A:** Gentler reaction **B:** Shorter delay | You cannot speed up the information or response | You can see or act on results sooner | Too gentle is slow; reacting hard with a long delay swings widely |

Here $\lambda$ is new real jobs per unit of time, $C$ is attempts you can handle in that time, and $a$ is attempts per real job.

### Interleaved Practice Set

Try each one before opening its answer. Draw it, sign it, nudge it, go all the way around.

> [!question] 1. The permit counter  
> A permit office counts unfinished applications at the end of each week: 40, 44, 52, 68, 100. New applications arrive at a steady rate. More of them now come back with mistakes. A supervisor says, "The staff are just careless."
>
> What loop would you test, what are its signs, and what observation would count against it?

> [!check]- Answer & Why  
> **[Confirmed by the numbers]** The weekly increases are 4, 8, 16 and 32, so the pile is growing faster each week.
>
> **[Inference]** A reinforcing loop to test: bigger pile →(+) more rushing →(+) more mistakes →(+) more rework →(+) bigger pile. All links are +, and a nudge to the pile comes back in the same direction.
>
> **Counts against it:** returned applications stay flat while the pile grows, or the extra pile is fully explained by something outside the loop, such as fewer staff on duty.
>
> "Careless" stops the investigation too early. Ask what is shaping the mistakes. A first move is to protect the time for checking and limit how much work is open at once.

> [!question] 2. The stockroom swing  
> A shop wants 100 units on the shelf, and customer demand is steady. Stock rises past 100 on day 9 and peaks on day 13. It falls past 100 on day 17 and bottoms out on day 21. The manager plans to order **more aggressively** to fix the swings.
>
> Estimate the lag, and judge the plan.

> [!check]- Answer & Why  
> **Lag:** about **4 days**, from crossing the target (day 9) to turning (day 13). The second half agrees: day 17 to day 21.
>
> The peak and the trough are 8 days apart, so a full swing is about 16 days. That is not the lag.
>
> **[Inference]** This is a balancing loop with delay. Orders react to the shelf now, while earlier orders are still on the way.
>
> **The plan is likely to backfire.** A stronger reaction plus the same delay gives bigger overshoot. Better: count what is ordered but not yet arrived, correct only part of the remaining gap, and shorten delivery time if possible.

> [!question] 3. The help line  
> A help line can handle $C = 100$ calls per minute. New problems arrive at $\lambda = 80$ per minute. After a short outage, callers give up after 30 seconds and redial, averaging $a = 3$ attempts per problem. About 600 calls are waiting. A manager proposes raising capacity by 20% and says the rest "will clear now that the outage is over."
>
> Will that work? What would you do?

> [!check]- Answer & Why  
> **Check the trap:** $80 < 100 < 80 \times 3 = 240$. New problems fit, but attempts do not.
>
> **A 20% increase** gives $C = 120$, still far below 240. At 100 calls per minute, 600 waiting calls mean about **6 minutes** of waiting, far beyond 30 seconds. If the line keeps working calls that were abandoned or duplicated, the repeats can keep the pile alive after the outage.
>
> **Starting cap:** $C \times \text{timeout} = 100 \times 0.5 = 50$ waiting calls. Beyond that, reject at once with a cheap message that says when to try again. Also remove abandoned and duplicate calls from the queue, and encourage spaced-out retries. Then adjust the cap by watching how many problems actually get solved.

> [!question] 4. Two charts, one meeting  
> Chart A shows weekly defects: 80, 56, 42, 34. Chart B shows active volunteers: 90, 87, 81, 69. A team member says, "Both are going down, so both have the same kind of loop."
>
> Are they right?

> [!check]- Answer & Why  
> **No.** Direction alone never identifies a loop. Look at the step sizes.
>
> - **Chart A** falls by 24, 14, then 8. The shrinking steps suggest **[Inference]** a balancing process that is levelling off. If the pattern holds, it settles somewhere in the low 20s **[Speculation]**. Ask whether that is acceptable, or whether the goal is much lower.
> - **Chart B** falls by 3, 6, then 12. The growing steps suggest **[Inference]** a reinforcing loop going **down**. One to test: fewer volunteers → more shifts each → more burnout → even fewer volunteers.
>
> Four points are thin evidence. For B, check whether shifts per person really rose **before** people left. If they did not, look for another cause.

### Novel Transfer Challenge

> [!question] The blood bank appeal  
> A blood bank wants 200 units on its shelf, and donated blood expires after a limited time.
>
> - When stock is below 200, the coordinator sends a mass appeal **every day**.
> - Donated blood becomes usable about **7 days** after an appeal.
> - The booking hotline handles 120 calls per hour. After an appeal, 90 people per hour want to book. Callers give up after 3 minutes and redial, averaging 2 attempts each.
> - Busy staff are making more errors on donor forms, which must then be redone.
>
> The coordinator says: "Send bigger appeals. A large buffer is always safer. And tell the staff to stop making mistakes."
>
> 1. Name the loops and their types.
> 2. Predict what happens to the shelf.
> 3. Is the hotline trapped? What cap would you start with?
> 4. Answer all three of the coordinator's claims, and say what would show your diagnosis is wrong.

> [!check]- Answer & Why  
> **1. Loops**
>
> - **Stock correction (balancing, delayed):** lower stock →(more) appeals → more donations → higher stock.
> - **Redialing (reinforcing):** more callers waiting → longer wait → more redials → more callers waiting.
> - **Rework (reinforcing, to test):** more waiting work → more rushing → more form errors → more waiting work.
>
> **2. The shelf.** **[Inference]** It is likely to overshoot. Around seven daily appeals can go out before the first one shows up as usable blood. The donations they trigger then arrive in a wave. Some blood may expire, appeals may stop, and a later shortage can follow.
>
> **3. The hotline.** $90 < 120 < 90 \times 2 = 180$, so it is in the trap condition. The rate is 2 calls per minute, so the starting cap is $2 \times 3 = 6$ waiting callers. Beyond that, reject quickly and offer a booking slot or a later time.
>
> **4. The claims**
>
> - **"Bigger appeals."** This reacts harder across the same delay, and it sends even more calls to a hotline that is already trapped. Instead, track donors who have booked or donated but whose blood is not yet usable. Appeal only for the gap that remains.
> - **"A large buffer is always safer."** Not here. Extra blood can expire, and a huge intake adds load on staff. Some reserve helps, but its size has a cost.
> - **"Stop making mistakes."** Human error is not the end of the investigation. Check what creates the rush, and follow where the errors send work next.
>
> **What would count against this diagnosis?**
>
> - The shelf swings track changes in hospital demand, and continue the same way after appeals account for blood already on the way.
> - Redials fall sharply, but the waiting work does not improve.
> - Form errors are just as common in quiet hours as in busy ones.
>
> **The question to carry forward:** *What have we already changed that has not shown up yet?*
