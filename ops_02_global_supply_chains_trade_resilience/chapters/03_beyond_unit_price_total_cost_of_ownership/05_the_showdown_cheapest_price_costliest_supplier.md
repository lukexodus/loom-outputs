## The Showdown: Cheapest Price, Costliest Supplier

In March 2021 the container ship *Ever Given* blocked the Suez Canal for about six days. The same month, a fire at a Renesas chip factory in Japan deepened an already severe shortage of car chips. From late 2023, attacks in the Red Sea led many shipping lines to sail the much longer way around Africa.

A supplier's price quote shows none of this. It also shows none of the quieter costs: import tax, faulty parts, and cash stuck in goods you cannot use yet.

### Advance Organizer

**Goal.** From a blank page, list every cost of buying from each supplier, rank the suppliers, and find the value of one input at which the winner changes.

**Use this when** two or more sources can supply the same item and they differ in price, distance, quality, trade terms or setup effort.

**You already have these tools:**

- **Landed cost:** price plus every cost of getting a unit to your door, adjusted for what each quote's Incoterms rule (the trade term saying who pays what) already includes.
- **Money on the water:** goods in transit tie up cash, and tied-up cash has a cost.
- **Hidden lines:** defects, delay fees and setup costs belong in the comparison.
- **Currency and cash timing:** exchange rates and payment dates change what you really pay.
- **Rearranging:** you can solve one equation for one unknown.

**Three new ideas:**

1. A **total cost of ownership (TCO) ledger** is an itemised list of what one usable unit from one supplier costs you, beyond its price.
2. The **dominant cost driver** is the ledger line that does the most to put the winner ahead.
3. A **break-even input** is the value of one assumption (such as defect rate) at which two suppliers tie. Cross it and the ranking flips.

### The Case

You buy 100,000 electronic control boards a year. Two suppliers can make them.

| Input | Supplier A (overseas) | Supplier B (nearby) |
| --- | --- | --- |
| Price per board | $20.00 | $23.00 |
| Trade term | FCA origin terminal | FCA supplier's dock |
| Freight and insurance you pay, per board | $1.20 | $0.70 |
| Import duty rate | 10% | 0% (trade agreement) |
| Destination charges per board, including expected delay fees | $0.60 | $0.30 |
| Defect rate | 4% | 1% |
| Days in transit | 40 | 5 |
| Extra buffer stock, in days of use | 30 | 15 |
| One-time onboarding (audits, test equipment) | $60,000 | $30,000 |

**FCA** means the seller hands the goods, cleared for export, to your carrier at the named place. From there you pay the freight and carry the risk.

**Assumptions for both suppliers:**

- Each defective board costs $30 to find and put right.
- Holding stock costs 0.1% of its value per day (36.5% a year).
- You pay for boards when they are handed over, and you value tied-up boards at their price.
- This country charges duty on the goods' value without international freight. Some countries include freight and insurance.
- Onboarding is spread over three years, or 300,000 boards.

> [!question] Entry Prediction  
> A is $3.00 cheaper per board. Before building anything, predict: which supplier is cheaper overall, and roughly by how much? Then name the one line you expect to hurt A most.
>
> > [!check]- Answer & Why  
> > **B is cheaper, by $1.74 per board**, or $174,000 a year. The single biggest thing working against A is import duty ($2.00), followed by tied-up money and defects. The naive method stops at the price, which is only the cost the supplier chooses to show you.

### Conceptual Why + Worked Example

**Why a ledger works.** You are not really buying a board. You are buying a *working* board, *at your plant*, *when you need it*. Every step between the quote and that outcome that costs money gets its own line. Using the same lines for every supplier stops a cost from disappearing just because one quote hides it.

#### Step 1: Build the landed cost

- **Price:** start with the quote.
- **Freight and insurance:** FCA leaves these to you, so add them.
- **Duty:** A pays $10\% \times 20.00 = 2.00$. B pays nothing.
- **Destination charges:** add them because they are paid before the board reaches you.

#### Step 2: Add what happens after arrival, and around it

- **Defects:** spread the cost of bad boards over all boards bought. For A, $4\% \times 30 = 1.20$.
- **Tied-up money:** each board's cash is stuck while it travels and while it waits in the extra buffer. For A, that is $40 + 30 = 70$ days, so $20 \times 0.001 \times 70 = 1.40$. For B it is $23 \times 0.001 \times 20 = 0.46$.
- **Onboarding:** divide the one-time cost by the boards it serves. For A, $60{,}000 / 300{,}000 = 0.20$.

#### Step 3: Total, rank, and compare line by line

| Ledger line ($ per board) | A | B | A minus B |
| --- | --- | --- | --- |
| Price | 20.00 | 23.00 | −3.00 |
| Freight and insurance | 1.20 | 0.70 | +0.50 |
| Duty | 2.00 | 0.00 | **+2.00** |
| Destination charges | 0.60 | 0.30 | +0.30 |
| **Landed cost** | **23.80** | **24.00** | **−0.20** |
| Defects | 1.20 | 0.30 | +0.90 |
| Tied-up money | 1.40 | 0.46 | +0.94 |
| Onboarding | 0.20 | 0.10 | +0.10 |
| **TCO** | **26.60** | **24.86** | **+1.74** |

A wins on price, and still narrowly wins on landed cost. It **loses** on TCO. The dominant cost driver behind B's win is **duty**.

The price line is usually the largest number in a ledger, but the largest number is not what decides. The *differences* between columns decide.

#### A picture of the same ledger

Think of each supplier as an iceberg. **Price (visible)** is the tip above the **Waterline**, and **Hidden costs** are the mass below. **Supplier A** shows the smaller tip but drags far more underneath than **Supplier B**.

<!-- tapestry-visual:start id=ch03.it05.v1 -->
![Two icebergs at one waterline. Supplier A has a smaller tip but a much larger submerged section than Supplier B, and is larger overall.](Attachments/ch03_it05_v1.jpg)
*The cheaper tip sits on the heavier hidden mass.*
<!-- tapestry-visual:end id=ch03.it05.v1 -->

**Where the picture breaks:** most of a real iceberg is underwater, but in this ledger the price is still the biggest part of both totals. The picture shows only that hidden mass can reverse a ranking. Use the table for amounts.

#### Step 4: Find what would flip the winner

**Why this step matters.** A TCO figure is not a measured fact. $26.60 is the result of a defect rate someone estimated, a duty rule that can change, and a holding cost someone chose. So ask how wrong an input must be before your decision changes.

**Method:**

1. Pick one input and call it $x$.
2. Rewrite that supplier's TCO as a fixed part plus the part that moves with $x$.
3. Set it equal to the rival's TCO.
4. Solve for $x$, then check that the answer is physically possible.

**B's defect rate, $d$.** Remove B's current defect line ($24.86 - 0.30 = 24.56$), then add it back as unknown:

$$
24.56 + 30d = 26.60 \quad\Rightarrow\quad d = 0.068 = 6.8\%
$$

B would have to go from 1% defective to more than 6.8% before A won.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 360" role="img" aria-label="Break-even chart for Supplier B's defect rate" font-family="sans-serif" font-size="13" fill="currentColor">  
<title>Break-even on B's defect rate (svg_diagram)</title>  
<text x="80" y="22" font-size="15">TCO per board vs. B's defect rate (svg_diagram)</text>  
<line x1="80" y1="300" x2="600" y2="300" stroke="currentColor" />  
<line x1="80" y1="40" x2="80" y2="300" stroke="currentColor" />  
<text x="50" y="304">24</text><text x="50" y="239">25</text><text x="50" y="174">26</text><text x="50" y="109">27</text><text x="50" y="44">28</text>  
<text x="74" y="320">0%</text><text x="176" y="320">2%</text><text x="280" y="320">4%</text><text x="384" y="320">6%</text><text x="488" y="320">8%</text><text x="586" y="320">10%</text>  
<text x="270" y="345">B's defect rate</text>  
<text x="20" y="200" transform="rotate(-90 20 200)">USD per board</text>  
<line x1="80" y1="131" x2="600" y2="131" stroke="`#d9534f`" stroke-width="3" stroke-dasharray="8 5" />  
<text x="90" y="122">Supplier A: 26.60</text>  
<line x1="80" y1="263.6" x2="600" y2="68.6" stroke="`#3b82c4`" stroke-width="3" />  
<text x="520" y="70">Supplier B</text>  
<circle cx="132" cy="244.1" r="5" fill="`#3b82c4`" />  
<text x="140" y="262">B today: 1%, 24.86</text>  
<circle cx="433.6" cy="131" r="6" fill="none" stroke="currentColor" stroke-width="2" />  
<line x1="433.6" y1="131" x2="433.6" y2="300" stroke="currentColor" stroke-dasharray="3 3" />  
<text x="442" y="160">Tie at 6.8%</text>  
<text x="200" y="285">left of tie: B wins</text>  
<text x="465" y="285">right: A wins</text>  
</svg>

**A's duty rate, $t$.** Without duty, A totals 24.60:

$$
24.60 + 20t = 24.86 \quad\Rightarrow\quad t = 1.3\%
$$

If A's duty fell below 1.3%, say under a new trade agreement, **A would win**.

**A's transit time, $T$**, keeping the buffer fixed:

$$
25.80 + 0.02T = 24.86 \quad\Rightarrow\quad T = -47 \text{ days}
$$

A negative number of days is impossible. So **transit time alone cannot flip this ranking**: even instant delivery would not save A. That is a useful result, not an arithmetic mistake.

### Faded Example

**Supplier C** quotes $21.00 **CIP destination port**. Under CIP, the seller pays carriage and insurance to the named destination, but risk passes to you when the goods reach the first carrier at origin.

C's invoice shows that $1.00 of the price is carriage and insurance. Destination charges are $0.60, duty is 5%, defects are 2%, transit is 30 days, extra buffer is 20 days, and onboarding is $90,000. The other assumptions are unchanged.

> [!question] Complete C's ledger
>
| Line ($ per board) | C |
| --- | --- |
| Price | 21.00 |
| Extra freight and insurance | 0.00 |
| Duty | ___ |
| Destination charges | 0.60 |
| **Landed cost** | ___ |
| Defects | ___ |
| Tied-up money | ___ |
| Onboarding | ___ |
| **TCO** | ___ |
>
> 1. Rank A, B and C.
> 2. What is the dominant cost driver in C's lead over B?
> 3. At what defect rate would C tie with B?
> 4. A storm ruins C's container mid-ocean. C paid the freight, so does C bear the loss?
>
> > [!check]- Answer & Why
> >
> > | Line | C | Why |
> > | --- | --- | --- |
> > | Duty | 1.00 | 5% of 20.00, because carriage and insurance are excluded here |
> > | Landed cost | 22.60 | 21.00 + 0 + 1.00 + 0.60 |
> > | Defects | 0.60 | 2% × 30 |
> > | Tied-up money | 1.05 | 21 × 0.001 × (30 + 20) |
> > | Onboarding | 0.30 | 90,000 / 300,000 |
> > | **TCO** | **24.55** |  |
> >
> > 1. **C (24.55), then B (24.86), then A (26.60).** The cheapest quote ranks last and the dearest ranks second.
> > 2. **Price.** C's $2.00 price advantage over B is its largest. Price *can* be the dominant driver; you only know after comparing every line.
> > 3. $23.95 + 30d = 24.86$, so $d \approx 3.0\%$. C's lead disappears if its defect rate is about one point worse than estimated. This is a fragile win, so test C's quality before committing.
> > 4. **No. You bear the risk**, because it passed at origin when the first carrier received the goods. You claim on the insurance C was required to buy. Who pays the freight and who carries the risk are separate questions.

### Boundary Conditions & Failure Modes

#### 1. The inputs are assumptions

| Assumption | How it can be wrong |
| --- | --- |
| Defect rate | A sample run is better than full production |
| Duty rate or basis | Government rules change |
| Price | Exchange rates move, or a price-adjustment clause triggers |
| Volume | Fewer boards make onboarding dearer per board |
| One-at-a-time break-even | Longer transit often forces a bigger buffer too |

Always report a TCO **with its assumptions and its nearest break-even**.

Also leave out **sunk costs**. If you already paid to onboard a current supplier, switching does not refund it, so it should not count in the choice ahead.

#### 2. Rare, severe events are missing

You can add an expected-loss line. Suppose a local flood stops B once in 20 years and costs you $3,000,000 each time. The average is $150,000 a year, or $1.50 per board.

An average still hides the bad year. Write the $3,000,000 beside the ledger and ask whether the business could survive it.

#### 3. Two suppliers can share one weak point

Buying from both A and B is called **dual sourcing**. It protects you from a problem at *one* of them. It does not protect you if both rely on the same supplier one tier further back.

```mermaid
flowchart LR
  F["Tier 2: one chip factory"] --> A["Tier 1: Supplier A, overseas"]
  F --> B["Tier 1: Supplier B, nearby"]
  A -->|ocean leg| P["Your plant"]
  B -->|road leg| P
```

Suppose A and B each fail on their own in 10 years out of 100, with no link between them. Both would fail in the same year about once in 100 years.

Now add a shared chip factory that fails in 5 years out of 100 and stops both. The chance of losing both rises to about **6 years in 100**. Ask suppliers who makes their critical parts, and expect that the answer may be incomplete.

#### 4. Bringing production home is not automatically safer

**Reshoring** means moving supply back to your own country. It can remove an ocean crossing or a border. It can also put production in one exposed site, or still depend on imported parts.

In 2022, a shutdown and recall at one large Abbott plant in Michigan contributed to a nationwide US infant formula shortage. The supply was domestic, and it was also concentrated.

### Exit Check (Unassisted Problem & Transfer)

Close the worked example. Start with a blank page.

> [!question] Unassisted problem  
> You buy 50,000 pump sensors a year. A defective sensor costs $50. Holding stock costs 0.1% of price per day. One-time costs are spread over three years.
>
| Input | X (overseas, current supplier) | Y (proposed domestic supplier) |
| --- | --- | --- |
| Price and term | $40, FCA origin | $46, DAP your plant (delivery included) |
| Freight and insurance you pay | $1.50 | none |
| Import duty | 5%, excluding freight | none |
| Destination charges | $0.50 | none |
| Defect rate | 2% | 1% |
| Transit | 30 days | 2 days |
| Extra buffer | 20 days | 10 days |
| Onboarding | $90,000, paid last year | $150,000, not yet paid |
| You pay | at handover | on delivery |
>
> 1. Build both ledgers, rank them, and give the yearly gap.
> 2. Name the dominant cost driver.
> 3. Holding everything else fixed, find the break-even values for X's duty rate, transit time and defect rate.
>
> > [!check]- Answer & Why
> >
> > | Line ($ per sensor) | X | Y |
> > | --- | --- | --- |
> > | Price | 40.00 | 46.00 |
> > | Freight and insurance | 1.50 | 0 |
> > | Duty | 2.00 | 0 |
> > | Destination charges | 0.50 | 0 |
> > | Defects | 1.00 | 0.50 |
> > | Tied-up money | 2.00 | 0.46 |
> > | Onboarding | 0 | 1.00 |
> > | **TCO** | **47.00** | **47.96** |
> >
> > 1. **X wins** by $0.96, or **$48,000 a year**. X's onboarding is sunk, so it is excluded. Y is paid on delivery, so only its buffer ties up your money.
> > 2. **Price**: X's $6.00 advantage is what keeps it ahead.
> > 3. Duty: $45.00 + 40t = 47.96$, so $t = 7.4\%$. Transit: $45.80 + 0.04T = 47.96$, so $T = 54$ days. Defects: $46.00 + 50d = 47.96$, so $d = 3.92\%$. Above any of these values, Y wins.

> [!question] Transfer: a shipping disruption and a reshoring pitch  
> X's ships are rerouted. Transit rises by 14 days, freight rises by $0.80 per sensor, and you add 10 days of buffer.
>
> A manager says: "Transit is only 44 days, below the 54-day break-even, so nothing changes. And if it does, moving to Y removes our overseas risk."
>
> Y buys its sensing chip from the same overseas factory as X. Evaluate both claims. Then check what happens if the rerouting lasts only one of the next three years, with X back to normal for the other two.
>
> > [!check]- Answer & Why  
> > **First claim: wrong.** The 54-day figure assumed only transit changed. Here three things changed:
> >
> > $$
> > 47.00 + 0.80 + 40 \times 0.001 \times (14+10) = 48.76
> > $$
> >
> > Y now wins by $0.80, or $40,000 a year. Duty is unchanged because this country excludes freight from it.
> >
> > **Second claim: not established.** Y removes the sensor's ocean crossing, but the chip still comes from the same overseas source. A factory fire there could stop both. Ask how the chip travels, how much Y holds in buffer, and whether another chip source has been approved.
> >
> > **One year of disruption:** X's three-year average is $(48.76 + 47.00 + 47.00)/3 \approx 47.59$, which is below Y's 47.96. **X wins again.** How long you assume the disruption lasts decides the answer. State that assumption openly, and consider what evidence would make you revise it.

### Retention Anchors

**Decision triggers**

- "Supplier A is cheaper" → ask, "Cheaper delivered, working, and after holding costs?"
- "The TCO is $X" → ask, "Under which assumptions, and what flips it?"
- "We have two suppliers" or "It's made locally" → trace shared parts and single sites.

**Invariants**

- Same ledger lines and same time span for every supplier.
- Count each cost once. Check what the trade term already includes.
- Leave sunk costs out.
- Differences between columns decide the ranking.

**Break-even move:** remove the line that depends on $x$, add it back with $x$ unknown, set equal to the rival, solve, and check that the answer is possible.

**Common traps**

- Stopping at price or at landed cost.
- Forgetting days in the buffer when counting tied-up money.
- Assuming that whoever pays the freight also carries the risk.
- Using a one-input break-even when several inputs have moved.
- Treating an average loss as if it described the worst year.
