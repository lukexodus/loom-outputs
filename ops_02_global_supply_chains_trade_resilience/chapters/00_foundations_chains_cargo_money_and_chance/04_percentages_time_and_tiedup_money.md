## Percentages, Time, and Tied-Up Money

### Advance Organizer

**Goal:** work out what it costs to have a sum locked in goods for any number of days, and name what every percentage is taken *of*.

**Prerequisites**

- **Arithmetic:** add, subtract, multiply, divide, and rearrange one equation for one unknown.
- **Chains and flows:** firms hand goods forward through supplier tiers, while money and information also move between them.

**When the procedure applies:** your money has gone out for goods and has not yet come back. The goods may be on a ship, in customs, or on a shelf.

| Term | Plain meaning |
| --- | --- |
| **Percent (%)** | Parts per hundred |
| **Base** | The amount a percentage is taken *of* |
| **Tied-up money** | Money paid out and not yet recovered |
| **Annual rate** | A percentage of an amount, per year |
| **Opportunity cost** | What you give up by not putting money to its best other use |

All amounts are in US dollars and hypothetical. A year counts as 365 days.

> [!question] Entry Prediction  
> A distributor can use spare money to repay a loan charging 12% per year.
>
> 1. It has already paid $200,000 for chips. Their ship waits 6 extra days, with no fee and no damage, so the sale money comes back 6 days later. What does the wait cost?
> 2. Supplier A charges $196,000, and the money stays tied up for 120 days. Supplier B charges $200,000, tied up for 30 days. Which is cheaper?

> [!check]- Answer & Why
>
> 1. **$394.52**, not zero. The $200,000 could have been reducing the loan during those 6 days: $200{,}000 \times 0.12 \times 6/365 = 394.52$.
> 2. **Supplier B**, by $1,760.
>
|  | A | B |
| --- | --- | --- |
| Price | $196,000.00 | $200,000.00 |
| Cost of tied-up money | $7,732.60 | $1,972.60 |
| **Total** | **$203,732.60** | **$201,972.60** |
>
> A saves $4,000 on price but adds $5,760 in tied-up money. The lowest price is not automatically the lowest total.

### Conceptual Why + Worked Example

#### Idea 1: A percentage needs a base

$$
\text{part} = \text{base} \times \frac{p}{100}
$$

Here $p$ is the number before the % sign. The same 10% gives different amounts on different bases:

| 10% of… | Base | Amount |
| --- | --- | --- |
| one chip's price | $4 | $0.40 |
| a freight bill | $3,000 | $300 |
| a container of chips | $200,000 | $20,000 |

A **percentage change** uses the starting value as its base. Suppose a chip rises from $4 to $5 during a shortage, then falls back to $4:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 215" width="100%" role="img" aria-label="(svg_diagram) Price bars: 4 rises to 5 then falls to 4; the same one dollar is 25 percent of 4 and 20 percent of 5">  
 <title>(svg_diagram) Same dollar, two bases</title>  
 <line x1="40" y1="180" x2="560" y2="180" stroke="currentColor" />  
 <rect x="80" y="60" width="80" height="120" fill="currentColor" fill-opacity="0.2" stroke="currentColor" />  
 <rect x="260" y="60" width="80" height="120" fill="currentColor" fill-opacity="0.2" stroke="currentColor" />  
 <rect x="260" y="30" width="80" height="30" fill="currentColor" fill-opacity="0.6" stroke="currentColor" />  
 <rect x="440" y="60" width="80" height="120" fill="currentColor" fill-opacity="0.2" stroke="currentColor" />  
 <rect x="440" y="30" width="80" height="30" fill="none" stroke="currentColor" stroke-dasharray="5 4" />  
 <g fill="currentColor" font-size="13" text-anchor="middle">  
 <text x="300" y="20">+1 = 25% of 4</text>  
 <text x="480" y="20">−1 = 20% of 5</text>  
 <text x="120" y="200">Start: USD 4</text>  
 <text x="300" y="200">After rise: USD 5</text>  
 <text x="480" y="200">After fall: USD 4</text>  
 </g>  
</svg>

The dollar movement is identical. The percentages differ because the base moved from 4 to 5.

**Rearrangements:** $p = \dfrac{\text{part}}{\text{base}} \times 100$ and $\text{base} = \dfrac{\text{part}}{p/100}$.

**Customs link:** an import duty rate also needs a stated base. The United States generally leaves international freight and insurance out of the value that duty is charged on. The European Union and the Philippines include them.

#### Idea 2: An annual rate accrues by the day

**Concrete:** 10% per year on $36,500 is $3,650 per year, or $10 for each day.

**Representational:**

| Days | 1 | 6 | 30 | 365 |
| --- | --- | --- | --- | --- |
| Cost on $36,500 at 10\% | $10 | $60 | $300 | $3,650 |

**Abstract:**

$$
C = V \times r \times \frac{d}{365}
$$

- $C$ is the cost of the tied-up money.
- $V$ is the amount tied up, which is the base.
- $r$ is the annual rate as a decimal (10% = 0.10).
- $d$ is the number of days.

#### Idea 3: Paid-for goods still cost money while they wait

Paying the supplier does not end the cost. It **starts the clock**. Until a customer's money arrives, the same sum cannot repay a loan, buy another order, or earn a return. That forgone benefit is the opportunity cost. No invoice need arrive for it to be real.

This extends the flow picture from the first unit: the gap in time between money going out and money coming back is what you pay for.

```mermaid
flowchart LR
    A["Money out: pay supplier"] --> B["Goods at sea"]
    B --> C["Customs clearance"]
    C --> D["Goods in warehouse"]
    D --> E["Money back: customer pays"]
    A -. "clock runs on this sum" .-> E
```

#### The procedure

1. **Amount:** find each sum of your own money that leaves.
2. **Days:** count from the day that sum leaves to the day it comes back.
3. **Rate:** take the annual rate of the best other use you could really choose.
4. **Scale:** apply $V \times r \times d/365$ to each sum, then add the results.

#### Worked example: chips by sea or by air

A buyer pays $500,000 for chips. The rate is 10%. Price and freight are both paid on day 0.

|  | Sea | Air |
| --- | --- | --- |
| Freight | $3,000 | $12,000 |
| Days until money returns | 75 | 45 |

| Step | Sea | Air | Why |
| --- | --- | --- | --- |
| Amount $V$ | $503,000 | $512,000 | Freight is money out too |
| Days $d$ | 75 | 45 | Money out to money back |
| Cost $C$ | $10,335.62 | $6,312.33 | $V \times 0.10 \times d/365$ |
| **Price + freight + $C$** | **$513,335.62** | **$518,312.33** | Same items compared |

**Sea wins by $4,976.71.** Air saves about $4,000 of tied-up money but costs $9,000 more in freight.

**Change only the value.** Suppose chips in the same size and weight of shipment are worth $2,000,000:

|  | Sea | Air |
| --- | --- | --- |
| Cost $C$ | $41,157.53 | $24,805.48 |
| **Total** | **$2,044,157.53** | **$2,036,805.48** |

**Air now wins by $7,352.05.** Freight charges stayed put while the base for the money cost grew. This is one reason valuable chips often fly.

**Where the choice flips:** set the two totals equal and solve for the chip price $P$:

$$
(P+3{,}000)\left(1+\tfrac{0.10 \times 75}{365}\right) = (P+12{,}000)\left(1+\tfrac{0.10 \times 45}{365}\right) \quad\Rightarrow\quad P = 1{,}105{,}500
$$

Above $1,105,500, air is cheaper on these figures.

### Faded Example

In March 2021 the container ship *Ever Given* blocked the Suez Canal for six days. It was then held in Egypt until July during a compensation dispute. The cargo aboard waited with it.

The importer below is hypothetical:

- Goods cost $400,000, plus $20,000 freight and insurance, all paid on day 0.
- Duty is 5% of goods plus freight and insurance, paid at customs clearance.
- The customer's money arrives 30 days after clearance.
- Planned clearance is day 60. The hold-up moves it to day 160.
- The rate is 10%.

> [!question] Fill the missing steps
>
> 1. Duty = 5% of ______ = ______
> 2. Days tied up for the $420,000: planned ______, held up ______
> 3. Days tied up for the duty money: planned ______, held up ______
> 4. Total cost of tied-up money: planned ______, held up ______
> 5. Extra cost caused by the hold-up: ______

> [!check]- Answer & Why
>
> 1. 5% of **$420,000** = **$21,000**. The base includes freight and insurance because this rule says so.
> 2. **90** and **190**. This money left on day 0 and returns 30 days after clearance.
> 3. **30** and **30**. Duty leaves only at clearance, so the earlier wait does not touch it.
> 4. Planned: $10{,}356.16 + 172.60 = $ **$10,528.77** (rounded after adding). Held up: $21{,}863.01 + 172.60 = $ **$22,035.62** (rounded after adding).
> 5. **$11,506.85**, which is $420{,}000 \times 0.10 \times 100/365$.
>
> Each sum has its own clock. This figure covers only tied-up money, not other charges or lost sales from the hold-up.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Supplier lets you pay later | Counting from shipment overstates the cost | Start the clock when your money leaves |
| Customer pays a deposit early | Full purchase amount overstates your tie-up | Subtract their money from the day it arrives |
| Money is borrowed | Adding loan interest *and* opportunity cost on the same sum counts twice | Count one charge for that sum |
| Rate is uncertain | One precise-looking answer hides a judgment | Recalculate with a low and a high rate |
| Contract uses a 360-day year | Dividing by 365 gives a different charge | Use the contract's day count for actual interest |
| Several years, with earnings added back to the balance | Simple day scaling understates growth | Use a method that earns on past earnings |
| Storage, insurance, damage, goods losing value | $C$ omits them | Add them as separate items |

**Percent versus percentage points.** A duty rate moving from 5% to 7% rises by 2 **percentage points**, the simple gap between two rates. On an unchanged goods value, the duty *bill* rises by 40%, because $2/5 = 0.40$.

**Percentages on different bases** cannot simply be added or subtracted. Convert each to money first.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> The rate is 15%. Freight is equal for both offers.
>
> - **Supplier X:** $250,000, all paid 100 days before your money returns.
> - **Supplier Y:** $254,000. You pay 30% of it 100 days before your money returns, and the rest 40 days before.
>
> Which is cheaper? By what percentage is Y's price higher than X's, and what is the base?

> [!check]- Answer & Why
>
> - **X:** $250{,}000 \times 0.15 \times 100/365 = 10{,}273.97$. Total **$260,273.97**.
> - **Y deposit:** $76{,}200 \times 0.15 \times 100/365 = 3{,}131.51$.
> - **Y balance:** $177{,}800 \times 0.15 \times 40/365 = 2{,}922.74$.
> - **Y total:** **$260,054.25**.
>
> **Y is cheaper by about $220.** Its price is **1.6\% higher**, with X's $250,000 as the base: $4{,}000/250{,}000$. Paying most of the money later more than offsets the higher price.

> [!question] Transfer: a move-it-closer proposal  
> A manager proposes replacing an overseas circuit-board supplier with a nearby one. The rate is 12%.
>
|  | Overseas | Nearby |
| --- | --- | --- |
| Price, delivered | $1,000,000 | $1,060,000 |
| Days money is tied up | 120 | 45 |
>
> 1. Which is cheaper on price plus tied-up money?
> 2. What annual rate would make them equal?
> 3. The manager says, "Nearby also means safer." What must be checked?

> [!check]- Answer & Why
>
> 1. Overseas totals **$1,039,452.05** and nearby totals **$1,075,682.19**. **Overseas is cheaper by $36,230.14**: the shorter tie-up does not recover the $60,000 price gap.
> 2. Solve $1{,}000{,}000(1+120r/365) = 1{,}060{,}000(1+45r/365)$. This gives $r \approx 0.303$, or **30.3% per year**.
> 3. Check the supplier tiers behind the nearby firm. If it buys chips or board material from the same upstream source as the overseas firm, one stoppage there can hit both. Distance and days tied up do not show this. The nearby option may reduce some dangers, keep others, and add new ones.

### Retention Anchors

**Decision triggers**

- You see "%": ask **"of what?"**
- You see "per year" with a number of days: multiply by $d/365$.
- You see "already paid" and "waiting": the clock is running.
- You see a cheaper quote: compare payment dates and the date money returns.

**Invariants**

- $C = V \times r \times d/365$
- $V$ is your money actually out, not the selling price.
- Sums paid on different days get separate clocks.
- With the amount and rate unchanged, doubling the days doubles $C$.

**Error traps**

| Trap | Correction |
| --- | --- |
| "+25% then −25% returns to the start" | The second base is larger, so the result is lower |
| "Paid-for stock is free to hold" | The money still has another possible use |
| Using 12 instead of 0.12 | Convert the percent to a decimal |
| "Lowest price means lowest total" | Include freight, tied-up money, and other applicable costs |
| "Nearer supplier means lower risk" | Trace its upstream suppliers before judging |
