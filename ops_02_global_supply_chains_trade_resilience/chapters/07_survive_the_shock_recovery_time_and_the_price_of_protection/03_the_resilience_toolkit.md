## The Resilience Toolkit

### Advance Organizer

You can already find where a supply chain is fragile and measure how long it would take to hurt. This unit covers what you can **do** about it.

Three ideas you will reuse:

- **Lock-in:** when tooling or know-how is specific to one supplier, switching is slow and costly, and that supplier can squeeze you (called *holdup*).
- **The diamond:** two direct (tier-1) suppliers that both buy from one deeper (tier-2) supplier can fail together.
- **Two clocks:** *time-to-survive* (TTS) is how long you can keep going after a supply stops, and *time-to-recover* (TTR) is how long until you again receive what you need.

The **exposure gap** is the stretch where you have run out but supply is not back yet. The four tools here matter only if they change one of those two clocks.

> [!question] Entry Prediction  
> A device maker holds 20 days of a controller chip. It buys from Supplier A, then adds Supplier B, already tested and approved. Both A and B get their silicon wafers (the discs chips are made on) from one foundry, F, which is a chip-making factory. F burns and will be down for 90 days.
>
> How large is the gap with A alone, and how large with A and B?

> [!check]- Answer & Why  
> **70 days in both cases** (90 − 20), assuming A and B have no separate wafer stock or other wafer source. B stops for the same reason A does, so adding it moves neither clock. B could still help if only A's own factory burned. Whether a backup works depends on **which thing fails**.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: two disruptions

**A ten-minute fire.** In 2000, a small fire at a Philips chip plant in New Mexico cut supply to both Nokia and Ericsson. Nokia spotted the problem within days, pushed Philips to use capacity at other plants, turned to other suppliers, and redesigned some chips so that more factories could make them. Ericsson reacted much later, when alternatives were largely taken, and reportedly lost about $400 million in sales.

**A stockpile that ran down.** After the 2011 Japan earthquake, Toyota mapped its deeper suppliers and had suppliers hold months of certain chips. In early 2021 this helped it keep building while some rivals cut output. Later that year Toyota also cut production sharply, as chip shortages and pandemic shutdowns at suppliers continued.

These stories contain four tools, often called **levers**:

| Lever | Plain meaning | Seen in |
| --- | --- | --- |
| **Buffer stock that buys time** | Extra stock held to cover an outage, counted in days of use | Toyota's chip stock |
| **Backup or reserved capacity** | A second source ready to produce, or room you pay a supplier to keep free for you | Nokia obtaining capacity elsewhere |
| **Design flexibility that admits substitutes** | A product built so that more than one part can do the job | Nokia's redesigned chips |
| **Early-warning visibility** | Learning of trouble sooner, including knowing which deeper plants your parts come from | Nokia's quick detection, Toyota's supplier map |

#### Representational: a worked example

A tracker maker (invented figures) uses 200 controllers per day. It has 3,000 on hand and 1,000 already on the way that the fire will not affect.

**Step 1: find survival time.** Both lots can be used, so $T_S = (3000 + 1000) \div 200 = 20$ days.

**Step 2: find the two routes back to supply.**

- **Wait for repair.** Normal deliveries resume after $R = 90$ days.
- **Switch.** It takes $D = 10$ days to learn of the problem and decide, then $A = 120$ days to find, approve, and receive a replacement.

**Step 3: take the faster route.** Waiting takes 90 days and switching takes $10 + 120 = 130$, so $T_R = 90$.

**Step 4: subtract.** The gap is $90 - 20 = 70$ days.

Now change one thing at a time. Supplier B below is approved, has reserved capacity, does **not** depend on the failed plant, and can cover all demand with $A = 30$. The redesign lets a second, pre-tested controller from an unaffected maker arrive with $A = 35$.

| Change | $T_S$ | $T_R$ | Gap | Why |
| --- | --- | --- | --- | --- |
| None | 20 | 90 | **70** | Waiting is the fastest route |
| 30 more days of buffer | 50 | 90 | **40** | Survival gets longer |
| Reserved capacity at B | 20 | 40 | **20** | Switching now beats waiting |
| Redesign for a substitute | 20 | 45 | **25** | A faster route exists |
| Warning only ($D = 1$) | 20 | 90 | **70** | Switching takes 121 days, so you still wait |
| Warning plus B | 20 | 31 | **11** | Earlier start on a usable route |
| Buffer plus B | 50 | 40 | **0** | Supply returns before stock runs out |
| B, but B also needs the failed plant | 20 | 90 | **70** | The backup fails too |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 235" role="img" font-family="sans-serif" font-size="12">  
<title>Survival, gap and recovery under four choices (svg_diagram)</title>  
<text x="0" y="16" fill="currentColor" font-size="13">Two clocks and the gap (svg_diagram)</text>  
<text x="0" y="47" fill="currentColor">No lever</text>  
<rect x="120" y="32" width="100" height="22" fill="`#2e7d32`" />  
<rect x="220" y="32" width="350" height="22" fill="`#c62828`" />  
<text x="395" y="47" fill="`#ffffff`" text-anchor="middle">gap 70</text>  
<text x="0" y="83" fill="currentColor">More buffer</text>  
<rect x="120" y="68" width="250" height="22" fill="`#2e7d32`" />  
<rect x="370" y="68" width="200" height="22" fill="`#c62828`" />  
<text x="470" y="83" fill="`#ffffff`" text-anchor="middle">gap 40</text>  
<text x="0" y="119" fill="currentColor">Reserved B</text>  
<rect x="120" y="104" width="100" height="22" fill="`#2e7d32`" />  
<rect x="220" y="104" width="100" height="22" fill="`#c62828`" />  
<rect x="320" y="104" width="250" height="22" fill="`#455a64`" />  
<text x="270" y="119" fill="`#ffffff`" text-anchor="middle">gap 20</text>  
<text x="445" y="119" fill="`#ffffff`" text-anchor="middle">supply back</text>  
<text x="0" y="155" fill="currentColor">Buffer and B</text>  
<rect x="120" y="140" width="200" height="22" fill="`#2e7d32`" />  
<rect x="320" y="140" width="250" height="22" fill="`#455a64`" />  
<text x="445" y="155" fill="`#ffffff`" text-anchor="middle">supply back, no gap</text>  
<line x1="120" y1="180" x2="570" y2="180" stroke="currentColor" />  
<text x="120" y="197" fill="currentColor" text-anchor="middle">0</text>  
<text x="220" y="197" fill="currentColor" text-anchor="middle">20</text>  
<text x="320" y="197" fill="currentColor" text-anchor="middle">40</text>  
<text x="370" y="197" fill="currentColor" text-anchor="middle">50</text>  
<text x="570" y="197" fill="currentColor" text-anchor="middle">90 days</text>  
<text x="120" y="222" fill="currentColor">Green: surviving. Red: gap. Grey: supply restored.</text>  
</svg>

#### Abstract: the rule

$$
T_R = \min(R,\; D + A) \qquad \text{Gap} = \max(0,\; T_R - T_S)
$$

In words: recovery takes whichever route is quicker, and the gap is recovery time minus survival time, never below zero.

```mermaid
flowchart LR
    B["Buffer stock"] -->|raises| TS["Survival time"]
    C["Backup capacity"] -->|shortens switching| TR["Recovery time"]
    F["Flexible design"] -->|opens a faster route| TR
    V["Early warning"] -->|cuts detection delay| TR
    TS --> G["Exposure gap"]
    TR --> G
    X["Shared failed plant"] -.->|can disable| C
    X -.->|can disable| F
```

#### Your turn: a faded example

A pump maker uses 50 castings a day and holds 900. Its port closes, and normal deliveries will not resume until day 40. Shipping through another port takes $D = 4$ days to detect and decide, then $A = 26$ days to arrange and deliver.

> [!question] Faded step 1  
> Survival time is $900 \div 50 = 18$ days. What are the recovery time and the gap?

> [!check]- Answer & Why  
> $T_R = \min(40,\; 4 + 26) = 30$ days, so the gap is $30 - 18 = 12$ days. The other port beats waiting by 10 days, but castings still arrive after the stock is gone.

> [!question] Faded step 2  
> How many extra castings would close the remaining gap? Would a second casting supplier that ships through the closed port help instead?

> [!check]- Answer & Why  
> You need $12 \times 50 = 600$ extra castings, stored where the closure does not block them. The second supplier does not help on its normal route because it is stuck at the same **chokepoint**. What matters is an independent path, not another company name.

### First-Principles Mechanism & Misconceptions

A shortage exists only while you need a part and cannot get it. So in a full stoppage, a lever can shrink the gap by making your stock last longer or by bringing supply back sooner.

| Lever | Works only if | Does little or nothing when |
| --- | --- | --- |
| Buffer | It is the affected part, usable, and out of harm's way | The outage far outlasts it (the remainder stays exposed) |
| Backup or reserved capacity | It is approved, truly available, and independent of the failure | It shares the failed plant, port, region, or export rule |
| Flexible design | The substitute is tested in advance and obtainable | The substitute shares the same source |
| Early warning | You have an action ready to start | Your only choice is still to wait |

**Boundary conditions**

- A backup covering only part of demand does not end the shortage. It shrinks the daily shortfall and makes the buffer drain more slowly.
- Warning that arrives **before** the disruption, such as an announced strike, can also lengthen survival by letting you stock up.
- The simple rule treats one part with a full stop. With several parts, the one with the worst gap can halt the whole product.

#### Misconception 1: "A second supplier fixes concentration risk"

**Predict:** A and B each supply 50%. Using shares as decimals, HHI (the sum of squared supply shares) is $0.5^2 + 0.5^2 = 0.5$, or two effective sources. It looks safer than one.

**Refute:** At tier 2, F supplies 100%. HHI there is $1$, meaning one effective source.

**Repair:** Ask, "For **this** failure, does the second source keep producing?" Trace both suppliers upstream, and check shared locations, routes, and export rules.

#### Misconception 2: "Resilience just means holding more inventory"

**Predict:** More stock always solves it.

**Refute:** To close the 70-day gap by stock alone, the tracker maker needs $70 \times 200 = 14{,}000$ more chips. At $8 each and a 25\% annual carrying cost rate, that ties up $112,000 and costs $28,000 a year. A longer outage would still outrun it.

**Repair:** Stock moves only the survival clock. The other three levers can attack the recovery clock, and a combination may need far less stock.

#### Misconception 3: "The lowest unit price gives the lowest total cost"

**Predict:** For 50,000 chips a year, X at $7.60 beats Y at $8.00.

**Refute:** Suppose X's longer lead time needs 6,000 more chips of buffer than Y, its defect rate is 2% against 0.5%, and each defect costs $20.

| Annual cost line | X | Y |
| --- | --- | --- |
| Purchase | $380,000 | $400,000 |
| Carrying the extra buffer | $11,400 | $0 |
| Defects | $20,000 | $5,000 |
| **Total of these lines** | **$411,400** | **$405,000** |

**Repair:** Compare total cost of ownership (TCO), meaning every cost the choice causes. Y is $6,400 cheaper on these lines, even before disruption losses.

#### Misconception 4: "Bringing production home automatically lowers risk"

**Predict:** A nearby factory removes the danger.

**Refute:** If that factory still needs wafers from F, F's fire stops it too. If it is your only assembler, one local storm can also stop everything.

**Repair:** Moving closer can remove a sea chokepoint or shorten transit. It helps only with failures whose path it actually changes.

### Contrasting Cases

|  | Supplier holdup | Canal blockage | **Non-example:** cargo lost at sea |
| --- | --- | --- | --- |
| **Situation** | Your only molder controls the only mold for your casing and stops shipping in a price dispute | A canal closes on your shipping route, as Suez did in 2021 | Chips sold FCA Kaohsiung terminal go overboard after handover to your carrier |
| **What fails** | A relationship you are locked into | A route | One shipment |
| **Lengthen survival** | Stock of casings | Stock at your own site | Stock you already held |
| **Shorten recovery** | A second mold you own, with an approved molder ready to run it | An air bridge (urgent units by air, the rest by sea) | A ready source for a fast replacement order |
| **Trap** | A second molder with no mold cannot start quickly | A second supplier using the same canal stays blocked | Arguing over who pays restores no chips |

**The risk-transfer dispute, resolved.** You demand free replacement chips, and the seller refuses. Under FCA (Free Carrier), risk passed when the seller handed the goods to your carrier, so the loss is yours unless the seller failed some other duty, such as proper packing. Cargo insurance, if you bought it, can repay money. The Incoterms rule and the insurance decide **who bears the loss**; by themselves they change neither $T_S$ nor $T_R$.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, name the four levers, say which clock each mainly moves, and give one condition for each to work.

> [!check]- Answer & Why
>
> - **Buffer:** lengthens survival, if the stock is usable and unaffected.
> - **Backup or reserved capacity:** shortens recovery, if it is ready and independent of the failure.
> - **Flexible design:** shortens recovery, if a substitute is pre-tested and obtainable.
> - **Early warning:** shortens the detection delay and so can shorten recovery, if there is an action to start.
>
> Each condition matters because a lever that cannot operate during the failure moves no clock.

> [!question] 2. Discrimination  
> A typhoon will shut your supplier's whole region. Which proposals reduce the gap?  
> (a) A backup supplier next door to the first.  
> (b) Three more weeks of stock in a distant, safe warehouse.  
> (c) A daily status feed, with no alternative source.  
> (d) Moving your final assembly home while still buying from the same supplier.

> [!check]- Answer & Why  
> Only **(b)** clearly reduces it, by up to 21 days of survival. (a) shares the typhoon. (c) tells you sooner but offers no faster route, assuming the feed gives no notice early enough to stock up. (d) leaves the failed supply path in place.

> [!question] 3. Novel transfer  
> A medical device maker has $T_S = 25$, $R = 60$, $D = 12$, and an independent, approved backup with $A = 40$. Proposal P cuts $D$ to 2. Proposal Q adds 20 days of buffer. Find the current gap, the gap under each, and the gap under both.

> [!check]- Answer & Why
>
| Plan | $T_S$ | $T_R$ | Gap |
| --- | --- | --- | --- |
| Current | 25 | 52 | 27 |
| P | 25 | 42 | 17 |
| Q | 45 | 52 | 7 |
| Both | 45 | 42 | 0 |
>
> Q helps more than P on its own, but only the pair closes the gap. P saves 10 days of recovery, while Q adds 20 days of survival.

> [!question] 4. Spiral link  
> Nokia and Ericsson were hit by the same fire. Use $D$ and $A$ to explain how their gaps could differ.

> [!check]- Answer & Why  
> The failed plant was shared, but each firm's response was not. Nokia's quicker detection cut $D$. Its access to other capacity and willingness to redesign gave it routes with a shorter $A$. Ericsson started later and found fewer options, so its recovery took longer. A disruption's cost depends on the response as well as the event.

### Retention Anchors

**Primitives**

- Buffer: stock that buys time.
- Backup capacity: a source ready to take over.
- Flexible design: another part can do the job.
- Early warning: the response starts sooner.

**Causal edges**

- More usable cover → longer $T_S$.
- Ready independent capacity or substitute → shorter switching time.
- Earlier detection plus a ready action → shorter $T_R$.
- Shared failed source → the backup may change nothing.

**Refuted**

- Two suppliers do not guarantee two independent paths.
- Resilience is more than inventory.
- Lowest price is not necessarily lowest TCO.
- A closer factory is not automatically a safer one.

**One question to carry forward:** *For this particular failure, which clock does the lever move, and by how much?* Next, in **Pricing the Protection**, you weigh what moving that clock costs.
