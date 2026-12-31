## Capstone: Audit a Global Sourcing Plan

### Advance Organizer

A **sourcing plan** says who you will buy from, on what terms, how the goods will travel, and how you will cope when something breaks. You already have the separate tools. This unit uses them together on a plan you have never seen.

| Lens | Question it answers | Answer comes in |
| --- | --- | --- |
| Term risk | Who bears a loss, and where does that change? | A named point |
| Total cost of ownership (TCO), meaning every cost of getting and using a unit | What does a unit really cost? | Money per unit |
| Mode fit | Is sea, air, or another mode worth its price? | Money per kilogram, days |
| Chokepoints | What single thing could stop supply? | Shares, named nodes |
| Recovery gap | How long would we be without supply? | Days, money per event |

You will finish with three tools:

- **Integrated evaluation memo:** a short document with your recommendation, the five findings side by side, and what the call rests on.
- **Assumption register:** a table of every input you had to supply yourself, the value you used, and what happens if it is wrong.
- **Recommendation flip conditions:** the specific values or facts at which your recommendation would change.

> [!question] Entry Prediction  
> Harbor Pump Co. (a fictional firm) buys 20,000 electronic control boards a year. A proposal says: "Switch from Supplier A at $40 to Supplier B at $36 and save $80,000 a year. B's chip modules come from two vendors, so supply is protected."
>
> Which will the audit find? (1) Both claims hold. (2) Only the saving holds. (3) Only the protection holds. (4) Neither holds.

> [!check]- Answer & Why  
> **(4) Neither holds.** The $80,000 compares prices only, leaving out freight, stock, defects, and the cost of approving a new supplier. "Two vendors" counts only the names you can see. If both vendors buy from the same chip factory, one fire stops both. The worked example below shows each step.

### Concrete-to-Abstract Model

#### Four ways a reasonable-looking plan breaks

- **A sea lane fails.** In March 2021 the ship *Ever Given* blocked the Suez Canal for about six days. From late 2023, attacks in the Red Sea led many carriers to sail around southern Africa, adding roughly one to two weeks between Asia and Europe.
- **One chip plant fails.** A March 2021 fire at Renesas's Naka plant in Japan cut supply of chips that carmakers depended on. Restoring production took about three months.
- **A make-or-buy choice fails.** Boeing handed large sections of the 787 to outside partners, who subcontracted further. Integration problems and poor sight of the lower tiers contributed to a first delivery more than three years late.
- **A trade term misfits (illustrative).** A contract says FOB, a rule under which risk passes to the buyer when goods are on board the ship. The seller drops the goods at an inland warehouse, and a forklift crushes them before loading. The seller still bears the risk of goods it no longer physically controls, and the parties argue over when the damage happened.

Each story is invisible on a price list. Each one is caught by asking a different question.

#### The structure of an audit

```mermaid
flowchart TD
    P["Unseen plan"] --> T["1. Term risk"]
    P --> C["2. TCO"]
    P --> M["3. Mode fit"]
    P --> K["4. Chokepoints"]
    K --> R["5. Recovery gap"]
    T --> L{"Passes every must-pass limit?"}
    C --> L
    M --> L
    R --> L
    L -- "No" --> X["Fix the plan or reject it"]
    X --> P
    L -- "Yes" --> E["Compare cost plus expected disruption cost"]
    E --> Memo["Memo: call, assumption register, flip conditions"]
```

A **must-pass limit** is a line the firm will not cross, such as "no single event may cost more than $1,000,000."

#### The recovery arithmetic

**Time-to-survive (TTS)** is how long you can keep going on the stock you hold. **Time-to-recover (TTR)** is how long the broken source takes to resume.

$$
\text{gap days} = \text{TTR} - \text{TTS} \quad (\text{use } 0 \text{ if the result is negative})
$$

$$
\text{loss per event} = \text{gap days} \times \text{daily stoppage cost}
$$

$$
\text{expected loss per year} = \text{loss per event} \times \text{events per year}
$$

**The invariant:** the five lenses answer different questions, so keep their answers visible. Check the limits first, compare money among the plans that pass, and say what would reverse the call.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: the plan as received

| Item | Supplier A (current) | Supplier B (proposed) |
| --- | --- | --- |
| Price per board | $40.00 | $36.00 |
| Freight and insurance per board | $1.00 | $1.80 |
| Import duty rate | 5% | 5% |
| Days in transit | 28 | 56 |
| Days of buffer stock | 45 | 90 |
| Defect rate | 0.5% | 2% |
| One-time approval cost | none | $120,000 |

B would sell on FOB terms and ship by sea in shared containers. Each board weighs 0.5 kg. A stoppage costs $11,000 a day in lost margin. Finance's limit is $1,000,000 per event.

#### Step 1: Term risk

Shared-container cargo is handed to a consolidator (a firm that packs several shippers' goods into one box) *before* it reaches the ship. FOB puts the risk handoff later, on board.

**Fix:** use **FCA at the named consolidator warehouse**. FCA passes risk when the goods are handed to the buyer's carrier. **Why:** the risk point now matches a handoff you can observe. The cost is that Harbor takes risk earlier, so its cargo insurance must start at that warehouse. A carrier's own liability is capped and is no substitute.

Remember that risk transfer, cost transfer, and title (ownership) are separate handoffs. FCA does not settle title; the contract must.

#### Step 2: TCO

The plan omits the **carrying cost rate**, the yearly cost of holding stock as a share of its value. Assume 25%. Money is tied up for transit days plus buffer days.

- A: $\$40 \times 0.25 \times 73/365 = \$2.00$
- B: $\$36 \times 0.25 \times 146/365 = \$3.60$

Assume each defect costs $100 to fix, and spread B's approval cost over three years (60,000 boards).

| Cost per board | A | B | B minus A |
| --- | --- | --- | --- |
| Price | $40.00 | $36.00 | −$4.00 |
| Freight and insurance | $1.00 | $1.80 | +$0.80 |
| Duty | $2.00 | $1.80 | −$0.20 |
| Carrying stock | $2.00 | $3.60 | +$1.60 |
| Defects | $0.50 | $2.00 | +$1.50 |
| Approval cost | $0.00 | $2.00 | +$2.00 |
| **TCO** | **$45.50** | **$47.20** | **+$1.70** |

**Why it matters:** the $80,000 "saving" is really an extra cost of $34,000 a year ($\$1.70 \times 20{,}000$) during the approval-cost period.

> **Misconception repair: "The lowest unit price means the lowest total cost."** B's lower price *causes* none of its other costs to fall except duty. Its distance, defects, and newness add $5.90, which is more than the $4.00 saved on price.

#### Step 3: Mode fit

Should B's boards fly? Assume air costs $4.00 more per kg than sea and cuts transit from 56 days to 8.

**Value density** is value per kilogram: $\$36 / 0.5 = \$72$ per kg. The **break-even value density** is where the carrying cost saved equals the extra freight:

$$
\frac{\$4.00}{0.25 \times 48/365} \approx \$122 \text{ per kg}
$$

At $72, sea wins. If faster delivery also cut 30 days of buffer, the break-even would fall to about $75 per kg. Sea would still win, but narrowly. This assumes the boards are dense enough that freight is billed on actual weight.

#### Step 4: Chokepoints

Trace past tier 1 (your direct supplier) to the suppliers behind it. A **fab** is a chip factory.

```mermaid
flowchart LR
    F["Fab F: 100% of chips"] --> M1["Module vendor M1: 50%"]
    F --> M2["Module vendor M2: 50%"]
    M1 --> B["Supplier B: 100% of boards"]
    M2 --> B
    B --> H["Harbor Pump"]
```

The Herfindahl–Hirschman Index (HHI) adds up each source's share squared. A value of 1 means a single source.

- Module level: $0.5^2 + 0.5^2 = 0.50$, which looks like two sources.
- Fab level: $1.0^2 = 1.00$, which is one source.

B's sea lane also crosses a narrow strait. Assume rerouting adds 14 days. B's 90-day buffer absorbs that, although the buffer is thinner until it is rebuilt.

> **Misconception repair: "Dual sourcing removes the chokepoint."** It protects against failures that hit M1 and M2 *independently*, such as one vendor's machine breaking. A fire at Fab F is a **common cause**: it starves both at once. Two suppliers in this diamond shape are really one.

#### Step 5: Recovery gap

The plan gives no fab data. Assume Fab F takes 150 days to recover and such an outage happens once in 20 years. A has not disclosed its fab, so assume it also uses F. That is the choice least favorable to staying with A.

|  | TTS | Gap | Loss per event | Expected loss per board per year of supply | TCO plus expected loss |
| --- | --- | --- | --- | --- | --- |
| B | 90 days | 60 days | $660,000 | $1.65 | $48.85 |
| A as is | 45 days | 105 days | **$1,155,000** | $2.89 | $48.39 |
| A with 60-day buffer | 60 days | 90 days | $990,000 | $2.48 | $48.39 |

The 15 extra days add $0.41 of carrying cost per board, which is included in the last row.

Look at the last two rows. **Their totals are the same, yet one breaks the $1,000,000 limit and the other does not.**

> **Misconception repair: "One composite score can settle the choice."** Even a total in money, the most meaningful single number available, hides the breach because it averages a rare large loss over many years. A points score is weaker still: its weights are chosen by someone, and a high price score can offset a failed survival limit. Show the limit as its own pass or fail line.

#### Step 6: Write the memo

**Recommendation:** Stay with A and raise its buffer from 45 to 60 days. Do not switch to B as proposed.

**Findings**

- **Term:** B's FOB misfits shared containers. Use FCA if B is ever chosen. A's term still needs checking.
- **TCO:** A is $1.70 per board cheaper before disruption costs and extra buffer.
- **Mode:** sea.
- **Chokepoint:** B has one hidden fab. A's fab is undisclosed.
- **Recovery:** A fails the limit today and passes, narrowly, with 60 days.

**Assumption register**

| Assumption | Value used | Why | If wrong |
| --- | --- | --- | --- |
| Carrying cost rate | 25% a year | Working estimate | A higher rate penalizes B's longer pipeline more |
| Defect cost and approval spread | $100; 3 years | Working estimates | Longer contract life helps B |
| Duty base | Goods price, without international freight | Simplification; rules differ by country | Recalculate duty |
| A's fab | Same as B's | Worst case for this call | A different, equally safe fab removes the need for extra buffer |
| Fab recovery and frequency | 150 days; 1 in 20 years | No data; chosen as a severe case | See flip conditions |

**Flip conditions** (changing one input at a time)

- B wins if its price falls below about **$35.60**, only $0.40 less than quoted.
- B wins if its defect rate is shown to be below about **1.5%**.
- If fab recovery exceeds about **151 days**, A's 60-day buffer no longer passes the limit, so it must grow.
- If outages are more frequent than 1 in 20 years, more buffer at A pays for itself. This changes the buffer size, **not** the supplier: A with 90 days has the same gap as B at a lower TCO ($46.73 against $47.20).

> **Misconception repair: "A risk with no data can be left out."** Leaving it out sets its value to zero, which is itself an assumption, and usually the least believable one. Put a stated value in the register and find how far it can move before your call changes.

#### Faded example: a reshoring proposal

**Reshoring** means moving supply back to your home country. A firm buys 50,000 sensors a year. A proposal says a domestic plant will "eliminate our supply risk." That plant would still buy its sensor chip from the same single fab the offshore supplier uses.

| Cost per sensor | Offshore | Domestic |
| --- | --- | --- |
| Price | $16.00 | $22.00 |
| Freight | $1.20 | $0.30 |
| Duty (10% offshore) | $1.60 | $0.00 |
| Carrying at 25% | $1.60 (146 days) | ? (36.5 days) |
| Defects | $0.20 | $0.60 |
| Approval and ramp-up | $0.00 | $1.00 |
| **TCO** | **$20.60** | **?** |

A stoppage costs $20,000 a day.

| Event | TTR | Frequency | Offshore buffer: 90 days | Domestic buffer: 30 days |
| --- | --- | --- | --- | --- |
| Chip fab outage | 120 days | 1 in 20 years | 30-day gap | ? |
| Long port shutdown | 105 days | 1 in 10 years | 15-day gap | No gap |

> [!question] Faded Step
>
> 1. Find the domestic carrying cost and TCO.
> 2. Find the domestic chip gap, its loss per event, and each option's total expected loss per year.
> 3. **Flip condition:** at what offshore duty rate would the two TCOs be equal?
> 4. Write your call in one sentence.

> [!check]- Answer & Why
>
> 1. Carrying: $\$22 \times 0.25 \times 36.5/365 = \$0.55$. TCO: **$24.45**, which is $3.85 more per sensor, or $192,500 a year.
> 2. Gap: $120 - 30 = 90$ days, so **$1,800,000** per event. Domestic expected loss: $\$1{,}800{,}000/20 = \$90{,}000$ a year. Offshore: chip $\$600{,}000/20 = \$30{,}000$ plus port $\$300{,}000/10 = \$30{,}000$, for **$60,000**.
> 3. Offshore TCO without duty is $19.00. Solve $19.00 + 16t = 24.45$, giving $t \approx$ **34%**. This compares TCO only; including expected loss raises it to about 38%.
> 4. **Do not reshore as proposed:** it costs more and raises expected disruption loss.
>
> **Why:** reshoring removes the port risk but inherits the fab dependency, and the smaller buffer leaves less time to survive it. The new domestic site is also a single plant with a ramp-up to get through. An audit should also list plant fire for *both* options. It is not quantified here; if both plants have the same fire risk, the smaller domestic buffer would make reshoring look worse.

> **Misconception repair: "Reshoring automatically lowers risk."** Distance is only one source of risk. Moving the last factory does not move the chip fab behind it.

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> A colleague writes: "I averaged five lens scores. Plan X got 7.4 and Plan Y got 6.9, so choose X. We had no flood data, so I skipped flood." Explain what can go wrong and what you would send instead.

> [!check]- Answer & Why  
> Averaging lets strength in one lens cancel failure in another, so X could breach a must-pass limit and still score higher. The weights also decide the result without saying why. Skipping flood treats its frequency or loss as zero.
>
> Send a memo with each finding in its own unit, limits checked first, a stated flood assumption in the register, and the value of that assumption at which the call would flip.

> [!question] Audit a new plan  
> A brake maker buys 40,000 castings a year. It now buys offshore from O under **CIF** (the seller pays sea freight and buys insurance to the buyer's port). It holds 60 days of buffer.
>
> A proposal moves everything to nearby supplier N, which has "two plants for safety," both in one river valley. The firm would hold 15 days of buffer.
>
> - TCO per casting: O $12.00, N $12.60
> - A flood stops both N plants for 60 days, about once in 10 years
> - A port closure stops O's arrivals for 45 days
> - Stoppage cost: $8,000 a day
>
> (a) A container from O falls overboard mid-ocean. Who bears the loss?  
> (b) Give your recommendation, one assumption, and one computed flip condition.

> [!check]- Answer & Why  
> **(a) The buyer.** Under CIF, risk passed when the goods were on board at the origin port. The seller paying freight to the destination moves the *cost* point, not the *risk* point. The buyer claims on the insurance the seller bought, which need only be minimum cover, so check what it includes. If containers are handed over before loading, CIP (the any-mode counterpart) fits better.
>
> **(b) Stay with O.**
>
> - **TCO:** N adds $\$0.60 \times 40{,}000 = \$24{,}000$ a year.
> - **Chokepoint:** two plants in one valley share a flood, so they act as one source for this event.
> - **Recovery:** N's gap is $60 - 15 = 45$ days, a $360,000 loss per flood, or $36,000 expected per year. O's 60-day buffer covers the 45-day port closure.
> - **Assumption:** the proposal lists no other O risks, so none are priced. N's term and mode are also unstated and must be confirmed.
> - **Flip condition:** N's total disadvantage is $\$24{,}000 + \$36{,}000 = \$60{,}000$ a year. N would win if it avoided unlisted O risks with an expected loss above that amount.
>
> **Why:** "nearer" and "two plants" sound protective, but the added cost, shared flood, and smaller buffer all work against N.

### Retention Anchors

**Core primitives**

- Five lenses: term risk, TCO, mode fit, chokepoints, recovery gap.
- Integrated evaluation memo, assumption register, flip conditions.

**Causal edges**

- Handoff before the term's risk point → disputes and mismatched insurance.
- Lower price with longer lead time or more defects → TCO can rise.
- Shared sub-tier source → several visible suppliers fail together.
- TTR longer than TTS → stoppage → lost margin.
- Missing input left out → silently treated as zero.

**Boundary conditions**

- Dual sourcing helps against independent failures, not against a shared cause.
- Reshoring removes some route risks and can keep or add others.
- Expected loss does not show whether you survive the single bad event.
- A flip condition holds with the other inputs fixed. If one changes, recompute.
- A call is only as firm as the assumptions that could reverse it, so name them.
