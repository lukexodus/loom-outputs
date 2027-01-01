## Chapter 4 Synthesis: Carve, Pour or Stack: Process–Volume Economics

**The chapter in one sentence:** first keep only the routes that can make an acceptable part on time, then find which one has the lowest **total** cost at **your** quantity.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    REQ["Requirements: shape, material, strength, delivery date"] -->|remove routes that fail| ROUTES["Acceptable routes"]

    ROUTES --> CARVE["Carve: machine from solid stock"]
    ROUTES --> POUR["Pour or mold: shape stored in tooling"]
    ROUTES --> STACK["Stack: build each part in layers"]

    CARVE -->|chips and cutting time| V["Per-part cost v"]
    CARVE -->|programming and fixtures| F["Fixed cost F"]
    POUR -->|mold paid up front| F
    POUR -->|short time per part, shared across cavities| V
    STACK -->|machine hours for every part| V

    HIDDEN["Buy-to-fly, scrap credit, finishing"] --> V
    EXTRA["Fixtures, tool replacement, change allowance"] --> F

    F --> TOTAL["Total cost C = F + v x n"]
    V --> TOTAL
    N["Quantity n"] --> TOTAL
    TOTAL --> UNIT["Unit cost U = F / n + v"]
    TOTAL -->|set two totals equal| CROSS["Crossover Q* = extra F / saving in v"]

    CROSS --> PICK["Choose the route"]
    LEAD["Lead time: can it arrive when needed?"] --> PICK
```

### Side-by-Side Discrimination Table

| Confusable pair (A vs B) | Think A when... | Think B when... | Failure mode if you mix them up |
| --- | --- | --- | --- |
| **Fixed cost** vs **per-part cost** | You do *not* pay it again for one more part | You *do* pay it again for one more part | Spreading a repeating cost over the quantity, so large orders look too cheap |
| **Total cost** vs **unit cost** | Comparing routes or finding a crossover | Asking what each part costs at a stated quantity | Quoting "per part" with no quantity attached |
| **Low fixed cost** route vs **low per-part cost** route | Quantity is below the crossover | Quantity is above the crossover | Buying a mold that never pays for itself, or printing thousands of identical parts |
| **Machining** vs **casting** | Few parts, or the design may still change | Many identical parts, enough to repay the mold | Ignoring chips on one side, or finishing on the other |
| **Molding** vs **additive** | Many copies of one shape | Few copies, or every part is different | Assuming printed parts get cheap at volume the way molded parts do |
| **More cavities** vs **more printers** | You want less press time per part | You want more printed parts per day | Treating extra capacity as a lower cost per part |
| **Buy-to-fly** vs **net material cost** | Judging how much stock is wasted | Counting the money: stock paid minus scrap recovered | Assuming scrap is refunded at the purchase price |
| **Change allowance** vs **actual change cost** | Comparing routes on average before you know | Asking whether you could survive the change happening | Treating an average as a worst case |
| **Cheapest** vs **acceptable** | Ranking routes that already pass | Deciding which routes may be ranked at all | Picking a low-cost part that is too weak or arrives too late |

### Interleaved Practice Set

Try each one on paper before opening the answer.

> [!question] Problem 1: Three routes, two order sizes  
> A bracket can be made three ways, and all three pass the strength test.
>
> - **Machining:** quoted at $500 total for 10 parts and $1,700 total for 50 parts.
> - **Casting:** $2,000 up front, then $6 per part.
> - **Printing:** $50 up front, then $40 per part.
>
> Which route is cheapest for 40 parts? For 200 parts? Over what quantity range does each route win?

> [!check]- Answer & Why  
> **Recover the machining costs from its quotes**
>
> - $v = (1700 - 500) / (50 - 10) = 30$ dollars per part
> - $F = 500 - 30 \times 10 = 200$ dollars
>
> **Totals**
>
| Route | 40 parts | 200 parts |
| --- | --- | --- |
| Printing | $1,650 | $8,050 |
| Machining | **$1,400** | $6,200 |
| Casting | $2,240 | **$3,200** |
>
> **Switch points**
>
> - Printing to machining: $(200 - 50) / (40 - 30) = 15$ parts
> - Machining to casting: $(2000 - 200) / (30 - 6) = 75$ parts
>
> So printing wins below 15, machining wins from 16 to 74, and casting wins from 76 up. At exactly 15 and 75, two routes tie.
>
> **Why:** no route beats another on *both* costs, so each one gets its own winning range.

> [!question] Problem 2: The printer farm proposal  
> You need 10,000 identical plastic clips.
>
> - **Molding:** $6,000 mold with 4 cavities, 40 s cycle, press rate $72 per hour, $0.50 material per clip.
> - **Printing:** no tooling, 2 machine-hours per clip, printer rate $3 per hour (this covers the cost of owning the printer), $1.00 material per clip.
>
> A colleague says, "Buy 20 printers. At that scale printing will beat the mold." Are they right? Where is the crossover?

> [!check]- Answer & Why  
> **Per-part costs**
>
> - Molding time per clip: $40 / 4 = 10$ s. The press costs $0.02 per second, so $v = 0.50 + 0.20 = 0.70$ dollars.
> - Printing: $v = 1.00 + 2 \times 3 = 7.00$ dollars.
>
> **Crossover:** $6000 / (7.00 - 0.70) \approx 952.4$, so molding strictly wins from **953 clips**.
>
> **At 10,000 clips**
>
> - Molding: $13,000, or $1.30 each
> - Printing: $70,000, or $7.00 each
>
> **The colleague is wrong.** Twenty printers split 20,000 machine-hours into 1,000 hours each (about 42 days nonstop). Each clip still uses 2 machine-hours. The farm adds **capacity**, but it does not lower $v$. The press needs only about 28 hours of running time.

> [!question] Problem 3: The quote is not the whole story  
> You need 200 aluminum brackets, each 0.5 kg finished. Stock or casting metal costs $8 per kg, and clean scrap sells for $1 per kg.
>
|  | Machining | Casting |
| --- | --- | --- |
| Buy-to-fly | 6 | 1.2 |
| Other cost per part, including finishing | $18.50 | $11.30 |
| Up-front cost | $400 | $3,600 mold + $600 finishing fixture |
| Cost of a design change | $200 | $2,000 |
>
> There is a 30% chance of one design change.
>
> **(a)** Which route has the lower expected total?  
> **(b)** You then learn that the mold takes 8 weeks, but 50 brackets are due in 2 weeks. Machining can meet every date. Does your choice change?

> [!check]- Answer & Why  
> **Per-part cost**
>
> - Machining buys 3 kg for $24 and recovers $2.50 from 2.5 kg of scrap. $v = 24 - 2.50 + 18.50 = 40$ dollars.
> - Casting buys 0.6 kg for $4.80 and recovers $0.10. $v = 4.80 - 0.10 + 11.30 = 16$ dollars.
>
> **(a) Expected totals at 200 parts**
>
> - Machining: $400 + 40 \times 200 + 0.3 \times 200 = 8{,}460$ dollars
> - Casting: $4{,}200 + 16 \times 200 + 0.3 \times 2{,}000 = 8{,}000$ dollars
>
> **Casting** is lower by $460. The tie point is a change probability of about **56%**.
>
> **(b) Yes, switch to all machining.** Casting now needs a stopgap:
>
> - Machine the first 50: $400 + 50 \times 40 = 2{,}400$ dollars
> - Cast the other 150: $4{,}200 + 150 \times 16 = 6{,}600$ dollars
>
> The combined $9,000 is already more than $8,400 for machining all 200, even before any change allowance. You would pay two sets of fixed costs, and only 150 parts would earn back the mold.

> [!question] Problem 4: "That mold is obviously worse"  
> Two molds make the same acceptable plastic cap, each at $2.00 per cap.
>
> - **Aluminum mold:** $3,000, lasts 5,000 caps.
> - **Steel mold:** $8,000, lasts 100,000 caps.
>
> Machining is also possible at $500 up front and $4.00 per cap. A teammate crosses out the steel mold: "Same cost per cap, higher price. It can never win." Check this at 4,000 caps and at 12,000 caps.

> [!check]- Answer & Why
>
| Route | 4,000 caps | 12,000 caps |
| --- | --- | --- |
| Machining | $16,500 | $48,500 |
| Aluminum mold | **$11,000** (1 mold) | $33,000 (3 molds) |
| Steel mold | $16,000 | **$32,000** (1 mold) |
>
> The teammate is right at 4,000 and **wrong at 12,000**.
>
> **Why:** discarding a beaten route is valid only when you compare the *real* fixed costs. At 12,000 caps the aluminum option costs $9,000 in tooling, not $3,000, because worn molds must be replaced.

### Novel Transfer Challenge

> [!question] The custom earpiece company  
> A company will sell 3,000 custom earpieces this year, each shaped to **one customer's ear**. It will also sell 3,000 **identical** charging cradles. All routes below give acceptable parts on time.
>
| Item | Printing | Molding |
| --- | --- | --- |
| Earpiece | $8 file preparation per design + $4 per piece | $60 mold per design + $1 per piece |
| Cradle | $9 per piece, no setup | $12,000 mold + $1 per piece |
>
> There is a 50% chance the cradle design changes before production. A change costs $4,000 in mold rework and nothing for printing.
>
> A manager says, "Both are 3,000 units, so use the same process for both." What do you recommend?

> [!check]- Answer & Why  
> **Earpieces: print them.**  
> The quantity that matters is the number of parts **sharing one mold**, which here is 1.
>
> - Printed: $8 + 4 = 12$ dollars each, or $36,000 in total
> - Molded: $60 + 1 = 61$ dollars each, or $183,000 in total
>
> A mold would need 18 copies of the same ear shape to strictly win, since $(60 - 8) / (4 - 1) \approx 17.3$.
>
> **Cradles: mold them.**
>
> - Crossover: $12{,}000 / (9 - 1) = 1{,}500$ parts, and you need 3,000
> - Printed: $27,000
> - Molded: $15,000, plus a change allowance of $0.5 \times 4{,}000 = 2{,}000$, for **$17,000**
>
> Even a *certain* change gives only $19,000, so the change risk cannot reverse this choice.
>
> **What to tell the manager:** equal annual volume does not mean equal economics. Ask **"How many parts share each fixed cost?"** The earpieces are 3,000 orders of one. The cradles are one order of 3,000.
