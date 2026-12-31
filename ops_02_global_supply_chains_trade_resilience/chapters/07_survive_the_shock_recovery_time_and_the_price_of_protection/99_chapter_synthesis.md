## Chapter 7 Synthesis: Survive the Shock: Recovery Time and the Price of Protection

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    MAP["Map the chain, including lower tiers"] --> TEST["Remove one node, then shared-cause groups"]
    TEST --> TTS["TTS: how long your line keeps running"]
    TEST --> TTR["TTR: how long until supply reaches your line"]
    TTS --> GAP["Gap = TTR minus TTS, never below zero"]
    TTR --> GAP
    GAP --> LOSS["Loss = lost margin in the gap + costs of responding"]

    BUF["Buffer"] -->|lengthens| TTS
    ALT["Ready backup or flexible design"] -->|shortens| TTR
    WARN["Early warning with a ready action"] -->|shortens| TTR
    SHARED["Shared upstream source"] -.->|can cancel the benefit of| ALT

    LOSS --> SURV{"Loss greater than survival threshold?"}
    SURV -->|Yes| FLAG["Flag it: protect, even if rare"]
    SURV -->|No| AVG["Judge mainly on average cost"]
    FLAG --> PRICE["Price options: f* = P / (L0 - L1)"]
    AVG --> PRICE
    PRICE --> PLAN["Chosen protection and response plan"]

    PLAN --> HIT["Real incident: first 72 hours"]
    HIT --> ACT["Name owner, check stock and transit, triage"]
    ACT --> OPT["Expiring option: act if p is above fee / net gain"]
    ACT --> ALLOC["Must-keeps first, then loss per scarce unit"]
    HIT -.->|what you learn updates| MAP
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when... | Use the second when... | Failure mode |
| --- | --- | --- | --- |
| **TTS** vs **TTR** | Asking how long you can keep going | Asking how long until supply is back | Starting the clocks at different moments |
| **Supplier repair time** vs **TTR at your line** | Tracking the supplier's progress | Calculating your exposure gap | Forgetting ramp-up and shipping |
| **Buffer** vs **backup or substitute** | You need time, whatever caused the stop | You need supply during a long outage | Stock runs out, or the backup shares the failed source |
| **Early warning** vs **buffer** | A ready action can start sooner | You need cover already in hand | A warning with no action moves no clock |
| **One-node test** vs **group test** | Finding individual weak points | Nodes share a plant, region, port or system | Passing each supplier while missing the shared one |
| **Worst-case loss** vs **expected loss** | Testing whether the firm survives | Comparing average yearly value | A small average hides a ruinous loss |
| **Survival test** vs **break-even test** | Asking "Can we absorb this?" | Asking "Does this pay on average?" | Treating one answer as the other |
| **Yearly frequency `f`** vs **incident probability `p`** | Pricing protection before anything happens | Deciding on an option during an incident | Using a long-run average when you have live news |
| **Margin per product** vs **margin per scarce unit** | Comparing products when supply is not limited | Allocating a short input | Giving scarce parts to a product that uses too many |

### Interleaved Practice Set

> [!question] 1. The motor line  
> An e-bike maker has one motor supplier and 3 weeks of motor stock. A fire stops the supplier. Repair takes 5 weeks, ramp-up 1 week, and shipping 2 weeks. The firm loses $200,000 of margin per week without motors. Its survival threshold is $800,000.
>
> Two measures are proposed:
>
> - **A:** hold 2 extra weeks of stock.
> - **B:** pre-book air freight, cutting shipping to half a week.
>
> (a) Is the node flagged today? (b) Does A or B remove the flag? (c) What if repair takes 1 week longer?

> [!check]- Answer & Why  
> **(a)** TTR = 5 + 1 + 2 = 8 weeks. Gap = 8 − 3 = 5 weeks. Loss = **$1,000,000**, so it is flagged.
>
| Case | TTS | TTR | Loss | With 1 more week of repair |
| --- | --- | --- | --- | --- |
| A | 5 | 8 | $600,000 | $800,000 |
| B | 3 | 6.5 | $700,000 | $900,000 |
>
> **(b)** Both remove the flag on the base estimate. A moves TTS, while B moves TTR.
>
> **(c)** B is flagged again. A sits exactly on the threshold, so it is not *greater*, but there is no room for error. B's figures also leave out the air freight bill, which would make its loss larger.

> [!question] 2. The morning after  
> A fire stops your only chip supplier, with no confirmed restart date. You have 600 chips for the coming period.
>
| Product | Margin each | Chips each | Demand |
| --- | --- | --- | --- |
| A | $90 | 3 | 150 |
| B | $50 | 1 | 300 |
>
> You must deliver 40 units of A under a key commitment (included in A's demand).
>
> (a) Allocate the chips. (b) A broker will reserve replacement chips for a $2,000 fee, expiring tonight. If the outage is long, using the reservation gains $10,000 after purchase costs, before the fee. You estimate a 30% chance of a long outage. Pay? (c) You pay. Two days later, news shows that buying the chips would cost $8,000 and save only $3,000 of margin. Buy?

> [!check]- Answer & Why  
> **(a)** Keep the commitment first: 40 A uses 120 chips, leaving 480. B earns $50 per chip and A earns $30, so fill B next: 300 chips. The last 180 chips make 60 more A.
>
> Result: **100 A and 300 B, for $24,000 margin**. Putting A first because it earns more per product would give 150 A and 150 B, only $21,000.
>
> **(b)** Break-even `p` = 2,000 / 10,000 = 20%. Your estimate is 30%, so **pay**. The average net value is 0.30 × 10,000 − 2,000 = $1,000.
>
> **(c)** **Do not buy.** Spending $8,000 to save $3,000 loses another $5,000. The fee is gone either way. Paying it can still have been a sound decision on what you knew then.

> [!question] 3. "Both suppliers passed"  
> Two molders each supply half of a part. Neither can raise output. Both buy resin from one plant. You hold 2 weeks of parts at normal use. A complete stoppage costs $100,000 per week, and a half stoppage costs $50,000. If either a molder or the resin plant fails, supply takes 6 weeks to return to your line. The survival threshold is $250,000. The resin plant fails about once in 40 years.
>
> A manager says: "Each molder passes the stress test. A third molder using the same resin will make us even safer." Check both claims.

> [!check]- Answer & Why  
> **Remove one molder:** you are short only half your use, so 2 weeks of stock lasts 4 weeks. Gap = 2 weeks. Loss = 2 × $50,000 = **$100,000**. It passes.
>
> **Remove the resin plant:** both molders stop. TTS = 2 weeks and the gap is 4 weeks. Loss = **$400,000**. It is flagged.
>
> Expected loss is only about $400,000 / 40 = **$10,000 a year**. That small average does not make $400,000 survivable.
>
> The third molder does **nothing for a resin failure**. Look at independent resin, a usable substitute or more stock. At least 1.5 extra weeks of normal use would bring this estimate down to the threshold, with no margin for a longer outage.

> [!question] 4. The backup next door  
> A key site can be stopped by a local fire (about 5% a year) or a regional flood (about 5% a year). Either causes a $2,000,000 loss today. A backup contract costs $90,000 a year, but the backup is in the same flood zone. After a fire, using it leaves $350,000 of lost margin plus $150,000 of extra costs. After a flood, it cannot operate. The survival threshold is $1,000,000.
>
> Does the contract pay on average? Does it solve the survival problem?

> [!check]- Answer & Why  
> For a fire, `L1` = 350,000 + 150,000 = $500,000, so `A` = $1,500,000.
>
> `f*` = 90,000 / 1,500,000 = **6% a year**.
>
> Count only fires, because the backup does not work against floods. Since 5% is below 6%, it **does not pay on average**: it avoids $75,000 a year on average and costs $90,000.
>
> It also **does not fully solve survival**. It makes a fire survivable but leaves the flood loss at $2,000,000. Look for protection outside the flood zone. If an outside backup had the same cost and results for both events, the relevant frequency would be about 10%, and it would pay.

### Novel Transfer Challenge

> [!question] The drinks maker and the missing bubbles  
> A drinks maker needs carbon dioxide (CO₂) to package its products. It buys from two gas distributors, and both get their gas from the same fertiliser plant.
>
> - The on-site tank normally holds 6 days of use.
> - If the plant stops, it needs 18 days to restart, then 3 days to get gas to your tank.
> - Lost margin is $4,000 per day without gas.
> - The survival threshold is $40,000.
> - Such shutdowns happen about once in 12 years.
>
| Option | Yearly cost | Effect |
| --- | --- | --- |
| A: bigger tank | $2,500 | Adds 6 days of cover |
| B: third distributor, same plant | $800 | Another delivery company |
| C: reserved supply from a distillery | $1,500 | Full supply arrives 10 days after the failure; $6,000 extra cost per shutdown |
>
> 1. What is the loss today?
> 2. Which single option would you choose?
> 3. What happens if the plant takes 10 days longer?
> 4. During a shutdown, lager earns $12 per case and uses 0.4 kg of CO₂. Sparkling water earns $6 and uses 0.15 kg. With no must-keep orders, which gets gas first?

> [!check]- Answer & Why  
> **1. Today:** TTS = 6 days and TTR = 21 days. Loss = 15 × $4,000 = **$60,000**, so it is flagged.
>
> **2. Compare the options:**
>
| Option | Loss with option | Survives? | Break-even `f*` |
| --- | --- | --- | --- |
| A | 9 days × $4,000 = $36,000 | Yes | 2,500 / 24,000 ≈ 10.4% |
| B | $60,000 | No | Never pays for this failure |
| C | 4 days × $4,000 + $6,000 = $22,000 | Yes | 1,500 / 38,000 ≈ 3.9% |
>
> The estimated frequency is 1/12, about 8.3%. **Choose C**: it passes the survival test and pays on average. A passes survival but does not pay on average.
>
> **3. Ten days longer:** TTR becomes 31 days without protection.
>
> - A now loses 19 × $4,000 = **$76,000** and fails.
> - C's lost margin stays at $16,000 because its supply still arrives on day 10. Its extra gas cost may rise, so check that. It also has to be able to keep supplying for the whole outage.
>
> **4. Scarce gas:** lager earns $30 per kg of CO₂, while water earns $40 per kg. **Water goes first**, up to its demand.
>
> **Before signing C:** check that the distillery, its transport and its equipment do not depend on the same failed source. A different company name is not enough.
