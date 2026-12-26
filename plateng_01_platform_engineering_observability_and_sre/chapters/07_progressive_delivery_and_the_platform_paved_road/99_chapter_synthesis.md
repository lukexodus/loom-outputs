## Chapter 7 Synthesis: Progressive Delivery and the Platform Paved Road

The chapter in one sentence: **expose a change to a little, measure it fairly, keep a way back, and make that safe route the easiest one to take.**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    GP["Golden path: safe defaults"] --> DS["Declaration: versions, config, traffic share"]
    GP --> TO["Less toil and fewer repeated mistakes"]
    DS --> RC["Reconciler: observe, compare, act"]
    RC --> RU["Replace instances"]
    RU --> GS["Ready before traffic, drain before exit"]
    GS --> ST["Choose strategy: rolling, blue-green, canary, flag"]
    ST --> EX["Exposure: how many meet the change, and for how long"]
    EX --> TM["Telemetry counted per version"]
    TM --> CB["Compare with live baseline, check enough data"]
    CB --> GT{"Gate verdict"}
    GT -->|"healthy"| PR["Promote: raise share"]
    GT -->|"not enough evidence"| HD["Hold or wait, with a limit"]
    GT -->|"data missing"| HL["Halt and investigate"]
    GT -->|"clearly harmful"| RB["Roll back, then verify"]
    PR --> DS
    RB --> DS
    ST --> SD["Shared data and messages"]
    SD -->|"harm can spread past the canary"| EX
    SD -->|"old version must still read it"| RB
```

Read it as a loop: a verdict changes the declaration, and the reconciler makes it real. Shared data is the side path that can defeat both a small share and a rollback.

### Side-by-Side Discrimination Table

**The four delivery strategies**

| Strategy | Use it when | What it limits | How you undo | Typical failure |
| --- | --- | --- | --- | --- |
| **Rolling update** | Routine change where old and new can run together | Capacity lost during replacement | Roll the old version back out | "Started" treated as "ready", or in-flight work cut off |
| **Blue-green** | You want to move all traffic at once and switch back fast, and can pay for two full sets | How *long* harm lasts, if you act | Switch traffic back | Every user meets the bad release |
| **Canary** | You have enough traffic to judge a small share | How *many* requests meet the change | Set the canary share to zero | Too little data, or harm hidden in combined numbers |
| **Feature flag** | You want to turn one behaviour on or off apart from deploying | Who gets the behaviour | Flip the flag, with the old path still in place | A live-read value reaches everyone at once |

None of these four undoes data already written.

**Pairs that are easy to confuse**

| Pair | How to tell them apart | If you mix them up |
| --- | --- | --- |
| Readiness vs liveness | Readiness: "send me traffic?" Liveness: "restart me?" | A warming or draining instance gets restarted |
| Deploy vs release | Deploy puts code in place; release gives users the behaviour | You redeploy when a flag flip was enough |
| Rollback vs repair | Rollback changes what runs; repair fixes what was already written or done | Bad data stays after a "successful" rollback |
| Live baseline vs yesterday | Live baseline shares today's conditions | Outside changes get blamed on your release |
| Hold or wait vs halt | Hold: evidence is not yet enough. Halt: the evidence itself is missing or suspect | Silence gets read as health |
| Passed gate vs good release | A pass means no measured harm beyond your margins | Slow leaks or silent wrong results slip through |
| Reconciled vs healthy | Reconciled: matches the declaration. Healthy: meets the SLO | A bad value is faithfully applied and trusted |
| Golden path vs mandate | A golden path is the easiest supported route, with escape hatches | Teams work around the platform |

### Interleaved Practice Set

> [!question] Problem 1: The fix that did not stick  
> Every release causes a few failed requests. Current settings: routing delay 10 s, drain deadline 25 s, grace period 30 s. The longest normal request takes 20 s. An engineer hand-edits the running service to a 45 s grace period, and the errors stop. Two days later they return.
>
> Why did the errors happen, why did they come back, and what is the proper fix?

> [!check]- Answer & Why
>
> - **Cause:** routing delay plus drain deadline is 10 + 25 = 35 s, which is longer than the 30 s grace period. The process can be killed while still finishing requests.
> - **Return:** the hand edit differed from the declaration, so the reconciler overwrote it.
> - **Fix:** set the grace period to 45 s **in the declaration** (35 s < 45 s), with a new config version, and roll it out gradually.
> - **Also check the order:** mark not ready, keep accepting while routing catches up, then close, finish in-flight work and exit. Liveness stays healthy throughout.

> [!question] Problem 2: The calm dashboard  
> A service receives 400 requests per second. A canary takes 5%. The SLO is 99.9% success. The gate rolls back if burn rate is at least 10 in **both** the 1-minute and 5-minute windows and the canary is much worse than the baseline. It needs at least 1,000 canary requests in a window to judge it.
>
| Window | Canary requests / errors | Baseline requests / errors |
| --- | --- | --- |
| 1 minute | 1,200 / 30 | 22,800 / 23 |
| 5 minutes | 6,000 / 120 | 114,000 / 114 |
>
> A teammate says, "The service-wide error rate is only about 0.2%. Let's promote." What is the verdict?

> [!check]- Answer & Why  
> **Roll back.**
>
> - The error budget is 100% − 99.9% = 0.1%.
> - 1-minute canary: 30 / 1,200 = 2.5%, a burn rate of **25**.
> - 5-minute canary: 120 / 6,000 = 2.0%, a burn rate of **20**.
> - The baseline is about 0.1%, so the canary is far worse. Both windows have enough requests.
>
> The service-wide figure over 5 minutes is (120 + 114) / 120,000 ≈ 0.195%, a burn rate of about 2. The healthy 95% hides the sick 5%.
>
> Over those 5 minutes, 400 × 0.05 × 300 = **6,000 requests** met the canary. Each extra minute before traffic is removed adds 1,200. After rolling back, confirm that the canary share really is zero.

> [!question] Problem 3: The healthy canary  
> A new version adds the order status `PARTIALLY_SHIPPED`, switched on by a flag for the 5% canary. It writes to the shared database. The canary's error rate stays at 0.1%. The old version's error rate climbs from 0.1% to 1.2%.
>
> Should the gate promote? Would rolling every instance back to the old version fix it?

> [!check]- Answer & Why  
> **Do not promote.** The canary looks better than the baseline only because the baseline is being harmed. The likely cause is that old instances cannot read the new status.
>
> **Rolling back the code alone could make it worse.** The new rows stay in the database. If every instance runs the old version, more of the traffic reaches code that cannot read them.
>
> A safer sequence:
>
> 1. Turn the flag off, so no more new-status rows are written.
> 2. Repair the existing rows carefully, or give every instance that reads them the ability to understand the status.
> 3. Make sure **every version that could run** can read the status.
> 4. Only then turn the flag on again, gradually.
>
> The lesson: a 5% canary limits who *runs* the new code, not who *reads* what it writes. The gate should also check baseline health and what was written.

> [!question] Problem 4: The template that always waits  
> The golden path gives every new service a 1% canary, a minimum of 500 canary requests, and a 30-minute limit. A small internal service receives 2 requests per second. On every release the gate times out, and an engineer clicks "promote" by hand.
>
> What is wrong, and what should change?

> [!check]- Answer & Why
>
> - 1% of 2 requests per second is 0.02 per second. In 30 minutes (1,800 s) that is only **36 requests**. Reaching 500 would take 25,000 s, almost 7 hours.
> - The manual click promotes without evidence. It is also **toil**: repeated, automatable, leaves nothing better and grows with more services and releases.
> - To get 500 requests in 30 minutes, the share must be at least 500 / (2 × 1,800) ≈ 14%. A 20% share gets there in about 21 minutes.
> - Treat canary share as a **starting value** that depends on traffic, not one fixed answer. Where real traffic is still too low, consider a longer limit or added test requests, knowing that test requests may miss real-user faults.
> - Do **not** make timeout mean "pass". Roll out the template change gradually, because shared templates share mistakes too.

### Novel Transfer Challenge

> [!question] Parcel lockers  
> You look after 200 parcel lockers. Each handles about 30 pickups a day. Each locker downloads its firmware and settings from a central declaration, and some are offline for up to 3 days. The new firmware stores pickup codes in a new format and sends a new event format to the central server.
>
> The proposed plan: "Update 2 lockers. If we see no errors after one hour, update the other 198. If something breaks, we'll re-send the old firmware."
>
> Find the weaknesses and design a safer rollout. Use **Share, Reach, Signal, Reverse**.

> [!check]- Answer & Why  
> **Share: how much gets the change**
>
> - 2 lockers handle about 60 pickups a day, so one hour gives only a handful. "No errors" means almost nothing.
> - If your floor is 300 pickups, 10 lockers (5%) reach it in about a day. Then expand in steps.
> - Choose a mix of busy and quiet sites.
>
> **Reach: how far harm can spread**
>
> - The central server must understand the new events **before** any locker sends them.
> - It must keep accepting old events longer than the offline period, allowing for replays and failed messages.
> - A bad live-read setting, such as a door that relocks too quickly, could reach every locker at once. Canary settings too.
>
> **Signal: how you would know**
>
> - Compare updated lockers with similar old-version lockers over the same period.
> - Count failed pickups over all attempts, and pickup time over successful ones.
> - A silent locker is **missing data**, not zero errors. Halt and find out why.
> - Check the codes and events that were written, not only whether requests succeeded.
>
> **Reverse: how you undo it**
>
> - Can old firmware read codes stored in the new format? If not, a rollback could leave parcels locked in. First ship a version that reads both formats, and only later start writing the new one.
> - Offline lockers receive a rollback only when they reconnect. Verify the version each locker reports.
> - Rehearse the rollback on a test locker before relying on it.
>
> **Two more carry-overs**
>
> - **Graceful restart:** stop offering new transactions, finish any open-door pickup, then restart. Accept new work only once the door hardware and code store are ready.
> - **Paved road:** put these gates into the standard release template, so the next firmware update gets them by default.
>
> **Why this transfers:** there is no web server pool here, but the same problems remain: limited exposure, fair evidence, shared state and a proven way back.
