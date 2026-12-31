# Fin 03 - Credit Markets, Interest Rates & Risk

## Syllabus

### Pretraining: The Money Toolkit
- Percentages, Percentage Points and Basis Points
- Write Your Own Rules: Formulas and Row-by-Row Tables
- Powers, Brackets and the Small-Change Shortcut
- Compounding and Present Value
- Debt Contracts: Who Owes Whom, and When
- Balance Sheets and the Equity Cushion
- Counting Risk: Frequencies and Weighted Averages

### Three Wrecks Before Any Jargon
- The Bank That Bought Safe Bonds
- The Boom That Turned: A Credit Cycle Inverts
- The Hedge That Ran Out of Cash
- One Skeleton, Three Wrecks

### Bond Prices, Yields and the Curve
- A Bond Is a Bundle of Dated Promises
- Yield: The One Rate Hidden in a Price
- Bump and Reprice: Why Some Bonds Swing Harder
- The Yield Curve: A Rate for Every Date

### Duration, Convexity and Portfolio Exposure
- Deriving the Shortcut for a Single Payment
- Duration as a Balance Point
- Dollar Exposure: DV01 and Portfolios
- Convexity: Where the Straight Line Bends
- Moving Cash Flows: Prepayment and Extension
- Twists and Buckets: Beyond Parallel Shifts

### Leverage and Funding Fragility
- Leverage: Why Small Losses Become Ruin
- Duration Gap: How Rate Shocks Reach Equity
- Hidden Losses: Book Value vs Market Value
- Sticky Money vs Flighty Money
- Repo and Haircuts: Borrowing Against Assets
- The Deleveraging Spiral
- Stress-Testing an Unseen Balance Sheet

### Credit Spreads, Ratings and Tail Risk
- Default Arithmetic
- What a Spread Pays For
- Spread Blowouts Without a Single Default
- Ratings: What the Letters Measure
- The Credit Cycle: Why Calm Can Be Dangerous
- Independent vs Common-Cause Defaults
- Pooling and Tranching: Manufacturing AAA
- Why AAA Can Hide a Cliff

### Hedging: Moving Risk, Not Deleting It
- Map the Exposure Before the Hedge
- Forwards and Futures: Locking a Price
- Swaps and DV01 Matching
- Options: Paying for a Floor or a Ceiling
- Credit Default Swaps: Insurance Against Default
- What Every Hedge Leaves Behind
- Hedge or Hidden Bet?

### Runs: When Illiquidity Becomes Insolvency
- Why a Healthy Bank Can Be Run
- The Fire-Sale Threshold
- Triggers: Why This Run, Why Now
- Runs Without Tellers: Repo and Money Funds
- Circuit Breakers and Their Limits
- Diagnose a Run Unaided

### Contagion Paths and Unaided Diagnosis
- Direct Dominoes: Counterparty Chains
- Shared Assets: Contagion Without a Contract
- Funding and Information Contagion
- The Collateral Channel: AIG 2008
- Draw the Contagion Map
- Capstone A: Unseen Portfolio and Hedge
- Capstone B: Unseen Panic

---

# Pretraining: The Money Toolkit

## Percentages, Percentage Points and Basis Points

## Percentages, Percentage Points and Basis Points

### Advance Organizer

In March 2023, a US lender called Silicon Valley Bank failed. In the year before, interest rates had jumped. **Interest** is the fee paid for using someone else's money, and an **interest rate** states that fee as a share of the sum, usually per year.

The US central bank, the Federal Reserve, steers a very short-term interest rate inside a target range. The top of that range was 0.25% in early March 2022 and 4.75% in early February 2023. The bank had put much money into long-term investments that paid fixed, low rates. When market rates jumped, those investments lost market value, customers rushed to withdraw, and the bank failed. Later units explain that chain.

This unit handles the first link: **how big was the rate move, and what is it worth in money?**

**Goal.** Take any rate move and:

1. State the absolute move (how far the rate itself travelled).
2. State the relative move (how big that is compared with where it started).
3. Turn it into money per year on a stated sum.

**Refresher.** You already know that decimals and fractions are two ways to write the same number, so $0.25 = \frac{1}{4}$.

**When this applies.** Use it whenever someone says a rate, price or share "rose" or "fell". Every money figure here assumes one full year and a sum that stays the same.

> [!question] Entry Prediction  
> Commit to an answer for both before opening the key.
>
> 1. You have $1,000 in an investment. It loses 50%, then gains 50%. How much do you have?
> 2. A rate goes from 2% to 3%. Has it risen by 1%?

> [!check]- Answer & Why
>
> 1. **$750.** Losing 50\% of $1,000 leaves $500. The 50\% gain is then measured on $500, so it adds only $250.
> 2. **Not in the usual relative sense.** It rose by 1 **percentage point**. Compared with its starting level of 2, a rise of 1 is half as much again, so the rate rose by **50%**.
>
> Both traps have the same cause: a percentage means nothing until you know what it is a percentage *of*.

### Conceptual Why + Worked Example

#### Idea 1: A percentage of an amount

"Percent" means "per hundred". So 3% is $\frac{3}{100}$, or 0.03. The **base** is the amount the percentage is taken from.

$$
\text{part} = \frac{\text{percent}}{100} \times \text{base}
$$

For example, 3% of $200 is $0.03 \times 200 = \$6$.

#### Idea 2: Percentage points versus percentage change

When the thing that moves is itself a percentage, there are two honest ways to measure the move.

| Measure | Question it answers | How to get it | 2% → 3% |
| --- | --- | --- | --- |
| **Percentage points** (absolute) | How far did the rate travel? | new rate − old rate | 1 percentage point |
| **Percentage change** (relative) | How big is that next to the start? | (new − old) ÷ old × 100 | 50% |

#### Idea 3: The basis point

A **basis point** (bp, often said "bip") is one hundredth of a percentage point.

$$
1 \text{ bp} = 0.01 \text{ percentage points} \qquad 100 \text{ bp} = 1 \text{ percentage point}
$$

It exists for two reasons. Small moves matter on large sums, and "25 basis points" can only mean an absolute move. A useful anchor: **1 bp on $1,000,000 is $100 per year.**

#### The procedure

```mermaid
flowchart TD
    A["A rate moves from old to new"] --> B["Subtract: new minus old"]
    B --> C["Absolute move in percentage points"]
    C --> D["Multiply by 100: basis points"]
    C --> E["Divide by 100, times the sum: money per year"]
    C --> F{"Is the old rate zero?"}
    F -->|No| G["Divide by old rate, times 100: percentage change"]
    F -->|Yes| H["Percentage change is undefined"]
```

#### Worked Example

A company has borrowed $8,000,000. Its yearly rate moves with the market and goes from **3.00% to 3.75%**. What changed?

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Old yearly interest | $0.0300 \times 8{,}000{,}000 = \$240{,}000$ | Sets the starting cost in money. |
| 2. Absolute move | $3.75 - 3.00 = 0.75$ points | Subtracting shows how far the rate travelled. |
| 3. In basis points | $0.75 \times 100 = 75$ bp | Each point holds 100 bp. |
| 4. Relative move | $\frac{0.75}{3.00} \times 100 = 25\%$ | Compares the move with the **old** rate. |
| 5. Extra money per year | $\frac{0.75}{100} \times 8{,}000{,}000 = \$60{,}000$ | The sum is charged the extra 0.75%. |

**Check it two ways.** The new interest is $0.0375 \times 8{,}000{,}000 = \$300{,}000$, which is $60,000 more than before. Also, 25% of the old $240,000 is $60,000.

Notice which number goes where. The **0.75%** applies to the sum borrowed. The **25%** applies to the old interest bill. Applying 25% to $8,000,000 would give $2,000,000, which is badly wrong.

#### Back to the 2022–23 rate shock

The top of the target range moved from 0.25% to 4.75%.

- Absolute move: 4.50 percentage points, or **450 bp**.
- Relative move: $\frac{4.50}{0.25} \times 100 = 1{,}800\%$.
- On an illustrative $1,000,000 charged at a rate that rose by the full 450 bp: **$45,000 more per year**.

The 1,800% sounds enormous partly because the starting rate was tiny. The 450 bp tells you what it costs. This is not a calculation of the bank's loss, which depends on how investment prices react to rates.

### Faded Example

A family business has borrowed $2,500,000. Its yearly rate goes from **4.00% to 4.60%**.

> [!question] Fill in steps 2 to 5
>
> 1. Old yearly interest: $0.0400 \times 2{,}500{,}000 = \$100{,}000$ *(done for you)*
> 2. Absolute move: ______ percentage points = ______ bp
> 3. Relative move: ______ ÷ ______ × 100 = ______ %
> 4. Extra money per year: ______
> 5. Check: find the new yearly interest and subtract the old.

> [!check]- Answer & Why  
> 2. $4.60 - 4.00 = 0.60$ points $= 60$ bp. Subtraction gives the absolute move.  
> 3. $\frac{0.60}{4.00} \times 100 = 15\%$. The old rate is the base because the question is "how big compared with before?"  
> 4. $\frac{0.60}{100} \times 2{,}500{,}000 = \$15{,}000$. Use the point move on the sum borrowed.  
> 5. $0.0460 \times 2{,}500{,}000 = \$115{,}000$, and $115{,}000 - 100{,}000 = \$15{,}000$. The two routes agree.

### Boundary Conditions & Failure Modes

#### Failure 1: Equal percentages down and up do not cancel

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 220" width="100%" style="max-width:420px" role="img" aria-label="Bars showing 100 falling by half to 50, then rising by half to only 75 (svg_diagram)">  
 <title>Each percentage change uses its own base (svg_diagram)</title>  
 <g fill="currentColor" font-size="13" font-family="sans-serif" text-anchor="middle">  
 <rect x="35" y="40" width="60" height="140" fill-opacity="0.35" />  
 <rect x="150" y="110" width="60" height="70" fill-opacity="0.35" />  
 <rect x="265" y="75" width="60" height="105" fill-opacity="0.35" />  
 <line x1="25" y1="40" x2="335" y2="40" stroke="currentColor" stroke-dasharray="5 4" />  
 <line x1="25" y1="180" x2="335" y2="180" stroke="currentColor" />  
 <text x="65" y="32">100</text>  
 <text x="180" y="102">50</text>  
 <text x="295" y="67">75</text>  
 <text x="65" y="198">Start</text>  
 <text x="180" y="198">Lose 50%</text>  
 <text x="180" y="214">(half of 100)</text>  
 <text x="295" y="198">Gain 50%</text>  
 <text x="295" y="214">(half of 50)</text>  
 </g>  
</svg>

The loss was taken from 100, but the gain was taken from 50. To climb from 50 back to 100 you must gain 50 on a base of 50, which is a **100% gain**.

#### Failure 2: A starting value of zero

If a rate goes from 0.00% to 4.50%, the percentage change would require dividing by zero. It does not exist. Report **450 bp** instead. The bottom of the Federal Reserve's range made exactly this move between early March 2022 and early February 2023.

#### Failure 3: "Rates rose 2%"

Starting from 5%, this phrase could mean two things.

| Reading | New rate | Extra per year on $1,000,000 |
| --- | --- | --- |
| Up 2 percentage points (200 bp) | 7.00% | $20,000 |
| Up 2 percent of the old rate (10 bp) | 5.10% | $1,000 |

One reading costs 20 times the other. Say "points" or "basis points" for absolute moves.

#### Failure 4: The wrong sum or period

The method gives money on the sum the new rate **actually applies to**. If only part of a borrowing is charged the new rate, use only that part. The result is for one full year on an unchanged sum, so do not quote it for other periods without further work.

### Exit Check (Unassisted Problem & Transfer)

Work both without looking back.

> [!question] Problem 1: A falling rate  
> A borrower owes $6,400,000. The yearly rate goes from 5.25% to 4.50%.
>
> 1. State the move in percentage points and in basis points.
> 2. State the percentage change in the rate.
> 3. State the change in yearly interest in dollars.
> 4. Separately, an investment falls 20%. What percentage gain restores it?

> [!check]- Answer & Why
>
> 1. $4.50 - 5.25 = -0.75$ points, a **fall of 75 bp**. The minus sign records direction.
> 2. $\frac{-0.75}{5.25} \times 100 \approx -14.3\%$. The base is the old rate, 5.25, not the new one.
> 3. $\frac{0.75}{100} \times 6{,}400{,}000 = \$48{,}000$ **less per year**. Check: $336,000 − $288,000 = $48,000.
> 4. **25%.** Picture 100 falling to 80. You need 20 back, measured on 80: $\frac{20}{80} \times 100 = 25\%$.

> [!question] Problem 2: "We're protected"  
> A company owes $15,000,000 at a rate that moves with the market. It has bought a **hedge**, a side deal that pays it money when something it fears happens. This hedge pays all the extra interest on $12,000,000 of the borrowing when rates rise. The rate goes from 3.50% to 5.75%.
>
> The finance chief says, "We're hedged, so this costs us nothing." Is that right? Give the move in bp, the percentage change in the rate, and the extra yearly cost the company still pays.

> [!check]- Answer & Why  
> **The claim is wrong.**
>
> - Move: $5.75 - 3.50 = 2.25$ points $= 225$ bp.
> - Percentage change: $\frac{2.25}{3.50} \times 100 \approx 64.3\%$.
> - Unprotected sum: $15{,}000{,}000 - 12{,}000{,}000 = \$3{,}000{,}000$, which is 20% of the borrowing.
> - Extra cost still paid: $\frac{2.25}{100} \times 3{,}000{,}000 = \$67{,}500$ per year.
>
> Without the hedge the extra cost would be $337,500, so the hedge removes $270,000, or 80%. It shrinks this exposure but does not erase it. Always ask **how much of the sum** is covered.

### Retention Anchors

**Decision triggers**

| When you hear | Do this |
| --- | --- |
| "The rate rose from A to B" | Subtract for points, then multiply by 100 for bp. |
| "How big a jump is that?" | Divide the move by the **old** value, then multiply by 100. |
| "What does it cost?" | Apply the point move to the affected sum. |
| "It rose 2%" (about a rate) | Ask: 2 points, or 2% of the old rate? |

**Invariants**

- 100 bp = 1 percentage point.
- 1 bp on $1,000,000 = $100 per year.
- Every percentage has a base. Name it before calculating.

**Common error traps**

- Calling a move from 2% to 3% "a 1% rise".
- Believing a 50% loss is repaired by a 50% gain.
- Applying the percentage change of a rate to the sum borrowed.
- Treating "hedged" as "fully covered".

## Write Your Own Rules: Formulas and Row-by-Row Tables

## Write Your Own Rules: Formulas and Row-by-Row Tables

### Advance Organizer

**Goal.** Turn a sentence about money moving into a rule you write yourself, put one rule inside another, and run the result row by row, on paper or in a spreadsheet.

**Refreshers**

- **Percentages and basis points (ch00.it01):** 3% of an amount is $0.03 \times$ the amount, and 100 basis points (bp) equal 1 percentage point.
- **Rearranging:** to isolate one unknown, do the same operation to both sides until it stands alone.

**When this procedure applies.** Use it when an amount this period depends on rates, payments or the amount left over from last period.

| New term | Plain meaning |
| --- | --- |
| **Variable** | A name standing for a number you can plug in or change |
| **Row rule** | A formula you write that every row of a table obeys |
| **Substitution** | Replacing a name with the thing it equals |
| **Round-by-round simulation** | Running the rules one row at a time, feeding each result into the next |

A formula is not only something you look up. It is a sentence written compactly. If you can say "what I keep is what comes in minus what goes out", you can build the formula.

> [!question] Entry Prediction  
> A bank has lent out $100 million and receives a fixed 3\% a year on it. It pays depositors (customers who placed money there and can ask for it back) on $90 million. The rate it pays them is 1% in Year 1 and rises by 1 percentage point each year.
>
> In which year does the bank **first** pay out more than it receives? Commit to a year before opening the answer.

> [!check]- Answer & Why  
> **Year 4.** The bank receives $100 \times 0.03 = 3.0$ million every year.
>
| Year | Rate paid | Amount paid, $ million | Received minus paid |
| --- | --- | --- | --- |
| 1 | 1% | 0.9 | 2.1 |
| 2 | 2% | 1.8 | 1.2 |
| 3 | 3% | 2.7 | 0.3 |
| 4 | 4% | 3.6 | −0.6 |
>
> The tempting answer is Year 3, "because the rate paid catches up with 3%". That compares two percentages taken of **different amounts**. A written rule keeps each rate attached to its own amount.

### Conceptual Why + Worked Example

#### The story

Keep the same bank, and add running costs of $0.5 million a year. How does its accumulated gain develop over five years of rising rates?

#### Step 1: Say the sentence

"Each year's gain is what borrowers pay, minus what depositors are paid, minus running costs."

*Why:* the sentence fixes what gets added and what gets subtracted before any number can distract you.

#### Step 2: Name the variables, with units

| Name | Meaning | Value |
| --- | --- | --- |
| $L$ | amount lent, $ million | 100 |
| $e$ | rate earned on it | 0.03 |
| $D$ | deposits paid on, $ million | 90 |
| $r$ | rate paid to depositors | changes by row |
| $C$ | running costs, $ million a year | 0.5 |
| $G$ | gain this year, $ million | to be found |

*Why:* names separate the **structure** of the problem from this year's numbers. Fixed numbers are written once, and $r$ is free to move.

#### Step 3: Write small rules, then substitute

$$
\text{received} = L \times e \qquad \text{paid} = D \times r
$$

$$
G = \text{received} - \text{paid} - C
$$

Replace "received" and "paid" with what they equal:

$$
G = L \times e - D \times r - C = 2.5 - 90 \times r
$$

*Why:* small rules are easy to check against the story. Substitution then leaves one rule with one moving input.

#### Step 4: Ask the rule a question

At what deposit rate is the gain zero?

$$
0 = 2.5 - 90 \times r \;\Rightarrow\; 90 \times r = 2.5 \;\Rightarrow\; r \approx 0.0278
$$

The yearly gain disappears at about **2.78%**, or 278 bp.

*Why:* rearranging finds the tipping point without trying rates one by one.

#### Step 5: Run it row by row

Add a second row rule, where $T$ is the running total:

$$
T \text{ after} = T \text{ before} + G
$$

```mermaid
flowchart LR
  R["Deposit rate for this row"] --> G["gain = 2.5 - 90 x rate"]
  B["total before"] --> A["total after = total before + gain"]
  G --> A
  A -->|"becomes total before in the next row"| B
```

| Year | $r$ | $T$ before | $G$ | $T$ after |
| --- | --- | --- | --- | --- |
| 1 | 1% | 0.0 | 1.6 | 1.6 |
| 2 | 2% | 1.6 | 0.7 | 2.3 |
| 3 | 3% | 2.3 | −0.2 | 2.1 |
| 4 | 4% | 2.1 | −1.1 | 1.0 |
| 5 | 5% | 1.0 | −2.0 | **−1.0** |

The **yearly** gain turns negative in Year 3, but the **running total** turns negative only in Year 5. Earlier gains hide the trouble for two years.

The deposit rate rose by 4 percentage points (400 bp). The amount paid rose from 0.9 to 4.5, a 400% increase. Those two "400s" measure different things.

#### Step 6: The same rules in a spreadsheet

A spreadsheet is a grid of boxes called cells. `B3` means column B, row 3. A formula starts with `=`.

Put 100 in `G1`, 0.03 in `G2`, 90 in `G3` and 0.5 in `G4`. Use columns A to D for year, rate, gain and total. Row 2 is the starting row, with 0 in `D2`. Years 1 to 5 go in rows 3 to 7.

```text
C3:  =$G$1*$G$2 - $G$3*B3 - $G$4
D3:  =D2 + C3
```

Copy `C3:D3` down to row 7. `B3` and `D2` move with each row. The dollar signs keep `$G$1` to `$G$4` pointing at the same fixed boxes.

### Faded Example

A delivery firm has borrowed $50 million. Its yearly interest rate is a **base** rate (which moves) plus the lender's **extra** charge.

To steady its costs, it makes a side deal, called a **hedge** because it is meant to cancel a risk. Each year the other party pays the firm $50 \times (\text{base} - 0.04)$. If that number is negative, **the firm pays them**.

The firm starts with $5 million in cash and earns $4 million a year before interest. All money below is in $ million.

> [!question] Fill the missing steps  
> Given:
>
> $$
> \text{charge} = 50 \times (\text{base} + \text{extra}) \qquad \text{receipt} = 50 \times (\text{base} - 0.04)
> $$
>
> 1. Write `net cost` in words as a rule using charge and receipt, then substitute both formulas into it. Keep the brackets and work inside them first.
> 2. Write the row rule for `cash after`.
> 3. Fill the blanks.
>
| Year | Base | Extra | Charge | Receipt | Net cost | Cash after |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 4% | 2% | 3.0 | 0.0 | 3.0 | 6.0 |
| 2 | 6% | 2% | ? | ? | ? | ? |
| 3 | 1% | 2% | ? | ? | ? | ? |
| 4 | 1% | 5% | ? | ? | ? | ? |
>
> 4. Base is in `B3` and extra is in `C3`. Write **one** cell formula for net cost.
> 5. Which change does the hedge cancel, and which does it miss?

> [!check]- Answer & Why  
> **1.** $\text{net cost} = \text{charge} - \text{receipt} = 50 \times (\text{base} + \text{extra}) - 50 \times (\text{base} - 0.04)$
>
> **2.** $\text{cash after} = \text{cash before} + 4 - \text{net cost}$
>
> **3.**
>
| Year | Charge | Receipt | Net cost | Cash after |
| --- | --- | --- | --- | --- |
| 2 | 4.0 | 1.0 | 3.0 | 7.0 |
| 3 | 1.5 | −1.5 | 3.0 | 8.0 |
| 4 | 3.0 | −1.5 | **4.5** | 7.5 |
>
> Subtracting a negative receipt **adds** to the cost: $1.5 - (-1.5) = 3.0$.
>
> **4.** `=50*(B3+C3) - 50*(B3-0.04)`
>
> **5.** It cancels moves in the **base** rate: net cost stays at 3.0 in Years 1 to 3. It misses the **extra** charge, so Year 4 costs 4.5. The side deal's rule reacts to base only.
>
> **Hedging does not remove all risk.** The firm also had to find cash for the side deal in Years 3 and 4. Without the hedge it would have ended Year 4 with 9.5 instead of 7.5. The hedge bought steadier base-rate costs, not a guaranteed gain.

#### A real hedge that demanded cash

In 1993 a US oil business owned by the German firm Metallgesellschaft had promised customers fuel at fixed prices for years ahead, and hedged with short-term oil contracts. Oil prices fell. The hedge demanded cash immediately, while any matching gain on the customer promises would arrive over years. Losses exceeded $1 billion. People still debate whether the plan was sound, but the cash pressure shows why a table needs a **cash column for each period**, not only a final total.

### Boundary Conditions & Failure Modes

#### Failure 1: A rule with a switch

You own an investment that loses nothing until a group of loans has lost more than $8 million. Others absorb those first losses.

$$
\text{your loss} = \text{the larger of } (\text{total loss} - 8) \text{ and } 0
$$

In a spreadsheet this is `=MAX(B2-8, 0)`: subtract 8, but never go below zero.

| Year | Total loan losses | Your loss |
| --- | --- | --- |
| 1 | 1 | 0 |
| 2 | 2 | 0 |
| 3 | 3 | 0 |
| 4 | 2 | 0 |
| 5 | 14 | **6** |

Four rows of zero tell you nothing about the size of the loss once the switch turns on.

**AAA does not mean a bad case is mild.** A top grade is a rating firm's opinion that trouble is unlikely. It is not a limit on the damage if trouble comes (rare, severe damage is often called **tail risk**). In 2007–2009, rating firms sharply cut the grades of many US mortgage-based investments first marked AAA.

#### Failure 2: The next row's input depends on this row's damage

A bank has $10 million of ready cash. It can absorb $6 million of losses and still repay everyone. Call that its **cushion**. Each extra $1 it must raise in a hurry costs it $0.20. News of losses brings more customers asking for money. All numbers are illustrative.

```text
hurried       = MAX(requests - cash before, 0)
cash after    = MAX(cash before - requests, 0)
loss          = 0.2 x hurried
cushion after = cushion before - loss
next requests = requests + 5 x loss
```

Substituting the first rule into the third gives `loss = 0.2 x MAX(requests - cash before, 0)`.

| Day | Requests | Cash before | Hurried | Loss | Cushion after |
| --- | --- | --- | --- | --- | --- |
| 1 | 8 | 10 | 0 | 0.0 | 6.0 |
| 2 | 8 | 2 | 6 | 1.2 | 4.8 |
| 3 | 14 | 0 | 14 | 2.8 | 2.0 |
| 4 | 28 | 0 | 28 | 5.6 | **−3.6** |

```mermaid
flowchart TD
  Q["Customers request money"] --> H["Ready cash runs out, so cash is raised in a hurry"]
  H --> L["Hurrying causes a loss"]
  L --> C["Cushion shrinks"]
  L -->|"news spreads, next day"| Q
```

**Short of cash today and short of money overall cannot be kept apart in a panic.** On Day 1 the bank could repay everyone. The act of finding cash quickly used up the cushion. If requests had stayed at 8, the cushion after Day 4 would still be 1.6.

A real case of speed: on 9 March 2023, customers of Silicon Valley Bank asked to withdraw about $42 billion in one day. The bank was closed the next day.

#### Other ways a correct-looking table goes wrong

| Trap | Example | Check |
| --- | --- | --- |
| Unit mix | typing 150 for 150 bp | write 0.015 |
| Rule feeds itself in the same row | requests depend on a loss that depends on those requests | use the **previous** row's loss |
| Fixed box slides when copied | `G1` becomes `G2` | write `$G$1` |
| Right arithmetic, guessed input | "5 extra requests per 1 lost" | change it and rerun |

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem A: Unassisted  
> A shop chain has borrowed $20 million at a yearly rate of base plus 150 bp. It earns $2.0 million a year before interest and starts with $1.0 million in cash. Base is 2%, 6%, 11% and 14% in Years 1 to 4.
>
> 1. Name your variables and write **one** row rule for cash, with the interest rule substituted into it.
> 2. At what base rate does cash stay unchanged over a year?
> 3. Run the four years.
> 4. If base stays at 14%, in which year does cash first fall below zero?

> [!check]- Answer & Why  
> **1.** With $b$ for base, in $ million:
>
> $$
> \text{cash after} = \text{cash before} + 2.0 - 20 \times (b + 0.015)
> $$
>
> The 150 bp is 0.015. The rule starts from last year's cash because money carries over.
>
> **2.** Unchanged cash means $2.0 = 20 \times (b + 0.015)$. Then $b + 0.015 = 0.10$, so $b = 8.5\%$.
>
> **3.**
>
| Year | Base | Interest | Cash after |
| --- | --- | --- | --- |
| 1 | 2% | 0.7 | 2.3 |
| 2 | 6% | 1.5 | 2.8 |
| 3 | 11% | 2.5 | 2.3 |
| 4 | 14% | 3.1 | 1.2 |
>
> **4.** Each further year loses 1.1. Year 5 ends at 0.1 and Year 6 at −1.0, so the answer is **Year 6**. Cash was already shrinking from Year 3, while it was still positive.

> [!question] Problem B: Transfer to two lenders  
> Lender A loses $1, $2 and $3 million on Days 1, 2 and 3. Lender B has no dealings with A, but B's customers get nervous:
>
> $$
> \text{B's requests today} = 3 + 4 \times \text{A's loss yesterday}
> $$
>
> Treat A's loss before Day 1 as zero. B has $10 million of ready cash and a $3 million cushion. Each $1 raised in a hurry costs B $0.25.
>
> On the evening of Day 2, B's manager says: "We paid everyone and our cushion is untouched. We hold AAA investments and our rate hedge works. We are safe."
>
> 1. Write B's loss as one substituted rule.
> 2. Run Days 1 to 4.
> 3. How much starting cash would have left B's cushion at exactly zero after Day 4?
> 4. Judge the manager's claim.

> [!check]- Answer & Why  
> **1.** $\text{B's loss} = 0.25 \times \text{larger of } (3 + 4 \times \text{A's loss yesterday} - \text{cash before}) \text{ and } 0$
>
> **2.**
>
| Day | Requests | Cash before | Hurried | Loss | Cushion after |
| --- | --- | --- | --- | --- | --- |
| 1 | 3 | 10 | 0 | 0.00 | 3.00 |
| 2 | 7 | 7 | 0 | 0.00 | 3.00 |
| 3 | 11 | 0 | 11 | 2.75 | 0.25 |
| 4 | 15 | 0 | 15 | 3.75 | **−3.50** |
>
> **3.** Requests total $3 + 7 + 11 + 15 = 36$. A cushion of 3 can pay for $3 \div 0.25 = 12$ of hurried cash. So starting cash must be $36 - 12 = 24$.
>
> **4.** The claim fails. Paying everyone on Day 2 used the last of the ready cash, so every later request is hurried. Trouble travelled from A to B through **customer behaviour**, with no dealings between the lenders. The AAA grade does not set the cost of hurrying, and a rate hedge does not reduce withdrawal requests. An untouched cushion on Day 2 describes the past rows, not the next one.

### Retention Anchors

**Decision triggers**

| When you see | Do this |
| --- | --- |
| "a percentage of..." | name the amount that the rate applies to |
| "left over", "carried forward" | add a before column and an after column |
| "only if", "beyond the first..." | write the switch with `MAX` |
| "news", "nervous", "as a result" | let the next row depend on this row |
| "it's hedged" | list which input the hedge reacts to, and check cash by period |

**Invariants**

1. Sentence first, then names and units, then rules, then numbers.
2. Each row starts exactly where the previous row ended.
3. Substitution changes how a rule is written, not what it gives. Check one row both ways.

**Error traps**

- Comparing rates that apply to different amounts.
- Reading a positive running total as a healthy current year.
- Treating AAA as a cap on loss.
- Treating a hedge as covering everything.
- Treating a cash shortage as harmless while the rush for cash is itself creating losses.

## Powers, Brackets and the Small-Change Shortcut

## Powers, Brackets and the Small-Change Shortcut

### Advance Organizer

During 2022, the US central bank raised its target interest rate from near zero to a range of 4.25%–4.50%, a move of about 425 basis points. In March 2023, Silicon Valley Bank failed. Later chapters examine how a rate move can damage a bank.

This unit gives you one warning from arithmetic: **a shortcut that is excellent for a 1 basis point change can miss by a lot for a 425 basis point change.**

**Goal.** You will multiply out $(1+x)^n$ and $1/(1+x)$, decide which pieces are small enough to drop, and predict when dropping them is unsafe.

**Refresher.** In the previous unit you wrote your own row rules (formulas applied row by row in a table).

**When this applies.** Use it when something is multiplied or divided by "1 plus a small change." Here $x$ is that change written as a decimal, so 1 basis point is $x = 0.0001$ and 425 basis points is $x = 0.0425$.

> [!question] Entry Prediction  
> A square plate is 1 metre on each side. Each side is made longer by 0.1 metre.
>
> 1. A colleague says the new area is $1 + 0.1^2$ square metres. Is that right? ($0.1^2$ means $0.1 \times 0.1$.)
> 2. Another colleague uses "new area $\approx 1 + 2x$" and finds it nearly perfect when $x = 0.0001$. Will it be nearly perfect when $x = 1$?

> [!check]- Answer & Why
>
> 1. **No.** The area is $1.1 \times 1.1 = 1.21$, not $1.01$. The colleague kept the tiny piece ($0.01$) and lost the large one ($0.20$).
> 2. **No.** At $x = 1$ the side is 2 and the true area is 4, but the shortcut says 3. The piece it ignores, $x \times x$, is tiny only when $x$ is tiny.

### Conceptual Why + Worked Example

#### Exponents: short writing for repeated multiplication

In $a^n$, the **base** $a$ is the number being multiplied, and the **exponent** $n$ says how many copies of it are multiplied together.

$$
1.1^2 = 1.1 \times 1.1 \qquad x^3 = x \times x \times x
$$

So $x^2$ does not mean $2x$. Multiplying a small number by itself makes it much smaller:

| Change | $x$ | $x^2$ | $x^3$ |
| --- | --- | --- | --- |
| 1 basis point | 0.0001 | 0.00000001 | 0.000000000001 |
| 100 basis points | 0.01 | 0.0001 | 0.000001 |
| 425 basis points | 0.0425 | about 0.0018 | about 0.000077 |
| 10,000 basis points | 1 | 1 | 1 |

#### Brackets: see it, then write it

Here is the plate from your prediction, with the added length drawn large so you can see it.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 460 400" width="100%" style="max-width:460px" role="img" aria-label="A square with side 1 plus x split into four pieces with areas 1, x, x and x squared">  
<title>Area of (1 + x) squared (svg_diagram)</title>  
<rect x="0" y="0" width="460" height="400" fill="`#ffffff`" />  
<text x="230" y="24" text-anchor="middle" font-size="15" fill="`#111111`">(1 + x) × (1 + x) as area (svg_diagram)</text>  
<rect x="80" y="60" width="220" height="220" fill="`#cfe2ff`" stroke="`#111111`" />  
<rect x="300" y="60" width="80" height="220" fill="`#ffe0a3`" stroke="`#111111`" />  
<rect x="80" y="280" width="220" height="80" fill="`#ffe0a3`" stroke="`#111111`" />  
<rect x="300" y="280" width="80" height="80" fill="`#f4b6b6`" stroke="`#111111`" />  
<g font-size="18" fill="`#111111`" text-anchor="middle">  
<text x="190" y="176">area 1</text>  
<text x="340" y="176">area x</text>  
<text x="190" y="326">area x</text>  
<text x="340" y="326">area x²</text>  
<text x="190" y="50">side 1</text>  
<text x="340" y="50">x</text>  
<text x="50" y="176">side 1</text>  
<text x="60" y="326">x</text>  
</g>  
<text x="230" y="386" text-anchor="middle" font-size="13" fill="`#111111`">Not to scale: x is enlarged</text>  
</svg>

A **term** is a piece that gets added to other pieces. To **expand** brackets, multiply every term in one bracket by every term in the other:

$$
(1+x)(1+x) = 1 + x + x + x^2 = 1 + 2x + x^2
$$

The four products are the four pieces of the square. The two strips are the part that $1 + x^2$ leaves out.

To **factor** is to go the other way: rewrite a sum as a multiplication. Both terms of $2x + x^2$ contain $x$, so

$$
2x + x^2 = x(2 + x)
$$

Expanding the right side gets you back to the left, which is how you check a factoring.

#### The shortcut, and why it works

A **small-change approximation** keeps the 1 and the $x$ term and drops the rest:

$$
(1+x)^2 \approx 1 + 2x
$$

The sign $\approx$ means "is close to." The gap is exactly $x^2$. Compared with the part you kept, $2x$, the gap is $x^2 / 2x = x/2$. At $x = 0.01$, you miss only half of one percent of the change.

#### Division by $1 + x$

You want the number that $1/(1+x)$ stands for. Try $1 - x$ and test it by multiplying by $(1+x)$:

$$
(1-x)(1+x) = 1 + x - x - x^2 = 1 - x^2
$$

The result falls short of 1 by $x^2$. So $1 = (1-x)(1+x) + x^2$. Divide both sides by $(1+x)$:

$$
\frac{1}{1+x} = 1 - x + \frac{x^2}{1+x}
$$

This is exact for every $x$ except $-1$, where you would be dividing by zero. For tiny $x$ the last piece is about $x^2$, so

$$
\frac{1}{1+x} \approx 1 - x
$$

#### Worked example: same formula, two sizes of change

A figure of $10,000,000 is to be multiplied by $(1+x)^2$. Your **tolerance** (the largest miss you will accept) is $1,000. Test the shortcut at 1 and at 425 basis points.

| Step | $x$ = 1 basis point | $x$ = 425 basis points | Why this step |
| --- | --- | --- | --- |
| 1. Write as a decimal | 0.0001 | 0.0425 | The formula needs $x$ as a number, not as "425" |
| 2. Expand | $1 + 2x + x^2$ | $1 + 2x + x^2$ | Shows every piece before any is dropped |
| 3. Shortcut $1 + 2x$ | 1.0002 | 1.085 | Keeps the two largest pieces |
| 4. Dropped piece $x^2$ | 0.00000001 | 0.00180625 | This is the whole error |
| 5. Error in money | $0.10 | $18,062.50 | Multiply by the amount; a small decimal can be a large sum |
| 6. Compare with $1,000 | **Accept** | **Reject** | The tolerance decides what is negligible |

**Negligible** means too small to matter for the decision in front of you. It depends on $x$, on the amount and on the tolerance.

For division at 425 basis points, the error is $x^2/(1+x) = 0.00180625 / 1.0425 \approx 0.001733$, or about $17,330 on the same amount. That also fails.

### Faded Example

> [!question] Fill the gaps  
> A figure of $5,000,000 is multiplied by $(1+x)^3$ with $x = 0.02$. Tolerance: $2,000.
>
> **Step 1 (given).** $(1+x)^3 = (1+x)^2(1+x) = (1 + 2x + x^2)(1+x)$. Expanding one pair at a time keeps the work manageable.
>
> **Step 2.** Multiply every term by 1, then every term by $x$, and combine: $1 + \_\_\,x + \_\_\,x^2 + x^3$.
>
> **Step 3.** The shortcut keeps 1 and the $x$ term. Its value is ___.
>
> **Step 4.** The exact value is ___, so the error in money is ___.
>
> **Step 5.** Accept or reject? If you reject, keep one more term and test again.

> [!check]- Answer & Why  
> **Step 2:** $1 + 3x + 3x^2 + x^3$. There are two ways to make an $x$ term twice over (from $2x \times 1$ and $1 \times x$, giving $3x$) and likewise $x^2 \times 1$ plus $2x \times x$ gives $3x^2$.
>
> **Step 3:** $1 + 3(0.02) = 1.06$.
>
> **Step 4:** $1.02^3 = 1.061208$. The gap is $0.001208$, which is $6,040.
>
> **Step 5:** **Reject.** Keeping $3x^2 = 0.0012$ gives $1.0612$. The gap is now $x^3 = 0.000008$, or $40, which passes. A failed shortcut can often be repaired by keeping the next term.

### Boundary Conditions & Failure Modes

#### Failure 1: the change is large

| $x$ | Exact $1/(1+x)$ | Shortcut $1 - x$ | Gap |
| --- | --- | --- | --- |
| 0.01 | 0.9901 | 0.99 | about 0.0001 |
| 0.05 | 0.9524 | 0.95 | about 0.0024 |
| 0.20 | 0.8333 | 0.80 | about 0.033 |
| 1 | 0.5 | 0 | 0.5 |
| −0.5 | 2 | 1.5 | 0.5 |

Passing a test at a tiny $x$ says nothing about a large one. Near $x = -1$ the exact value becomes enormous and the shortcut misses it badly.

#### Failure 2: $x$ is small, but there are many brackets

When you expand $(1+x)^n$, each product takes either 1 or $x$ from each of the $n$ brackets:

- There are $n$ ways to take exactly one $x$.
- There are $n(n-1)/2$ ways to take exactly two, one way for each pair of brackets.

$$
(1+x)^n = 1 + nx + \frac{n(n-1)}{2}x^2 + \text{higher powers}
$$

So $(1+x)^n \approx 1 + nx$. Test it with your row-rule skill at $x = 0.01$. The exact column multiplies the previous row by 1.01; the shortcut column adds 0.01.

| Row $n$ | Exact | Shortcut | Gap |
| --- | --- | --- | --- |
| 1 | 1.0100 | 1.01 | 0 |
| 2 | 1.0201 | 1.02 | 0.0001 |
| 10 | 1.1046 | 1.10 | 0.0046 |
| 30 | 1.3478 | 1.30 | 0.0478 |

The same $x$ becomes less safe as $n$ grows. A quick warning gauge is the first dropped term divided by the kept change:

$$
\frac{\text{first dropped term}}{nx} = \frac{(n-1)x}{2}
$$

At $n = 2$ and $x = 0.01$, this is 0.5%. At $n = 30$, it is already 14.5%. The gauge is itself an estimate, and a large reading means you should compute exactly.

#### Failure 3: the $x$ terms cancel

Multiply by $(1+x)$ and then by $(1-x)$:

$$
(1+x)(1-x) = 1 - x^2
$$

"Keep only the $x$ terms" says nothing changed. In fact, the $x^2$ term is now the **entire** change, so you cannot drop it. Remember this when later chapters use one position to offset another: cancelling the first-order piece need not cancel everything.

```mermaid
flowchart TD
    A["Expression built from 1 + x"] --> B["Write x as a decimal"]
    B --> C["Expand to see the terms"]
    C --> D{"Do the x terms cancel?"}
    D -->|Yes| E["Keep the x squared term or compute exactly"]
    D -->|No| F["Try keeping 1 and the x term"]
    F --> G["Size the error on the actual amount"]
    G --> H{"Within tolerance?"}
    H -->|Yes| I["Use the shortcut and state its error"]
    H -->|No| J["Keep more terms or compute exactly"]
```

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: unassisted  
> A figure of $20,000,000 is multiplied by $(1+x)^4$. Your tolerance is $5,000.
>
> Expand the expression. Then decide whether $1 + 4x$ is acceptable at (a) 50 basis points and (b) 300 basis points.

> [!check]- Answer & Why  
> $(1+x)^4 = 1 + 4x + 6x^2 + 4x^3 + x^4$. There are 4 brackets and $4 \times 3 / 2 = 6$ pairs.
>
> **(a)** $x = 0.005$. Exact is about $1.0201505$ and the shortcut is $1.02$. The gap is about $0.0001505$, or about $3,010. **Accept.**
>
> **(b)** $x = 0.03$. Exact is about $1.1255088$ and the shortcut is $1.12$. The gap is about $0.0055088$, or about $110,176. **Reject.**
>
> The change became 6 times larger, but the error became about 37 times larger. The main dropped term contains $x^2$, so it grows roughly with the square of the change.

> [!question] Problem 2: transfer  
> A figure of $1,000,000 is divided by $(1+x)$ **twice**.
>
> (a) Use the small-change idea to build a shortcut with a single $x$ term.  
> (b) Test it at $x = 0.10$. Is it too high or too low, and by how much money?  
> (c) A colleague says, "It matched to within a dollar at 1 basis point, so it is verified." Reply in one or two sentences.

> [!check]- Answer & Why  
> **(a)** Each division is about multiplication by $(1-x)$, so the result is about $(1-x)^2 = 1 - 2x + x^2$. Dropping $x^2$ gives $1 - 2x$. (The pieces already dropped from each division are also of $x^2$ size, so keeping this $x^2$ alone would not give full $x^2$ accuracy.)
>
> **(b)** Exact is $1/1.1^2 = 1/1.21 \approx 0.826446$. The shortcut gives $0.80$. It is **too low** by about $26,446.
>
> **(c)** The test covered only a tiny change. The error grows roughly with $x^2$, so it must be checked again at the size of change you actually face.

### Retention Anchors

**Decision triggers**

- You see "1 plus a small change": expand, keep the $x$ term, then size what you dropped.
- The change or the number of brackets gets larger: test again.
- The $x$ terms cancel: look at $x^2$.

**Invariants**

- $(1+x)^2 = 1 + 2x + x^2$, exactly.
- $\dfrac{1}{1+x} = 1 - x + \dfrac{x^2}{1+x}$, exactly, when $x \neq -1$.
- $(1+x)^n \approx 1 + nx$ is an approximation that needs $x$ small and $(n-1)x/2$ small.

**Common error traps**

- Writing $(1+x)^2 = 1 + x^2$, which loses both strips of the square.
- Entering 425 basis points as $x = 425$ or $x = 4.25$. It is $x = 0.0425$.
- Calling a decimal error negligible before multiplying by the amount.
- Trusting a large-change result because the shortcut passed a small-change test.

## Compounding and Present Value

## Compounding and Present Value

### Advance Organizer

**Where you are:** Chapter 0, The Money Toolkit, Unit 4 of 56.

**The problem this unit solves:** how much is a promise of future dollars worth *today*?

This question matters in real failures. Silicon Valley Bank, a US bank that failed in March 2023, held many promises of dollars to be paid years later. Interest rates rose sharply, and those promises became worth less. That was one part of the story, and this unit gives you the arithmetic behind that part.

**What you need first:**

- **Row rules** (ch00.it02). We need them first because money growing over time is one rule applied row after row.
- **Powers and the small-change shortcut** (ch00.it03): $(1+r)^n$ means $n$ copies of $(1+r)$ multiplied together, and when changes are small it is roughly $1+nr$.
- **Rearranging one equation.** We need it because valuing a promise is growth solved backwards.

**Your path:** grow money forward → compress the rows into a power → run it backwards → predict what moves today's value.

> [!question] Entry Prediction  
> You may take **$100 today** or a promise of **$150 in ten years**. The promise is certain to be kept, you do not need the money before then, and money you hold can grow by 5% each year.
>
> 1. Which do you take?
> 2. If money could grow by only 3% each year, would your choice change?
>
> Write down your choices and one reason before opening the answer.

> [!check]- Answer & Why  
> **At 5%, take $100 today.** It grows to $100 \times 1.05^{10} \approx \$162.89$, which beats $150.
>
> **At 3%, take the promise.** $100 grows to only $100 \times 1.03^{10} \approx \$134.39$, which is less than $150.
>
> The promise did not change. What you could do with money in the meantime changed, and that changed which choice was better.

### Concrete-to-Abstract Model

#### Step 1: Watch money grow

An **interest rate** is the percentage added to your money over a period. Here the period is one year. You start with $100 at 5% and leave everything in.

| Year | Start of year | Added (5% of start) | End of year |
| --- | --- | --- | --- |
| 1 | $100.00 | $5.00 | $105.00 |
| 2 | $105.00 | $5.25 | $110.25 |
| 3 | $110.25 | $5.51 | $115.76 |

The amount added gets bigger each year, because you earn on your original $100 **and** on what was added earlier. This is **compound growth**.

The row rule is:

$$
\text{end} = \text{start} \times (1+r)
$$

Here $r$ is the rate written as a decimal, so 5% is $0.05$. Each year's end becomes the next year's start.

#### Step 2: Compress the rows

Call today's amount $P$ and apply the rule repeatedly:

- After 1 year: $P(1+r)$
- After 2 years: $P(1+r)(1+r) = P(1+r)^2$
- After 3 years: $P(1+r)^3$

After $n$ years, the **future amount** $F$ is:

$$
F = P(1+r)^n
$$

**Shortcut check:** for 3 years at 5%, $1+nr = 1.15$, close to the exact $1.157625$. For 10 years, the shortcut gives $1.50$ but the exact value is about $1.63$. The shortcut gets worse as the growth piles up.

> [!question] Checkpoint 1  
> $200 grows at 10\% per year for 2 years. What is the result, and why is it not $240?

> [!check]- Answer & Why  
> $200 \times 1.10^2 = \$242$.
>
> Adding $20 twice gives $240, but that ignores the second year's growth on the first $20. That extra is $10\% \times 20 = \$2$.

#### Step 3: Run it backwards

Now someone promises you **$100 in ten years**. What amount today would grow into exactly that at 5%?

You know $F$, $r$ and $n$, so rearrange to find $P$:

$$
P = \frac{F}{(1+r)^n} = \frac{100}{1.05^{10}} \approx \$61.39
$$

This $P$ is the **present value**: the amount today that matches a future amount at a chosen rate. Working backwards like this is called **discounting**.

The multiplier that does the job is the **discount factor**:

$$
\text{discount factor} = \frac{1}{(1+r)^n} \qquad \text{present value} = F \times \text{discount factor}
$$

At 5% for ten years the factor is about $0.6139$. In words, each dollar due then is worth about 61 cents now.

```mermaid
flowchart LR
    P["Today: present value P"] -->|"grow: multiply by (1+r), n times"| F["Year n: future amount F"]
    F -->|"discount: divide by (1+r), n times"| P
```

**The invariant** (what stays true in both directions): at a given rate, $P$ today and $F$ in year $n$ are linked by $P(1+r)^n = F$.

Our working assumptions are one growth step per year, the same rate every year, a promise that is certain to be paid, and no fees or taxes.

> [!question] Checkpoint 2  
> At 10%, what is the discount factor for 2 years? What is $242 due in 2 years worth today?

> [!check]- Answer & Why  
> The factor is $1/1.10^2 = 1/1.21 \approx 0.8264$.
>
> The present value is $242/1.21 = \$200$. This undoes Checkpoint 1 exactly, because discounting is growth in reverse.

#### Step 4: See what moves today's value

Each entry below is a discount factor.

| Rate | 1 year | 5 years | 10 years | 30 years |
| --- | --- | --- | --- | --- |
| 3% | 0.9709 | 0.8626 | 0.7441 | 0.4120 |
| 5% | 0.9524 | 0.7835 | 0.6139 | 0.2314 |
| 7% | 0.9346 | 0.7130 | 0.5083 | 0.1314 |

Read **across** a row: a later date gives a smaller value today. Read **down** a column: a higher rate gives a smaller value today.

```mermaid
flowchart LR
    R["Higher rate r"] --> M["Larger growth multiplier (1+r)^n"]
    N["Later date: larger n, with r above zero"] --> M
    M --> D["Smaller discount factor"]
    D --> V["Same promise is worth less today"]
```

The reason is the same in both cases. When each dollar today can grow into more by the payment date, you need fewer of today's dollars to match the promise.

### Worked → Faded Practice + Misconception Repair

#### Worked example: the rate rises

**Situation:** you are promised $2,000 in 3 years. The rate moves from 4% to 6%, a rise of 2 percentage points, or 200 basis points.

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Old multiplier | $1.04^3 = 1.124864$ | Find how much $1 would grow at the old rate. |
| 2. Old present value | $2000 / 1.124864 \approx \$1{,}777.99$ | Divide to travel back to today. |
| 3. New multiplier | $1.06^3 = 1.191016$ | Only the rate has changed. |
| 4. New present value | $2000 / 1.191016 \approx \$1{,}679.24$ | Value the same promise again. |
| 5. Dollar change | $1679.24 - 1777.99 = -\$98.75$ | New minus old gives the direction. |
| 6. Percentage change | $-98.75 / 1777.99 \approx -5.55\%$ | Compare the change with the starting value. |

The rate rose by 2 **percentage points**, but the value fell by about 5.55 **percent**. These measure different things.

#### Faded practice: you finish it

> [!question] Complete the steps  
> You are promised $5,000 in 4 years. The rate moves from 5% to 8%.
>
> - **Given:** $1.05^4 = 1.21550625$, so the old present value is about $4,113.51.
> - **Your turn:** find the new multiplier, the new present value and the percentage change.

> [!check]- Answer & Why
>
> - New multiplier: $1.08^4 = 1.36048896$
> - New present value: $5000 / 1.36048896 \approx \$3{,}675.15$
> - Percentage change: $(3675.15 - 4113.51)/4113.51 \approx -10.66\%$
>
> The higher rate lets a smaller amount today grow to $5,000, so the present value falls. If your value rose, check whether you multiplied when you should have divided.

#### Misconception repair: "A dollar in ten years is worth a dollar today"

**Why it is tempting:** both are labelled "one dollar."

**Test it at 5%:** $100 today grows to about $162.89 in ten years. To end up with $100, you only need about $61.39 now. So paying $100 today for a promise of $100 in ten years leaves you about $62.89 behind where you could have been.

**Repair:** a dollar amount needs a **date**. Before comparing amounts with different dates, move them to the same date.

**Where the two are equal:** at a rate of exactly zero, the discount factor is 1. If the rate is below zero, the factor is above 1.

**A related trap:** "If the promise is certain, its value cannot fall." Every promise in this unit is certain to be paid, yet its value today still fell when the rate rose. Certainty of payment and stability of today's value are different things.

### Exit Check (Production & Transfer)

> [!question] A. Explain the cause  
> Without using a formula, explain to a friend why a higher rate lowers today's value of a fixed future payment.

> [!check]- Answer & Why  
> A good answer has this chain: a higher rate means money held today grows faster → less money is needed today to reach the same future amount → so the promise is worth less today.
>
> "Because the bottom of the fraction gets bigger" is correct arithmetic, but it does not yet explain the cause.

> [!question] B. New case: two promises  
> Promise X pays $1,000 in 2 years. Promise Y pays $1,000 in 20 years. The rate rises from 4% to 5%.
>
> Predict which loses the larger percentage of its value, then calculate. Use $1.04^{20} \approx 2.1911$ and $1.05^{20} \approx 2.6533$.

> [!check]- Answer & Why
>
| Promise | Value at 4% | Value at 5% | Percentage change |
| --- | --- | --- | --- |
| X (2 years) | $924.56 | $907.03 | about −1.90% |
| Y (20 years) | $456.39 | $376.89 | about −17.42% |
>
> **Y falls much more.** The rate change enters the multiplier once for every year of waiting: 2 times for X and 20 times for Y.

> [!question] C. Transfer: two payments  
> You are promised $300 in 1 year **and** another $300 in 2 years. At 10%, what is the whole promise worth today?

> [!check]- Answer & Why  
> $300/1.10 \approx \$272.73$ and $300/1.10^2 \approx \$247.93$, for a total of about **$520.66**.
>
> Each payment has its own date, so each needs its own discount factor. You can add them only after both are expressed in today's dollars.

**Ready to move on?** You should be able to build $F = P(1+r)^n$ from the row rule, reverse it, and explain both "higher rate" and "later date." If one is shaky, redo the step it comes from: Step 2, Step 3 or Step 4.

### Retention Anchors

**Core primitives**

- **Compound growth:** $F = P(1+r)^n$
- **Present value:** $P = F/(1+r)^n$
- **Discount factor:** $1/(1+r)^n$, today's value of $1 due in $n$ years

**Causal edges**

- Higher rate → smaller discount factor → lower present value
- Later date → lower present value, when the rate is above zero
- Longer wait → larger percentage fall from the rate rises shown here

**Boundary conditions**

- The formula as written assumes one growth step per year and the same rate each year.
- The rate and $n$ must use the same time unit.
- $1+nr$ is only an approximation, useful when the growth involved is small.
- These calculations do not account for the chance that a promise is broken.

**Next:** Unit 5, *Debt Contracts: Who Owes Whom, and When*, looks at the promises themselves. You now have the tool for valuing their dated payments.

## Debt Contracts: Who Owes Whom, and When

## Debt Contracts: Who Owes Whom, and When

### Advance Organizer

On 9 March 2023, customers of Silicon Valley Bank, a US bank, tried to take out about $42 billion in one day. The bank could not pay, and authorities closed it the next morning.

The customers' money had not been sitting in a vault. They had **lent** it to the bank, and the bank had put much of it into promises from others that would be repaid only years later. The bank owed money *now* but was due to be paid *later*.

To read a story like this, ask four questions of any **debt** (money owed by one party to another):

| Question | Term you will learn |
| --- | --- |
| Who owes whom? | **borrower** (owes) and **lender** (is owed) |
| How much? | **principal and coupon** |
| When? | **maturity** |
| What if the promise breaks? | **default** and **collateral** |

**Link back:** percentages turn a quoted rate into dollars (5% of $1,000 is $50). The dated dollars you discounted earlier now have a name attached: someone promised to pay them.

> [!question] Entry Prediction  
> You put $1,000 into an ordinary bank account. Is that cash now stored for you? If not, who owes what to whom?

> [!check]- Answer & Why  
> It is not stored separately for you. **The bank owes you $1,000.** You are the lender and the bank is the borrower. The cash becomes the bank's to use, and you hold its promise to pay you when you ask. This is why the bank's ability to keep promises matters to you.

### Chunked Structure & Dual Coding

#### Three forms, one skeleton

| Form | What it is | Borrower → owes → lender | When repayment is due |
| --- | --- | --- | --- |
| **Loan** | A direct agreement to lend | You → bank (for a car loan) | On a set schedule |
| **Bond** | A loan cut into pieces that investors can buy | **Issuer** (the company or government that sells it) → bondholder | On set dates |
| **Deposit** | Money placed with a bank | Bank → you | Often any time you ask; some on a set date |

#### Four terms

| Term | Plain meaning |
| --- | --- |
| **Principal and coupon** | Principal is the amount borrowed that must be returned. A coupon is the regular **interest** payment (the price of borrowing), usually a yearly percentage of principal. Loans and deposits usually just say "interest". |
| **Maturity** | The date the final repayment is due. |
| **Default** | Failing to pay what was promised, when it was promised. Some contracts allow a few days' grace. |
| **Collateral** | Something of value the borrower pledges, which the lender may take if there is a default. A loan with it is **secured**; without it, **unsecured**. |

#### Worked example 1: turn a bond into dated promises

You buy a $1,000 bond with a 5% yearly coupon and a maturity of 3 years.

1. **Find the principal:** $1,000, because that is what you lend and must get back.
2. **Convert the coupon to dollars:** $0.05 \times 1000 = 50$, because the rate applies to the principal.
3. **Place each payment on a date:** the principal joins the last coupon, because year 3 is maturity.

Total promised: $50 + 50 + 1050 = 1150$ dollars.

#### When a promise breaks

Default does **not** automatically mean losing everything. What the lender gets back is called the amount **recovered**.

#### Worked example 2: the unsecured bond breaks

The company pays the year 1 coupon, then fails. You eventually recover $400.

1. **Promised:** $1,150.
2. **Received:** $50 + 400 = 450$, because both payments reached you.
3. **Shortfall:** $1150 - 450 = 700$ dollars.

This simple count ignores *when* the money arrives. A real legal claim usually covers principal and interest already due, not all future coupons.

#### Worked example 3: collateral helps, but only as far as it sells

A borrower owes $200,000 on a home loan, and the house is the collateral. Ignore selling costs.

| House sells for | Lender gets | Lender is short | Borrower gets back |
| --- | --- | --- | --- |
| $230,000 | $200,000 | $0 | $30,000 |
| $170,000 | $170,000 | $30,000 | $0 |

**Why:** the lender may keep only what is owed. If the sale brings in less, collateral cannot fill the gap. Whether the lender can pursue the borrower for the remaining $30,000 depends on the law and the contract.

> [!question] Faded Example  
> You lend $5,000 for 2 years at 8\% a year, secured by equipment. The borrower pays year 1's interest, then defaults at maturity. The equipment sells for $3,500, and you receive that money.
>
> 1. Yearly interest = ____
> 2. Total promised over 2 years = ____
> 3. Total received = ____
> 4. Shortfall = ____

> [!check]- Answer & Why
>
> 1. $0.08 \times 5000 = 400$, since the rate applies to principal.
> 2. $400 + 5400 = 5800$, since the final date carries interest and principal.
> 3. $400 + 3500 = 3900$, counting both the interest paid and the sale money.
> 4. $5800 - 3900 = 1900$. The loan was secured and you still came up short.

### Discriminative Contrast

#### Bank account vs safe-deposit box

A **safe-deposit box** is a locked compartment you rent at a bank. What you put inside stays yours, and the bank has not borrowed it. A **bank account** works differently: the bank may lend your money onward and owes you the amount.

<!-- tapestry-visual:start id=ch00.it05.v1 -->
![Left panel: cash stays inside a locked safe-deposit box. Right panel: deposited cash flows from the bank to borrowers while the depositor holds the bank's promise.](Attachments/ch00_it05_v1.jpg)
*A box holds your cash. An account holds the bank's promise to you.*
<!-- tapestry-visual:end id=ch00.it05.v1 -->

**Deposit insurance** is a government-backed scheme that repays depositors up to a limit if a bank fails. In the US in 2023 the limit was generally $250,000 per depositor, per bank, per ownership category. In the Silicon Valley Bank case, authorities made an exception and protected all deposits, including amounts above the limit. Owners and certain unsecured lenders got no such protection.

#### Bond vs share

A **share** is a slice of ownership in a company.

|  | Bond | Share |
| --- | --- | --- |
| You are | A lender | A part-owner |
| Dated promise of repayment? | Yes | No |
| Regular payment | Coupon, owed under the contract | **Dividend**, a payout the company may choose to skip |
| Company does very well | You still get only what was promised | Your slice can become far more valuable |
| Company fails | Generally paid before owners | Generally last in line |

#### Strong signals vs guarantees

| It is tempting to think | What is true |
| --- | --- |
| "Rated AAA, so it cannot fail." | AAA is a rating firm's top grade: an **opinion** that default is very unlikely. It is not a promise from the firm. Many mortgage-based bonds rated AAA were sharply downgraded in 2007–2008, and some lost money. |
| "Secured, so I cannot lose." | Collateral can sell for less than the debt. |
| "They will have the money later, so it is not default." | The contract names a date. Money arriving later does not make today's payment on time. |

### Exit Check (Retrieval & Discrimination)

> [!question] 1. Produce the promises  
> A city sells you a $2,000 bond with a 4% yearly coupon and 2-year maturity. Who owes whom, and what is paid when?

> [!check]- Answer & Why  
> The city (borrower) owes you (lender). End of year 1: $80. End of year 2: $2,080. The coupon is $0.04 \times 2000$, and the principal returns at maturity.

> [!question] 2. Discriminate  
> For each, say whether it is a debt owed **to you**: (a) savings account, (b) jewellery in a safe-deposit box, (c) a company share, (d) a company bond.

> [!check]- Answer & Why  
> (a) Yes, the bank owes you. (b) No, the jewellery is still your own property, not borrowed by the bank. (c) No, you are a part-owner with no dated repayment. (d) Yes, the issuer owes you coupons and principal.

> [!question] 3. Predict  
> A company's profits triple. You hold its $1,000 bond with a 5% coupon. What happens to your promised payments?

> [!check]- Answer & Why  
> Nothing changes: $50 a year and $1,000 at maturity. A lender is owed what the contract says. Better profits may make the promise safer, but they do not make it bigger.

> [!question] 4. Revisit percentages  
> A new $2,000 bond pays a 5% coupon instead of 4%. State the change in percentage points, in basis points, in yearly dollars, and as a percentage change in the payment.

> [!check]- Answer & Why  
> Up 1 percentage point, which is 100 basis points. The payment rises from $80 to $100, so by $20. That is $20 / 80 = 25\%$ more money. The first two measure the gap between rates; the last measures growth relative to the old payment.

> [!question] 5. Find the flaws  
> A friend says: "This bond is rated AAA and backed by property. I can't lose, and if payment is a few months late that's not a default." Correct the claims.

> [!check]- Answer & Why
>
> - **AAA** is an opinion, not a guarantee.
> - **Property** may sell for less than what is owed.
> - **Lateness:** missing the promised date is a default, apart from any grace period the contract allows. A few months is normally well beyond a few days' grace.

### Retention Anchors

- **Read every debt as:** who → owes whom → how much → on what date → or else what.
- **Principal** is the money to be returned; **coupon** is the payment for borrowing it.
- **Maturity** is the final due date.
- **Default** is a broken payment promise, not necessarily a total loss.
- **Collateral** is something to seize, not a guarantee of full repayment.
- **Deposit ↔ safe-deposit box:** the bank owes you ↔ the contents stay yours.
- **Bond ↔ share:** lender ↔ part-owner.
- **AAA ↔ certain:** a top grade ↔ no such thing is promised.

## Balance Sheets and the Equity Cushion

## Balance Sheets and the Equity Cushion

### Advance Organizer

In the debt contracts unit (ch00.it05), you looked at one promise at a time: who lends, who borrows, what must be repaid, and by when. A bank has a huge number of these promises running at once. It is the **lender** in some and the **borrower** in others.

This unit puts all of them on one page so you can answer a single question: **when something the bank owns loses value, who takes the hit?**

The question is a practical one. In March 2023, California regulators closed Silicon Valley Bank, a large US bank. Later units examine how banks get into trouble, and all of that work starts from the page you will build here.

You already have the two tools you need:

- **Row-by-row tables (ch00.it02):** each new row is the old row plus whatever the latest event changes.
- **Debt contracts (ch00.it05):** the borrower owes the lender principal (the amount lent), perhaps with coupons (interest payments). Default means failing to pay as promised, and collateral is property the lender can take if that happens.

> [!question] Entry Prediction  
> Harbor Bank's owners put in $10. Customers deposit $90. The bank lends $70 of that money and spends $5 on a building.
>
> Then a borrower who owes $6 of the $70 defaults, with no collateral. Which recorded numbers shrink: the bank's cash, the customers' deposits, or something else? Write down your answer before reading on.

> [!check]- Answer & Why  
> **The loans shrink by $6, and the owners' stake shrinks by $6.**
>
> Cash does not move, because that money left the bank when the loan was made. Deposits do not move, because the bank still owes customers $90. A borrower failing to pay the bank does not cancel what the bank owes someone else. The next section shows this line by line.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The concrete story

Three words organise everything:

- **Assets** are what the bank owns, including money that others owe to it. Examples are cash, loans it has made, and its building.
- **Liabilities** are what the bank owes to others. A **deposit** (money a customer places with the bank and can ask to have back) is a liability.
- **Equity** is what would be left for the owners if you subtracted everything owed from everything owned.

A **balance sheet** is a snapshot of these three at one moment. In this unit, take the recorded value of each asset as given.

#### Step 2: Worked example, one event at a time

All amounts are in dollars.

| Step | Event | Cash | Loans | Building | Deposits | Equity | Assets = Liabilities + Equity |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Owners put in 10 | 10 | 0 | 0 | 0 | 10 | 10 = 0 + 10 |
| 2 | Customers deposit 90 | 100 | 0 | 0 | 90 | 10 | 100 = 90 + 10 |
| 3 | Bank lends 70 | 30 | 70 | 0 | 90 | 10 | 100 = 90 + 10 |
| 4 | Bank buys a building for 5 | 25 | 70 | 5 | 90 | 10 | 100 = 90 + 10 |
| 5 | 6 of loans default, no collateral | 25 | 64 | 5 | 90 | 4 | 94 = 90 + 4 |

Why each row changes the way it does:

1. **Owners put in money.** Cash arrives, and nobody has to be repaid on a promised date or amount. It all counts as the owners' stake.
2. **Customers deposit.** Cash arrives, *and* a debt of the same size is created. The owners are no richer.
3. **The bank lends.** Cash is swapped for a borrower's promise to repay. One asset becomes another.
4. **The bank buys a building.** This is another swap of one asset for another.
5. **A borrower defaults.** A promise the bank owned is now worth nothing. Nothing arrives to replace it, and nothing the bank owes has gone away. The difference must come out of equity.

#### Step 3: The picture

The left column of each pair is what the bank owns. The right column shows who has a claim on it. The two columns are always the same height.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 340" role="img" aria-label="Balance sheet before and after a 6 dollar default: loans and equity both shrink by 6, deposits stay at 90" style="max-width:100%;height:auto;font-family:sans-serif">  
<title>(svg_diagram) One default of 6: before and after</title>  
<rect x="0" y="0" width="640" height="340" fill="`#ffffff`" />  
<text x="165" y="22" text-anchor="middle" font-size="14" font-weight="bold" fill="`#111111`">Before default</text>  
<text x="475" y="22" text-anchor="middle" font-size="14" font-weight="bold" fill="`#111111`">After default of 6</text>  
<rect x="60" y="50" width="100" height="12" fill="`#d9d9d9`" stroke="`#333333`" />  
<text x="110" y="60" text-anchor="middle" font-size="10" fill="`#111111`">Building 5</text>  
<rect x="60" y="62" width="100" height="168" fill="`#a9cce3`" stroke="`#333333`" />  
<text x="110" y="150" text-anchor="middle" font-size="13" fill="`#111111`">Loans 70</text>  
<rect x="60" y="230" width="100" height="60" fill="`#d4e6f1`" stroke="`#333333`" />  
<text x="110" y="265" text-anchor="middle" font-size="13" fill="`#111111`">Cash 25</text>  
<rect x="170" y="50" width="100" height="24" fill="`#f5b041`" stroke="`#333333`" />  
<text x="220" y="67" text-anchor="middle" font-size="12" fill="`#111111`">Equity 10</text>  
<rect x="170" y="74" width="100" height="216" fill="`#d7bde2`" stroke="`#333333`" />  
<text x="220" y="185" text-anchor="middle" font-size="13" fill="`#111111`">Deposits 90</text>  
<rect x="370" y="64.4" width="100" height="12" fill="`#d9d9d9`" stroke="`#333333`" />  
<text x="420" y="74" text-anchor="middle" font-size="10" fill="`#111111`">Building 5</text>  
<rect x="370" y="76.4" width="100" height="153.6" fill="`#a9cce3`" stroke="`#333333`" />  
<text x="420" y="157" text-anchor="middle" font-size="13" fill="`#111111`">Loans 64</text>  
<rect x="370" y="230" width="100" height="60" fill="`#d4e6f1`" stroke="`#333333`" />  
<text x="420" y="265" text-anchor="middle" font-size="13" fill="`#111111`">Cash 25</text>  
<rect x="480" y="64.4" width="100" height="9.6" fill="`#f5b041`" stroke="`#333333`" />  
<text x="586" y="73" font-size="12" fill="`#111111`">Equity 4</text>  
<rect x="480" y="74" width="100" height="216" fill="`#d7bde2`" stroke="`#333333`" />  
<text x="530" y="185" text-anchor="middle" font-size="13" fill="`#111111`">Deposits 90</text>  
<line x1="370" y1="50" x2="580" y2="50" stroke="`#c0392b`" stroke-width="1.5" stroke-dasharray="5 4" />  
<text x="475" y="43" text-anchor="middle" font-size="12" fill="`#c0392b`">missing slice = loss of 6</text>  
<text x="110" y="310" text-anchor="middle" font-size="12" fill="`#111111`">Assets 100</text>  
<text x="220" y="310" text-anchor="middle" font-size="12" fill="`#111111`">Claims 100</text>  
<text x="420" y="310" text-anchor="middle" font-size="12" fill="`#111111`">Assets 94</text>  
<text x="530" y="310" text-anchor="middle" font-size="12" fill="`#111111`">Claims 94</text>  
</svg>

#### Step 4: The abstract rule

Write $A$ for total assets, $L$ for total liabilities and $E$ for equity. Equity is defined as the **residual**, meaning the leftover:

$$
E = A - L
$$

Rearranging gives the **balance-sheet identity** (an identity is an equation that is true by construction):

$$
A = L + E
$$

---

### First-Principles Mechanism & Misconceptions

#### Why equity absorbs the loss

A liability is a debt contract. The amount owed is set by that contract, not by how well the bank's own loans turn out. Owners have no such fixed amount. They get whatever remains.

So suppose assets fall by an amount $F$ while liabilities stay the same:

$$
E_{\text{new}} = (A - F) - L = (A - L) - F = E - F
$$

Equity falls by exactly the size of the loss. This is why it is called a **cushion**: it takes the hit before the amounts owed to others are threatened.

#### Where the cushion runs out

Go back to Harbor Bank before the default, with $A = 100$, $L = 90$ and $E = 10$.

- A loss of 6 leaves $E = 4$. Assets (94) still exceed what is owed (90).
- A loss of 10 leaves $E = 0$. Assets exactly match what is owed.
- A loss of 14 leaves $E = -4$. The bank owes 90 but owns only 86.

In the last case, the page still balances: $86 = 90 + (-4)$. **A balance sheet that balances does not prove the bank is healthy.** The identity holds even when the lenders, including depositors, cannot all be paid from these assets. Who finally bears that shortfall depends on laws and protection schemes outside this unit.

The cushion can also be stated as a percentage. Harbor Bank's assets can fall by $10/100 = 10\%$ before equity reaches zero.

#### The general row rule

The symbol $\Delta$ means "change in". For any event:

$$
\Delta E = \Delta A - \Delta L
$$

```mermaid
flowchart TD
    A["An event happens"] --> B["Update every asset and liability it touches"]
    B --> C{"Change in assets minus change in liabilities"}
    C -->|"Zero"| D["Equity unchanged"]
    C -->|"Positive"| E["Gain: equity grows"]
    C -->|"Negative"| F{"Is the loss bigger than equity?"}
    F -->|"No"| G["Equity absorbs all of it"]
    F -->|"Yes"| H["Equity goes below zero: assets cannot cover what is owed"]
```

#### Misconception 1: "Equity is a pile of cash set aside for emergencies"

> [!question] Predict  
> A bank has equity of 10. It then lends out every dollar of cash it holds. What is its equity now?

> [!check]- Answer & Why  
> **Still 10.**
>
> **Refute:** If equity were a pile of cash, lending out all the cash would destroy it. But lending swaps one asset (cash) for another (a loan). Total assets and total liabilities do not change, so $A - L$ does not change.
>
> **Repair:** Equity is not an item you can find in a vault. It is the result of a subtraction. It sits on the claims side of the page and says how much of the assets belongs to the owners after debts. Cash sits on the assets side. A bank can have large equity and little cash, or lots of cash and little equity.

#### Misconception 2: "Customer deposits are the bank's own money"

> [!question] Predict  
> Customers deposit another $1,000 in cash. The bank now holds that cash and may lend it. How much richer are the bank's owners at that moment?

> [!check]- Answer & Why  
> **Not at all.**
>
> **Refute:** $\Delta A = +1000$ and $\Delta L = +1000$, so $\Delta E = 1000 - 1000 = 0$.
>
> **Repair:** The bank does control the cash and can use it, so it is correctly listed as an asset. But it arrives attached to an equal debt. In the language of ch00.it05, the depositor is the **lender** and the bank is the **borrower**.

---

### Contrasting Cases

In each case below, something worth 6 changes hands or disappears. Compare what happens to equity.

| Case | Event | $\Delta A$ | $\Delta L$ | $\Delta E$ | Loss? |
| --- | --- | --- | --- | --- | --- |
| Example 1 | A bank's borrower defaults on 6, no collateral | −6 | 0 | −6 | Yes |
| Example 2 | A flood wrecks a bakery's uninsured oven, recorded at 6 | −6 | 0 | −6 | Yes |
| Example 3 | A borrower who owes 10 defaults, and the bank takes collateral worth 6 | −10 + 6 = −4 | 0 | −4 | Yes, but only 4 |
| Non-example 1 | A depositor withdraws 6 in cash | −6 | −6 | 0 | No |
| Non-example 2 | A bank lends 6 in cash | −6 + 6 = 0 | 0 | 0 | No |

- **Examples 1 and 2** look different (a bank and a bakery) but have the same structure.
- **Example 3** shows that default and loss are not the same size. Collateral replaces part of what was lost.
- **Non-example 1** is the important trap. Assets fall, yet there is no loss, because the debt falls by the same amount.

The precise rule is therefore: **equity absorbs any fall in assets that is not matched by a fall in liabilities.**

---

### Faded Example

Lighthouse Bank's first three events are done for you.

| Step | Event | Cash | Loans | Property taken | Deposits | Equity |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Owners put in 8 | 8 | 0 | 0 | 0 | 8 |
| 2 | Customers deposit 72 | 80 | 0 | 0 | 72 | 8 |
| 3 | Bank lends 60 | 20 | 60 | 0 | 72 | 8 |
| 4 | A borrower repays 10 of principal plus a coupon of 1, in cash | ? | ? | ? | ? | ? |
| 5 | A borrower owing 15 defaults, and the bank takes collateral worth 9 | ? | ? | ? | ? | ? |

> [!question] Complete rows 4 and 5  
> Fill in each row, then check that assets equal liabilities plus equity.

> [!check]- Answer & Why  
> **Row 4:** cash 31, loans 50, property 0, deposits 72, equity 9. Check: $31 + 50 = 72 + 9 = 81$.
>
> Cash rises by 11. The loan falls by only 10, because that is the principal paid back. The extra 1 is a gain to the owners, so equity rises by 1.
>
> **Row 5:** cash 31, loans 35, property 9, deposits 72, equity 3. Check: $31 + 35 + 9 = 72 + 3 = 75$.
>
> The full 15 loan leaves the page and property worth 9 enters it. The net loss of 6 comes out of equity. Deposits stay at 72.

---

### Exit Check (Unassisted Production)

Answer each one without looking back.

> [!question] 1. Mechanism recall  
> In two or three sentences, explain why a loan default lowers equity and not deposits.

> [!check]- Answer & Why  
> The default destroys part of an asset the bank owns. The amount the bank owes depositors is fixed by a separate contract, which the default does not change. Since equity is assets minus liabilities, the whole net loss shows up in equity.
>
> A complete answer mentions both that the debt is **unchanged** and that equity is the **leftover**.

> [!question] 2. Discrimination  
> Which of these events change a bank's equity, and by how much?
>
> - (a) A customer deposits 30.
> - (b) A borrower repays 5 of principal.
> - (c) The bank pays depositors 2 of interest in cash (not previously recorded as owed).
> - (d) A borrower owing 8 defaults, and the bank takes collateral worth 8.

> [!check]- Answer & Why  
> **Only (c): equity falls by 2.**
>
> - (a) Cash and deposits both rise by 30.
> - (b) Cash rises by 5 and loans fall by 5.
> - (c) Cash falls by 2 and the amount owed in deposits is unchanged, so the owners bear it.
> - (d) A loan of 8 is replaced by property worth 8. There is a default but no loss on this balance sheet.

> [!question] 3. Novel transfer  
> A new ferry company's owners put in 40. It borrows 160 and spends 180 on boats. A storm then destroys an uninsured boat recorded at 50.
>
> Build the balance sheet before and after. What is the largest percentage fall in total assets that equity could have absorbed? What happened here?

> [!check]- Answer & Why  
> **Before:** cash $40 + 160 - 180 = 20$, boats 180, so $A = 200$. Liabilities are 160 and equity is 40.
>
> **Largest fall absorbed:** $40/200 = 20\%$.
>
> **After:** cash 20, boats 130, so $A = 150$. Liabilities are still 160, so $E = -10$.
>
> The loss of 50 was 25% of assets, more than the 20% cushion. Equity absorbs the first 40. The remaining 10 is a shortfall: the company owes more than it owns. The 20 of cash is not an extra cushion, because it is already counted in $A$.

> [!question] 4. Spiral link to debt contracts  
> A bank makes a home loan and also accepts a deposit. For each contract, name the lender, the borrower and the side of the bank's balance sheet. Which one can the home buyer's default shrink directly?

> [!check]- Answer & Why
>
> - **Home loan:** the bank is the lender, the home buyer is the borrower, and it is an **asset** of the bank.
> - **Deposit:** the customer is the lender, the bank is the borrower, and it is a **liability** of the bank.
>
> The home buyer's default shrinks the **loan** directly (net of any collateral taken). It does not shrink the deposit, because the depositor's contract is with the bank, not with the home buyer.

---

### Retention Anchors

**Primitives**

- **Assets:** what is owned, including what others owe you.
- **Liabilities:** what you owe others.
- **Equity:** the residual, $E = A - L$.
- **Identity:** $A = L + E$.

**Causal edges**

- Unmatched fall in assets → equity falls by the same amount.
- Matched fall in assets and liabilities → equity unchanged.
- One asset swapped for another of equal value → equity unchanged.
- Loss larger than equity → equity below zero → assets cannot cover what is owed.

**Refuted misconceptions**

- ~~Equity is emergency cash.~~ It is the result of a subtraction, not an object in a vault.
- ~~Deposits are the bank's own money.~~ The bank holds the cash but owes an equal amount.

## Counting Risk: Frequencies and Weighted Averages

## Counting Risk: Frequencies and Weighted Averages

### Advance Organizer

**Goal.** You will take a loan with an uncertain result, imagine it repeated 1,000 times, count what happens, and compute two things: the average result per case and an average that gives bigger loans more say.

**What you already have**

- A **percentage** is a share out of 100. A **percentage point** is the plain gap between two percentages, and a **basis point** is one hundredth of a percentage point.
- A **row rule** is a formula you write once and apply to every row of a table.

**When to use this procedure.** Use it when several results are possible, you can list them, and you can estimate how often each one happens.

> [!question] Entry Prediction  
> A lender makes 1,000 identical one-year loans of $100. Each borrower should repay $108. About 20 in 1,000 **default** (fail to pay as promised), and the lender then gets only $40 by selling the **collateral**.
>
> A colleague says: "The most likely result is $108, so the 1,000 loans will bring in $108,000." Where does this go wrong, and by how much?

> [!check]- Answer & Why  
> $108 *is* the most likely result for any one loan. But the lender owns all 1,000, including the roughly 20 that fail. Each failure brings in $68 less than promised ($108 − $40).
>
> The shortfall is $20 \times 68 = 1{,}360$ dollars, so the expected total is $106,640. The naive step drops a result because it is rare. Rare results still add money to, or remove it from, the total.

---

### Conceptual Why + Worked Example

#### Idea 1: probability as a frequency

A **probability** is how often something happens across many identical cases. "A 2% chance of default" means that out of 1,000 loans like this one, about 20 default.

$$
\text{probability} = \frac{\text{number of cases with that result}}{\text{total number of cases}} = \frac{20}{1{,}000} = 2\%
$$

The word "about" matters. One real batch of 1,000 might have 17 defaults or 24. The 20 is the long-run typical share. It also does not tell you *which* borrowers will fail.

#### Idea 2: expected value

The **expected value** is the average result per case when every case is counted as often as it happens.

**Worked Example A: what does one loan bring back on average?**

**Step 1. List every result.** A loan either repays or defaults.  
*Why:* the results must cover every case without overlapping, or some money is missed or counted twice.

**Step 2. Turn chances into counts out of 1,000.** 980 repay and 20 default.  
*Why:* whole borrowers are easier to picture than percentages. The counts must add to 1,000.

**Step 3. Apply the row rule:** row total = count × cash per loan.

| Result | Count | Cash per loan | Row total |
| --- | --- | --- | --- |
| Repays | 980 | $108 | $105,840 |
| Defaults | 20 | $40 | $800 |
| **All loans** | **1,000** |  | **$106,640** |

**Step 4. Divide the total by the number of loans.**

$$
\text{expected value} = \frac{106{,}640}{1{,}000} = 106.64 \text{ dollars}
$$

*Why:* this shares the whole pot equally across the loans, which tells you what each one is worth to the lender on average.

```mermaid
flowchart TD
    A["1,000 identical loans of $100"] --> B["980 repay: $108 each"]
    A --> C["20 default: $40 each"]
    B --> D["980 x 108 = $105,840"]
    C --> E["20 x 40 = $800"]
    D --> F["Total: $106,640"]
    E --> F
    F --> G["Divide by 1,000: $106.64 per loan"]
```

**Step 5. Sanity check.** The answer must lie between the worst result ($40) and the best ($108). It sits close to $108 because most loans repay.

**No single loan ever pays $106.64.** Each pays $108 or $40. The expected value is *not* the result you are most likely to see. It is the balance point of all the results across many cases.

#### The shortcut

You can split the division across the two rows:

$$
\frac{980 \times 108 + 20 \times 40}{1{,}000} = 0.98 \times 108 + 0.02 \times 40 = 106.64
$$

So in general, with probabilities $p$ and results $x$:

$$
\text{expected value} = p_1 x_1 + p_2 x_2 + \dots
$$

Multiply each result by its probability, then add.

#### Idea 3: weighted average

A **weighted average** lets some items count more than others. The **weight** is the measure of how much each one counts. Expected value is a weighted average in which the weights are frequencies. When loans differ in size, you can also use dollars as weights.

**Worked Example B: what share of the money is expected to default?**

A lender has two groups of loans.

| Group | Dollars lent (weight) | Default chance | Row rule: dollars × chance |
| --- | --- | --- | --- |
| Steady firms | $900,000 | 1\% | $9,000 |
| Shaky firms | $100,000 | 11\% | $11,000 |
| **Total** | **$1,000,000** |  | **$20,000** |

**Step 1. Choose the weight.** The question is about money, so weight by dollars.

**Step 2. Multiply each value by its weight.** This gives the dollars expected to default in each group.

**Step 3. Divide by the total weight.**

$$
\frac{20{,}000}{1{,}000{,}000} = 2\%
$$

**Step 4. Check against the simple average.** $(1\% + 11\%)/2 = 6\%$. That treats the small shaky group as if it were as large as the steady one. The weighted answer, 2%, recovers the true dollar total: $2\% \times 1{,}000{,}000 = 20{,}000$.

This 2% is the share that *defaults*, not the share *lost*, because collateral may bring some of it back.

---

### Faded Example

A lender makes 1,000 loans of $200. Three results are possible.

| Result | Count | Cash per loan | Row total |
| --- | --- | --- | --- |
| Repays with interest | 900 | $220 | $198,000 |
| Repays principal only | 60 | $200 | ? |
| Defaults | 40 | $80 | ? |

> [!question] Fill the missing steps
>
> 1. Complete the two row totals.
> 2. Find the expected cash back per loan.
> 3. Defaults rise from 40 to 60, and the 20 extra come from the top row. State the change in default probability in percentage points, in basis points and as a percentage change. Then find the new expected value.
> 4. Separately, the lender has $600,000 lent at 7\% interest and $200,000 at 11%. Find the size-weighted average interest rate.

> [!check]- Answer & Why
>
> 1. $60 \times 200 = 12{,}000$ and $40 \times 80 = 3{,}200$.
> 2. $(198{,}000 + 12{,}000 + 3{,}200)/1{,}000 = 213.20$ dollars. You divide by all 1,000 loans because each one had a chance of landing in any row.
> 3. The probability goes from 4% to 6%. That is **+2 percentage points**, or **+200 basis points**, or a **50% increase**. The new value is $(880 \times 220 + 60 \times 200 + 60 \times 80)/1{,}000 = 210.40$ dollars. As a check, 20 loans each lose $140, which is $2,800 in total or $2.80 per loan.
> 4. $(600{,}000 \times 7\% + 200{,}000 \times 11\%)/800{,}000 = 64{,}000/800{,}000 = 8\%$. The simple average of 9% gives the smaller loan too much say.

---

### Boundary Conditions & Failure Modes

#### 1. The same average can hide very different bad cases

Take two $100 loans.

| Loan | Defaults per 1,000 | Loss when it defaults | Expected loss |
| --- | --- | --- | --- |
| X | 10 | $10 | $0.10 |
| Y | 1 | $100 | $0.10 |

Y fails less often and has the same expected loss, yet it can wipe out the whole $100. Always read the outcome table, not only the average.

The same caution applies to **ratings**, which are grades of safety given by rating agencies, with **AAA** the highest. AAA means trouble was *judged* to be rare. It does not mean impossible, small when it happens, or unlikely to hit many investments together. The US Financial Crisis Inquiry Commission reported that 83% of the mortgage securities (investments built from many home loans) that Moody's rated AAA in 2006 were later downgraded, meaning their grade was lowered. A downgrade is not the same as a default, but it shows that the original judgement did not hold.

#### 2. One large case is not 1,000 small ones

Suppose the default chance is 2% and a default loses 60% of the amount lent. One $100,000 loan and 1,000 loans of $100 both have an expected loss of $1,200. The single loan loses either nothing or $60,000. The 1,000 loans will usually lose something near $1,200, **provided they do not tend to fail together**.

#### 3. Rare events can repeat

> [!question] Predict  
> A "1-in-100-year" loss struck last year. If one year's result has no effect on the next, what is the chance of such a loss this year?

> [!check]- Answer & Why  
> Still **1%**. "1-in-100-year" describes the chance in *each* year. It is not a timetable with a 99-year wait after each event. Last year's loss does not use anything up.

Picture 10,000 identical lenders over two years.

```mermaid
flowchart LR
    A["10,000 lenders"] --> B["Year 1 bad: 100"]
    A --> C["Year 1 fine: 9,900"]
    B --> D["Year 2 bad: 1"]
    B --> E["Year 2 fine: 99"]
    C --> F["Year 2 bad: 99"]
    C --> G["Year 2 fine: 9,801"]
```

Two bad years running happens to 1 lender in 10,000. That is rare *before anything has happened*. Once year 1 has been bad, the chance for year 2 is still 1 in 100.

Over 30 years, the chance of at least one bad year is $1 - 0.99^{30} \approx 26\%$.

#### 4. Years and borrowers are often linked

The counts above assume that one result does not change the odds of another. In a slump, many borrowers can lose income at once, so bad results bunch together. If a bad year raised the next year's chance to 20% (an illustrative figure), two bad years running would hit 20 lenders in 10,000 instead of 1.

#### 5. The counts are estimates

A probability taken from calm years can be far too low for hard years. A correct calculation with a wrong count gives a wrong answer.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1  
> A lender makes 1,000 loans of $500. Borrowers should repay $540. In 30 of 1,000 cases they default and the lender recovers $200.
>
> (a) What is the most likely cash back on one loan?  
> (b) What is the expected cash back?  
> (c) Separately, the lender has $2,000,000 lent at a 3\% default chance and $500,000 at a 13% default chance. What is the dollar-weighted default chance?

> [!check]- Answer & Why  
> (a) **$540**, because 970 of 1,000 loans pay it.
>
> (b) $(970 \times 540 + 30 \times 200)/1{,}000 = 529.80$ dollars. It is below $540 because the 30 failures are counted at what they actually pay.
>
> (c) $(60{,}000 + 65{,}000)/2{,}500{,}000 = 5\%$. The simple average, 8%, ignores that the safer group is four times as large.

> [!question] Transfer: the fee that usually wins  
> A firm collects a $2 fee for promising to pay $300 if a certain borrower defaults during the year. The chance of default is 1 in 100. The firm keeps the fee either way.
>
> (a) Find the most likely result and the expected result.  
> (b) The firm makes one such promise each year, to a new borrower with the same odds, and years do not affect each other. What is the chance of 20 years in a row with no payout?  
> (c) What fee would make the expected result zero?

> [!check]- Answer & Why  
> (a) The most likely result is a **$2 gain** (99 cases in 100). In the remaining case the result is $2 - 300 = -298$. The expected result is $0.99 \times 2 + 0.01 \times (-298) = -1$ dollar. The deal loses money on average even though it nearly always wins.
>
> (b) $0.99^{20} \approx 82\%$. A 20-year record of steady gains is what you would *usually* see from this losing deal, so the record alone cannot show that it is safe.
>
> (c) Let the fee be $f$. Set $f - 0.01 \times 300 = 0$, so $f = 3$ dollars. This covers the average payout only. It does not mean the firm can afford the $300 when it falls due.

---

### Retention Anchors

**Decision triggers**

- "There is a chance that..." → turn it into a count out of 1,000.
- Several possible results → build the table of count, result and row total.
- Items of different sizes → weight by size.

**Invariants**

- Counts add to the total number of cases, and probabilities add to 100%.
- A weighted average lies between the smallest and largest values.
- Weighted average × total weight = the actual total.

**Error traps**

- Treating the most likely result as the expected value.
- Taking a simple average of groups with different sizes.
- Reading "rare" or "AAA" as "cannot happen" or "cannot hurt much".
- Believing a rare event cannot strike twice in a row.
- Multiplying chances across cases that are linked, as if they were separate.

**One-line model:** picture 1,000 cases, count each result, total them, divide, and then look at the worst row.

## Chapter 0 Synthesis: Pretraining: The Money Toolkit

One story runs through the chapter. **A debt is a dated promise. A rate gives that promise a value today. The value sits on a balance sheet. A loss eats the equity.**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Debt contract<br/>who owes whom, how much, when"] --> B["Dated payments"]
    R["Interest rate<br/>moves measured in points or bp"] --> D["Compounding and discounting"]
    S["Powers and brackets<br/>small-change shortcut, then check the error"] -.-> D
    B --> D
    D --> V["Present value of the promise"]
    V --> BS["Balance sheet<br/>Equity = Assets - Liabilities"]
    A --> K["Promise may be broken"]
    K --> C["Count the cases<br/>weighted average and worst row"]
    C --> L["Possible losses"]
    L --> BS
    BS --> Q{"Is loss larger than equity?"}
    Q -->|Yes| N["Assets cannot cover what is owed"]
    Q -->|No| O["Cushion survives"]
    O --> H{"Is there enough cash, on time?"}
    H -->|No| F["Cash shortage<br/>forced sales can add losses"]
    H -->|Yes| P["Payments are met"]
    W["Row-by-row rules<br/>end of one period starts the next"] -.-> BS
    W -.-> H
    F --> L
```

Solid arrows show how one thing leads to another. Dotted arrows show a tool you use to work it out.

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | Failure mode |
| --- | --- | --- | --- |
| **A:** percentage points **B:** percentage change | You want the gap between two rates | You want the size of the move compared with where it started | Calling 4% → 6% "a 2% rise" |
| **A:** compounding **B:** discounting | You move money forward in time | You bring a future payment back to today | Multiplying by $(1+r)^n$ when you should divide |
| **A:** exact power **B:** shortcut $1+nx$ | $x$ or $n$ is large, or the money at stake is big | You need a quick estimate and have checked the error | Trusting the shortcut over many years |
| **A:** weighted average **B:** worst row | You ask what happens on average across many cases | You ask whether you can survive a bad case | Treating a small average loss as a small possible loss |
| **A:** equity **B:** cash | You ask whether assets exceed what is owed | You ask whether you can pay today | Assuming positive equity means the bills get paid |
| **A:** fall in value **B:** default | A promise is worth less today | A promised payment is actually broken | Saying a borrower defaulted because rates rose |
| **A:** collateral **B:** repayment | Describing what the lender may seize | Describing money actually returned | Assuming collateral always covers the whole debt |

### Interleaved Practice Set

Try each one on paper before opening the answer.

> [!question] 1. The promise that stayed the same  
> A small bank holds $750,000 in cash and one government promise to pay it $10,000,000 in exactly two years. It owes depositors $9,700,000. The yearly rate used to value the promise rises from 4% to 6%. Treat the deposit amount as unchanged.
>
> a) How big is the rate move in basis points, and as a percentage of the old rate?  
> b) What is the bank's equity before and after?  
> c) Has the government defaulted?

> [!check]- Answer & Why  
> **a)** $6 - 4 = 2$ points $= 200$ bp. Relative to the old rate, $2/4 = 50\%$.
>
> **b)** Divide the future payment by the growth over two years.
>
|  | At 4% | At 6% |
| --- | --- | --- |
| Value of the promise | $9,245,562 | $8,899,964 |
| Cash | $750,000 | $750,000 |
| Total assets | $9,995,562 | $9,649,964 |
| Deposits owed | $9,700,000 | $9,700,000 |
| **Equity** | **$295,562** | **−$50,036** |
>
> The promise lost $345,598, about 3.7% of its value. That is more than the whole cushion.
>
> **c)** No. It still owes $10,000,000 on the same date. Only the value **today** fell.
>
> **Why it matters:** a promise can be kept in full and its holder can still be in trouble.

> [!question] 2. The quick estimate  
> A company borrows $5,000,000 and pays nothing until the end. The debt grows at 425 basis points a year, compounded. A colleague estimates the amount owed as $P(1+nr)$.
>
> How far off is the colleague after 2 years? After 20 years?

> [!check]- Answer & Why  
> First convert: 425 bp $= 4.25\% = 0.0425$.
>
| Years | Exact: $P(1+r)^n$ | Shortcut: $P(1+nr)$ | Amount missed |
| --- | --- | --- | --- |
| 2 | $5,434,031 | $5,425,000 | $9,031 |
| 20 | $11,494,532 | $9,250,000 | $2,244,532 |
>
> **Why:** the shortcut leaves out interest earned on earlier interest. Over 2 years that piece is small, though $9,031 is still real money. Over 20 years it is more than $2 million.

> [!question] 3. The comfortable average  
> A lender has $10,000,000 of loans and $400,000 of equity. Out of 1,000 possible years, it expects these losses after any recoveries:
>
| Years out of 1,000 | Share of loans lost |
| --- | --- |
| 900 | 1% |
| 90 | 4% |
| 10 | 12% |
>
> A manager says: "Our average loss is far below our equity, so we are safe." Test the claim. Ignore interest income.

> [!check]- Answer & Why  
> **Weighted average:**
>
> $$
> \frac{900(1\%) + 90(4\%) + 10(12\%)}{1000} = 1.38\%
> $$
>
> That is $138,000, well below $400,000.
>
> **Worst row:** 12% of $10,000,000 is $1,200,000. Equity becomes $400{,}000 - 1{,}200{,}000 = -800{,}000$.
>
> **Verdict:** the average is correct, but the conclusion is wrong. The loss exceeds the cushion in 10 years out of 1,000. "Rare" tells you how often, not how badly.
>
> Also note that 1.38% is not the most likely result, which is 1%.

### Novel Transfer Challenge

> [!question] The fishing co-op's guarantee  
> A fishing cooperative has this balance sheet:
>
| Assets |  | Liabilities and equity |  |
| --- | --- | --- | --- |
| Cash | $200,000 | Liabilities | $700,000 |
| Buildings and equipment | $800,000 | Equity | $300,000 |
>
> It has also promised a lender: "Each year, if losses on your boat loans exceed $100,000, we pay the part above that." The promise appears on the balance sheet only when a payment falls due.
>
> - **Year 1:** loan losses are $60,000.
> - **Year 2:** loan losses are $250,000. The lender is now nervous and also demands $120,000 of cash as collateral. The co-op still owns this cash but cannot spend it.
> - To raise any missing cash, the co-op must sell equipment at 20% below its recorded value.
>
> a) Write the rule for the yearly payment.  
> b) After Year 2's demands, is the co-op short of equity, short of cash, or both?  
> c) What is its equity after the forced sale?  
> d) The manager had said: "A bad year has a 5% chance, so two in a row is only 0.25%." What is wrong with this?

> [!check]- Answer & Why  
> **a)** The switch is "only the part above":
>
> $$
> \text{payment} = \text{MAX}(\text{loss} - 100{,}000,\ 0)
> $$
>
> Year 1 pays $0. Year 2 pays $150,000.
>
> **b) Short of cash, not equity.**
>
| Year 2 step | Spendable cash | Equity |
| --- | --- | --- |
| Start (carried from Year 1) | $200,000 | $300,000 |
| Pay the guarantee | $50,000 | $150,000 |
| Post $120,000 collateral | **−$70,000** | $150,000 |
>
> The payment is a loss. The collateral is one asset changed into another, so equity does not move. It still uses up cash.
>
> **c)** To raise $70,000 at 80\% of recorded value, the co-op must sell equipment recorded at $70{,}000 / 0.80 = 87{,}500$. The extra loss is $17,500, so equity falls to **$132,500**.
>
> Check: collateral $120,000 + equipment $712,500 − liabilities $700,000 = $132,500.
>
> **d)** Multiplying assumes the two years are unrelated. The same storms, fish stocks or prices may hit year after year, and hit many boats at once. If the years are linked, the chance of two bad ones in a row can be much higher than 0.25%.
>
> **The chapter in one case:** read the promise, write the rule, carry each row forward, then check equity **and** cash.


# Three Wrecks Before Any Jargon

## The Bank That Bought Safe Bonds

## The Bank That Bought Safe Bonds

### Advance Organizer

This chapter shows three financial wrecks before building the formal tools. This first one is about **a change in interest rates** hurting a lender whose borrowers never miss a payment. The next wreck follows a lending boom that turns.

You need three earlier ideas:

- **Present value** is what a future payment is worth today: divide it by the growth that money could earn while you wait.
- **A debt contract** says who owes whom: the borrower owes principal (the amount borrowed), usually with coupons (regular interest payments), by set dates, the last of which is maturity.
- **A balance sheet** always satisfies assets = liabilities + equity, where equity is what is left for the owners and is the cushion that absorbs losses.

Two words for this story: a **bond** is a debt contract that its owner can sell to someone else before maturity, and a **deposit** is money a customer leaves at a bank, which the bank owes back, often on demand. A deposit is therefore the bank's liability.

> [!question] Entry Prediction  
> A bank puts most of its depositors' money into government bonds. Assume the government will certainly pay every coupon and all the principal. Can these bonds help destroy the bank? Choose **yes** or **no**, and write one sentence saying how or why not.

> [!check]- Answer & Why  
> **Yes.** "The borrower will pay" answers what you receive if you *wait*. It does not answer what someone will pay you *today*. If the bank has to sell before maturity, and buyers now offer less than the bank paid, the bank takes a real loss. The rest of this unit traces how that loss can become fatal.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: One bond, one surprise

You pay $100 for a bond. In one year it pays back $100 of principal plus a $2 coupon.

Right after you buy it, interest rates jump. New one-year bonds now pay 5%. A large, fast, unexpected move like this is an **interest-rate shock**. Here the rate rose by 3 percentage points, or 300 basis points.

You want to sell your old bond. What will a buyer pay? The buyer can earn 5% elsewhere, so your $102 is worth its present value at 5%:

$$
\frac{102}{1.05} = 97.14
$$

No one gains by paying you $100. Your bond now has two different values:

| Name | Question it answers | Our bond |
| --- | --- | --- |
| **Repayment value** | What principal does the borrower hand back at maturity? | $100 |
| **Market value** | What will a buyer pay for the bond today? | $97.14 |

The borrower's promise has not changed. What has changed is what else a buyer could do with the money.

#### Step 2: Put the bonds inside a bank

Cedar Bank is invented. It has $10 million of cash and $90 million (principal) of 2% government bonds with eight years left. It owes depositors $90 million, so its equity is $10 million.

After the shock, buyers offer only **$80 per $100** of principal for these bonds. That is a much bigger mark-down than in the one-year example. Take $80 as a quoted market price; calculating it for a many-year bond comes later.

<!-- tapestry-visual:start id=ch01.it01.v1 -->
![Cutaway bank with old 2% bonds tagged at 80 dollars beside a new 5% bond tagged at 100 dollars, depositors queuing at the door, and a thin cracked floor labeled equity under the building.](Attachments/ch01_it01_v1.jpg)
*One bank, three pressures: cheaper old bonds, people wanting cash, and a thin cushion underneath.*
<!-- tapestry-visual:end id=ch01.it01.v1 -->

In the picture, compare the **old 2% bonds** with the **new 5% bond**, then look at the **depositor queue** and the **thin equity floor**. The floor is only an analogy. Equity is not a pile of money or a physical object. It is the subtraction *assets minus liabilities*, so it shrinks whenever assets lose value and debts do not.

#### Step 3: Two views of the same bank

Banks may be allowed to keep bonds they intend to hold until maturity recorded at about what they paid. The **books** then look unchanged even though the market price has fallen.

| $ millions | On the books | At market value |
| --- | --- | --- |
| Cash | 10 | 10 |
| Bonds | 90 | $90 \times 0.80 = 72$ |
| **Total assets** | **100** | **82** |
| Deposits owed | 90 | 90 |
| **Equity** | **10** | **−8** |

The $18 million gap is a **paper loss**: a fall in market value on something not yet sold. Deposits do not fall with it. Cedar still owes $90 million.

#### Step 4: Worked example, round by round

**Round 1: ordinary withdrawals.** Customers need $20 million to pay their own bills.

1. Cedar pays the first $10 million from cash, because cash can be handed over without selling anything.
2. It still needs $10 million, and it cannot wait eight years. It must sell bonds. A sale made because cash is needed *now*, even at a poor price, is a **forced sale**.
3. To find the principal to sell, $S$, solve $0.80S = 10$, giving $S = 12.5$.
4. Cedar gives up bonds recorded at $12.5 million and receives $10 million. The $2.5 million difference is now a loss on the books, so equity falls to $7.5 million.

**Round 2: the news gets out.** Depositors hear that Cedar sold at a loss. They wonder how many more losses are sitting in the vault, and they all ask for their money. When many depositors rush to withdraw because they fear the bank cannot pay everyone, that is a **bank run**.

1. Cedar owes $70 million and has no cash left.
2. It sells all $77.5 million of remaining bonds and receives $77.5 \times 0.80 = 62$.
3. The loss on this sale is $15.5 million, more than the $7.5 million cushion.
4. Cedar is $8 million short. It fails.

| $ millions | Start | After round 1 | After round 2 |
| --- | --- | --- | --- |
| Cash | 10 | 0 | 62 |
| Bonds (principal) | 90 | 77.5 | 0 |
| Deposits owed | 90 | 70 | 70 |
| Equity | 10 | 7.5 | **−8** |

Notice the last number. The total loss is $2.5 + 15.5 = 18$, exactly the paper loss that existed before anyone withdrew. In this model the sales did not *invent* the loss. They turned it into a loss Cedar could no longer wait out.

#### Step 5: The chain

```mermaid
flowchart TD
    A["Interest-rate shock"] --> B["Old bonds: market value falls below repayment value"]
    B --> C{"Withdrawals bigger than cash?"}
    C -- "No" --> D["Paper loss only, for now"]
    C -- "Yes" --> E["Forced sale"]
    E --> F["Loss hits the books and equity shrinks"]
    F --> G["News of the loss"]
    G --> H["Bank run"]
    H --> I{"Can cash and bond sales pay everyone?"}
    I -- "No" --> J["Bank fails"]
    I -- "Yes" --> K["Depositors paid, cushion smaller"]
```

#### Step 6: The general rule

Let $C$ be cash, $F$ the principal of the bonds, $q$ the market price per $1 of principal, $D$ deposits, and $W$ the amount withdrawn.

$$
\text{book equity} = C + F - D \qquad \text{market equity} = C + qF - D
$$

If $W \le C$, no sale is needed. If $W > C$, the bank must sell principal $S$, and takes a loss:

$$
S = \frac{W - C}{q} \qquad \text{loss} = (1-q)S
$$

The most the bank can raise is $C + qF$. So **if every depositor runs** and $D > C + qF$, someone cannot be paid. That is the same statement as *market equity is below zero*.

This rule assumes bonds were bought at their principal amount, the price stays at $q$ however much is sold, and no one else lends to or rescues the bank.

> [!question] Faded Example: Birch Bank  
> Birch has cash 15, bonds 105 (principal) and deposits 108, all in $ millions. The market price is $q = 0.90$. Depositors withdraw 33, and later everyone else runs.
>
> 1. Book equity is 12. Market equity is ____.
> 2. In the first withdrawal, Birch must sell principal of ____, losing ____.
> 3. In the run, the remaining bonds raise ____ against deposits of ____. Does Birch pay everyone?

> [!check]- Answer & Why
>
> 1. $15 + 0.90 \times 105 - 108 = 1.5$. It is positive, but barely.
> 2. Cash covers 15, so 18 must come from bonds: $S = 18/0.90 = 20$, and the loss is 2.
> 3. The remaining 85 of bonds raises $0.90 \times 85 = 76.5$ against deposits of $108 - 33 = 75$. **Everyone is paid**, with 1.5 left over.
>
> Birch and Cedar both face a shock, a forced sale and a run. The difference is that Birch's cushion is bigger than its *whole* paper loss. It survives only if the price holds at 0.90.

### First-Principles Mechanism & Misconceptions

#### Why the run feeds itself

Suppose you have $100 at a bank. You think there is a 1 in 10 chance that others will run, and that if you stay during a run you will recover only $60. Assume you can withdraw in time at no cost.

| Your choice | Expected amount you get |
| --- | --- |
| Withdraw now | $100 |
| Stay | $0.9 \times 100 + 0.1 \times 60 = 96$ |

Withdrawing wins even though you think a run is unlikely. Every other depositor can reason the same way, so fear of a run can produce one.

This weakens when deposits are **insured**, meaning a public agency guarantees repayment up to a limit. A fully insured depositor who trusts the guarantee gets $100 either way and has much less reason to rush.

#### Misconception 1: "A bond that will not default cannot cause a loss."

**Predict.** A bond carries the top safety grade, often written AAA, meaning a rating firm judges the borrower very unlikely to default (fail to pay as promised). Is its holder safe from a large loss?

**Refute.** No. Cedar's borrower never defaulted, yet Cedar lost $18 million of market value. The grade addresses whether the borrower will pay. It does not promise what a buyer will pay before maturity. It also does not rule out a rare but severe bad outcome, often called **tail risk**, arriving by another route, such as a rate shock followed by a run.

**Repair.** Ask two separate questions: *Will it repay?* and *What would it sell for if I needed cash today?*

#### Misconception 2: "Paper losses are harmless, because the bonds repay in full eventually."

**Predict.** If Cedar never sells, has it lost nothing?

**Refute.** Waiting has a cost. Each $100 of old bonds pays $2 a year, while $100 in new bonds would pay $5. Over eight years that is $3 \times 8 = 24$ dollars of coupons given up. And "eventually" helps only if the bank can last that long, which depends partly on depositors choosing to stay.

**Repair.** A paper loss is a real fall in what the asset is worth today. Patience can recover the principal, but patience has a price and may not be available.

#### Misconception 3: "Cedar only had a cash problem. Underneath, it was fine."

**Predict.** Would more time to find cash, with nothing else changed, have meant Cedar was sound?

**Refute.** Its market equity was already −8. Its assets were worth less than its debts before the first withdrawal. Time could help only through things outside this example, such as a fall in rates, new money from owners or a rescue.

**Repair.** Running out of cash and having too little value are different measurements, but a run connects them: raising cash by selling cheaper assets eats the cushion, and a shrinking cushion makes more people want cash. Even Birch, with positive market equity, would fail if hurried selling pushed the price below $75/85 \approx 0.882$.

### Contrasting Cases

Each variation changes something important about Cedar. Amounts are in $ millions.

| Case | What differs | Forced sale? | Outcome |
| --- | --- | --- | --- |
| Cedar | Shock, thin cushion, withdrawals and run | Yes | Fails, 8 short |
| Patient Bank | Only 6 is withdrawn | No, cash covers it | Still open. Books show equity 10, market value shows −8 |
| Thick-Cushion Bank | Deposits 70, equity 30, everyone runs | Yes | Raises 82, pays 70, keeps 12 |
| **Non-example:** no shock | Price stays 1.00, everyone runs | Yes | Raises 100, pays 90, keeps 10. No rate-shock loss |

A bank that loses money because a borrower stops paying is also a **non-example**: that loss comes from default, not from a rate shock.

#### The real case behind the model

Silicon Valley Bank (SVB), a US bank, failed in March 2023. These points follow the public record, including the Federal Reserve's April 2023 review:

- SVB had put much of a rapid inflow of deposits into government and government-agency-backed bonds paying fixed, low rates. US interest rates then rose by more than 4 percentage points in about a year.
- On 8 March it announced that it had sold about $21 billion of securities at an after-tax loss of about $1.8 billion, and that it sought new money from investors.
- On 9 March depositors tried to withdraw about $42 billion. Regulators closed the bank on 10 March.
- More than nine-tenths of its deposits were above the insurance limit at the end of 2022. On 12 March US authorities announced that all depositors would nevertheless be protected.

Cedar is a simplification. SVB also had loans, different accounting groups of bonds, customers concentrated in one industry and serious management weaknesses.

### Exit Check (Unassisted Production)

Write your answers before opening any of them.

> [!question] 1. Mechanism recall  
> Without looking back, explain how a bank can fail when none of its bonds misses a payment.

> [!check]- Answer & Why  
> Rates jump → old low-coupon bonds sell for less than their repayment value → withdrawals exceed cash → the bank makes a forced sale and books a loss → news triggers a run → more bonds must be sold → the money raised cannot cover deposits. The key link is that deposits are still owed in full while the assets now sell for less.

> [!question] 2. Discrimination  
> Which is a forced sale, and which is a bank run?  
> (a) A bank chooses to sell some bonds to buy others, with plenty of cash on hand.  
> (b) A bank sells bonds because today's withdrawals exceed its cash.  
> (c) Many customers withdraw on payday to pay rent.  
> (d) Customers rush to withdraw because they fear others will empty the bank first.

> [!check]- Answer & Why  
> **(b)** is the forced sale: the bank cannot postpone it. **(d)** is the run: fear about other withdrawals drives it. In (a) the bank could have waited, even if it sells at a loss. In (c) the withdrawals are large but come from ordinary needs, not from fear about the bank.

> [!question] 3. Transfer: new numbers  
> Harbor Bank has cash 8, bonds 120 (principal) and deposits 112. The market price is 0.85. Depositors withdraw 25, then everyone else runs. Find book equity and market equity at the start, the loss in the first sale, and the final shortfall. After the first withdrawal, what minimum price would let Harbor pay everyone?

> [!check]- Answer & Why
>
> - Book equity is $8 + 120 - 112 = 16$. Market equity is $8 + 102 - 112 = -2$.
> - The first sale needs 17 in cash: $S = 17/0.85 = 20$, a loss of 3.
> - Then 100 of bonds faces 87 of deposits. The bonds raise 85, so Harbor is **2 short**.
> - It needs $100q \ge 87$, so $q \ge 0.87$.
>
> A healthy-looking book equity of 16 did not protect Harbor, because the paper loss was 18.

> [!question] 4. Transfer: a new setting  
> A scholarship fund holds government bonds that mature in ten years. It owes nothing until then, and no one can demand money early. Rates jump. Does it have a paper loss? Should you expect a forced sale or a run?

> [!check]- Answer & Why  
> It **does** have a paper loss, since buyers will pay less for its old bonds today, and it earns less than newer bonds pay. You should **not** expect a forced sale or a run from this setup, because nobody can require cash before the bonds repay. The same bonds are far more dangerous when funded by money that can leave at any moment.

> [!question] 5. Spiral link: present value and the equity cushion  
> A bank's only asset is $1,000 (principal) of bonds that each year pay a 3\% coupon and have one year left. It owes $960. The rate on new one-year bonds jumps to 8%. What is its equity on the books and at market value?

> [!check]- Answer & Why  
> Book equity is $1000 - 960 = 40$. The bonds pay 1,030 in one year, so their market value is $1030/1.08 = 953.70$. Market equity is $953.70 - 960 = -6.30$. Present value sets the new asset value, and the balance sheet passes the whole fall to equity because the debt is unchanged.

### Retention Anchors

**Primitives**

- **Interest-rate shock:** a large, fast, unexpected change in rates.
- **Repayment value and market value:** what the borrower repays at maturity, and what a buyer pays today.
- **Forced sale:** selling because cash is needed now.
- **Bank run:** a rush to withdraw driven by fear that the bank cannot pay everyone.

**Causal edges**

- Rates jump → old low-coupon bonds lose market value.
- Withdrawals exceed cash → forced sale → paper loss hits the books.
- News of the loss → run → more forced sales.
- Paper loss bigger than the cushion, plus a full run → the bank cannot pay from its own assets.

**Refuted**

- "No default means no loss." The price can fall while the promise holds.
- "Paper losses are harmless." Waiting costs income and may be impossible.
- "It was only a cash problem." In a panic, shortage of cash and loss of value can feed each other.

## The Boom That Turned: A Credit Cycle Inverts

## The Boom That Turned: A Credit Cycle Inverts

### Advance Organizer

This is the second of three wrecks. In the first, a bank held safe bonds, an interest-rate shock cut their market value, and a run forced it to sell. Here the fragile party is a **borrower** who must keep getting new loans, and the trigger is lenders changing their minds.

The problem this unit solves: **how can a loan look fine for years and then fail all at once?**

Three refreshers:

- **Debt contract:** a borrower owes a lender stated amounts at stated times.
- **Equity cushion:** equity is assets minus liabilities, the loss you can absorb before you owe more than you own.
- **Safe-bond bank:** something can be worth enough if held patiently and still fail you if you must sell today.

> [!question] Entry Prediction  
> In 2004 Dana buys a $200,000 house with $10,000 of her own money and a $190,000 **mortgage** (a loan with the house as collateral). She pays **interest only**, so the $190,000 owed never shrinks. The rate is a low 4% for two years, then jumps. Dana can spare $10,000 a year.
>
> 1. What must happen in 2006 for Dana to keep the house?
> 2. Could she default in 2008 with the same income and no earlier missed payment?

> [!check]- Answer & Why
>
> 1. She needs a **new loan** that repays the old one before the higher rate bites. Her budget cannot carry the jumped rate.
> 2. Yes. Her survival depends on a future lender saying yes. That decision can change even though Dana has not.

---

### Intuition to Formalism (Concreteness Fading)

#### The concrete scene

Dana's starter interest is $0.04 \times 190{,}000 = \$7{,}600$ a year, which fits her $10,000.

After two years the contract sets a new rate equal to the **short-term rate plus 6 percentage points**. Even with the 2004 short-term rate of 1%, that is 7%, or $13,300 a year. The loan never worked on its own.

It works only through **refinancing**: taking a new loan to repay an old one, before the old one comes due or turns unaffordable.

<!-- tapestry-visual:start id=ch01.it02.v1 -->
![A borrower on a sinking stepping stone waits while a lender on the riverbank holds the next stone.](Attachments/ch01_it02_v1.jpg)
*Each stone holds only for a while; someone else controls the next one.*
<!-- tapestry-visual:end id=ch01.it02.v1 -->

In the picture, the sinking stone is the **current low-rate loan**, the next stone is **refinancing**, and the water is the **unaffordable higher rate**. The analogy breaks in one place: real stones do not get scarcer when other people fall in, but loans can.

#### Two kinds of interest rate

A **short-term rate** is the yearly rate on borrowing repaid soon, such as in a few months. A **long-term rate** is the yearly rate on borrowing repaid far off, such as in ten years.

Usually the long-term rate is higher, because lenders want extra for tying money up. When the short-term rate is **above** the long-term rate, that is a **rate inversion**.

The **central bank** (in the US, the Federal Reserve) strongly steers very short-term rates. It raised its target from 1% in mid-2004 to 5.25% in mid-2006, a rise of 425 basis points. Long-term rates moved much less, and by late 2006 the short rate sat above the long rate.

#### The representational picture: a stylized 2004–2009

The rates below are rounded approximations of US history. The house values and lending limits are invented for Dana.

A **lending standard** is a condition you must meet to get a loan. One example is the largest loan a lender allows, as a percentage of the house's value.

| Year | Short rate | Long rate | Dana's house | Max loan | What happens |
| --- | --- | --- | --- | --- | --- |
| 2004 | 1.00% | 4.6% | $200,000 | 95% | Buys |
| 2006 | 5.25% | 4.8% | $230,000 | 95% | Refinances |
| 2008 | 2.00% | 3.7% | $195,000 | 80% | Refused |
| 2009 | near 0% | 3.3% | $170,000 | 80% | Forced sales spread |

The long and short rates here are base rates for very safe borrowing. Households pay more on top.

#### Worked example: the same test, two answers

**2006, step 1: can Dana stay on the old loan?** The new rate is $5.25 + 6 = 11.25\%$, so interest is $21,375. This exceeds $10,000. *Why it matters:* she must refinance.

**Step 2: is the house enough collateral?** The limit is $0.95 \times 230{,}000 = \$218{,}500$, which covers $190,000. *Why it matters:* the lender will advance enough to repay the old loan.

**Step 3: can she pay the new loan at first?** A new two-year starter rate of 5% costs $9,500. It fits. Dana refinances. *Why it matters:* no default is recorded, so the old loan looks like a success.

**2008, step 1: the second starter period ends.** The new rate is $2 + 6 = 8\%$, or $15,200. She must refinance again.

**Step 2: collateral.** The limit is $0.80 \times 195{,}000 = \$156{,}000$. She owes $190,000 and is $34,000 short. *Why it matters:* without that cash, no new loan repays the old one.

**Step 3: forced sale.** Dana cannot pay, so she defaults. A rushed sale fetches $175,000. The lender is $15,000 short, and Dana loses the house and her down payment.

Notice that just before the sale, her house ($195,000) was worth more than her debt ($190,000). She **could not pay now**. After the forced sale she also **owed more than she had**. In a panic, the first problem can turn into the second.

#### The abstract rules

Let $m$ be the maximum loan fraction, $V$ the house value, $B$ the balance owed, $r$ the new rate and $A$ the amount the borrower can pay per year. Refinancing needs **both**:

$$
m \times V \ge B \qquad \text{and} \qquad r \times B \le A
$$

For rates, define the gap $g$:

$$
g = r_{\text{long}} - r_{\text{short}}, \qquad g < 0 \text{ means inverted}
$$

In the table, $g$ goes from $+360$ basis points (2004) to $-45$ (2006) to $+170$ (2008).

#### Faded example

> [!question] Finish Lee's test  
> Lee owes $270,000, interest only, and can pay $15,000 a year. Lee's starter rate is ending, and the old loan would jump to 9%. A new loan would charge 5%, with a limit of 90% of house value.
>
> **Given:** staying costs $0.09 \times 270{,}000 = \$24{,}300$, so Lee must refinance.
>
> **You complete:** can Lee refinance if the house is worth $310,000? If it is worth $280,000?

> [!check]- Answer & Why  
> Payment test: $0.05 \times 270{,}000 = \$13{,}500 \le 15{,}000$. It passes in both cases.
>
> At $310,000 the limit is $279,000, which covers $270,000. Lee refinances.
>
> At $280,000 the limit is $252,000. Lee is $18,000 short and is refused unless she has that cash. The house is still worth more than the debt, but the test uses $mV$, not $V$.

---

### First-Principles Mechanism & Misconceptions

#### Why can short rates sit above long rates?

A ten-year lender can compare one long loan with a string of short ones. So, as a simplified rule, the long rate is about the **average of expected short rates, plus an extra for waiting**.

Suppose the short rates expected over five years are 5.25%, 4.25%, 3.25%, 3.25% and 3.25%. Their average is 3.85%. Add 0.50 points for waiting and the long rate is 4.35%, below today's 5.25%. Inversion often means lenders expect short rates to **fall later**, frequently because they expect a weaker economy.

It can also squeeze lenders. One that borrows at 5.25% short and lends at 4.8% long loses 45 cents per $100 per year on that loan. Real banks often pay depositors less than the central bank's rate and charge borrowers more than the base long rate, so the squeeze is usually milder than this.

#### The loop

```mermaid
flowchart TD
    A["Short-term rates rise"] --> B["Higher payments after starter period"]
    A --> C["Some lenders earn less on new loans"]
    B --> D["Borrowers must refinance"]
    C --> E["Lenders tighten standards"]
    D --> F["Refinancing refused"]
    E --> F
    F --> G["Defaults and forced sales"]
    G --> H["House prices fall"]
    G --> I["Lenders take losses"]
    H --> F
    H --> E
    I --> E
```

The **lending-standard swing** is the movement from loose conditions to tight ones and back. In the boom, rising prices let struggling borrowers refinance, so few defaulted. Lenders read that as safety and loosened further. In the turn, the same links ran in reverse.

#### Misconception 1: "Tighter lending only responds to defaults"

> [!question] Predict  
> Dana's house stays at $200,000. She has missed nothing and owes $190,000. The only change is that the loan limit drops from 95% to 80%. What happens when she needs to refinance?

> [!check]- Answer & Why  
> **Refute:** the limit falls from $190,000 to $160,000. She is $30,000 short. If she cannot find it and cannot afford the higher rate, she defaults. The tightening came first and **caused** the default.
>
> **Repair:** tightening is both effect and cause. In US history, missed payments were already rising in 2006–2007, and lenders tightened in response. That tightening then produced more defaults.

The two forces also compound. Using Dana's 2006 and 2008 figures:

| What changes from 2006 | Loan limit | Shortfall on $190,000 |
| --- | --- | --- |
| Only the price falls | $185,250 | $4,750 |
| Only the standard tightens | $184,000 | $6,000 |
| Both | $156,000 | $34,000 |

#### Misconception 2: "An inversion is a countdown timer"

> [!question] Predict  
> Rates invert today. Can you name the month the crash will begin?

> [!check]- Answer & Why  
> **Refute:** no. The 2006 inversion came more than a year before the recession (a broad fall in economic activity) that began in December 2007. The inversion that started in 2022 lasted about two years, and no US recession had been declared by the time it ended in 2024.
>
> **Repair:** an inversion is a **warning about conditions and expectations**. It contains no date, and the expectations behind it can be wrong. Dana broke in 2008, after the inversion had already ended. What mattered to her was when **her** loan needed renewing and what lenders would offer then.

---

### Contrasting Cases

|  | Dana | A small factory owner | Sam (non-example) |
| --- | --- | --- | --- |
| Borrowing | Two-year starter mortgage | One-year loan, renewed each year, for machines that pay off over ten | 30-year mortgage, rate fixed, payment affordable |
| Needs a new loan soon? | Yes | Yes | No |
| Lenders pull back | Refinance refused | Renewal refused, although the factory may be profitable | No immediate effect |
| House or asset value falls | Collateral test fails | Harder to renew | Equity shrinks, but payments continue |

Sam can owe more than the house is worth and still not default, as long as he keeps paying and need not sell. Lower value alone does not set a deadline. Sam could still default if, for example, he lost his income.

| Short rate, then long rate | Inversion? | Reason |
| --- | --- | --- |
| 2% then 5% | No | Long is above short |
| 6% then 7% | No | Both are high, but long is above short |
| 3% then 2.5% | Yes | Short is above long, although both are low |

---

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> Explain, in a causal chain, how a borrower who has always paid on time can end up in default.

> [!check]- Answer & Why  
> The loan is affordable only for a while, so the borrower must refinance. Lenders tighten, or the collateral falls in value, or both. The new loan is too small or too costly to replace the old one. The higher payment cannot be met, and default follows. Past punctuality does not supply the missing cash.

> [!question] 2. Discrimination  
> Which of these is a rate inversion, and which is a lending-standard swing?
>
> (a) The short rate rises from 2% to 4% while the long rate is 5%.  
> (b) Lenders that accepted a 5% down payment now require 25%.  
> (c) The short rate is 4.5% and the long rate is 4%.

> [!check]- Answer & Why  
> (a) Neither. Short rates rose but remain below long rates.  
> (b) A lending-standard swing toward tight. It concerns the conditions for getting a loan.  
> (c) An inversion, with $g = -50$ basis points. It says nothing by itself about any one lender's conditions.

> [!question] 3. Novel transfer  
> A company owns a warehouse worth $11 million and $0.5 million in cash. It owes $8 million, due in six months. It expected to refinance, but lenders now offer at most 50\% of the warehouse's value. A rushed sale would fetch $7 million. What happens?

> [!check]- Answer & Why  
> Today, assets are $11.5 million and liabilities $8 million, so equity is $3.5 million.
>
> The new loan limit is $5.5 million. With cash, the company can raise $6 million and is $2 million short.
>
> A rushed sale plus cash gives $7.5 million, still $0.5 million short, so the lender is not fully repaid and equity is gone. A positive cushion on paper did not protect a company that had to find the money by a fixed date. It might escape with more time, a patient buyer or a new owner adding money.

> [!question] 4. Spiral link  
> Compare Dana with the bank that bought safe bonds. What plays the role of the depositors' run? In each debt contract, who can demand what, and when?

> [!check]- Answer & Why  
> The bank owes depositors, who can ask for their money at once. Dana owes her mortgage lender payments on set dates, with a much higher payment after the starter period.
>
> The run corresponds to **new lenders refusing to lend**: money that the borrower was counting on disappears. In both cases a deadline forces a sale at a poor time. The difference is that Dana's old lender cannot simply demand everything early in this story. Her deadline comes from the rate jump written into her contract.

---

### Retention Anchors

**Primitives**

- **Refinancing:** a new loan repays an old one.
- **Short-term vs long-term rate:** the yearly price of borrowing repaid soon vs far off.
- **Rate inversion:** short rate above long rate.
- **Lending-standard swing:** loan conditions move between loose and tight.

**Causal edges**

- Loan works only if refinanced → borrower depends on a future lender.
- Rising prices and loose standards → easy refinancing → few visible defaults → looser standards.
- Tight standards or falling collateral → refusal → default → forced sale → lower prices → tighter standards.
- Cannot pay now → forced sale at a low price → may end up owing more than you have.

**Refuted**

- "Lenders only tighten after defaults." Tightening can also cause them.
- "Inversion fixes the crash date." It warns, gives no date, and can be followed by no recession.
- "A borrower who has always paid is safe." Check what must be renewed, and when.

## The Hedge That Ran Out of Cash

## The Hedge That Ran Out of Cash

### Advance Organizer

In *The Bank That Bought Safe Bonds*, a bank held bonds that would repay in full later, but depositors wanted cash **now**. The forced sale happened at today's lower market value. This unit shows the same trap in a firm that had deliberately protected itself.

Three refreshers:

- A **debt contract or delivery promise** fixes who owes what to whom, and when.
- **Equity = assets − liabilities.** It is the cushion that absorbs losses.
- **Market value** (what something fetches today) can differ from what it pays if held to the end.

The problem to solve is this: **can a firm be right about the size of its protection and still be destroyed by its timing?**

> [!question] Entry Prediction  
> A fuel firm has $4,000 in cash. It has promised to sell 10 barrels a month for 10 years (1,200 barrels) at $20 each. To protect itself against rising prices, it holds short-term contracts on 1,200 barrels that gain when the price rises and lose when it falls.
>
> The price falls from $20 to $15 over three months. The contracts lose $6,000, and the customer promise gains $6,000. What happens?
>
> - (a) Nothing much, because the two cancel.
> - (b) The firm runs out of cash.
> - (c) The firm pays easily but ends up poorer.
>
> Pick one and write down your reason.

> [!check]- Answer & Why  
> **(b).** The $6,000 loss must be paid in cash within those three months. The $6,000 gain arrives a few dollars at a time over 10 years. The two amounts match, but their dates do not.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the fuel firm

All numbers here are invented. The firm adds no markup and earns no interest on cash, so every dollar you see comes from the price move.

The firm's danger is a **rise** in price. If fuel costs $25, it must buy at $25 and sell at $20. So it makes a second deal that gains $1 per barrel for every $1 rise and loses $1 for every $1 fall.

A second deal chosen to gain when the first one loses is an **offsetting position**, or **hedge**. A "position" is simply a deal you are currently holding.

The hedge has a catch. These contracts are **short-dated** (they expire soon, and the firm replaces each one with a new one), and their losses are collected as prices move. A demand to pay cash now to cover losses built up on a contract is a **margin call**. If you miss it, the other side can shut the contract down.

<!-- tapestry-visual:start id=ch01.it03.v1 -->
![A firm between two equal tanks. One drains rapidly through an open pipe. The other is full but sealed, releasing only a slow drip from a time-locked tap over many years.](Attachments/ch01_it03_v1.jpg)
*Cash leaves quickly today, while the matching gain can only drip out over years.*
<!-- tapestry-visual:end id=ch01.it03.v1 -->

**How the picture maps:** the open drain is the margin calls, and the sealed tank is the gain on the customer promise.

**Where it breaks:** water in a sealed tank is really there. The firm's later gain is only expected, and it can shrink if the price recovers or a customer stops buying. The drain can also run backwards: when prices rise, the contracts pay cash in.

#### Worked example: round by round

Each month, apply one row rule:

**new cash = old cash − margin call + gain on that month's delivery**

For simplicity, the contract count stays at 1,200 barrels during these three months.

| Month | Price | Margin call (1,200 × that month's fall) | Delivery gain (10 × (20 − price)) | Cash at end |
| --- | --- | --- | --- | --- |
| Start | $20 |  |  | $4,000 |
| 1 | $18 | 1,200 × 2 = $2,400 | 10 × 2 = $20 | $1,620 |
| 2 | $16 | 1,200 × 2 = $2,400 | 10 × 4 = $40 | **−$740** |
| 3 | $15 | 1,200 × 1 = $1,200 | 10 × 5 = $50 | **−$1,890** |

Why each step happens:

1. **The call is large** because the contracts re-price all 1,200 barrels at once.
2. **The gain is small** because only 10 barrels are delivered each month.
3. **Negative cash is impossible to spend.** In month 2 the firm must find $740 or fail to pay.
4. **The total gap is lopsided:** $6,000 was demanded, and only $110 came in from cheaper fuel.

#### Faded example: you finish it

> [!question] Complete month 2  
> A firm has $3,000 cash and can borrow at most $500. It promised 5 barrels a month at $30 for 10 years, and holds short-dated contracts on 600 barrels.
>
| Month | Price | Margin call | Delivery gain | Cash at end |
| --- | --- | --- | --- | --- |
| 1 | $27 | 600 × 3 = $1,800 | 5 × 3 = $15 | $1,215 |
| 2 | $23 | ? | ? | ? |
>
> Can it pay after borrowing?

> [!check]- Answer & Why  
> Margin call: 600 × 4 = $2,400, using only the **new** fall from $27 to $23. Delivery gain: 5 × 7 = $35, using the **whole** gap between $30 and $23. Cash: 1,215 − 2,400 + 35 = **−$1,150**.
>
> Borrowing $500 leaves it **$650 short**. The contract bills you for each new fall, while each delivery earns the full price gap on only a few barrels.

#### Representational: the causal shape

```mermaid
flowchart TD
    A["Fuel price falls"] --> B["Short contracts lose"]
    A --> C["Customer promise gains"]
    B --> D["Margin calls: large cash out NOW"]
    C --> E["Cheaper fuel: small cash in OVER YEARS"]
    D --> F{"Enough cash or borrowing today?"}
    E --> F
    F -- "Yes" --> G["Hedge stays; later gains can arrive"]
    F -- "No" --> H["Contracts closed; loss becomes permanent"]
    H --> I["Protection gone if price rises again"]
```

#### Abstract: the invariant rule

A **gain–loss timing mismatch** exists when a loss and its offsetting gain turn into cash on different dates.

Let $C_t$ be cash at the end of round $t$, and let $B$ be the most you can borrow:

$$
C_t = C_{t-1} + \text{cash in}_t - \text{cash out}_t
$$

$$
\text{You can keep paying only if } C_t + B \ge 0 \text{ in every round.}
$$

Matching **totals** answers "what do I gain or lose overall?" The rule above answers "can I pay on the day?" You need both answers.

### First-Principles Mechanism & Misconceptions

#### Why the two sides pay on different dates

The two deals have different rules. The contracts collect losses as they build, so the other side is never owed a large unpaid amount. The customer pays only when fuel is delivered. Nothing forces these two sets of rules to line up, even when the barrel counts match exactly.

#### Misconception 1: "If it offsets on paper, the firm cannot run out of cash"

> [!question] Predict  
> Suppose the price jumps from $20 straight to $15 before any delivery. A lender covers the $2,000 the firm lacks. Has equity fallen?

> [!check]- Answer & Why  
> **Not on paper.** See the table below. Equity is unchanged, yet the firm has no cash at all.

**Refute:**

| Balance sheet item | Before the fall | After, with a $2,000 loan |
| --- | --- | --- |
| Cash (asset) | $4,000 | $0 |
| Gain on customer promise (asset on paper) | $0 | $6,000 |
| Loan (liability) | $0 | $2,000 |
| **Equity** | **$4,000** | **$4,000** |

Without that lender, the firm cannot pay, despite showing $4,000 of equity.

**Repair:** equity tells you whether assets exceed liabilities. It does not tell you whether those assets can pay today's bill.

The table is also generous. It counts a dollar received in year 10 like a dollar today. At 5% a year, the $600 gain due in year 10 has a present value of only $600 / 1.05^{10} \approx$ $368.

#### Misconception 2: "Running short of cash is separate from owing more than you own"

A firm that owns more than it owes is **solvent**. One that owes more than it owns is **insolvent**.

> [!question] Predict  
> The lender refuses. The contracts are closed with the $6,000 loss locked in: $4,000 paid and $2,000 still owed. The price then returns to $20. What is equity?

> [!check]- Answer & Why  
> **−$2,000.** The customer promise is now worth $0, cash is $0, and $2,000 is still owed. The contracts are gone, so the recovery pays nothing back on them.

**Refute:** a firm showing $4,000 of equity became insolvent after it could not pay. If the price goes on to $25 with no hedge, the promise loses another $6,000, and equity reaches −$8,000.

**Repair:** a cash shortage can force you to act at a bad moment, and that forced action can destroy the cushion. In a panic, when lenders pull back, the two problems feed each other.

#### Misconception 3: "A hedge removes risk"

The hedge reduced the danger from rising prices. It also **added** the danger of large cash demands when prices fall.

Even a firm that pays every call still faces these risks:

- The price may recover, shrinking the gain on the promise while the contracts start paying back.
- Customers paying $20 for $15 fuel may default on their promises.
- A lender who seemed willing may refuse when asked.

**When the mismatch does not sink a firm:** the price moves the friendly way, or the firm has enough cash, or a lender has made a binding promise in advance to cover the calls. Holding fewer contracts also shrinks the calls, but leaves more of the price danger uncovered.

#### The real case: Metallgesellschaft, 1993

A U.S. oil arm of the German firm Metallgesellschaft promised fuel at fixed prices for up to ten years, on the order of 160 million barrels. It covered these promises with short-dated contracts (traded as *futures* and *swaps*). Oil fell from roughly $19 a barrel to under $15 during 1993, and cash demands mounted. The parent closed much of the position, lost more than $1 billion, and needed a rescue from its banks.

Economists still disagree. Some argue that the hedge was workable and closing it locked in avoidable losses. Others argue that it was too large and too demanding of cash from the start. The real case also had costs from replacing expiring contracts, which our example leaves out.

### Contrasting Cases

| Case | Setup | What happens | Lesson |
| --- | --- | --- | --- |
| **A. Mismatch bites** | 10-year promise, short contracts, price falls $20 → $15 | $6,000 is demanded now; gains trickle in | Equal size, unequal dates |
| **B. Mismatch runs the friendly way** | Same firm, price rises $20 → $23 | Contracts pay in $3,600 now; the first delivery loses only $30 | No squeeze yet, but that cash is needed for later delivery losses |
| **C. Non-example: dates nearly match** | 100 barrels due in one month at $20, one-month contracts, price falls to $15 | $500 lost on contracts, $500 gained on delivery about the same time | A hedge with little timing gap; a few days' difference or a customer default can still hurt |
| **D. Non-example: not a hedge** | No customer promise, contracts on 1,200 barrels, price falls to $15 | $6,000 lost with no gain anywhere | This is a bet; equity of $4,000 becomes −$2,000 |

The bank from *The Bank That Bought Safe Bonds* shares Case A's shape: money due to it later cannot meet money demanded from it now.

### Exit Check (Unassisted Production)

Answer each one before opening its block.

> [!question] 1. Mechanism recall  
> In two or three sentences, explain why a gain and a loss of equal size can still sink a firm.

> [!check]- Answer & Why  
> The loss on the short contracts must be paid in cash as prices move. The gain on the long promise arrives only as deliveries happen. If cash plus borrowing cannot cover the gap on any date, the firm fails to pay, whatever the eventual totals say.
>
> A complete answer mentions **dates**, **cash** and **what happens on non-payment**.

> [!question] 2. Discrimination
>
> - **P** promises cocoa monthly for 6 years at a fixed price, covered by one-month contracts that gain when cocoa rises.
> - **Q** promises one cocoa delivery in March at a fixed price, covered by a contract ending in March.
> - **R** has no promises and buys the contracts hoping cocoa rises.
>
> Which has a serious timing mismatch? Which is not hedging? Which price direction drains P?

> [!check]- Answer & Why  
> **P** has the serious mismatch: short contracts against years of deliveries. **R** is not hedging, because nothing offsets its contracts. **A fall** drains P: its contracts lose now, while cheaper cocoa helps only as each delivery comes due. Q's two sides arrive at about the same time.

> [!question] 3. Novel transfer  
> A mine will dig and sell 10 tonnes of copper a month for 5 years. To protect its selling price, it holds short-dated contracts on 600 tonnes that gain when copper falls and lose when it rises. It has $200,000 cash and can borrow $50,000.
>
> In month 1, copper rises by $500 a tonne. Can the mine pay? Has it lost money on paper?

> [!check]- Answer & Why  
> Margin call: 600 × 500 = $300,000. Extra sales money this month: 10 × 500 = $5,000.
>
> 200,000 + 50,000 + 5,000 − 300,000 = **−$45,000**, so it **cannot pay**.
>
> On paper it has roughly broken even, since the higher price is worth 600 × 500 = $300,000 across future sales (before allowing for present value). The danger here is a price **rise**. Which direction drains cash depends on which way the contracts point.

> [!question] 4. Spiral link: balance sheet  
> The fuel firm starts with $4,000 equity, all in cash. The price falls from $20 to $17 before any delivery, and the firm pays the call and closes its contracts. The price then returns to $20, and later reaches $21. What is equity at $17, $20 and $21?

> [!check]- Answer & Why  
> The loss is 1,200 × 3 = $3,600, leaving $400 cash.
>
> - **At $17:** 400 + 3,600 promise gain = **$4,000**.
> - **At $20:** the promise gain disappears, leaving **$400**.
> - **At $21:** the promise loses 1,200, giving 400 − 1,200 = **−$800**.
>
> Paying the call was not enough. Closing the hedge made the contract loss permanent and left the promise unprotected.

### Retention Anchors

**Primitives**

- **Hedge (offsetting position):** a deal that gains when another loses.
- **Margin call:** a demand for cash now to cover a contract's losses so far.
- **Gain–loss timing mismatch:** the two sides turn into cash on different dates.

**Causal chain**  
Price moves against the short contracts → margin call → cash and borrowing run out → contracts closed → loss locked in and protection gone → equity can turn negative.

**Refuted beliefs**

- "It offsets, so we can pay." Check cash on every date.
- "Cash trouble is separate from insolvency." A forced close can turn one into the other.
- "Hedging removes risk." It can trade price risk for cash-timing risk.

**One question to carry forward:** *When does each side turn into cash, and who covers the gap until then?*

## One Skeleton, Three Wrecks

## One Skeleton, Three Wrecks

### Advance Organizer

You have studied three failures separately. This unit lays them on top of each other and pulls out four questions you can ask of the next one, before you learn any bond mathematics.

**What you need first** (one line each):

- **Equity** is assets (what you own) minus liabilities (what you owe).
- **The Bank That Bought Safe Bonds:** a bond can be on track to repay in full, yet be worth less today after rates rise.
- **The Boom That Turned:** easy lending in good times can flip to tight lending when defaults rise and collateral loses value.
- **The Hedge That Ran Out of Cash:** an offsetting position can work on paper but demand cash before its matching gain arrives.

**About the facts here:** the firms in the practice cases (Harbor, Northgate, Cedar, Dunmore, Lakeside) and their numbers are invented. Claims about real events carry sources.

> [!question] Entry Prediction  
> A bank holds very safe bonds. A lender financed a property boom. A fuel supplier protected itself against price moves. All three get into serious trouble.
>
> Write down what you think they have in common, or write "nothing".

> [!check]- Answer & Why  
> All three can be examined with the same questions: what changed their value, what made the change hit harder, who demanded cash, and who else got hurt. The *triggers* differ (rates, defaults, a fuel price). The *chain of cause and effect* has a shared shape. If you wrote "nothing", keep that note and test it against the cases below.

### Intuition to Formalism (Concreteness Fading)

#### Worked example: Harbor Bank

Harbor has $10m cash and $90m of safe bonds. It owes depositors $92m, so its equity is $8m. Then interest rates jump.

**Question 1: What moves value?**  
The bonds' market value falls 6%: $0.06 \times 90 = 5.4$. Harbor loses $5.4m, although no bond has missed a payment.

This is **exposure**: the outside thing that can change your value, and how much money is at stake when it moves. Harbor is exposed to interest rates.

**Question 2: What magnifies it?**  
Total assets are $100m, but only $8m is Harbor's own cushion. The loss is 5.4% of assets and $5.4 / 8 = 67.5\%$ of equity. Equity drops to $2.6m.

This is **leverage**: holding a position that is large compared with your own money, so a small move takes a big bite. One measure is assets ÷ equity, here $100/8 = 12.5$.

**Question 3: What demands cash now?**  
Depositors ask for $30m. Harbor has $10m, so it is $20m short.

This is **liquidity need**: cash that must be paid by a deadline. The problem is the gap between that and the cash you can get in time.

Harbor must make a forced sale. Buyers pay only 80 cents per $1 of current market value. To raise $20m it gives up $20 / 0.80 = 25$, losing another $5m. Equity is now $2.6 - 5 = -2.4$. Harbor owes more than it owns, which is called being **insolvent**.

**Question 4: Who else gets hit?**  
Depositors still waiting may not be repaid in full. Harbor's selling can push down the price of bonds that other banks hold. Customers of similar banks may get scared and withdraw too.

This is **contagion**: one party's trouble becoming another's.

#### The other two wrecks

**Northgate Lender** has $200m of assets ($10m cash, $190m property loans) and $20m of equity. Developers default, costing $12m after collateral is sold. Northgate's own lenders must decide whether to renew $50m due in three months.

**Cedar Fuel** promised customers fuel at a fixed price for years. To hedge, it took contracts on $400m of fuel that gain when fuel rises and lose when it falls. Fuel falls 10\%. The contracts lose $40m, due now. The customer promises become about $40m more valuable, but that money arrives over years. Cedar has $15m cash.

| Question | Harbor | Northgate | Cedar |
| --- | --- | --- | --- |
| **1. Exposure** | Interest rates | Borrower defaults, property values | Fuel price. The two sides roughly cancel in *value*, but not in *timing* |
| **2. Leverage** | $12.5$: loses 67.5% of equity | $200/20 = 10$: loses $10 \times 6\% = 60\%$ | $400m position: each 1\% fall calls for $4m cash |
| **3. Liquidity need** | $30m withdrawals vs $10m cash | $50m due vs $10m cash, if not renewed | $40m margin call vs $15m cash |
| **4. Contagion** | Depositors, bondholders, similar banks | Tighter lending starves other developers, causing more defaults | Lenders, customers, others holding the same contracts |

#### The invariant rule

```mermaid
flowchart TD
    T["Trigger: rates, defaults or a price moves"] --> V["1. Exposure: value changes"]
    T -->|margin call| C
    V --> L["2. Leverage: the hit to equity is magnified"]
    L --> C["3. Liquidity need: cash due now"]
    C -->|cash falls short| S["Forced sale or lending cut"]
    S -->|sale discount adds losses| V
    S --> X["4. Contagion: others are hit"]
    X -->|lower prices and fear| V
```

In words: **a move changes value, leverage enlarges the damage, a cash deadline forces action, and connections spread it.** The arrows that point back up are why a small start can grow.

> [!question] Faded example: your turn  
> Dunmore Property owns one building worth $20m and owes $16m, due now. It has no spare cash. The building's value falls 10%. A new lender will lend only 70% of the new value. A quick sale would fetch 90% of the new value.
>
> Answer the four questions, with numbers for 2 and 3. Then find the equity left after a quick sale.

> [!check]- Answer & Why
>
> 1. **Exposure:** property values. A 10% fall costs $2m.
> 2. **Leverage:** equity was $20 - 16 = 4$, so assets ÷ equity is $5$. Equity falls $5 \times 10\% = 50\%$, to $2m.
> 3. **Liquidity need:** $16m is due. The new loan is $0.70 \times 18 = 12.6$, leaving a $3.4m gap.
> 4. **Contagion:** the low sale price may be used to value nearby buildings, weakening their owners' collateral. If the sale fetched less than the debt, the lender would lose too.
>
> A quick sale brings $0.90 \times 18 = 16.2$. After repaying $16m, equity is **$0.2m**. A 10% fall plus a deadline took 95% of Dunmore's cushion.

### First-Principles Mechanism & Misconceptions

#### Why leverage magnifies

Since $E = A - D$ (equity, assets, debts), if the debt stays the same, every dollar lost on assets comes out of equity:

$$
\frac{\Delta E}{E} = \frac{A}{E} \times \frac{\Delta A}{A}
$$

Here $\Delta$ means "change in". The lenders' claim does not shrink just because your assets did.

**Limits of the four questions:** they help you find mechanisms. They do not tell you whether a failure will happen, or when. If you cannot answer one, you need more information.

#### Misconception 1: "Every disaster is a one-off"

> [!question] Predict  
> Can Harbor's questions organize a real bank failure with a very different size and set of customers?

> [!check]- Answer & Why  
> Yes. See Silicon Valley Bank (2023) below. The details are particular to it, but the questions carry over.

- **Exposure:** the bank put largely uninsured deposits into longer-term securities, and losses on them mounted as rates rose. "Uninsured" means above the government's guarantee. It had also removed protections against rising rates. [federalreserve](https://www.federalreserve.gov/publications/2023-april-svb-executive-summary.htm)[federalreserve](https://www.federalreserve.gov/publications/2023-April-SVB-Key-Takeaways.htm)
- **Magnifier:** the passages I retrieved give no leverage figure, so I leave this slot unfilled. A blank is something to look up.
- **Cash demand:** more than $40 billion left on March 9, with over $100 billion more expected the next day. [federalreserve](https://www.federalreserve.gov/publications/2023-april-svb-executive-summary.htm)
- **Others hit:** Signature Bank also suffered a run and failed, and authorities acted to guarantee all deposits at both banks. [federalreserve](https://federalreserve.gov/newsevents/testimony/barr20230328a.htm)[banking.senate.gov](https://www.banking.senate.gov/wp-content/uploads/media/doc/Barr%20Testimony%203-28-23.pdf)

**Repair:** expect the *details* to be new and the *questions* to be reusable.

#### Misconception 2: "AAA means little risk of a huge loss"

AAA is a rating agency's top grade, a judgment that failure to pay is very unlikely.

> [!question] Predict  
> Harbor's bonds are all AAA. Does that protect it?

> [!check]- Answer & Why  
> No. Harbor was hurt by rising rates, leverage and a run. None of these required a missed payment. The grade is also a judgment that can be badly wrong. The US Financial Crisis Inquiry Commission reported that 83% of the mortgage securities Moody's rated triple-A in 2006 were later downgraded. A downgrade is a lowered grade, which is not the same as a default.  
> [publicintegrity](https://publicintegrity.org/2011/08/22/5887/does-doj-probe-mean-government-finally-turning-heat-rating-agencies)  
> **Repair:** a top rating does not rule out a rare, very large loss. Still ask all four questions.

#### Misconception 3: "A hedge removes the risk"

> [!question] Predict  
> Cedar's gain and loss are both about $40m. Is it safe?

> [!check]- Answer & Why  
> No. It owes $40m now and has $15m, a $25m gap, while the matching gain arrives over years. If it closes the contracts to stop further calls, its customer promises are left unprotected against a price rise.
>
> **Repair:** a hedge can shrink one exposure while creating a liquidity need. Check value *and* cash timing.

#### Misconception 4: "Short of cash is a separate problem from being insolvent"

> [!question] Predict  
> After the rate jump, Harbor still had $2.6m of equity. Was the run only a temporary cash problem?

> [!check]- Answer & Why  
> No. Raising the cash through a discounted sale cost $5m, more than the whole cushion. Its equity went from $+2.6$ to $-2.4$.
>
> **Repair:** in a panic the two feed each other. Doubt about solvency (owning at least what you owe) triggers withdrawals, and forced sales to meet them destroy solvency. They are different measurements, but you cannot judge one while ignoring the other.

### Contrasting Cases

|  | Harbor | Cedar | **Non-example:** Ana |
| --- | --- | --- | --- |
| Situation | Bank funded by deposits | Hedged fuel supplier | Owns safe bonds, owes nothing, needs no cash for years |
| Value moves? | Yes | Sides roughly offset | Yes, market value falls |
| Magnified? | Heavily | Large position vs little cash | No borrowing |
| Cash demanded? | Yes, withdrawals | Yes, margin call | No |
| Others hit? | Plausibly many | Plausibly several | Little or none |

Ana really is poorer at today's prices. But nothing enlarges the loss or forces her to act, so it does not turn into the chain above. **An exposure by itself is not a wreck.**

### Exit Check (Unassisted Production)

Answer without looking back.

> [!question] 1. Mechanism recall  
> Name the four questions. Then explain how withdrawals can make a solvent bank insolvent.

> [!check]- Answer & Why  
> What moves value? What magnifies it? What demands cash now? Who else gets hit?
>
> Withdrawals exceed available cash, so the bank sells assets quickly at a discount. The discount is a new loss taken out of equity. If it is bigger than the equity left, the bank becomes insolvent. A strong answer includes the discount: selling at full market value would raise cash without adding this loss.

> [!question] 2. Discrimination  
> Firms M and N each have $100 of assets and lose 4\%. M had $5 of equity and owes nothing for years. N had $50 of equity, and its $50 debt is due tomorrow. N has no cash and can sell at 80 cents on the dollar. Which is closer to insolvency?

> [!check]- Answer & Why  
> **M.** It lost $4 of $5, so one more dollar of loss wipes it out, even with no deadline.
>
> N has the urgent cash need but a thick cushion. After the 4% loss, equity is $46. Raising $50 takes $50/0.8 = 62.5$ of assets, a $12.5 loss, leaving $33.5. Leverage and liquidity need are **separate questions**: urgency alone does not tell you who is weakest.

> [!question] 3. Novel transfer  
> Lakeside Fund has $50m of investors' money and borrows $200m, renewed weekly, to buy $250m of AAA bonds backed by apartment loans. It holds no spare cash. The bonds fall 4\%. Its lender will now renew only $170m. A quick sale gets 96 cents per $1 of current value.
>
> Ask your four questions, find the final equity, and name one change that would most reduce the immediate danger.

> [!check]- Answer & Why
>
> 1. **Exposure:** the market value of those bonds, affected by whatever changes buyers' view of them. The fall costs $10m.
> 2. **Leverage:** $250/50 = 5$, so equity falls $5 \times 4\% = 20\%$, to $40m.
> 3. **Liquidity need:** $200m is due and only $170m is renewed, a $30m gap. It sells $30/0.96 = 31.25$, losing $1.25m. **Final equity: $38.75m.**
> 4. **Contagion:** selling can lower prices for other holders, whose lenders may then also lend less. If losses grew, Lakeside's lender could be hit.
>
> **Change:** borrow for a term long enough that repayment is not due during the stress, or hold spare cash. Either attacks the deadline. Less borrowing would also shrink the magnification. The AAA label answers none of the four questions by itself.

> [!question] 4. Spiral link  
> The margin call in *The Hedge That Ran Out of Cash* and the run in *The Bank That Bought Safe Bonds* look nothing alike. Which slot do they share, and how did the route into it differ?

> [!check]- Answer & Why  
> Both are **liquidity needs**. A margin call is a contractual demand triggered by a price move on a position. A run is many depositors choosing to withdraw, often out of fear. Either can force action before an expected later payment arrives.

### Retention Anchors

**Primitives**

- **Exposure:** what can move your value, and how much is at stake.
- **Leverage:** a position large relative to your own money.
- **Liquidity need:** cash due by a deadline, to be compared with cash you can get.
- **Contagion:** trouble passing to others through debts, sale prices, lending cuts or fear.

**Causal edges**

- Move → change in value → magnified change in equity.
- Cash shortfall → forced sale → further losses.
- Forced sales and fear → other parties hit → possibly another round.

**Refuted**

- "Each disaster is unrelated."
- "AAA rules out a huge loss."
- "Hedged means safe."
- "Cash trouble can be judged apart from solvency in a panic."

**Next:** *A Bond Is a Bundle of Dated Promises* takes apart what a bond is, the first step toward putting better numbers on your first question.

## Chapter 1 Synthesis: Three Wrecks Before Any Jargon

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    R["Rates jump"] --> V["Old bonds lose market value"]
    P["Price moves against hedge contracts"] --> M["Margin call"]
    I["Short rate above long rate"] -. "warns, gives no date" .-> T
    T["Lending standards tighten or collateral falls"] --> REF["Refinancing refused"]
    W["Depositors withdraw"] --> N
    M --> N{"Is cash due more than cash you can get?"}
    REF --> N
    N -- "No" --> H["Can wait, though income may suffer"]
    N -- "Yes" --> F["Forced sale or forced close"]
    V --> E["Own cushion shrinks, magnified by leverage"]
    F --> L["Loss locked in, protection may be lost"]
    L --> E
    E --> X["If loss beats cushion: owe more than you have"]
    E --> Q["News and fear"]
    Q --> W
    Q --> T
    F --> D["Lower sale prices"]
    D --> T
    D --> O["Others are hit: contagion"]
```

**How to read it:** the three wrecks start in different places but can all arrive at the same question: *is cash due more than cash you can get?* The arrows that circle back show how one forced sale can set up the next.

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when… | Use the second when… | Failure if you mix them up |
| --- | --- | --- | --- |
| **Repayment value** vs **market value** | Asking what is promised at maturity | Asking what a buyer pays today | "No default, so no loss" |
| **Paper loss** vs **locked-in loss** | The value has fallen but you still hold the position | You have sold or closed it | Thinking a paper loss is harmless, or that a later recovery helps a position you no longer hold |
| **Cash shortage** vs **owing more than you have** | You can't pay *by the deadline* | Everything you own is worth less than your debts | Missing how a forced sale can turn the first into the second |
| **Rate shock** vs **rate inversion** | Rates *change* sharply and unexpectedly | The short rate *sits above* the long rate | Treating a warning sign as a sudden loss or a dated forecast |
| **Margin call** vs **refused refinancing** | A contract's losses so far must be paid in cash | A lender won't replace a loan that is due | Watching your loan dates but not your contracts, or the reverse |
| **Exposure** vs **leverage** | Asking what can move your value, and how much is at stake | Asking how big the position is next to your own money | Judging an asset "safe" without seeing how small the cushion is |
| **Hedged** vs **safe** | Gains are designed to offset losses | Cash also covers every date until those gains arrive | Running out of money while "protected" |

### Interleaved Practice Set

> [!question] Problem 1: The books say one thing  
> A bank has 10 in cash and 90 in bonds. It owes depositors 92, so its own cushion is 8. The bonds were bought for 90 and repay 90. Rates jump, and their market value drops 10%, to 81. Then depositors withdraw 28.
>
> (a) Before the withdrawals, has anything been lost if no bond defaults?  
> (b) After the withdrawals and the sale, what cushion do the books show, if unsold bonds stay recorded at purchase price?  
> (c) What is the cushion using market value?

> [!check]- Answer & Why  
> **(a)** Yes. Market value fell by 9, which is more than the cushion of 8. The promise to repay still holds, but the bonds can't be turned into 90 today.
>
> **(b)** The bank pays 10 from cash and must raise 18. Each bond unit sells for 0.9, so it sells 20 of repayment value and receives 18. The locked-in loss is 2. The books show 70 in bonds, 64 owed and a **cushion of 6**.
>
> **(c)** The 70 of bonds is worth 63 today. 63 − 64 = **−1**.
>
> **Why it matters:** the books look positive while the bank can't cover its debts from today's asset values. With 100 of assets on a cushion of 8, leverage made a 10% bond fall enough to wipe it out.

> [!question] Problem 2: Profitable on paper  
> A builder has 30,000 in cash and a 500,000 loan due in 6 months. The building is expected to sell for 650,000 in 12 months. The builder has always paid on time. Lenders have just tightened, and the best offer for the building today is 460,000. Ignore interest and fees.
>
> What goes wrong if no lender will renew the loan and no better offer arrives? Which earlier wreck has the same shape?

> [!check]- Answer & Why  
> The loan is due **6 months before** the expected sale money. A forced sale gives 460,000 + 30,000 cash = 490,000, so the builder is **10,000 short**. If the expected sale had happened in time to repay, there would have been 180,000 left over.
>
> It has the same shape as the hedge wreck: money that may come later can't pay what is due now. A clean payment record doesn't help, because the loan depended on a future lender.

> [!question] Problem 3: The protected farmer  
> A farmer expects 1,000 tonnes of grain in 6 months. To hedge, she uses contracts that lock in 200 per tonne. The price rises to 260, and she gets a margin call for the loss so far. She has 25,000 in cash and can borrow 15,000. Her contracts are closed. At harvest, the price is 180.
>
> (a) How big is the cash shortfall?  
> (b) What does she end up with from grain and contracts, compared with holding the hedge to harvest?

> [!check]- Answer & Why  
> **(a)** The call is (260 − 200) × 1,000 = 60,000. She can find 40,000, so she is **20,000 short**.
>
> **(b)** Closed early: grain brings 180,000, minus the 60,000 contract loss = **120,000**.  
> Held to harvest: grain brings 180,000, plus a contract gain of (200 − 180) × 1,000 = 20,000, for a total of **200,000**.
>
> **Why:** closing locked in the loss *and* removed the protection just before she needed it. The hedge could offset price risk only if she could survive the cash calls along the way.

> [!question] Problem 4: The upside-down rates  
> A year ago the short rate was 1% and the long rate 3%. Today they are 5% and 4%. A lender holds old long-term loans paying a fixed 3%, and its depositors now receive the full short rate.
>
> (a) What has happened to the rate pattern?  
> (b) What has happened to the lender's yearly income and to the value of its old loans?  
> (c) A colleague says, "So the recession starts this spring." Respond.

> [!check]- Answer & Why  
> **(a)** The rates have **inverted**: short (5%) is above long (4%).
>
> **(b)** Per 100 lent and funded by deposits, the lender used to make 3 − 1 = **+2** a year. It now makes 3 − 5 = **−2**. The old loans would also sell for less, because new long loans pay more than 3%. Waiting is therefore costly even if every borrower pays.
>
> **(c)** Inversion is a warning. It gives no date, and a recession may not follow at all. The lender's income squeeze, however, is already happening.

### Novel Transfer Challenge

> [!question] The retirement fund that "couldn't lose"  
> A retirement fund owns 200 of long-term government bonds and 10 in cash. It borrowed 110 to help buy them, so its own stake, counting only these items, is 100.
>
> It pays pensions over many decades. Its adviser says that when rates rise, those future promises cost 30 less in today's money.
>
> Rates jump and the bonds fall 15%. The lender demands 25 in cash by Friday. Many similar funds face the same demand.
>
> 1. Name the exposure, the leverage and the liquidity need.
> 2. A board member says, "We lost 30 and gained 30, so nothing needs doing." What is wrong?
> 3. Before the fund can sell, other funds' selling pushes its bonds down another 10%. What is its stake now, using the same items?
> 4. What could have weakened this chain, and at what cost?

> [!check]- Answer & Why  
> **1. Exposure:** 200 of bonds whose value moves with rates. **Leverage:** 210 of assets on a stake of 100, or 2.1 times. **Liquidity need:** 25 due Friday against 10 in cash, a shortfall of 15.
>
> **2.** The two sides arrive on different dates. The lower cost of pensions is felt over decades, while the lender wants cash this week. It can't be used to pay the lender. "Government bond" also speaks to the promise of repayment and not to today's price.
>
> **3.** The first fall takes the bonds from 200 to 170. The second takes them to 153. The stake is 153 + 10 − 110 = **53**, down 47%. Each fund's selling hurts the others, which can bring further cash demands. That is contagion.
>
> **4.** A larger cash reserve or less borrowing would have reduced the need to sell. A backup source of cash could also help, if it stays available in a panic. The cost is likely to be lower returns in calm times, or a fee for the backup.
>
> **Transfer lesson:** ask *what can move, how much of it is mine, when is cash due, and who else must sell at the same time?*


# Bond Prices, Yields and the Curve

## A Bond Is a Bundle of Dated Promises

## A Bond Is a Bundle of Dated Promises

### Advance Organizer

In March 2023, Silicon Valley Bank, a large US bank, announced that it had sold a block of top-grade bond holdings at a loss of about $1.8 billion after tax. Depositors rushed to withdraw, and regulators closed the bank two days later.

In *The Bank That Bought Safe Bonds*, you saw how bonds can be expected to repay in full and still be worth less on the day they must be sold. This unit shows **how to calculate that value today**.

**Goal:** given any fixed set of promised payments and one interest rate, write the rule, build the table and state what the bundle is worth.

**What you bring:**

- **Present value** (*Compounding and Present Value*): an amount $A$ due in $t$ years is worth $A/(1+r)^t$ today at yearly rate $r$.
- **Debt contracts** (*Debt Contracts: Who Owes Whom, and When*): the contract states who pays, how much and on what date.
- **Row rules** (*Write Your Own Rules*): write one formula, then substitute into it row by row.

**Three new terms:**

| Term | Plain meaning |
| --- | --- |
| **Cash-flow schedule** | A dated list of every payment still to come |
| **Price as summed present values** | Value each payment today, then add those values |
| **Zero-coupon bond** | A bond with no coupons and only one payment, on one date |

**When the procedure applies:** the payment amounts and dates are fixed, you assume they will arrive, and you are given a **discount rate**. That is the yearly return you could earn elsewhere on money at similar risk. Here, one rate applies to every date.

> [!question] Entry Prediction  
> A bond has a **face value** (the principal printed on the contract) of $100. It pays a 3\% coupon, meaning $3 a year, for three years, and returns the $100 at the end of year 3. You can earn 5% a year elsewhere at similar risk.
>
> What is the most you should pay today?
>
> - A. $100, the face value
> - B. $109, the total of all the payments
> - C. Some other amount (above or below $100?)
>
> Commit to an answer and a reason before opening.

> [!check]- Answer & Why  
> **C, and below $100.**
>
> Put $100 into the 5\% alternative instead. You could collect $5, $5 and then $105. The bond gives only $3, $3 and $103, which is less on every date. So it is not worth $100 to you.
>
> B is even further off. It counts a dollar arriving in three years the same as a dollar in your hand, although the dollar in your hand can earn 5% a year in the meantime.
>
> The exact figure is built below.

### Conceptual Why + Worked Example

#### Start with one envelope

Picture a sealed envelope that pays $100 on a stated date and nothing before then. That is a **zero-coupon bond**. Its price today is the present value of its one payment.

At 5%, compare three such envelopes:

| Payment date | Calculation | Value today |
| --- | --- | --- |
| Year 1 | $100/1.05$ | $95.24 |
| Year 5 | $100/1.05^{5}$ | $78.35 |
| Year 10 | $100/1.05^{10}$ | $61.39 |

In the picture, the **promised amount (outline)** is the same for all three. The **value today (filled)** shrinks as the date moves further away. The **unfilled share** is not money that has gone missing. It is the growth your smaller sum could earn before the date arrives.

<!-- tapestry-visual:start id=ch02.it01.v1 -->
![Three same-sized envelopes on a timeline at years 1, 5 and 10. Each promises 100 dollars. Their filled portions shrink from about 95 percent to 78 percent to 61 percent, leaving a growing empty share.](Attachments/ch02_it01_v1.jpg)
*Same promise, later date, smaller value today (at a 5% discount rate).*
<!-- tapestry-visual:end id=ch02.it01.v1 -->

#### A coupon bond is several envelopes held together

The bond in your prediction has this **cash-flow schedule**:

| End of year | 1 | 2 | 3 |
| --- | --- | --- | --- |
| Payment | $3 | $3 | $103 (coupon plus principal) |

It delivers exactly the same cash, on the same dates, as three zero-coupon bonds paying $3, $3 and $103. If you can buy and sell freely, identical cash on identical dates should cost the same. So price each envelope and add.

#### Write the row rule

| Symbol | Meaning | Here |
| --- | --- | --- |
| $F$ | face value | 100 |
| $c$ | coupon rate | 0.03 |
| $r$ | discount rate | 0.05 |
| $t$ | year of a payment | 1, 2, 3 |
| $T$ | maturity (last year) | 3 |

**Payment rule:** before the last year, $CF_t = c \times F$. In the last year, $CF_T = c \times F + F$. ($CF_t$ means the cash paid in year $t$.)

**Discounting row rule:**

$$
PV_t = CF_t \times DF_t \qquad \text{where} \qquad DF_t = \frac{1}{(1+r)^t}
$$

**Price:**

$$
P = PV_1 + PV_2 + \dots + PV_T
$$

$DF_t$ is the discount factor: the value today of $1 due in year $t$.

#### Fill the table

| $t$ | $CF_t$ ($) | $DF_t$ | $PV_t$ ($) | Why this row looks this way |
| --- | --- | --- | --- | --- |
| 1 | 3 | $1/1.05 = 0.952381$ | 2.8571 | One year of waiting |
| 2 | 3 | $1/1.05^2 = 0.907029$ | 2.7211 | Same cash, one more year of missed growth |
| 3 | 103 | $1/1.05^3 = 0.863838$ | 88.9753 | Final coupon **and** principal arrive together |
| **Total** | **109** |  | **94.5535** | Add only the values measured today |

**The bond is worth $94.55.** Keep extra decimals in the rows and round at the end.

```mermaid
flowchart LR
    B["3-year coupon bond<br/>face 100, coupon 3 percent"] --> Z1["Zero-coupon piece<br/>3 due in year 1<br/>worth 2.8571 today"]
    B --> Z2["Zero-coupon piece<br/>3 due in year 2<br/>worth 2.7211 today"]
    B --> Z3["Zero-coupon piece<br/>103 due in year 3<br/>worth 88.9753 today"]
    Z1 --> P["Sum of values today<br/>price 94.55"]
    Z2 --> P
    Z3 --> P
```

#### Why the sum is the right price

Run it forward round by round. Put $94.5535 into the 5% alternative and pay yourself exactly what the bond would pay.

| Year | Start | After 5% growth | Pay out | Left over |
| --- | --- | --- | --- | --- |
| 1 | 94.5535 | 99.2812 | 3 | 96.2812 |
| 2 | 96.2812 | 101.0952 | 3 | 98.0952 |
| 3 | 98.0952 | 103.0000 | 103 | **0.0000** |

The pot covers every promise and ends empty. That is what makes $94.55 the matching price.

Run the same test on the two tempting answers:

- Starting with **$100** (face value) leaves about $6.31 over.
- Starting with **$109** (payments simply added) leaves about $16.72 over.

In both cases you would have paid more than necessary to create the same payments.

### Faded Example

> [!question] Fill the missing steps  
> A 3-year bond has face value $1,000 and a 6% annual coupon. The discount rate is 4%.
>
| $t$ | $CF_t$ ($) | $DF_t$ | $PV_t$ ($) |
| --- | --- | --- | --- |
| 1 | 60 | $1/1.04 = 0.961538$ | 57.6923 |
| 2 | 60 | ? | ? |
| 3 | ? | ? | ? |
| **Price** |  |  | ? |
>
> 1. Complete the table.
> 2. Name the zero-coupon bonds that make up this bundle.
> 3. Is the price equal to face value?

> [!check]- Answer & Why
>
| $t$ | $CF_t$ ($) | $DF_t$ | $PV_t$ ($) |
| --- | --- | --- | --- |
| 1 | 60 | 0.961538 | 57.6923 |
| 2 | 60 | $1/1.04^2 = 0.924556$ | 55.4734 |
| 3 | **1,060** | $1/1.04^3 = 0.888996$ | 942.3361 |
| **Price** |  |  | **1,055.50** |
>
> - **Year 3 is 1,060** because the last coupon and the principal share a date. Leaving out either one breaks the schedule.
> - **The bundle** is three zero-coupon bonds: $60 due in year 1, $60 due in year 2 and $1,060 due in year 3.
> - **The price is above face value.** The procedure adds the values of the promised payments. Nothing forces that sum to equal the printed principal. Here it is higher, while in the worked example it was lower.

### Boundary Conditions & Failure Modes

#### When the simple table is not enough

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| The borrower may default | A promised payment may never arrive | Do not treat the promised-payment total at a safe rate as the value |
| Payments can change or arrive early, as when homeowners repay mortgages that back a security | The schedule is not fixed | State the schedule you are assuming; the price depends on it |
| Payments are every six months | $t$ and $r$ may be measured in different units | Count half-years and use a half-year rate |
| Some payments have already been made | Past cash gets counted again | List only payments still to come |
| You must sell during a panic | Buyers may offer less than your calculated value | Treat the calculation and the cash offer as separate numbers |

#### "It is rated AAA, so little can go badly wrong"

AAA is a rating agency's highest grade for credit quality: its opinion about being paid as promised. It does not fix today's price or rule out **tail risk**, meaning rare but large losses. In 2007–2009, many mortgage-linked securities rated AAA were sharply downgraded and lost heavily.

Even certain payment leaves price risk. A $100 ten-year zero-coupon bond calculated at 2\% is worth $82.03. After an interest-rate shock to 5%, rerunning the row gives $61.39.

#### "It only needs cash, so it is still sound"

A bank holds that ten-year bond, scaled to $100 **million** face value. It owes depositors $75 million and has no other assets or debts.

| $ millions | At 2% | At 5% |
| --- | --- | --- |
| Bond value today | 82.03 | 61.39 |
| Deposits owed | 75.00 | 75.00 |
| Equity | **7.03** | **−13.61** |

At 5%, the bank is **insolvent at market value**: its assets are worth less than its liabilities. If depositors leave now, selling the bond cannot repay them. If they stay only because the bank pays them 5% a year, $75 million grows to about $122 million in ten years, while the bond pays $100 million.

In a panic, the need for cash and the question of solvency feed each other. Doubts about solvency trigger withdrawals, and forced sales at low prices deepen the hole.

#### "It is hedged, so the risk is gone"

A hedge can offset one loss and still create a cash problem. In 2022, many UK pension schemes used borrowed-money positions to hedge interest-rate risk. When rates jumped, those positions required cash or collateral quickly, although the pensions being protected were due over many years. Forced selling followed, and the Bank of England intervened.

Ask of any hedge: **when does each side require or deliver cash?**

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A 4-year bond has face value $100 and a 5% annual coupon. The discount rate is 8%.
>
> Write the row rule, build the full table, find the price and list the zero-coupon pieces.

> [!check]- Answer & Why  
> **Rule:** $PV_t = CF_t/(1.08)^t$, with $CF_t = 5$ for years 1 to 3 and $CF_4 = 105$.
>
| $t$ | $CF_t$ ($) | $DF_t$ | $PV_t$ ($) |
| --- | --- | --- | --- |
| 1 | 5 | 0.925926 | 4.6296 |
| 2 | 5 | 0.857339 | 4.2867 |
| 3 | 5 | 0.793832 | 3.9692 |
| 4 | 105 | 0.735030 | 77.1781 |
| **Price** |  |  | **90.06** |
>
> **Pieces:** zero-coupon bonds paying $5 in years 1, 2 and 3, and $105 in year 4.
>
> **Why:** each payment is discounted for its own waiting time. The total promised is $120 and the face value is $100, but neither is the calculated price.

> [!question] Transfer: a loan and a bank run  
> A bank lent $300. The borrower will repay $100 of principal at the end of each of the next three years, plus 10% interest on the amount still owed during that year.
>
> The discount rate is now 12%. The bank's books still show the loan at $300. Depositors are owed $295 and all want it today. The bank has no other assets.
>
> If it can sell the loan at your calculated value, can it pay them? Assume every loan payment would arrive.

> [!check]- Answer & Why  
> **Schedule:** the amounts owed during the three years are 300, 200 and 100. So the payments are $130, $120 and $110.
>
| $t$ | $CF_t$ ($) | $PV_t = CF_t/1.12^t$ ($) |
| --- | --- | --- |
| 1 | 130 | 116.0714 |
| 2 | 120 | 95.6633 |
| 3 | 110 | 78.2958 |
| **Price** | **360 promised** | **290.03** |
>
> **No. It is $4.97 short.**
>
> - The books show $5 of equity ($300 − $295), but the value today gives −$4.97.
> - The $360 of future payments is not $360 available today.
> - The method still works although principal comes back in pieces. Build the schedule from the contract, then discount each row.
> - A forced-sale offer below $290.03 would make the shortfall larger.

### Retention Anchors

**Decision trigger:** when you see promised cash on future dates and need its value today, run five steps:

1. **Schedule** every remaining payment.
2. **Write** the row rule.
3. **Discount** each row.
4. **Add** the present values.
5. **Check** by rolling the price forward; it should end at zero, apart from rounding.

**Invariants**

- A coupon bond is a bundle of zero-coupon bonds.
- With a positive discount rate, each future payment is worth less today than its promised amount.
- With a positive discount rate, the price is less than the simple total of future payments.

**Error traps**

| Trap | Correction |
| --- | --- |
| "The bond is worth its face value." | Calculate the price; it may be below, above or equal |
| "Add up everything I will receive." | Discount first, then add |
| Forgetting principal in the last row | Read the contract date by date |
| Using the coupon rate to discount | Coupon rate sets the **cash paid**; discount rate sets its **value today** |
| "A top rating, a hedge or waiting removes the risk." | Check today's value, cash deadlines and what you owe |

## Yield: The One Rate Hidden in a Price

## Yield: The One Rate Hidden in a Price

### Advance Organizer

**Where you are.** You know that a bond is a bundle of dated promises: fixed payments on fixed dates, each worth its present value today, and the price is the sum of those values.

**The problem.** In March 2023, Silicon Valley Bank announced a loss of about $1.8 billion on bonds it had sold after interest rates rose, and it failed within days. Many of its bonds were considered very safe from default. To see how a safe bond can lose money, you need to read the interest rate that is hidden inside its price.

**Words used below:**

| Term | Plain meaning |
| --- | --- |
| Face value | The principal repaid at maturity (here usually $100) |
| Coupon rate | The yearly coupon as a percentage of face value |
| Market price | What a buyer will pay for the bond today |
| AAA rating | A rating agency's top grade: its opinion that default is very unlikely |

All bonds below pay one coupon a year, and prices are worked out just after any coupon has been paid.

> [!question] Entry Prediction  
> Harbor Bank (an invented example) paid $100 for a 3-year bond with face value $100 and a 3% coupon rate. The next day, new bonds that are just as safe pay 5%. The old bond's issuer is perfectly healthy.
>
> 1. Will a buyer pay more than, less than, or exactly $100 for Harbor's bond?
> 2. Will that buyer earn 3% a year?

> [!check]- Answer & Why
>
> 1. **Less than $100.** Nobody will pay $100 for $3 a year when the same $100 buys $5 a year elsewhere. The price has to drop until the old bond is as good a deal as the new one.
> 2. **No, about 5%.** The buyer receives the same $3 coupons but pays less and still collects $100 at maturity. That gain makes up the gap.

### Concrete-to-Abstract Model

#### Step 1: The concrete case

Harbor's bond still promises exactly the same money:

| Year | 1 | 2 | 3 |
| --- | --- | --- | --- |
| Payment | $3 | $3 | $103 |

A buyer who wants 5% a year discounts every payment at 5%:

$$
\frac{3}{1.05}+\frac{3}{1.05^2}+\frac{103}{1.05^3} = 2.86+2.72+88.98 \approx 94.55
$$

(The rounded parts add to 94.56. Keeping all the decimals gives 94.55.)

The rate rose by 2 percentage points (200 basis points). The price fell by $5.45, which is 5.45\% of $100. These are different measurements, so keep their units apart.

Repeat the calculation at other rates:

| Rate the buyer requires | Price of the 3% bond | Name for this situation |
| --- | --- | --- |
| 1% | $105.88 | **Premium**: price above face value |
| 3% | $100.00 | **Par**: price equals face value |
| 5% | $94.55 | **Discount**: price below face value |

#### Step 2: The structure

```mermaid
flowchart TD
    A["Fixed promised payments"] --> C["Price = sum of present values"]
    B["Required yield rises"] --> D["Every discount factor shrinks"]
    D --> C
    C --> E["Price falls"]
```

#### Step 3: The general rule

Let $P$ be the price, $C$ the yearly coupon, $F$ the face value, $n$ the years to maturity and $y$ a rate written as a decimal:

$$
P=\frac{C}{1+y}+\frac{C}{(1+y)^2}+\dots+\frac{C+F}{(1+y)^n}
$$

The **yield to maturity** (or just **yield**) is the single value of $y$, used for every payment date, that makes the right side equal the market price.

So the formula can be read in two directions. If you know the required yield, you can calculate the price. If you know the market price, you can search for the yield.

#### Why price must fall when yield rises

This is the **inverse price–yield link**. Follow one term of the formula:

1. $y$ goes up, so $(1+y)^t$ gets bigger for every payment year $t$.
2. The payment on top of the fraction does not change.
3. A fixed positive amount divided by a bigger number is smaller.
4. Every term shrinks, so their sum, $P$, must shrink.

Run the steps backwards for a falling yield: every term grows, so the price rises.

#### Why coupon versus yield tells you which side of par

Work backwards from maturity for the 3% bond at a 3% yield:

- One year before the end: $103/1.03 = 100$.
- Two years before: you will hold something worth 100 plus a 3 coupon a year later, so again $103/1.03 = 100$.
- Each earlier year repeats this, so the price is par.

Now raise the yield above 3%. The inverse link says the price drops below par. Lower the yield below 3% and the price rises above par.

| Compare | Price | Reason |
| --- | --- | --- |
| Coupon rate < yield | Discount | The coupons pay too little, so a lower price makes up the difference |
| Coupon rate = yield | Par | The coupons pay exactly the required rate |
| Coupon rate > yield | Premium | The coupons pay extra, so buyers pay extra for them |

### Worked → Faded Practice + Misconception Repair

#### Worked example: find the yield by trial and error

A 3-year bond has face value $100, a 4\% coupon rate and a market price of **$94.65**. Find its yield.

**1. Predict the side.** The price is below par, so the yield must be **above 4%**. This tells you where to start searching.

**2. Guess 5% and price the bond.**

$$
\frac{4}{1.05}+\frac{4}{1.05^2}+\frac{104}{1.05^3}\approx 97.28
$$

This is higher than 94.65. A price that is too high means the guess is **too low**, so raise it.

**3. Guess 7%.**

$$
\frac{4}{1.07}+\frac{4}{1.07^2}+\frac{104}{1.07^3}\approx 92.13
$$

Now the price is too low, so the answer lies between 5% and 7%.

**4. Guess 6%.**

$$
\frac{4}{1.06}+\frac{4}{1.06^2}+\frac{104}{1.06^3}\approx 94.65
$$

It matches. **The yield is 6%.** If it had not matched, you would keep narrowing the range.

**5. Interpret it.** You pay $94.65 and are promised $4+4+104 = 112$. Your return comes from the coupons **and** from the $5.35 gap between your price and the face value.

#### Faded practice

A 2-year bond has face value $100, a 5\% coupon rate and a price of **$96.38**. A first guess of 6% gives a price of $98.17.

> [!question] Finish the search  
> Before calculating: was your starting direction "above 5%" or "below 5%", and why? Should the next guess be higher or lower than 6%? Then find the yield.

> [!check]- Answer & Why
>
> - **Above 5%**, because the price is below par.
> - **Higher than 6%**, because $98.17 is above the market price. A higher yield pulls the price down.
> - Try 7%: $5/1.07 + 105/1.07^2 = 4.67 + 91.71 = 96.38$. **The yield is 7%.**

#### Misconception 1: "The coupon rate is what a buyer earns today"

The coupon rate is set against **face value**. It fixes the size of the payments and ignores what you paid for them.

In the worked example, the coupon rate is 4% and the yield is 6%. Even dividing the coupon by the price, $4/94.65 \approx 4.23\%$, falls short, because it leaves out the $5.35 gained at maturity.

Yield has conditions too. It is a **promised** rate: you get it if the issuer pays in full, you hold to maturity, and each coupon is reinvested at that same yield.

#### Misconception 2: "Rising rates are good news for holders of existing fixed-rate bonds"

New money can be lent at the higher rate, but money already locked into an old bond cannot. The holder's coupons stay the same while the bond's market price falls.

A AAA rating does not prevent this. The rating is about the chance of **default**, and Harbor's price fell with no change in that chance. A top rating also does not rule out rare, severe losses.

Return to the bank from *The Bank That Bought Safe Bonds*. Suppose Harbor holds $10 million in cash and $100 million face value of the 3% bond, and owes depositors $106 million:

| ($ millions) | Bonds at face value | Bonds at market price (5% yield) |
| --- | --- | --- |
| Cash + bonds | 10 + 100 = 110 | 10 + 94.55 = 104.55 |
| Deposits | 106 | 106 |
| Equity | **+4** | **−1.45** |

If depositors stay, and the issuer pays, the bonds still repay $100 million at maturity. If depositors withdraw more than the $10 million in cash, Harbor must sell bonds at the lower price and the loss becomes real.

Depositors who see the right-hand column also have a reason to leave first. During a panic, "short of cash" and "short of assets" cannot be judged separately: the need for cash decides which column counts.

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> Without saying "because they move in opposite directions," explain to a new colleague why a rise in yield must lower the price of a fixed-payment bond.

> [!check]- Answer & Why  
> The bond's payments are fixed. A higher yield means each payment is divided by a larger number, so each present value is smaller. The price is the sum of those present values, so it falls.
>
> In economic terms, a buyer who can earn more elsewhere will only take the same payments at a lower price.

> [!question] New case  
> A fund buys a 2-year AAA bond with face value $100 and a 6\% coupon rate for **$103.77**. A manager says, "We earn 6% and, with that rating, we cannot lose."
>
> 1. Predict whether the yield is above or below 6%, then find it by trial and error.
> 2. Right after the purchase, the yield on this bond jumps to 7% and investors in the fund demand their cash. What happens?

> [!check]- Answer & Why  
> **1. Below 6%**, because the price is at a premium.
>
> - Try 5%: $6/1.05 + 106/1.05^2 = 101.86$. This is below 103.77, so the guess is too high.
> - Try 4%: $6/1.04 + 106/1.04^2 = 103.77$. **The yield is 4%**, not 6%. Part of each large coupon offsets the $3.77 paid above face value, which is not repaid.
>
> **2.** The new price is $6/1.07 + 106/1.07^2 = 98.19$. The bond has lost $5.58, or about 5.4% of the purchase price. The bond is now at a discount because its 6% coupon rate is below the 7% yield.
>
> To raise cash, the fund must sell near $98.19, turning the fall into a real loss. The AAA rating speaks to repayment by the issuer and gives no promise about the sale price today.

### Retention Anchors

**Core primitives**

- **Yield to maturity:** the one rate that makes the summed present values equal the market price.
- **Par, premium, discount:** price equal to, above, or below face value.
- **Coupon rate:** sets the payments. **Yield:** reflects the price paid for them.

**Causal edges**

- Yield up → each present value down → price down.
- Yield down → each present value up → price up.
- Coupon rate below yield → discount. Equal → par. Above → premium.
- Lower market price + forced sale → realized loss → less equity.

**Boundary conditions**

- The inverse link is shown here for positive payments that stay fixed when the yield changes.
- Yield is not a guaranteed return: default, early sale, or a different reinvestment rate can change what you earn.
- A top rating does not protect the market price from a rise in yield.
- A hedge (an offsetting position) can reduce this price risk, but it does not remove all risk. For example, it can bring margin calls that need cash before the matching gain arrives.

**Next:** *Bump and Reprice* uses the same move (change the yield, recalculate the price) to compare different bonds.

## Bump and Reprice: Why Some Bonds Swing Harder

## Bump and Reprice: Why Some Bonds Swing Harder

### Advance Organizer

In March 2023, Silicon Valley Bank failed while holding large amounts of US government and government-backed securities. The trouble was not missed payments on those securities. Interest rates had risen sharply, and the market value of its long-dated holdings had fallen.

At the end of 2022, one block of its securities (labelled "held to maturity") was worth about $15 billion less in the market than the value shown in its accounts. The bank's total equity was about $16 billion. In March 2023 it reported a loss on securities it had sold, depositors rushed to withdraw, and regulators closed it.

This extends **The Bank That Bought Safe Bonds**: "safe from default" and "safe from price falls" are different claims.

**Goal.** Given several bonds, rank which prices will fall most when yields rise, then prove the ranking by calculation.

**You need:** **A Bond Is a Bundle of Dated Promises** (price is the sum of each payment's present value), and last unit's **yield**, the single rate that makes those present values add up to the price.

**Terms for this unit**

- **Bump:** add a stated amount to a yield, such as +100 basis points (bp), which is +1 percentage point.
- **Reprice:** calculate the price again at the new yield.
- **Rate sensitivity:** the *percentage* change in a bond's price for a stated bump.

**Use this procedure when** a bond's promised payments are fixed and you want to know what a change in yield does to its price today. Unless stated otherwise, bonds here have face value 100, pay coupons once a year, and are repriced instantly, with no time passing.

> [!question] Entry Prediction  
> Three government bonds are certain to pay. Each has a yield of 4%, which then jumps to 5%.
>
> - **A:** 2-year, 4% coupon
> - **B:** 10-year, 8% coupon
> - **C:** 10-year, zero coupon (one payment of 100 at year 10)
>
> Before calculating, rank them from largest to smallest **percentage** price fall. Do they all carry the same risk? Does B's large coupon make it the most sensitive?

> [!check]- Answer & Why  
> **C, then B, then A.** All three can be free of default risk and still have very different rate sensitivity.
>
> C makes you wait 10 years for all your money. B also runs 10 years, but hands much of its value back earlier through coupons. A is finished in 2 years. The bigger coupon makes B *less* sensitive than C.

### Conceptual Why + Worked Example

#### Why waiting matters

A bond is a bundle of dated payments, so follow one payment $X$ due in year $t$. Its present value is $X/1.04^t$ before the bump and $X/1.05^t$ after. Divide new by old:

$$
\frac{\text{new value}}{\text{old value}}=\left(\frac{1.04}{1.05}\right)^t
$$

The payment size $X$ cancels. The percentage fall depends on **how long you wait**. The higher rate is applied once for every year of waiting, so its effect compounds.

| Payment due | New value ÷ old value | Fall in present value |
| --- | --- | --- |
| Year 1 | 0.9905 | 0.95% |
| Year 2 | 0.9810 | 1.90% |
| Year 5 | 0.9533 | 4.67% |
| Year 10 | 0.9087 | 9.13% |

This gives the **maturity effect**: with the same starting yield and bump, a later single payment falls by a larger percentage. For ordinary bonds priced at or above face value, longer maturity likewise means a larger fall when coupon rates match.

<!-- tapestry-visual:start id=ch02.it03.v1 -->
![A hinged beam tilted downward. A point near the hinge has dropped a little, while a point far from the hinge has dropped much more.](Attachments/ch02_it03_v1.jpg)
*One tilt, different drops: distance from today magnifies the effect.*
<!-- tapestry-visual:end id=ch02.it03.v1 -->

In the picture, the hinge is today, distance along the beam is waiting time, and the tilt is the rate bump. The analogy breaks in two places. A beam's drop is exactly proportional to distance, while percentage falls are not (year 10 is 9.13%, less than five times year 2's 1.90%). The beam also does not show how much of a bond's value sits at each date.

#### Worked example: rank, then reprice

**Step 1. List the dated payments.** This shows where the money sits in time.

- A: 4 in year 1, then 104 in year 2.
- B: 8 in each of years 1 to 9, then 108 in year 10.
- C: 100 in year 10.

**Step 2. Predict the ranking.** C has all its value at year 10. B has some value earlier. A has all its value by year 2. Predicted: C > B > A.

**Step 3. Reprice at both yields.** Use the same payments and change only the rate, so the rate is the sole cause of the price change.

For A:

$$
P_{4\%}=\frac{4}{1.04}+\frac{104}{1.04^2}=100.00 \qquad P_{5\%}=\frac{4}{1.05}+\frac{104}{1.05^2}=98.14
$$

For B, every coupon is 8, so add the ten discount factors once and multiply by 8. Then add the present value of the 100 principal. The ten factors sum to 8.1109 at 4% and 7.7217 at 5%.

$$
P_{4\%}=8(8.1109)+\frac{100}{1.04^{10}}=132.44 \qquad P_{5\%}=8(7.7217)+\frac{100}{1.05^{10}}=123.17
$$

For C:

$$
P_{4\%}=\frac{100}{1.04^{10}}=67.56 \qquad P_{5\%}=\frac{100}{1.05^{10}}=61.39
$$

**Step 4. Convert to percentages.** You can invest the same amount in any bond, so percentage change makes the comparison fair.

$$
\text{percentage change}=\frac{P_{\text{new}}-P_{\text{old}}}{P_{\text{old}}}\times 100
$$

| Bond | Price fall per 100 face | **Percentage fall** | Loss on $1,000 invested |
| --- | --- | --- | --- |
| A: 2-year, 4% | 1.86 | **1.86%** | $18.59 |
| B: 10-year, 8% | 9.28 | **7.01%** | $70.06 |
| C: 10-year zero | 6.17 | **9.13%** | $91.26 |

**Step 5. Check the prediction.** C > B > A holds. C is about five times as sensitive as A, although neither can default.

#### Why a bigger coupon dampens the swing

Look at the money column: B drops 9.28 and C only 6.17. This is the trap behind "higher coupon, more sensitive." B loses more money *per bond* because it costs far more. Per dollar invested, it loses less.

Split B into two chunks:

| Chunk of B | At 4% | At 5% | Percentage fall |
| --- | --- | --- | --- |
| Coupons, years 1–9 | 59.48 | 56.86 | 4.40% |
| Final 108, year 10 | 72.96 | 66.30 | 9.13% |
| Whole bond | 132.44 | 123.17 | 7.01% |

The early coupons fall less and pull the whole bond's percentage fall below C's. This is the **coupon effect**: with the same maturity, starting yield and bump, a higher coupon gives a smaller percentage change.

```mermaid
flowchart TD
    A["Same +100 bp on each yield"] --> B["Each extra year of waiting compounds the effect"]
    B --> C{"When does the bond's value arrive?"}
    C -->|"By year 2"| D["A falls 1.86%"]
    C -->|"Spread over years 1 to 10"| E["B falls 7.01%"]
    C -->|"All at year 10"| F["C falls 9.13%"]
```

### Faded Example

Two default-free 5-year bonds have a yield of 5%, which rises to 6%.

- **X:** zero coupon
- **Y:** 10% coupon

The five discount factors at 6% add to 4.2124, and $1/1.06^5=0.74726$.

| Step | X | Y |
| --- | --- | --- |
| Predicted larger percentage fall | ? | ? |
| Price at 5% | 78.35 | 121.65 |
| Price at 6% | 74.73 | ? |
| Percentage fall | ? | ? |
| Loss on $2 million invested | ? | ? |

> [!question] Fill the missing steps  
> State your prediction and its reason first. Then complete the table.

> [!check]- Answer & Why  
> **Prediction:** X falls more. Maturities match, and Y returns part of its value earlier through coupons.
>
> **Reprice Y:** $10(4.2124)+100(0.74726)=116.85$
>
> **X:** $(78.35-74.73)/78.35\approx 4.63\%$, a loss of about $92,600 on $2 million.
>
> **Y:** $(121.65-116.85)/121.65\approx 3.94\%$, a loss of about $78,900.
>
> Y drops more money per bond (4.80 against 3.63) but less per dollar invested. Small differences in the last digit come from rounding.

### Boundary Conditions & Failure Modes

#### When the ranking shortcut breaks

**1. The bumps differ.** Short-term and long-term rates can move by different amounts, as when rates invert. Suppose A's yield jumps from 4% to 7% while C's moves only from 4% to 4.5%. A then falls 5.42% and C falls 4.68%. Apply each bond's own bump.

**2. The two effects pull opposite ways.** B is longer than a 7-year zero but pays a high coupon. For 4% to 5%, B falls 7.01% and the 7-year zero 6.48%. An 8-year zero falls 7.37%, more than B. "Longer" and "higher coupon" alone cannot settle this, so reprice.

**3. Very long bonds priced far below face value.** With a 1% coupon and a yield moving from 10% to 11%, a 30-year bond falls about 13.8%, but a 100-year bond only about 9.1%. "Longer always swings more" is false here.

**4. Payments change when rates change.** This comparison holds the promised payments fixed. If a coupon resets with market rates, these rankings do not apply.

#### What a top rating does not tell you

A AAA rating is a rating agency's highest grade for **default** risk. It does not limit **tail risk**, the chance of a rare but very large loss. If C is rated AAA and its yield jumps from 4% to 7%, its price falls from 67.56 to 50.83, a loss of about 25%, with every promise still intact.

#### A hedge can offset value and still run out of cash

A fund owes 100 in 10 years. It holds a hedge that gains and loses exactly like a 10-year zero worth 67.56, and it has 2.00 in spare cash. Yields rise from 4% to 5%.

| Item | Effect | Cash today? |
| --- | --- | --- |
| Present value of the debt falls | Gain of 6.17 | No |
| Hedge loses value | Loss of 6.17 | Yes: margin call for 6.17 |

On paper, the two cancel. In cash, the fund is short 4.17 and may have to sell assets at once. The hedge removed one risk and left a **gain–loss timing mismatch**. In September 2022, a sudden jump in UK government bond yields triggered collateral calls on pension funds' borrowed-money hedges. The resulting forced sales pushed prices down further, and the Bank of England stepped in.

```mermaid
flowchart TD
    A["Yields jump"] --> B["Bond and hedge values fall"]
    B --> C["Margin calls or withdrawals demand cash"]
    C --> D["Forced sales"]
    D --> E["Prices fall further"]
    E --> F["Other holders lose value"]
    F --> C
```

The loop is a contagion path. Borrowing makes it more dangerous because a small percentage fall in assets can consume a large share of equity.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Three default-free bonds have a yield of 3%, which rises to 4%.
>
> - **P:** 3-year, 3% coupon
> - **Q:** 15-year, zero coupon
> - **R:** 15-year, 9% coupon
>
> 1. Rank their percentage falls before calculating.
> 2. Check by repricing.
> 3. You hold $30 million of P and $5 million of Q, at market value. Which holding loses more money?

> [!check]- Answer & Why  
> **1. Ranking:** Q > R > P. Q's value all arrives at year 15, R returns some earlier, and P ends at year 3.
>
> **2. Repricing:**
>
| Bond | At 3% | At 4% | Percentage fall |
| --- | --- | --- | --- |
| P | 100.00 | 97.22 | 2.78% |
| Q | 64.19 | 55.53 | 13.49% |
| R | 171.63 | 155.59 | 9.34% |
>
> **3. Money at risk:** P loses about $0.83 million and Q about $0.67 million. P is less sensitive, but you hold six times as much. **Exposure depends on both sensitivity and amount held.**

> [!question] Transfer: two banks with "safe" assets  
> North Bank and South Bank each have assets of 100, deposits of 92 and equity of 8. All assets are AAA-rated, default-free government bonds with a 4% yield.
>
> - North holds 2-year, 4% coupon bonds.
> - South holds 10-year zeros.
>
> Yields rise to 5%. Depositors then demand 30 from each bank. A quick sale brings in 2% less than the new market price.
>
> Find each bank's equity before and after the sale. Is South's problem only a shortage of cash?

> [!check]- Answer & Why  
> **After the yield rise:**
>
> - North: assets are 98.14, so equity is $98.14-92=6.14$.
> - South: assets are 90.87, so equity is $90.87-92=-1.13$.
>
> **After raising 30:** each bank must sell bonds with market value $30/0.98=30.61$, losing an extra 0.61.
>
> - North's equity is 5.53. It is damaged but still **solvent** (assets exceed debts).
> - South's equity is $-1.74$. It has 60.26 of assets against 62 of remaining deposits.
>
> South is not merely **illiquid** (short of cash now). It is also **insolvent** at market value: its assets are worth less than what it owes. The two feed each other. Depositors who see the shortfall have reason to withdraw first, and each discounted sale makes the shortfall larger.
>
> Waiting until maturity would repay the bonds in full, but only if the bank can keep its funding for 10 years. Even then, it may have to pay more for that funding while still earning the old return.

### Retention Anchors

**Decision triggers**

- "Rates rose; who is hurt most?" Ask **when each bond's value arrives**.
- Same coupon and yield, different maturity: longer usually swings more (see the far-below-face exception).
- Same maturity and yield, different coupon: **lower coupon swings more**.
- Effects conflict, or bumps differ: **reprice**.

**Procedure:** list payments → predict → reprice → convert to percentages → multiply by amount held → compare with equity and available cash.

**Invariant for one dated payment**

$$
\text{fraction lost}=1-\left(\frac{1+y_{\text{old}}}{1+y_{\text{new}}}\right)^t
$$

**Error traps**

- "Government bonds are all equally risky." Equal freedom from default does not mean equal rate sensitivity.
- "A bigger coupon means more sensitivity." Compare percentages, not money change per bond.
- "AAA means no large losses." The rating does not cap price falls.
- "Hedged means safe." Check when the cash must be paid.
- "It is only a liquidity problem." Check what the assets would fetch against what is owed.

## The Yield Curve: A Rate for Every Date

## The Yield Curve: A Rate for Every Date

### Advance Organizer

**Position.** Chapter 2 of 9, *Bond Prices, Yields and the Curve* (unit 15 of 56). The next unit derives a shortcut for how one payment's price responds to its rate.

**Prerequisites.**

- **A credit cycle inverts (ch01.it02):** when a boom turns, short-term rates can rise above long-term rates, lenders tighten standards and borrowers who rely on refinancing get squeezed.
- **A bond is a bundle of dated promises (ch02.it01):** each coupon and the final principal is a separate payment on a separate date.
- **Yield (ch02.it02):** yield to maturity is the one rate that, applied to every payment, reproduces the bond's price.

**Problem solved.** Money for one year and money for ten years usually carry different rates. This unit prices each payment at the rate for its own date, then shows why that matters to a lender that borrows short and lends long.

**The case behind it.** Silicon Valley Bank (SVB) took in large deposits in 2020 and 2021, when rates were very low, and put much of the money into long-term US government bonds and government-backed bonds paid from pools of home loans. In 2022 the US central bank raised short-term rates sharply, and the market value of those bonds fell. At the end of 2022, one large block of them was worth about $15 billion less than the value shown in SVB's accounts, close to its total equity of about $16 billion. In March 2023 SVB announced a loss on bonds it had sold, depositors rushed to withdraw, and regulators closed it.

> [!question] Entry Prediction  
> A bank buys a 3-year bond paying 40 a year plus 1,000 at the end. It funds the purchase mostly with deposits whose rate resets every year.
>
| Time until payment | 1 year | 2 years | 3 years |
| --- | --- | --- | --- |
| Rate before | 2% | 3% | 4% |
| Rate after | 6% | 5.5% | 5% |
>
> Nobody defaults. (a) Which does more damage to the bond's price: the 4-point rise at 1 year or the 1-point rise at 3 years? (b) What happens to the bank's yearly income?

> [!check]- Answer & Why  
> **(a) The 1-point rise at 3 years.** Only 40 arrives at year 1, while 1,040 arrives at year 3. A large payment far away outweighs a large rate change on a small, near payment.
>
> **(b) Income is squeezed and can turn negative.** The coupon stays at 40, but the deposit cost follows the 1-year rate, which tripled.

---

### Concrete-to-Abstract Model

#### Concrete: one bond, three dates, three rates

The bond above is three separate promises. The market charges a different yearly rate for waiting one, two or three years.

| Payment date | Amount | Rate for that date | Present value |
| --- | --- | --- | --- |
| Year 1 | 40 | 2% | $40/1.02 = 39.22$ |
| Year 2 | 40 | 3% | $40/1.03^2 = 37.70$ |
| Year 3 | 1,040 | 4% | $1040/1.04^3 = 924.56$ |
| **Price** |  |  | **1,001.48** |

#### Representational: the curve

The **yield curve** plots today's yearly rate against the time until payment, for borrowers of the same default risk, in the same currency.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 340" role="img" aria-label="Upward-sloping curve A at 2, 3 and 4 percent and inverted curve B at 6, 5.5 and 5 percent" font-family="sans-serif" font-size="13" fill="currentColor">  
 <title>Two yield curves over the same three dates (svg_diagram)</title>  
 <text x="300" y="22" text-anchor="middle" font-size="15">Same three dates, two shapes (svg_diagram)</text>  
 <g stroke="currentColor" stroke-width="1" opacity="0.25">  
 <line x1="80" y1="208" x2="520" y2="208" />  
 <line x1="80" y1="136" x2="520" y2="136" />  
 <line x1="80" y1="64" x2="520" y2="64" />  
 </g>  
 <line x1="80" y1="280" x2="520" y2="280" stroke="currentColor" />  
 <line x1="80" y1="45" x2="80" y2="280" stroke="currentColor" />  
 <text x="70" y="284" text-anchor="end">0%</text>  
 <text x="70" y="212" text-anchor="end">2%</text>  
 <text x="70" y="140" text-anchor="end">4%</text>  
 <text x="70" y="68" text-anchor="end">6%</text>  
 <text x="120" y="300" text-anchor="middle">1 year</text>  
 <text x="300" y="300" text-anchor="middle">2 years</text>  
 <text x="480" y="300" text-anchor="middle">3 years</text>  
 <text x="300" y="325" text-anchor="middle">Time until payment</text>  
 <g stroke="currentColor" stroke-dasharray="2 4" opacity="0.6">  
 <line x1="120" y1="208" x2="120" y2="64" />  
 <line x1="300" y1="172" x2="300" y2="82" />  
 <line x1="480" y1="136" x2="480" y2="100" />  
 </g>  
 <text x="126" y="142">+4 points</text>  
 <text x="306" y="130">+2.5</text>  
 <text x="486" y="123">+1</text>  
 <polyline points="120,208 300,172 480,136" fill="none" stroke="`#2f7ed8`" stroke-width="3" />  
 <polyline points="120,64 300,82 480,100" fill="none" stroke="`#d9534f`" stroke-width="3" stroke-dasharray="9 5" />  
 <g fill="`#2f7ed8`">  
 <circle cx="120" cy="208" r="5" /><circle cx="300" cy="172" r="5" /><circle cx="480" cy="136" r="5" />  
 <text x="120" y="228" text-anchor="middle">2%</text>  
 <text x="300" y="192" text-anchor="middle">3%</text>  
 <text x="480" y="156" text-anchor="middle">4%</text>  
 <text x="496" y="141">A: upward</text>  
 </g>  
 <g fill="`#d9534f`">  
 <circle cx="120" cy="64" r="5" /><circle cx="300" cy="82" r="5" /><circle cx="480" cy="100" r="5" />  
 <text x="120" y="52" text-anchor="middle">6%</text>  
 <text x="300" y="70" text-anchor="middle">5.5%</text>  
 <text x="480" y="88" text-anchor="middle">5%</text>  
 <text x="496" y="104">B: inverted</text>  
 </g>  
</svg>

| Shape | Meaning | Example |
| --- | --- | --- |
| **Upward-sloping** | Longer waits carry higher rates | A: 2%, 3%, 4% |
| **Inverted** | Shorter waits carry higher rates | B: 6%, 5.5%, 5% |

#### Abstract: the invariant

A **maturity-specific discount rate** $r_t$ is the yearly rate used for a single payment arriving $t$ years from now. With payment $C_t$ on date $t$:

$$
P = \frac{C_1}{1+r_1} + \frac{C_2}{(1+r_2)^2} + \dots + \frac{C_n}{(1+r_n)^n}
$$

**Each date's payment is discounted at that date's rate.** For a zero-coupon bond, its yield to maturity is the curve's rate for its date.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: a lender meets an inversion

**Setup.** The bank buys the bond for 1,001.48 using 980 of deposits and 21.48 of equity. The equity cushion is deliberately thin so the effect is visible. Assume deposits pay the 1-year rate. Curve A then jumps to curve B before any coupon is paid.

**Step 1: reprice each payment.** *Why:* market value depends on today's rate for each remaining date.

| Date | Value on A | Value on B | Loss |
| --- | --- | --- | --- |
| Year 1 | 39.22 | $40/1.06 = 37.74$ | 1.48 |
| Year 2 | 37.70 | $40/1.055^2 = 35.94$ | 1.77 |
| Year 3 | 924.56 | $1040/1.05^3 = 898.39$ | 26.17 |
| **Total** | **1,001.48** | **972.07** | **29.41** |

The total is computed before rounding. The smallest rate rise causes the largest loss because it applies to the largest and most distant payment.

**Step 2: recompute yearly income.** *Why:* the bond's coupon is fixed, while the deposit cost resets.

- Before: $40 - 0.02 \times 980 = 40 - 19.60 = +20.40$
- After: $40 - 0.06 \times 980 = 40 - 58.80 = -18.80$

**Step 3: apply the balance-sheet identity at market value.** *Why:* a sale today brings in the market price, not the repayment value.

- Before: $1001.48 - 980 = +21.48$
- After: $972.07 - 980 = -7.93$

Selling everything would no longer repay the depositors.

**Step 4: test "just wait until maturity."** *Why:* waiting works only if the funding stays and remains affordable. If the 1-year rate stayed at 6% for all three years, the income shortfalls would total $3 \times 18.80 = 56.40$. The bond's 1,000 principal exceeds the 980 of deposits by only 20. The bank ends at least 36.40 short, even though the bond paid in full.

```mermaid
flowchart TD
    A["Curve A jumps to curve B<br/>short rate now above long rate"]
    A --> B["Deposit cost resets<br/>19.60 to 58.80"]
    A --> C["Rates on the bond's dates rise<br/>price 1,001.48 to 972.07"]
    B --> D["Yearly income turns negative"]
    C --> E["Market-value equity below zero"]
    D --> F["Depositors doubt the bank"]
    E --> F
    F --> G["Run: cash needed now"]
    G --> H["Forced sale: paper loss becomes real"]
    H --> F
    H --> I["Contagion: lenders with similar<br/>holdings and funding are questioned"]
```

#### Faded practice

> [!question] Faded step 1: price off a new curve  
> A bond pays 30, 30 and then 530 at years 1, 2 and 3. The rates are 5%, 4.5% and 4%. The first two present values are $30/1.05 = 28.57$ and $30/1.045^2 = 27.47$. Find the third present value and the price, then name the shape.

> [!check]- Answer & Why  
> Third value: $530/1.04^3 = 471.17$. Price: $28.57 + 27.47 + 471.17 = 527.21$.
>
> The curve is **inverted**, since $5\% > 4.5\% > 4\%$. The year-3 payment uses 4% and an exponent of 3 because both the rate and the waiting time belong to that date.

> [!question] Faded step 2: income squeeze  
> A lender holds that bond and owes 480 of deposits at the 1-year rate. Find its yearly income at 5%, then at 7%.

> [!check]- Answer & Why  
> At 5%: $30 - 24.00 = +6.00$. At 7%: $30 - 33.60 = -3.60$.
>
> The income side depends on the short rate because that is what the lender pays to keep its funding. The coupon was fixed when the bond was issued.

#### Misconception repair: "there is one interest rate at any moment"

**Test it.** Price the original bond on curve A using only the 1-year rate of 2% for all three payments. The result is 1,057.68, which is 56.20 more than 1,001.48. A buyer using that single rate would overpay.

**What about yield to maturity?** The bond's yield at 1,001.48 is about 3.95%. That is a one-number summary of *this bond's* three rates, weighted toward year 4% because most of the money arrives then. A different bundle of payments on the same curve can have a different yield.

**Shape is not direction.** "Inverted" compares rates across dates on one day. It does not say which way any rate moved. If curve A became 6%, 4%, 3%, it would be inverted, yet a single payment due in year 3 would **gain** value because its rate fell from 4% to 3%.

#### Three related traps

| Claim | Why it fails |
| --- | --- |
| "AAA, the top grade from a credit rating agency, means a large loss is very unlikely." | A rating addresses default. The price of a bond that never defaults still falls when the rates for its dates rise. |
| "A hedge removes the risk." | A hedge tied to one point on the curve may miss a move at another. It can also demand cash: in 2022, a jump in long-term UK government bond rates caused margin calls on pension funds' hedging positions and pushed them to sell. |
| "The bank is only short of cash; its value is a separate matter." | In a panic the two feed each other. Withdrawals force sales at curve-based or worse prices, and the losses cause more withdrawals. |

---

### Exit Check (Production & Transfer)

> [!question] Causal explanation  
> In a short causal chain, explain how an inversion can sink a lender that borrows short and lends long even if every borrower pays in full.

> [!check]- Answer & Why
>
> 1. The short rate rises, so funding becomes more expensive each time it resets.
> 2. Income from older, fixed payments does not rise with it, so the yearly margin shrinks or turns negative.
> 3. If the rates for the loan's dates also rose, its market value falls and the equity cushion shrinks.
> 4. Funders who see this may withdraw or refuse to refinance.
> 5. The lender then sells at market value, turning a paper loss into a real one.
>
> Full repayment arrives too late, and may be too small to cover the added funding cost. The inversion alone does not guarantee failure: the outcome depends on what resets, what is fixed, the size of the equity cushion and whether funders stay.

> [!question] Novel application  
> A finance company owns a loan that makes one payment of 1,210 in two years. It borrows 1,040 for one year at a time.
>
| Rate | 1 year | 2 years | 10 years |
| --- | --- | --- | --- |
| Today | 4% | 6% | 6.5% |
| After the shock | 8% | 7% | 6.5% |
>
> The finance chief says: "The borrower is AAA, and we have a hedge that pays when the 10-year rate rises. We are safe."
>
> 1. Find the loan's price and the market-value equity, before and after.
> 2. If the company pays 8% in both years, what is left after repaying its debt?
> 3. Assess both of the chief's reassurances.

> [!check]- Answer & Why  
> **1. Price and equity**
>
|  | Price | Equity |
| --- | --- | --- |
| Before | $1210/1.06^2 = 1076.90$ | 36.90 |
| After | $1210/1.07^2 = 1056.86$ | 16.86 |
>
> The loan uses the 2-year rate because its only payment is two years away. More than half the equity cushion disappears.
>
> **2. Two-year outcome.** Debt grows to $1040 \times 1.08^2 = 1213.06$, so $1210 - 1213.06 = -3.06$. At a steady 4% the company would have kept $1210 - 1040 \times 1.04^2 = 85.14$. Unpaid interest is added to the borrowing here, which is why the debt compounds.
>
> **3. Reassurances.** The AAA rating speaks to whether the 1,210 will be paid, not to funding cost or today's price. The hedge pays nothing because the 10-year rate did not move. The exposure sits at 1 year (funding) and 2 years (loan value), so an offsetting position would need to respond to those rates, and could itself require cash if they moved the other way.

---

### Retention Anchors

**Core primitives**

- **Yield curve:** today's rates plotted against time until payment, for comparable default risk and one currency.
- **Maturity-specific discount rate:** the rate $r_t$ for a payment due in $t$ years.
- **Upward-sloping / inverted:** long rates above short rates / short rates above long rates.

**Causal edges**

- Payment date → its rate → its present value → summed price.
- Short rate up → funding cost up → margin on fixed-rate lending down.
- Rate for an asset's date up → asset price down → equity down.
- Funding withdrawn → forced sale → realised loss → further pressure and possible contagion.

**Boundary conditions**

- The curve used here gives rates for single payments. Published government curves often show yields on coupon-paying bonds, which can differ from these.
- Real curves can rise over some dates and fall over others.
- Actual deposit rates often lag the 1-year market rate, which softens the squeeze while depositors stay.
- Riskier borrowers pay more than the government at the same date.
- Inversion describes shape. Price changes depend on how each date's rate *moved*.

## Chapter 2 Synthesis: Bond Prices, Yields and the Curve

All names and numbers below are invented for practice. Assume annual payments and no default.

**Check these three ideas first**, because everything below builds on them:

1. **Present value:** what a future payment is worth today, found by dividing it by (1 + rate)^years.
2. **Equity:** what your assets are worth minus what you owe.
3. **Liquidity vs. solvency:** liquidity asks "can I pay cash when it is due?" Solvency asks "are my assets worth at least what I owe?"

If any of these feels shaky, try explaining it with a payment of 105 due in one year at a 5% rate. It is worth 100 today.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Bond contract"] --> B["List of dated payments"]
    C["Yield curve: one rate per date"] --> D["Discount each payment"]
    B --> D
    D --> E["Add present values: price"]
    E --> F["Yield: the single rate that gives this price"]
    G["Rates change"] --> C
    G --> H["Reprice every payment"]
    H --> I["Price change"]
    J["Maturity and coupon: when value arrives"] --> I
    I --> K["Equity changes"]
    G --> L["Funding cost changes"]
    L --> M["Margin and cash needs"]
    M --> N["Forced sale if cash is short"]
    N --> O["Loss becomes realised"]
    I --> O
```

Read it as one story: **payments → price → yield → price change → effect on you.**

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when... | Use the second when... | What goes wrong if you swap them |
| --- | --- | --- | --- |
| **Coupon rate** vs. **yield** | finding the cash paid | linking those payments to a price | You discount at the wrong rate |
| **Yield** vs. **curve rates** | summarising one bond's price in one number | pricing each payment by its date | You treat one bond's blended rate as the rate for every date |
| **Yield** vs. **return earned** | describing the rate built into today's price | measuring what you actually got | You assume an early sale still earns the yield |
| **Money change** vs. **percentage change** | finding the loss on the amount you hold | comparing sensitivity per unit invested | An expensive bond can look riskier only because it costs more |
| **Curve shape** vs. **curve movement** | comparing short and long rates today | working out whether a price rose or fell | "Inverted" gets misread as "long rates fell" |
| **Unrealised** vs. **realised loss** | the price fell and you still hold the bond | you sold at the lower price | You think not selling means no loss in value |
| **Liquidity** vs. **solvency** | checking cash against deadlines | checking asset value against debts | You pass one test and assume you passed both |

### Interleaved Practice Set

Before calculating, say which question you are answering: **price, yield, sensitivity or survival**.

> [!question] Problem 1: Two dates, two rates  
> The 1-year rate is 3% and the 2-year rate is 5%. A 2-year bond has face value 1,000 and a 4% coupon.
>
> a) What is its price?  
> b) Is it at par, premium or discount?  
> c) Without solving exactly, is its yield below 3%, between 3% and 4%, between 4% and 5%, or above 5%?

> [!check]- Answer & Why  
> **a)** 40 / 1.03 + 1,040 / 1.05² = 38.84 + 943.31 = **982.15**
>
> **b)** **Discount**, because the price is below 1,000.
>
> **c)** **Between 4% and 5%.** At a 4% yield the price would be 1,000, which is too high. At 5% it would be 981.41, slightly too low. So the yield is just under 5%.
>
> **Why:** most of the cash arrives in year 2, so the single yield sits close to the 2-year rate. It is not the simple average of 3% and 5%.

> [!question] Problem 2: Who loses most?  
> You can put 1,000,000 into **one** of these bonds. All yield 5%, and all yields then jump to 6%.
>
> - A: 2-year zero-coupon bond (one payment, at the end)
> - B: 5-year zero-coupon bond
> - C: 5-year bond with an 8% coupon, face value 1,000
>
> Predict the ranking first. Then calculate each loss.

> [!check]- Answer & Why  
> **Ranking, largest loss first: B, C, A.**
>
| Bond | Price change | Loss on 1,000,000 |
| --- | --- | --- |
| A | down 1.88% | about 18,800 |
| B | down 4.63% | about 46,300 |
| C | 1,129.88 → 1,084.25, down 4.04% | about 40,400 |
>
> **Why:** B waits longer than A. C pays more of its value early than B does.
>
> **Trap:** per bond with face value 1,000, C falls by 45.64 and B by only 36.27. But C costs more. With equal money invested, B loses more.

> [!question] Problem 3: "I locked in 5%"  
> Mira buys a 3-year zero-coupon bond, face value 1,000, at a 5% yield. One year later she must sell. The rate for the remaining 2 years is now 7%. What did she earn that year?

> [!check]- Answer & Why
>
> - Purchase price: 1,000 / 1.05³ = 863.84
> - Sale price: 1,000 / 1.07² = 873.44
> - Return: 873.44 / 863.84 − 1 = **1.11%**, not 5%
>
> **Why:** one year of waiting pushed the price up, but the higher rate pushed it down and took away most of the gain. Had she held to maturity, with no default, she would have earned 5% a year on this zero-coupon bond.

> [!question] Problem 4: The curve turns over  
> A bank holds 3-year zero-coupon bonds bought for 100 million at a 5% yield. Their total face value is 115.76 million. It owes depositors 92 million, so equity is 8 million.
>
> The 1-year rate moves from 3% to 6%. The 3-year rate moves from 5% to 5.5%. Deposits now cost the 1-year rate. Ignore the passage of time when repricing.
>
> a) The curve is now inverted. Did the bonds gain or lose value?  
> b) Compare yearly interest earned at the purchase yield with yearly deposit cost.  
> c) Depositors withdraw 30 million, and the bank sells bonds at the new market price. Is it still solvent?

> [!check]- Answer & Why  
> **a)** They **lost** value: 115.76 / 1.055³ = **98.59 million**, a loss of 1.41 million. Equity falls to 6.59 million. "Inverted" describes the shape. The 3-year rate still **rose**.
>
> **b)** Before: 5.00 − 2.76 = **+2.24 million**. After: 5.00 − 5.52 = **−0.52 million**. The zero-coupon bonds also pay no cash until year 3, so cash for deposit interest must come from elsewhere.
>
> **c)** **Yes, on these numbers.** Assets are 68.59 million and deposits are 62 million, leaving 6.59 million. About 0.43 million of the loss is now realised. Selling at market value does not lower market-value equity again. This assumes the sale itself does not push the price down.

**Checkpoint:** explain aloud why Problem 4(a) and Problem 4(b) are two *different* harms. One comes from the 3-year rate, the other from the 1-year rate.

### Novel Transfer Challenge

> [!question] The scholarship promise  
> A foundation has promised to pay 1,000,000 in exactly 10 years. It holds 700,000 of 2-year zero-coupon bonds.
>
> Today the 2-year rate is 4% and the 10-year rate is 5%. Suddenly they fall to 3.5% and 4%.
>
> A trustee says: "Great news. Rates fell, so our bonds went up."
>
> a) Is the trustee right about the foundation's position? Measure **surplus**: assets minus the present value of the promise.  
> b) What if the 700,000 had been in 10-year zero-coupon bonds instead?  
> c) What risk remains with the 2-year bonds, even if rates stop moving today?
>
> Hint: a promise you owe can be priced like a bond.

> [!check]- Answer & Why  
> **a) No.** The bonds rose, but the promise grew much more.
>
|  | Before | After |
| --- | --- | --- |
| Promise: 1,000,000 discounted 10 years | 613,913 | 675,564 |
| 2-year bonds | 700,000 | 706,780 |
| **Surplus** | **86,087** | **31,216** |
>
> **b)** The 10-year bonds would rise to about **770,296**, making surplus **94,732**. Their value arrives when the promise is due, so both respond to the same 10-year rate. Surplus can still change, because the bonds are worth more today than the promise.
>
> **c)** **Reinvestment risk.** The 2-year bonds pay out 8 years before the promise is due. The foundation does not yet know what rate it will get for those 8 years.
>
> **The big idea:** "rates fell" is not automatically good news. Price **both sides**, what you own and what you owe, and compare when each one's cash is dated.

**You have this chapter when** you can take a new situation, list the dated cash on both sides, pick a rate for each date, reprice after a change, and then check both equity and cash.


# Duration, Convexity and Portfolio Exposure

## Deriving the Shortcut for a Single Payment

## Deriving the Shortcut for a Single Payment

### Advance Organizer

In March 2023, Silicon Valley Bank disclosed an after-tax loss of about $1.8 billion on roughly $21 billion of bonds it had sold. Market interest rates had risen sharply, so older, lower-rate bonds were worth less. Depositors rushed to withdraw, and regulators closed the bank within days.

A risk analyst needs to answer quickly: **if rates move by this much, roughly what percentage of value does a bond lose?** The bank's bonds made many payments. This unit builds the simpler starting block, a bond with **one** payment.

**Goal.** Derive a one-line estimate of the price change, use it, and test it against the exact price.

**You will need:**

- **Small-change shortcut:** when $x$ is close to zero, $(1+x)^n \approx 1 + nx$.
- **A bond as dated promises:** a zero-coupon bond is a single promise, paying face value $F$ after $T$ years with nothing in between.
- **Bump and reprice:** change the yield, recalculate the price, and compare it with the old price.

**Use this procedure when** there is one payment, the price is $P = F/(1+y)^T$ (yield $y$ compounding once a year), and the yield change $\Delta y$ is small.

> [!question] Entry Prediction  
> A zero-coupon bond pays $1,000 in 10 years. Its yield rises from 4% to 5%, which is 1 percentage point, or 100 basis points. Does its price fall by about **1%**, about **9%**, or about **25%**? Commit to a guess and a reason.

> [!check]- Answer & Why  
> About **9%**. The tempting answer is 1%, matching the rate move. But the higher rate is applied in **each of the 10 years** of discounting, so its effect builds up to roughly ten times as much.

### Conceptual Why + Worked Example

#### Start concrete: reprice it

$$
P_{\text{old}} = \frac{1000}{1.04^{10}} = 675.56 \qquad P_{\text{new}} = \frac{1000}{1.05^{10}} = 613.91
$$

The price falls from $675.56 to $613.91, a change of **−9.13%**. This is bump and reprice, and it is exact for this formula. The shortcut aims to explain *why* the answer is near 10%, the bond's number of years.

#### The route

```mermaid
flowchart TD
    A["Price of one payment: F / (1+y)^T"] --> B["Divide new price by old price: F cancels"]
    B --> C["Factor out (1+y): only x = Δy / (1+y) is left"]
    C --> D["Exact ratio: 1 / (1+x)^T"]
    D --> E["Shortcut 1: (1+x)^T is about 1 + Tx"]
    E --> F["Shortcut 2: 1 / (1+Tx) is about 1 - Tx"]
    F --> G["Estimate: % price change is about -T/(1+y) × Δy"]
    D --> H["Exact repricing"]
    G --> I["Compare the two"]
    H --> I
```

Everything down to the "exact ratio" box is exact. Approximation enters only at the two shortcuts.

#### The derivation, with reasons

**Step 1. Compare new with old.** A percentage change depends on the ratio of new to old.

$$
\frac{P_{\text{new}}}{P_{\text{old}}} = \frac{F/(1+y+\Delta y)^T}{F/(1+y)^T} = \frac{(1+y)^T}{(1+y+\Delta y)^T}
$$

*Why:* $F$ cancels, so a $1,000 bond and a $1 billion bond with the same $T$ and $y$ lose the same **percentage**.

**Step 2. Factor the new bracket.**

$$
1+y+\Delta y = (1+y)\left(1+\frac{\Delta y}{1+y}\right)
$$

*Why:* this pulls out a copy of $(1+y)^T$ that cancels with the top. Writing $x = \Delta y/(1+y)$ leaves

$$
\frac{P_{\text{new}}}{P_{\text{old}}} = \frac{1}{(1+x)^T}
$$

In our example, $x = 0.01/1.04 = 0.009615$.

**Step 3. Apply the small-change shortcut.**

$$
\frac{1}{(1+x)^T} \approx \frac{1}{1+Tx}
$$

*Why:* $x$ is small, so we drop the pieces containing $x^2$, $x^3$ and so on.

**Step 4. Move the change out of the denominator.** Let $u = Tx$. Expanding gives $(1+u)(1-u) = 1 - u^2$. If $u$ is small, $u^2$ is tiny, so this product is nearly 1 and therefore

$$
\frac{1}{1+u} \approx 1-u
$$

**Step 5. Subtract 1 to get the percentage change.**

$$
\boxed{\frac{P_{\text{new}}-P_{\text{old}}}{P_{\text{old}}} \approx -\frac{T}{1+y}\,\Delta y}
$$

This is the **first-order price-change rule**. "First-order" means we keep the part proportional to $\Delta y$ and discard the parts with $\Delta y^2$ or higher powers.

The multiplier $D = T/(1+y)$ is called the **modified duration of a zero-coupon bond**. It is approximately the percentage price change for each 1 percentage point change in yield. The minus sign records that price and yield move in opposite directions.

#### Use it, then test it

1. **Multiplier:** $D = 10/1.04 = 9.615$.
2. **Change in decimals:** 100 basis points is $\Delta y = +0.01$.
3. **Estimate:** $-9.615 \times 0.01 = -0.09615$, or **−9.62%**.
4. **Estimated price:** $675.56 \times (1-0.09615) = 610.61$.
5. **Exact check:** $613.91, or −9.13%.

**The shortcut does not return the exact new price.** Here it is $3.31 too low per bond. Repeating the test with other yield changes shows how far to trust it:

| Yield change | Estimate | Exact | Gap (percentage points) |
| --- | --- | --- | --- |
| +10 basis points | −0.96% | −0.96% | about 0.005 |
| +100 basis points | −9.62% | −9.13% | 0.49 |
| +300 basis points | −28.85% | −24.75% | 4.09 |
| −100 basis points | +9.62% | +10.14% | 0.53 |

The gap is tiny for a small move and much larger for a big one. In all four tests, the exact price is above the estimated price.

This also explains what you saw when bumping and repricing: **longer bonds swing harder** because $T$ sits on top of the multiplier.

### Faded Example

A bank's only assets are zero-coupon government bonds with a market value of $50 million, $T = 8$ and $y = 2\%$. It owes depositors $44 million, so its equity is $6 million. The yield jumps to 4%.

> [!question] Fill the missing steps
>
> 1. $\Delta y = $ ______ (as a decimal)
> 2. $D = $ ______ / ______ $=$ ______
> 3. Estimated percentage change $=$ ______
> 4. Estimated loss on $50 million $=$ ______
> 5. Exact ratio $= (1.02/1.04)^8 = 0.8561$, so the exact loss is ______
> 6. Using the exact loss, equity is now ______
>
> The government is still expected to pay every bond in full. Why is the bank in danger anyway?

> [!check]- Answer & Why
>
> 1. $\Delta y = 0.02$.
> 2. $D = 8/1.02 = 7.843$. Use the **starting** yield, because the change is measured from there.
> 3. $-7.843 \times 0.02 = -15.69\%$.
> 4. About $7.84 million.
> 5. $1 - 0.8561 = 14.39\%$, or about $7.19 million. The estimate overstates the loss by about $0.65 million.
> 6. $6 - 7.19 = -1.19$ million. The assets are now worth less than the deposits.
>
> **Why the danger:** full repayment arrives in 8 years, but depositors can ask for money today. A forced sale happens at today's market value, turning the paper loss into a real one. Depositors who see the shortfall have a reason to run first, so the cash problem and the balance-sheet problem feed each other.
>
> A government backing or a top credit rating speaks to the chance of **default**. It does not stop the market price falling when rates rise.

### Boundary Conditions & Failure Modes

**Large moves and long maturities.** Both shortcuts need $T \times x$ to be small, so a modest-looking rate move can be too large for a long bond. At $y = 4\%$ and $T = 30$:

| Yield change | Estimate | Exact |
| --- | --- | --- |
| +2 percentage points | −57.7% | −43.5% |
| +4 percentage points | −115.4% | −67.8% |

The second estimate implies a negative price, which is impossible for this bond. Reprice exactly when the move is large or precision matters.

**Other limits:**

- **Several payments.** A coupon bond has payments at different dates, so there is no single $T$ to insert. Do not simply use its final maturity.
- **Different pricing formula.** The $(1+y)$ in the denominator comes from once-a-year compounding. With another formula, derive the rule again.
- **Which yield moved.** Use the change in the yield for this bond's maturity. A news report about a short-term rate may not tell you that.
- **Doubtful repayment.** The rule translates a yield change into a price change under a fixed promised payment. It does not tell you whether that payment will be made.
- **Time passing.** The comparison is immediately before and after a shock. It leaves out the price change from moving closer to maturity.

### Exit Check (Unassisted Problem & Transfer)

> [!question] 1. Unassisted problem  
> A fund holds $20 million (market value) of zero-coupon bonds with $T = 12$ and $y = 5\%$. The yield rises by 75 basis points. Estimate the percentage and money change. Then reprice exactly and state the size and direction of the estimate's error.

> [!check]- Answer & Why  
> $D = 12/1.05 = 11.43$ and $\Delta y = 0.0075$.
>
> **Estimate:** $-11.43 \times 0.0075 = -8.57\%$, a loss of about $1.71 million.
>
> **Exact:** $(1.05/1.0575)^{12} - 1 = -8.19\%$, a loss of about $1.64 million.
>
> The estimate overstates the loss by about $0.07 million, because the derivation discarded the higher-power pieces. If you got −857%, you entered 75 basis points as 0.75 instead of 0.0075.

> [!question] 2. Transfer  
> A company treasurer puts $10 million, needed for bills next month, into a top-rated 25-year zero-coupon bond yielding 4%. She says, "The rating is excellent, so the money is safe."
>
> (a) Test her claim against an immediate 1.5 percentage point rise in the yield.
>
> (b) What is the longest maturity for which the **estimated** loss from that shock is no more than 6%?

> [!check]- Answer & Why  
> **(a)** $D = 25/1.04 = 24.04$, so the estimate is $-24.04 \times 0.015 = -36.06\%$, about $3.61 million. The move is large for so long a bond, so reprice: $(1.04/1.055)^{25} - 1 = -30.09\%$, about **$3.01 million**.
>
> Her claim fails. The rating concerns whether the issuer will pay in 25 years, while her bills require a sale next month at whatever price the market offers.
>
> **(b)** Solve $\dfrac{T}{1.04} \times 0.015 = 0.06$, giving $T = 4.16$ years. The exact loss at that maturity is slightly under 6%. A loss is still possible, so a shorter maturity reduces this risk without removing it at 4.16 years.

### Retention Anchors

**Decision triggers**

- One payment and a small yield move: use $-\dfrac{T}{1+y}\Delta y$.
- A large move, a long maturity or a decision that depends on precision: reprice exactly.
- Several payments: this rule is not enough yet.

**Invariants**

- Yield up means price down.
- With the same starting yield, a longer zero has a larger multiplier.
- Face value changes the money amounts, but not the percentage change.

**Error traps**

- Treating a 1 point rate rise as a 1% price fall.
- Entering 100 basis points as 1 instead of 0.01.
- Using $T$ without dividing by $(1+y)$.
- Calling the estimate the exact new price.
- Reading a high credit rating as protection against rate moves.

**Next:** *Duration as a Balance Point* takes up what "how many years" can mean when a bond pays on several dates.

## Duration as a Balance Point

## Duration as a Balance Point

### Advance Organizer

In 2022, interest rates rose sharply. At the end of that year, Silicon Valley Bank (SVB) held about $91 billion of mostly government-backed bonds in one portfolio. Their market value was about $15 billion below the value on the bank's books, while the bank's total equity was about $16 billion.

In March 2023, SVB sold other bonds at a loss of about $1.8 billion and announced plans to raise new money. Depositors, many with balances above the government guarantee limit, then tried to withdraw $42 billion in one day. Regulators closed the bank the next morning.

```mermaid
flowchart LR
    A["Yields rise"] --> B["Present values of future payments shrink"]
    B --> C["Bond market value falls"]
    C --> D["Assets minus liabilities shrinks"]
    D --> E["Depositors fear a shortfall"]
    E --> F["Withdrawals surge"]
    F --> G["Forced bond sales"]
    G --> H["Paper loss becomes realized loss"]
    H --> E
```

This unit answers the question behind arrow B → C: **how hard does a given bond fall when its yield rises?**

- **You already have (ch03.it01):** for a single payment due in $T$ years, modified duration is $T/(1+y)$, where $y$ is the yield.
- **You also have (ch00.it07):** a weighted average counts each value in proportion to its weight.
- **You add now:** the same measure for a bond with many payments.

Assumed throughout: payments are annual, compounding is annual, one yield discounts every payment, and promised payments arrive.

> [!question] Entry Prediction  
> Two bonds both mature in 3 years and both yield 10%.
>
> - Bond A pays nothing until one payment at year 3.
> - Bond B pays $100 at years 1 and 2, then $1,100 at year 3.
>
> If both yields rise by the same small amount, does A fall more, B fall more, or do they fall by the same percentage? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **A falls by a larger percentage.** All of A's value waits until year 3. Part of B's value arrives at years 1 and 2, and near payments are less sensitive to the yield than far ones. The same maturity does not mean the same sensitivity.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: Bond B is three small zero-coupon bonds

As in ch02.it01, a bond is a bundle of dated promises. Each promise can be treated as its own zero-coupon bond. Find what each one is worth today, then ask what **share** of the bond's price it makes up. That share is its **present-value weight**.

**Worked example** (face value $1,000, coupon 10%, yield 10%):

| Year $t$ | Payment | Present value | Weight | $t \times$ weight |
| --- | --- | --- | --- | --- |
| 1 | $100 | $100/1.10 = 90.91$ | 0.0909 | 0.0909 |
| 2 | $100 | $100/1.21 = 82.64$ | 0.0826 | 0.1653 |
| 3 | $1,100 | $1100/1.331 = 826.45$ | 0.8264 | 2.4793 |
| **Total** |  | **$1,000.00** | **1.000** (rounded) | **2.7355** |

1. **Discount each payment**, because a dollar received later is worth less today.
2. **Divide each present value by the price**, because a piece's pull on the bond's percentage change depends on how much of the price it is.
3. **Average the dates using those weights:** 2.74 years. This is the **Macaulay duration**.
4. **Divide by $1+y$:** $2.7355/1.10 = 2.487$. This is the bond's **modified duration**.
5. **Use it.** The yield rises 10 basis points ($\Delta y = 0.001$). The price change is about $-2.487 \times 0.001 = -0.249\%$, or $-\$2.49$. Repricing all three payments at 10.10\% gives $-\$2.48$.

#### Representational: the payments on a beam

Picture a beam marked in years. At each payment date, place a coin stack sized by that payment's **present value**. The point where the beam balances is the Macaulay duration. For Bond B it sits at 2.74 years, pulled slightly left of Year 3 by the two small coupon stacks. Bond A has a single stack, so its balance point is directly under Year 3.

<!-- tapestry-visual:start id=ch03.it02.v1 -->
![Two time beams. The coupon bond has two small coin stacks and one large one and balances just before year 3. The zero-coupon bond has one stack and balances exactly at year 3.](Attachments/ch03_it02_v1.jpg)
*Coupons move value earlier, so the coupon bond balances before maturity; the zero balances at maturity.*
<!-- tapestry-visual:end id=ch03.it02.v1 -->

**What maps:** position is payment date, stack weight is present value, and the fulcrum is Macaulay duration.

**Where the analogy breaks:**

- Nothing is paid at the balance point. It is an average date.
- Real weights stay put, but these stacks change size when the yield changes.
- The beam assumes every stack really arrives, so it says nothing about default.

#### Faded example: your turn

> [!question] Fill in the missing steps  
> A 2-year bond has face value $1,000, a 25% coupon and a 25% yield.
>
| Year | Payment | Present value | Weight |
| --- | --- | --- | --- |
| 1 | $250 | $200 | ? |
| 2 | $1,250 | ? | ? |
>
> Find the Macaulay duration, the modified duration and the approximate percentage price change for a 10 basis point rise.

> [!check]- Answer & Why
>
> - Year 2 present value: $1250/1.5625 = \$800$. The price is $1,000.
> - Weights: 0.2 and 0.8, because each is that piece's share of the price.
> - Macaulay duration: $1(0.2) + 2(0.8) = 1.8$ years.
> - Modified duration: $1.8/1.25 = 1.44$.
> - Price change: $-1.44 \times 0.001 = -0.144\%$.

#### Abstract: the invariant rule

Here $\sum_t$ means "add up over every payment date," $P$ is the price and $PV_t$ is the present value of the payment at date $t$.

$$
w_t=\frac{PV_t}{P}, \qquad D_{mac}=\sum_t t\,w_t
$$

$$
D_{mod}=\frac{D_{mac}}{1+y}, \qquad \frac{\Delta P}{P}\approx -D_{mod}\,\Delta y
$$

### First-Principles Mechanism & Misconceptions

#### Why the weighted average appears

Each payment is a zero-coupon bond with modified duration $t/(1+y)$. So its change in money is about:

$$
\Delta PV_t \approx -PV_t \cdot \frac{t}{1+y}\cdot \Delta y
$$

The bond's change is the sum of these pieces. Divide that sum by $P$:

$$
\frac{\Delta P}{P} \approx -\frac{1}{1+y}\left(\sum_t t\,\frac{PV_t}{P}\right)\Delta y
$$

The bracket is $D_{mac}$. The weighted average is not an extra definition laid on top. It falls out of adding up the zeros.

#### Misconception 1: "Duration is just time to maturity"

> [!question] Predict  
> A 30-year bond has a 10% coupon and a 10% yield. Is its Macaulay duration near 30, 20 or 10 years?

> [!check]- Answer & Why  
> **Refute:** it is about **10.4 years**.
>
> **Repair:** coupons arrive for decades before the final repayment, and the far-off face value is heavily discounted. Maturity is the date of the *last* payment. Duration is the value-weighted *average* date. They are equal for a zero-coupon bond, where one payment holds all the weight.

#### Misconception 2: "A bond's duration stays the same whatever its yield is"

> [!question] Predict  
> A promise pays $500 at year 1 and $1,000 at year 10. If its yield is 15% instead of 5%, does its balance point move earlier, move later or stay put?

> [!check]- Answer & Why  
> **Refute:** it moves **earlier**, from 6.07 years to 4.26.
>
| Yield | PV of year 1 | PV of year 10 | Year 10 weight | $D_{mac}$ |
| --- | --- | --- | --- | --- |
| 5% | $476.19 | $613.91 | 56% | 6.07 |
| 15% | $434.78 | $247.18 | 36% | 4.26 |
>
> **Repair:** the higher yield cuts the near payment's value by about 9% and the far one's by about 60%, because the far payment is divided by $(1+y)$ ten times. Weight slides toward today.
>
> **Boundary:** a zero's Macaulay duration always equals its maturity. Its modified duration $T/(1+y)$ still changes with the yield.

#### What duration does not tell you

- **It is not a default measure.** AAA, the top credit rating, is an opinion about repayment. A long AAA bond can still swing hard when yields move. Nor does AAA guarantee low **tail risk** (the chance of rare, very bad outcomes): many AAA-rated mortgage-linked securities lost heavily in 2007–09.
- **It does not make a hedge complete.** An offsetting position sized for small, equal yield moves can still be hurt by unequal moves or margin calls. In 2022, UK pension funds that had borrowed to hedge faced margin calls when government bond yields jumped, forcing asset sales until the Bank of England stepped in.
- **It does not separate cash trouble from value trouble.** In a panic, withdrawals force sales, sales turn paper losses into realized ones, and visible losses cause more withdrawals.
- **It is a small-change approximation** using one yield. When yields for different maturities move by different amounts, one number cannot describe the result.

### Contrasting Cases

**Examples** (all yield 10%; price change is for a 10 basis point rise):

| Bond | Maturity | $D_{mac}$ | $D_{mod}$ | Price change |
| --- | --- | --- | --- | --- |
| 3-year zero | 3 | 3.00 | 2.73 | about −0.27% |
| 3-year, 10% coupon | 3 | 2.74 | 2.49 | about −0.25% |
| 10-year, 10% coupon | 10 | 6.76 | 6.14 | about −0.61% |
| 30-year, 10% coupon | 30 | 10.37 | 9.43 | about −0.94% |

**Non-examples** (all for the 3-year, 10% coupon bond):

| Calculation | Result | Verdict |
| --- | --- | --- |
| Date of last payment | 3.00 | Maturity, which ignores earlier payments |
| Plain average of dates 1, 2, 3 | 2.00 | Ignores payment size |
| Dates weighted by undiscounted dollars | 2.77 | Ignores present value |
| Dates weighted by present value | 2.74 | **Macaulay duration** |

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking up, explain why a coupon bond's modified duration is a weighted average of its payment dates, divided by $1+y$.

> [!check]- Answer & Why  
> Each payment is a zero with modified duration $t/(1+y)$. The bond's money change is the sum of the pieces' changes. Dividing by the price turns each piece's value into its weight $PV_t/P$. The shared $1/(1+y)$ factors out, leaving $\sum_t t\,w_t$.

> [!question] 2. Discrimination  
> At a 10% yield, compare a 5-year zero with a 6-year, 15% coupon bond whose Macaulay duration is 4.51 years. Which has the larger percentage fall for the same small yield rise?

> [!check]- Answer & Why  
> **The 5-year zero.** Its modified duration is $5/1.1 = 4.55$, against $4.51/1.1 = 4.10$ for the coupon bond. The longer maturity is misleading because large coupons move value earlier.

> [!question] 3. Novel transfer  
> A lender will receive $400 at the end of each of years 1, 2 and 3. The yield is 10%. Find the price, both durations and the approximate money change if the yield rises 20 basis points.

> [!check]- Answer & Why
>
> - Present values: 363.64, 330.58 and 300.53, so the price is **$994.74**.
> - $D_{mac} = (363.64 + 2\times330.58 + 3\times300.53)/994.74 = 1.94$ years.
> - $D_{mod} = 1.94/1.1 = 1.76$.
> - Change: $-1.76 \times 0.002 \times 994.74 \approx$ **−$3.50**.
>
> The loan matures in 3 years but balances before year 2, because much of its value is repaid early.

> [!question] 4. Judge the claim  
> A treasurer says: "Our bonds are AAA and we can wait for repayment, so a long duration is no danger." The bank's deposits can be withdrawn at any time. What is wrong?

> [!check]- Answer & Why
>
> - AAA addresses default, not the fall in market value when yields rise.
> - Waiting works only if the bank is never forced to sell. Withdrawable deposits can force a sale at today's market value.
> - A long duration means a larger fall for a given small rise, which can eat into equity and itself trigger the withdrawals.

> [!question] 5. Spiral link (ch02.it03)  
> By bumping and repricing, you found that lower-coupon bonds swing harder than higher-coupon bonds of the same maturity and yield. Explain this with the beam.

> [!check]- Answer & Why  
> A lower coupon puts smaller stacks on the early dates, so more of the weight sits at maturity. The balance point moves right, duration rises and the percentage price change grows.

### Retention Anchors

**Primitives**

- **Present-value weight:** one payment's share of the bond's price.
- **Macaulay duration:** the value-weighted average payment date, in years.
- **Modified duration:** $D_{mac}/(1+y)$, the approximate percentage price fall per 1 percentage point rise in yield, applied to small changes.

**Causal edges**

- Higher coupon → more weight on early dates → shorter duration.
- Higher yield → distant payments lose more weight → shorter duration (for a bond with several payments).
- Longer duration → larger percentage price change for the same small yield move.

**Refuted**

- ✗ Duration is maturity. ✓ They match for a zero-coupon bond; coupons pull duration earlier.
- ✗ Duration is fixed. ✓ It depends on the yield.
- ✗ AAA, hedged or "only illiquid" means safe. ✓ Each leaves a route to loss.

## Dollar Exposure: DV01 and Portfolios

## Dollar Exposure: DV01 and Portfolios

### Advance Organizer

On 8 March 2023, Silicon Valley Bank announced that it had sold about $21 billion of bonds to raise cash, taking a loss of about $1.8 billion after tax. Depositors rushed to withdraw, and the bank was closed on 10 March.

The bank had reported the duration of those bonds as about 3.6 years. "3.6 years" does not sound alarming. Treated as modified duration, however, 3.6 on $21 billion means roughly **$7.6 million of value lost for every 0.01 percentage point rise in yields**. The failure had several causes. This unit covers one of them: how to turn a list of bonds into dollars at risk.

**Goal.** Given a holdings list you have never seen, you will:

1. find each position's dollar sensitivity (a **position** is the amount of one bond you hold),
2. add them up,
3. state the estimated loss when every yield moves by the same amount,
4. name the largest contributor.

**What you need already**

- **Duration (previous unit).** Modified duration is Macaulay duration divided by (1 + yield per period), and it gives the approximate percentage price change for a 1 percentage point change in yield.
- **Basis point (bp).** 1 bp = 0.01 percentage point = 0.0001 as a decimal.
- **Weighted average.** Each item counts in proportion to its weight.

**When to use this.** Use it when you hold several interest-bearing positions and need to know how much money a small rate move puts at risk, and where that risk sits.

> [!question] Entry Prediction  
> A fund owns two bonds:
>
> - Bond X: $90 million market value, modified duration 2
> - Bond Y: $10 million market value, modified duration 15
>
> Every yield rises by 1 percentage point. Which bond loses more dollars? Is the portfolio's duration (2 + 15) / 2 = 8.5?

> [!check]- Answer & Why  
> **X loses more.** X falls about 2% of $90M = $1.8M. Y falls about 15% of $10M = $1.5M.
>
> **The portfolio duration is not 8.5.** The total loss is $3.3M on $100M, or 3.3% for a 1 point rise, so the portfolio duration is 3.3.
>
> Duration is a *percentage* sensitivity. To get dollars you must multiply by *how much money is there*. A simple average acts as if $50M sat in each bond.

### Conceptual Why + Worked Example

#### Why the steps work

Percentages of different amounts cannot be added directly. A 2% loss on $90M and a 15\% loss on $10M do not make a 17% loss. Dollar losses *can* be added. So the method converts every position into dollars first.

**Concrete.** You own $10 million of a bond with modified duration 6. Yields rise 1 bp, which is 0.01 percentage point. The price falls about 6 × 0.01\% = 0.06\%. On $10 million, that is **$6,000**.

**Named.**

- **DV01** ("dollar value of one basis point") is that $6,000: the approximate dollar change in value for a 1 bp change in yield.
- **Dollar duration** is modified duration × market value, here 6 × $10M = $60M. It is a scaling number, not a likely loss. Divide it by 10,000 to get DV01. (Some sources scale dollar duration differently, so check the convention.)

**General form.** With $V$ as the market value and $D$ as modified duration:

$$
\text{Dollar duration} = D \times V
$$

$$
\text{DV01} = D \times V \times 0.0001
$$

$$
\text{Estimated loss} \approx \text{DV01} \times \text{rise in yield in bp}
$$

A useful shortcut is that **$1 million at duration 1 has a DV01 of $100**.

#### The procedure

```mermaid
flowchart LR
  A["Holdings list"] --> B["Market value of each position"]
  A --> C["Modified duration of each position"]
  B --> D["DV01 of each position, with sign"]
  C --> D
  D --> E["Add the signed DV01s"]
  D --> F["Compare sizes: largest contributor"]
  E --> G["Multiply by shock in bp: estimated loss"]
```

**Sign rule used here:** a position that *loses* when yields rise has a positive DV01. An offsetting position (a hedge) that *gains* when yields rise has a negative DV01.

#### Worked example

Every yield rises 75 bp. The holdings are:

| Position | What the list says |
| --- | --- |
| A: government notes | Market value $80M, modified duration 1.8 |
| B: corporate bond | Market value $30M, Macaulay duration 6.3, yield 5% (annual) |
| C: AAA government long bond | Face value $15M, price 80 per 100 of face, modified duration 14 |

**Step 1: Get market values.** A and B are given. C is $15M × 0.80 = **$12M**.  
*Why:* a percentage price change applies to what the bond is worth now, not to the amount repaid at maturity.

**Step 2: Get modified durations.** B needs converting: 6.3 / 1.05 = **6.0**.  
*Why:* the price-change rule uses modified duration, not Macaulay duration.

**Step 3: Compute each DV01.**

| Position | $V$ ($M) | $D$ | DV01 = $V$ (in $M) × $D$ × 100 |
| --- | --- | --- | --- |
| A | 80 | 1.8 | $14,400 |
| B | 30 | 6.0 | **$18,000** |
| C | 12 | 14 | $16,800 |
| **Total** | **122** |  | **$49,200** |

*Why the × 100:* $1,000,000 × 0.0001 = $100.

**Step 4: Apply the shock.** $49,200 × 75 = **$3,690,000 estimated loss**, about 3.0% of $122M.  
*Why:* DV01 is the loss per bp, and there are 75 of them.

**Step 5: Name the largest contributor.** It is **B**, at $18,000 of $49,200 (about 37%).

A is the biggest holding and C has the longest duration, yet neither is the biggest risk. If you had wrongly used C's $15M face value, you would have got $21,000 and named the wrong bond.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 260" width="100%" role="img" aria-label="Three rectangles showing that position B has the largest area, and so the largest DV01, although A is widest and C is tallest" font-family="sans-serif" font-size="13" fill="currentColor">  
<title>(svg_diagram) DV01 as rectangle area</title>  
<text x="20" y="20">(svg_diagram) Width = market value, height = duration, area = DV01</text>  
<line x1="20" y1="210" x2="620" y2="210" stroke="currentColor" stroke-width="1" />  
<rect x="30" y="188.4" width="320" height="21.6" fill="`#5b8def`" fill-opacity="0.55" stroke="`#5b8def`" />  
<rect x="380" y="138" width="120" height="72" fill="`#e8833a`" fill-opacity="0.65" stroke="`#e8833a`" stroke-width="2" />  
<rect x="530" y="42" width="48" height="168" fill="`#3aa876`" fill-opacity="0.55" stroke="`#3aa876`" />  
<text x="190" y="178" text-anchor="middle">A: $14,400 per bp</text>  
<text x="440" y="128" text-anchor="middle">B: $18,000 per bp</text>  
<text x="554" y="34" text-anchor="middle">C: $16,800 per bp</text>  
<text x="190" y="230" text-anchor="middle">$80M wide × 1.8 high</text>  
<text x="440" y="230" text-anchor="middle">$30M × 6</text>  
<text x="554" y="230" text-anchor="middle">$12M × 14</text>  
<text x="320" y="252" text-anchor="middle">Widest is A, tallest is C, largest area is B</text>  
</svg>

#### Cross-check: value-weighted portfolio duration

**Value-weighted portfolio duration** is the weighted average of the durations, using each position's share of total market value as its weight:

$$
D_{\text{portfolio}} = \frac{V_A D_A + V_B D_B + V_C D_C}{V_A + V_B + V_C}
$$

$$
D_{\text{portfolio}} = \frac{80(1.8) + 30(6) + 12(14)}{122} = \frac{492}{122} \approx 4.03
$$

It reproduces the total: 4.03 × $122M × 0.0001 ≈ $49,200.

The simple average is (1.8 + 6 + 14) / 3 ≈ 7.27. That would overstate the risk by about 80%, because it gives the $12M bond the same say as the $80M one.

### Faded Example

Every yield rises 50 bp. Fill in each "?" before opening the answer.

| Position | What the list says | $D$ | Signed DV01 |
| --- | --- | --- | --- |
| D: short-term notes | Market value $200M | 0.9 | +$18,000 |
| E: utility company bond | Market value $50M | 4.4 | ? |
| F: AAA 20-year zero-coupon bond | Market value $6M, yield 5% (annual) | ? | ? |
| G: hedge contract | Gains $15,000 per bp rise in yields | not needed | ? |

> [!question] Complete the calculation
>
> 1. Fill the four blanks (round durations to one decimal).
> 2. Find the total DV01.
> 3. Find the estimated loss.
> 4. Which position adds the most exposure?

> [!check]- Answer & Why
>
> - **E:** 50 × 4.4 × 100 = **+$22,000**.
> - **F:** a zero-coupon bond's Macaulay duration equals its maturity, so $D = 20/1.05 \approx$ **19.0**. DV01 = 6 × 19.0 × 100 = **+$11,400**.
> - **G:** **−$15,000**, negative because it gains when yields rise.
> - **Total:** 18,000 + 22,000 + 11,400 − 15,000 = **$36,400 per bp**.
> - **Loss:** 36,400 × 50 = **$1,820,000**.
> - **Largest contributor:** **E**.
>
> D holds the most money and F has by far the longest duration. E wins because dollar risk depends on the two *multiplied together*.

### Boundary Conditions & Failure Modes

**1. The estimate is for small moves.** DV01 rests on the small-change approximation and on today's values and durations. Treat results for big moves as rough, and recompute after yields have moved.

**2. One shock number assumes all yields move equally.** If they do not, multiply each position's DV01 by *its own* yield change, then add.

**3. A hedge does not remove all risk.** Suppose you add a hedge with DV01 −$49,200 to the worked example. The total DV01 is zero. But if the bond yields rise 50 bp while the yield driving the hedge rises only 30 bp:

$$
\text{Net loss} \approx 49{,}200 \times 50 - 49{,}200 \times 30 = \$984{,}000
$$

A zero total DV01 protects against the equal move it was built for, not against every move.

**4. A AAA rating does not mean a small loss is guaranteed.** A rating is an opinion about default, meaning how likely payments are to be missed. It does not measure price sensitivity. Bond C is AAA, yet a 100 bp rise takes about $1.68M, or 14% of its value, with every payment still expected on time. A top rating also does not rule out a rare, severe credit loss.

**5. Weights break down when net value is near zero.** Some hedge contracts have large DV01 but little or no market value, so a value-weighted duration misses them or becomes meaningless. **Add DV01s instead.**

**6. DV01 measures value, not cash.** It does not tell you whether you will be forced to sell. In a panic, losses and cash shortages feed each other: lower asset values shrink equity, worried depositors withdraw, the bank makes forced sales, and the losses become real. "It is only a cash problem" is not a safe conclusion until you have checked the size of the loss.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Every yield rises 40 bp.
>
| Position | What the list says |
| --- | --- |
| H | Market value $150M, modified duration 0.5 |
| I | Face value $60M, price 95 per 100, modified duration 3.0 |
| J | 10-year zero-coupon bond, market value $20M, yield 6% (annual) |
| K | AAA long bond, market value $5M, modified duration 17 |
>
> Find each DV01, the total, the estimated loss and the largest contributor. A colleague says, "Portfolio duration is about 7.5, and K is our biggest risk." Evaluate both claims.

> [!check]- Answer & Why
>
| Position | $V$ ($M) | $D$ | DV01 |
| --- | --- | --- | --- |
| H | 150 | 0.5 | $7,500 |
| I | 57 | 3.0 | $17,100 |
| J | 20 | 10/1.06 ≈ 9.4 | $18,800 |
| K | 5 | 17 | $8,500 |
| **Total** | **232** |  | **$51,900** |
>
> **Estimated loss:** 51,900 × 40 = **$2,076,000**.
>
> **Largest contributor:** **J**.
>
> **Claim 1 is wrong.** 7.5 is the simple average. The value-weighted figure is 519 / 232 ≈ **2.24**, because most of the money is in low-duration H.
>
> **Claim 2 is wrong.** K has the longest duration but holds only $5M. Its DV01 is less than half of J's.

> [!question] Transfer: a company's hedge  
> A company owns $40M of bonds with modified duration 5. It wants a total DV01 of zero using identical hedge contracts, each of which gains $80 per 1 bp rise in yields and loses $80 per 1 bp fall.
>
> Hedge losses must be paid in cash immediately (a margin call). The company has $500,000 of spare cash.
>
> How many contracts does it need? Then all yields, including the one driving the hedge, **fall** 60 bp. What happens to total value, and what happens to cash?

> [!check]- Answer & Why  
> **Bond DV01:** 40 × 5 × 100 = $20,000.
>
> **Contracts:** solve $80n = 20{,}000$, so $n =$ **250**.
>
> **Value:** the bonds gain about 20,000 × 60 = $1.2M and the hedge loses 80 × 250 × 60 = $1.2M. The net change is about zero.
>
> **Cash:** $1.2M is due now and $500,000 is available, leaving a **$700,000 shortfall**. The bond gain is not spendable cash unless the company sells or borrows.
>
> **Why it matters:** this is a gain–loss timing mismatch. The hedge offset the value change but created a liquidity need. Selling bonds to meet it would also lower the bond DV01, leaving the hedge too large unless it is reduced too.

### Retention Anchors

**Decision triggers**

- "How much do we lose if rates move?" → compute signed DV01s.
- "What is our portfolio duration?" → weight by market value.
- "Where is the risk?" → compare DV01s, not holdings or durations alone.
- "We are hedged." → ask *against which move*, and *who must pay cash when*.

**Invariants**

- DV01 = modified duration × market value × 0.0001.
- Signed position DV01s add to the portfolio DV01.
- $1M at duration 1 ≈ $100 per bp.

**Error traps**

| Trap | Fix |
| --- | --- |
| Averaging durations equally | Use market-value weights |
| Naming the longest bond as the biggest risk | Multiply duration by market value |
| Using face value | Use market value |
| Using Macaulay duration | Convert to modified duration |
| Treating 1 bp as 0.01 | 1 bp = 0.0001 |
| Adding a hedge as positive | A position that gains when yields rise is negative |
| Reading AAA as "price cannot fall much" | Check DV01 separately from the rating |

## Convexity: Where the Straight Line Bends

## Convexity: Where the Straight Line Bends

### Advance Organizer

A bank treasurer holds $100 million (market value) of 10-year zero-coupon government bonds yielding 4\%. Yields jump 3 percentage points (300 basis points). Her modified-duration shortcut says she has lost about $28.8 million. Repricing the bonds exactly gives a different answer, millions of dollars away.

Large moves do happen. US short-term policy rates rose more than four percentage points during 2022, and longer-term yields rose by more than two. In March 2023, Silicon Valley Bank disclosed a large loss on bonds sold after their prices had fallen, and depositors then ran. The bend studied here did not cause that failure. It matters for measuring how big such a loss is.

- **Where you are:** you can estimate a price change with modified duration. Now you test how far that estimate can be trusted.
- **Powers and shortcuts refresher:** when $x$ is small, $(1+x)^n \approx 1+nx$, because the pieces containing $x^2$ and higher powers are tiny.
- **Dollar exposure refresher:** DV01 is the dollar price change for a 1 basis point yield move, and the DV01s of positions add up across a portfolio.
- **Problem solved:** what those discarded tiny pieces do when the rate move is not tiny.

This unit uses annual compounding, writes yields as decimals inside formulas, and assumes every promised payment is made on time.

> [!question] Entry Prediction  
> A 3-year zero pays $100 at maturity and yields 4\%, so its price is $88.90. Its modified duration is $3/1.04 = 2.885$.
>
> The shortcut says a 3-point rise costs 8.65% and a 3-point fall gains 8.65%. Is the **exact** loss bigger, smaller or the same? What about the exact gain? Commit to both, with a reason.

> [!check]- Answer & Why  
> **The loss is smaller (8.18%) and the gain is bigger (9.18%).**
>
> At 7% the price is $100/1.07^3 = 81.63$. At 1% it is $100/1.01^3 = 97.06$.
>
> The shortcut assumes price changes at the same speed at every yield. It does not. As yields rise, each further point removes fewer dollars. As yields fall, each further point adds more.

### Concrete-to-Abstract Model

#### The picture: a curve and a straight line

Plot price against yield and you get a curve that bends. This bend is **price–yield curvature**.

The modified-duration shortcut is a straight line that touches the curve at today's yield and has the same steepness there (a *tangent line*). The picture uses a 10-year zero because its bend is easier to see.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 390" role="img" aria-label="(svg_diagram) Price-yield curve of a 10-year zero lying above its straight-line duration estimate on both sides of 4 percent" style="width:100%;height:auto;font-family:sans-serif;font-size:13px">  
<title>(svg_diagram) Exact price curve versus straight-line duration estimate</title>  
<line x1="70" y1="340" x2="600" y2="340" stroke="currentColor" stroke-width="1" />  
<line x1="70" y1="40" x2="70" y2="340" stroke="currentColor" stroke-width="1" />  
<g fill="currentColor">  
<text x="42" y="272">40</text><text x="42" y="200">60</text><text x="42" y="128">80</text><text x="35" y="56">100</text>  
<text x="62" y="358">0%</text><text x="270" y="358">4%</text><text x="578" y="358">10%</text>  
<text x="315" y="380">Yield</text><text x="20" y="28">Price</text>  
<text x="130" y="68">Rates down: line understates gain</text>  
<text x="222" y="130">Exact price (curve)</text>  
<text x="240" y="265">Duration estimate (straight line)</text>  
<text x="380" y="190">Rates up: line overstates loss</text>  
</g>  
<line x1="278" y1="169" x2="278" y2="340" stroke="currentColor" stroke-width="1" stroke-dasharray="4 4" />  
<polyline fill="none" stroke="`#2563eb`" stroke-width="3" points="70,52 122,86 174,117 226,144 278,169 330,191 382,211 434,229 486,245 538,260 590,273" />  
<line x1="70" y1="75" x2="590" y2="309" stroke="`#d97706`" stroke-width="2.5" />  
<line x1="122" y1="86" x2="122" y2="99" stroke="`#dc2626`" stroke-width="4" />  
<line x1="538" y1="260" x2="538" y2="286" stroke="`#dc2626`" stroke-width="4" />  
<line x1="132" y1="74" x2="123" y2="87" stroke="currentColor" stroke-width="1" />  
<line x1="520" y1="195" x2="537" y2="260" stroke="currentColor" stroke-width="1" />  
<circle cx="278" cy="169" r="5" fill="currentColor" />  
</svg>

The curve sits **above** the line on both sides of the starting point. The vertical gap between them is the **large-shock error**: exact result minus straight-line estimate.

#### Finding the missing piece: two periods

Start with the exact price ratio for a zero with $n$ years left, yield $y$ and yield change $\Delta y$:

$$
\frac{P_{new}}{P_{old}}=\left(\frac{1+y}{1+y+\Delta y}\right)^n=\frac{1}{(1+x)^n},\qquad x=\frac{\Delta y}{1+y}
$$

Here $x$ is just the yield change measured relative to $1+y$.

**Step 1: expand the bracket.** For $n=2$, $(1+x)^2 = 1+2x+x^2$. Call the extra part $u=2x+x^2$, so the ratio is $1/(1+u)$.

**Step 2: get rid of the division.** Multiply out this pair:

$$
(1+u)(1-u+u^2)=1+u^3
$$

When $u$ is small, $u^3$ is very small, so $1/(1+u)\approx 1-u+u^2$.

**Step 3: substitute and keep terms up to $x^2$.** We keep $x^2$ because it is the first piece the straight line ignores.

$$
1-(2x+x^2)+(2x+x^2)^2 \approx 1-2x-x^2+4x^2 = 1-2x+3x^2
$$

So the fractional price change is $-2x+3x^2$. The first term is the duration shortcut. The second is new.

> [!question] Faded step: now do three periods  
> $(1+x)^3 = 1+3x+3x^2+x^3$. Set $u=3x+3x^2+x^3$, apply $1-u+u^2$, and keep terms up to $x^2$. What is the fractional price change?

> [!check]- Answer & Why
>
> $$
> 1-(3x+3x^2)+9x^2 = 1-3x+6x^2
> $$
>
> The change is $-3x+6x^2$. The $x^3$ terms are dropped because they are much smaller than the ones kept. The squared term is positive again, and it is larger for the longer bond.

#### The invariant

| Years $n$ | Straight-line term | Squared term |
| --- | --- | --- |
| 1 | $-x$ | $+1x^2$ |
| 2 | $-2x$ | $+3x^2$ |
| 3 | $-3x$ | $+6x^2$ |
| $n$ | $-nx$ | $+\frac{n(n+1)}{2}x^2$ |

The last row holds for any whole number of years. Written in terms of $\Delta y$:

$$
\frac{\Delta P}{P}\approx -D_{mod}\,\Delta y+\tfrac12 C\,(\Delta y)^2,\qquad C=\frac{n(n+1)}{(1+y)^2}\ \text{(zero-coupon bond)}
$$

$C$ is called **convexity**, a number measuring how strongly price bends. The added piece $\tfrac12 C(\Delta y)^2$ is the **convexity correction**.

A coupon bond is a bundle of zeros. With one yield for all its payments, its convexity is the present-value-weighted average of theirs.

### Worked → Faded Practice + Misconception Repair

#### Worked example: 3-year zero, yield 4% to 7%

| Step | Calculation | Why |
| --- | --- | --- |
| 1. Duration | $3/1.04=2.885$ | Gives the straight line's steepness |
| 2. Straight-line change | $-2.885\times0.03=-8.65\%$ | First estimate |
| 3. Convexity | $3\times4/1.04^2=11.09$ | Measures the bend |
| 4. Correction | $\tfrac12\times11.09\times0.03^2=+0.50\%$ | A square is positive |
| 5. Combine | $-8.65\%+0.50\%=-8.15\%$ | The bend softens the loss |
| 6. Check exactly | $81.63/88.90-1=-8.18\%$ | Only 0.03 points away (rounded figures) |

> [!question] Faded example: the same bond, yield 4% to 1%  
> Steps 1 and 3 are unchanged. Complete steps 2, 4 and 5, then compare with the exact price of $97.06.

> [!check]- Answer & Why  
> Straight line: $-2.885\times(-0.03)=+8.65\%$.
>
> Correction: $\tfrac12\times11.09\times(-0.03)^2=+0.50\%$. Squaring removes the minus sign, so the correction stays positive.
>
> Total: $+9.15\%$. Exact: $97.06/88.90-1=+9.18\%$.

#### Repair 1: "Duration alone works for any size of move"

| Bond and rise in yield (from 4%) | Straight line | Exact | Gap in points |
| --- | --- | --- | --- |
| 3-year, +0.1 point | −0.288% | −0.288% | under 0.001 |
| 3-year, +1 point | −2.88% | −2.83% | 0.05 |
| 3-year, +3 points | −8.65% | −8.18% | 0.48 |
| 10-year, +3 points | −28.85% | −24.75% | 4.10 |

Tripling the move from 1 to 3 points makes the gap about nine times larger, because the correction depends on $(\Delta y)^2$. Longer maturity widens it too. The shortcut is very good for small moves and poor for large moves on long bonds.

#### Repair 2: "Convexity is an extra source of loss"

For a plain bond (fixed payments on fixed dates), the correction is **added** whether yields rise or fall. The bond still loses when yields rise, but it loses *less* than the straight line says. When yields fall, it gains *more*.

#### Repair 3: "A top rating means little can go badly wrong"

AAA is the highest grade rating agencies give, meaning they judge default very unlikely. It does not promise a stable price.

Take a hypothetical AAA 30-year zero, with yields rising from 4% to 7%. Its exact price falls **57%** with no missed payment. This is a severe tail risk (a rare but very damaging outcome).

It also shows the limits of both estimates. The straight line says −87%. Adding the correction says −48%, which now *understates* the loss by about 9 points. For long bonds and large shocks, reprice exactly.

#### Repair 4: "A hedge with matching DV01 removes all risk"

A desk holds $1 million of a 10-year zero. It adds an offsetting position that gains when a 2-year zero's price falls, on $5 million of that bond. Both sides have a DV01 of about $962. Assume both yields start at 4% and move by the same amount.

| Yields move | 10-year holding | 2-year offset | Net |
| --- | --- | --- | --- |
| Up 3 points | −$247,500 | +$276,400 | **+$28,900** |
| Down 3 points | +$340,000 | −$301,400 | **+$38,600** |

Matching DV01 matches the **steepness** at the starting point, not the **bend**. The 10-year bends much more than the 2-year position, so a large move leaves money over.

Here the leftover is a gain. A desk holding the exact opposite positions would lose those amounts in **both** directions despite being "hedged." If the two yields moved by different amounts, there could be a further leftover.

### Exit Check (Production & Transfer)

> [!question] Explain and apply  
> A bank holds $60 million of 2-year zeros and $40 million of 10-year zeros (market values). Both yield 5%, and both yields rise by 2 points.
>
> 1. Estimate the dollar loss using duration alone, then with the convexity correction. Use value-weighted averages for both.
> 2. Explain in two sentences *why* the two estimates differ in that direction.
> 3. A trader holds the reverse of the 10-year holding and nothing else, so she gains exactly what that holding loses. Does the straight line overstate or understate her gain?

> [!check]- Answer & Why  
> **1. Weighted measures**
>
> $D_{mod}=0.6\times\frac{2}{1.05}+0.4\times\frac{10}{1.05}=4.95$
>
> $C=0.6\times\frac{6}{1.05^2}+0.4\times\frac{110}{1.05^2}=43.17$
>
> Duration alone: $-4.95\times0.02=-9.90\%$, a loss of about **$9.90 million**.
>
> Correction: $\tfrac12\times43.17\times0.02^2=+0.86\%$, so the loss is about **$9.04 million**. Exact repricing gives $9.10 million.
>
> **2. Why:** the straight line keeps removing value at the speed that applied at 5%. The true curve flattens as yields rise, so later parts of the move remove less.
>
> **3. Overstates.** The holding loses less than the line predicts, so her mirror-image gain is also smaller. The bend helps the holder of the plain bond and works against whoever holds the reverse.

### Retention Anchors

**Core primitives**

- **Price–yield curvature:** the slope of price against yield changes as yield changes.
- **Convexity correction:** $+\tfrac12 C(\Delta y)^2$, added to the duration estimate.
- **Large-shock error:** exact result minus straight-line estimate.

**Causal edges**

```mermaid
flowchart TD
    A[Larger yield move] --> B[Squared term grows faster than the move]
    C[Longer maturity] --> D[Stronger bend]
    B --> E[Larger straight-line error]
    D --> E
    E --> F[Plain bond: loss overstated, gain understated]
    E --> G[DV01-matched hedge can have a leftover gain or loss]
```

**Boundary conditions**

- The signs above apply to plain bonds with fixed payments, held rather than reversed.
- Duration plus convexity is still an approximation. Reprice exactly when bonds are long or shocks are large.
- A yield-based price estimate says nothing about whether the borrower will pay.
- A portfolio shortcut using one $\Delta y$ assumes all its yields move by that same amount.

## Moving Cash Flows: Prepayment and Extension

## Moving Cash Flows: Prepayment and Extension

### Advance Organizer

In March 2023, Silicon Valley Bank failed after depositors rushed to withdraw. At the end of 2022, most of its largest bond portfolio was government-agency mortgage bonds maturing in ten years or more. Such bonds are unlikely to default, yet they had lost much of their market value as interest rates climbed. [federalreserve](https://www.federalreserve.gov/publications/2023-april-svb-evolution-of-silicon-valley-bank.htm)[federalreserve](https://www.federalreserve.gov/publications/2023-April-SVB-Evolution-of-Silicon-Valley-Bank.htm)

Something else had also changed. The bank's duration figure for that portfolio went from 4.1 years at the end of 2021 to 6.2 years a year later. Buying different bonds can move this figure too, so not all of the rise came from the effect studied here. But one cause is built into mortgages: borrowers may repay early, so the real timing can differ greatly from the contract's final date. [sec](https://www.sec.gov/Archives/edgar/data/719739/000071973923000021/sivb-20221231.htm)

**Where you are in the map**

| Unit idea | Question it answers |
| --- | --- |
| Duration (ch03.it02) | Where is the balance point of the payments? |
| Convexity (ch03.it04) | How does the price line bend? |
| **This unit** | What if the payments **move** when rates move? |

**Refresher (ch03.it04):** convexity is the bend in the price–yield curve. A plain fixed-payment bond gains more from a rate fall than it loses from an equal rise.

**Three words to know first**

- A **mortgage** is a loan to buy a home, with the home as collateral.
- A **mortgage bond** here means a bond whose payments come from a pool of many mortgages.
- A **credit rating** such as **AAA** (the top grade) is an opinion about how likely default is.

> [!question] Entry Prediction  
> Two bonds each cost 100, repay a principal of 100 and pay a coupon of 6 per year. No one defaults.
>
> - **Plain bond:** repays principal in year 5, no matter what.
> - **Toy mortgage bond:** repays in year 5 if rates stay at 6%, in year 2 if rates fall to 4%, and in year 8 if rates rise to 8%.
>
> Which bond gains more when rates fall? Which loses more when rates rise? Commit before reading on.

> [!check]- Answer & Why  
> The **plain bond gains more** and the **mortgage bond loses more**. When rates fall, the mortgage bond's above-market coupons are cut short. When rates rise, its below-market coupons last longer. Its timing changes in the unhelpful direction both times.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one homeowner

Ana owes money on a mortgage at 6%.

- **Rates fall to 4%.** She takes a new, cheaper loan and uses it to pay off the old one (refinancing). Her lender gets the money back early and can now lend it again at only about 4%.
- **Rates rise to 8%.** Her 6% loan is now a bargain. She keeps it as long as she can. Her lender is stuck earning 6% while new loans pay 8%.

This introduces the first new idea.

**Prepayment** means repaying principal earlier than scheduled. A **call right** is a bond issuer's right to repay its bond early at a set price, often 100. In both cases, **the borrower chooses and the lender must accept**.

|  | Prepayment | Call right |
| --- | --- | --- |
| Who chooses | Each homeowner | The bond's issuer |
| How it happens | Gradually, across many loans | Usually one decision for the bond or a block of it |
| Rate-driven reason to use it | Refinance more cheaply | Replace expensive debt |
| Who bears the cost | Mortgage bond holder | Callable bond holder |

#### Representational: three rate worlds

Our toy returns all principal on one date. A real pool returns it in many pieces, but the direction of the effect is the same.

| Year | 1 | 2 | 3–4 | 5 | 6–7 | 8 |
| --- | --- | --- | --- | --- | --- | --- |
| Plain bond, any rate | 6 | 6 | 6 each | **106** | 0 | 0 |
| Mortgage, rates 4% | 6 | **106** | 0 | 0 | 0 | 0 |
| Mortgage, rates 6% | 6 | 6 | 6 each | **106** | 0 | 0 |
| Mortgage, rates 8% | 6 | 6 | 6 each | 6 | 6 each | **106** |

#### Worked Example: the mortgage bond when rates rise to 8%

**Step 1: choose the schedule first.** Rates rose, so Ana and her neighbours stay put. Principal moves to year 8. *Why first:* the discounting is wrong if the dates are wrong.

**Step 2: discount the coupons.** The eight one-year-to-eight-year discount factors at 8% add to 5.7466. So the coupons are worth $6 \times 5.7466 = 34.48$.

**Step 3: discount the principal.** It is worth $100 / 1.08^8 = 54.03$.

**Step 4: add.** The price is $34.48 + 54.03 = 88.51$, a loss of **11.49**.

**Compare:** the plain bond, still ending in year 5, is worth 92.01, a loss of only 7.99.

> [!question] Faded Example: rates fall to 4%
>
> 1. Which schedule applies to the mortgage bond?
> 2. Complete: price $= 6 \times 0.9615 + \underline{\hspace{1cm}} \times 0.9246$
> 3. The plain bond is worth 108.90. Compare the two gains.

> [!check]- Answer & Why
>
> 1. Principal returns in year 2, because refinancing is now attractive.
> 2. $6 \times 0.9615 + 106 \times 0.9246 = 103.77$.
> 3. The mortgage bond gains **3.77** and the plain bond gains **8.90**. The mortgage holder loses six of those 6% payment years after year 2: years 3, 4 and 5 compared with the plain bond.

#### The balance point moves

Recall from ch03.it02 that Macaulay duration is the balance point of the payments' present values.

| Balance point, in years | Rates 4% | Rates 6% | Rates 8% |
| --- | --- | --- | --- |
| Plain bond | 4.5 | 4.5 | 4.4 |
| Mortgage bond | **1.9** | 4.5 | **6.5** |

<!-- tapestry-visual:start id=ch03.it05.v1 -->
![Two time-line beams. On the plain bond the large final payment remains at year 5. On the mortgage bond it moves from year 5 to year 8 and the pivot shifts to the right.](Attachments/ch03_it05_v1.jpg)
*Rates rise: the plain bond keeps its dates, while the mortgage bond's principal slides out and pulls its balance point with it.*
<!-- tapestry-visual:end id=ch03.it05.v1 -->

In the picture, coins stand for payments and the pivot for the balance point. The analogy is rough in two ways: the true balance point weighs **present values**, not coin counts, and a real pool shifts gradually.

This is the second new idea. **Extension risk** is the risk that rising rates push principal later, making the bond more rate-sensitive just when rate rises are hurting it.

#### Abstract: measure it by bump and reprice

The duration formula for fixed payments assumes the dates stay put. So use bump and reprice (ch02.it03): move the rate, **update the schedule**, then reprice. With $P_0$ today's price, $P_-$ the price after rates fall and $P_+$ after they rise:

$$
D=\frac{P_- - P_+}{2P_0\,\Delta y}\qquad C=\frac{P_- + P_+ - 2P_0}{P_0(\Delta y)^2}
$$

Here $\Delta y = 0.02$, or 200 basis points.

|  | Duration $D$ | Convexity $C$ |
| --- | --- | --- |
| Plain bond | 4.22 | about $+23$ |
| Mortgage bond | 3.82 | about $-193$ |

The third new idea is **negative convexity**: the price–yield line bends so that an equal-sized rate move costs more than it pays. Duration tends to **rise as rates rise** and **fall as rates fall**.

**Price against rate, three computed points per bond (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 400" role="img">  
<title>Plain bond bends upward and mortgage bond bends downward (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="400" fill="`#ffffff`" />  
<line x1="70" y1="340" x2="580" y2="340" stroke="`#444444`" />  
<line x1="70" y1="40" x2="70" y2="340" stroke="`#444444`" />  
<g stroke="`#dddddd`">  
<line x1="70" y1="63" x2="580" y2="63" />  
<line x1="70" y1="178.5" x2="580" y2="178.5" />  
<line x1="70" y1="294" x2="580" y2="294" />  
</g>  
<g font-family="sans-serif" font-size="13" fill="`#222222`">  
<text x="36" y="68">110</text>  
<text x="36" y="183">100</text>  
<text x="44" y="298">90</text>  
<text x="90" y="360">4%</text>  
<text x="310" y="360">6%</text>  
<text x="530" y="360">8%</text>  
<text x="290" y="386">Market rate</text>  
<text x="76" y="30">Price</text>  
</g>  
<polyline points="100,76 320,178.5 540,271" fill="none" stroke="`#2b6cb0`" stroke-width="3" />  
<polyline points="100,135 320,178.5 540,311" fill="none" stroke="`#c05621`" stroke-width="3" />  
<line x1="100" y1="76" x2="540" y2="271" stroke="`#2b6cb0`" stroke-dasharray="6 5" />  
<line x1="100" y1="135" x2="540" y2="311" stroke="`#c05621`" stroke-dasharray="6 5" />  
<g fill="`#2b6cb0`"><circle cx="100" cy="76" r="5" /><circle cx="540" cy="271" r="5" /><circle cx="320" cy="173" r="3" /></g>  
<g fill="`#c05621`"><circle cx="100" cy="135" r="5" /><circle cx="540" cy="311" r="5" /><circle cx="320" cy="223" r="4" /></g>  
<circle cx="320" cy="178.5" r="6" fill="`#222222`" />  
<g font-family="sans-serif" font-size="13">  
<text x="112" y="72" fill="`#2b6cb0`">Plain: 108.90</text>  
<text x="112" y="152" fill="`#c05621`">Mortgage: 103.77</text>  
<text x="490" y="258" fill="`#2b6cb0`">92.01</text>  
<text x="490" y="330" fill="`#c05621`">88.51</text>  
<text x="328" y="165" fill="`#222222`">Today: 100</text>  
<text x="300" y="244" fill="`#c05621`">Average: 96.14</text>  
</g>  
</svg>

The solid lines only join computed points; they are not the full curve. The dashed lines show the test. If the average of the two bumped prices is **above** today's price, convexity is positive (plain bond: 100.46). If it is **below**, convexity is negative (mortgage: 96.14).

---

### First-Principles Mechanism & Misconceptions

#### Why it happens

The lender has handed the borrower a choice. The borrower uses it when doing so saves money, which is when it costs the lender.

```mermaid
flowchart TD
  U["Rates rise"] --> U1["Refinancing is unattractive"]
  U1 --> U2["Principal arrives later"]
  U2 --> U3["Balance point moves out"]
  U3 --> U4["Price falls harder"]
  U4 --> S["Pressured holders sell"]
  S -->|"can push yields higher"| U
  D["Rates fall"] --> D1["Refinancing is attractive"]
  D1 --> D2["Principal arrives early"]
  D2 --> D3["Balance point moves in"]
  D3 --> D4["Price gain is limited"]
```

The loop on the left is a **contagion** path. A holder who wants steady rate sensitivity must also sell or add offsetting positions after rates rise. If many do so together, they can amplify the move. How much this matters depends on the market at the time.

#### Boundary conditions

- **Prepayment never fully stops.** People move, sell homes or die even when rates are high.
- **Prepayment is never instant for everyone.** Refinancing has fees and effort, so the limit on gains is soft.
- **Extension has an end.** The loans' contracts set a final date.
- **Penalties matter.** A large enough charge for early repayment weakens the effect.
- **Investors are usually paid for this.** Mortgage bonds tend to offer extra yield in return. Our toy sets both yields at 6% to isolate the timing effect.

#### Misconception 1: "A bond's payment dates are always fixed in advance."

**Predict:** a mortgage bond's final date is 30 years away. Will you wait 30 years for your principal?

**Refute:** usually not. Homeowners repay along the way, at a speed that changes with rates and life events.

**Repair:** some contracts fix **dates**; others fix **rules** that decide the dates. Ask who can change the timing.

#### Misconception 2: "Falling rates help a mortgage bond as much as a plain bond."

**Predict:** you hold $50 million of each toy bond and rates drop 2 points.

**Refute:** the plain holding gains $4.45 million. The mortgage holding gains about $1.89 million.

**Repair:** a price rise depends on keeping the high coupons. Prepayment takes them away when they are most valuable.

#### Misconception 3: "AAA or government backing means low risk of big losses."

**Predict:** nobody in the toy can default. Can it still lose more than 10%?

**Refute:** yes, it lost 11.49%. A rating addresses default, not price swings from rates or timing.

**Repair:** ask two separate questions: "Will I be paid?" and "What is this worth if I must sell before then?" Even the first answer can be badly wrong in rare, severe cases: many AAA-rated mortgage securities were sharply downgraded in 2007–2009.

#### Misconception 4: "Hedging eliminates all risk."

**Worked setup:** you hold $100 million of the mortgage bond. You add an offsetting position that moves exactly opposite to some amount of the plain bond.

**Step 1: match total swings.** The mortgage bond's prices span 15.26 per 100 and the plain bond's span 16.89.

**Step 2: size it.** $100 \times 15.26/16.89 = 90.35$, so offset $90.35 million of plain bond.

**Step 3: rates rise.** Mortgage: $-11.49$. Offset: $+0.9035 \times 7.99 = +7.22$. Net: **$-4.27$ million**.

> [!question] Faded Example: now rates fall 2 points  
> Find the offset's loss and your net result. Which part may demand cash first?

> [!check]- Answer & Why  
> The offset loses $0.9035 \times 8.90 = 8.04$ million. The mortgage bond gains 3.77 million. The net is **−4.27 million** again. The hedge matched the average sensitivity but not the bend. Its losses can also trigger a **margin call** while your mortgage gain is still only a higher price, not cash.

A real case had the same theme, with far more complex securities. Askin Capital told an investor its mortgage strategy was "market neutral", meaning protected against market swings. Its funds had borrowed heavily. In March 1994, margin calls flooded in and lenders sold off nearly all the positions. The SEC also found that the firm had misled investors about performance, so hedging failure is not the whole story. [case-law.vlex.com +2](https://case-law.vlex.com/vid/884522619)

At Silicon Valley Bank, the problem included missing protection. The Federal Reserve's review found it removed hedges while rates were rising. [federalreserve](https://www.federalreserve.gov/publications/2023-April-SVB-Evolution-of-Silicon-Valley-Bank.htm)

#### Misconception 5: "A cash shortage and a worth shortage are separate problems."

A toy bank owns the mortgage bond (100) and 5 in cash. It owes depositors 97, so equity is 8. Rates rise 2 points.

|  | Before | After, at market price | After, at repayment value |
| --- | --- | --- | --- |
| Assets | 105 | 93.51 | 105 |
| Deposits owed | 97 | 97 | 97 |
| Equity | 8 | **−3.49** | 8 |

**Predict:** "We only need time. The bond will repay 100." Is that enough?

**Refute:** time now costs money and has grown longer. Suppose depositors must be paid close to 8%, and the cash earns nothing. The bank pays $97 \times 8\% = 7.76$ a year and receives 6. Repayment has also moved from year 5 to year 8.

If depositors withdraw 20, the bank uses its 5 in cash and must raise 15. It sells $15/0.8851 = 16.95$ of bond principal, locking in a loss of 1.95. If its selling pushes the price lower, the hole deepens.

**Repair:** in a panic, the need for cash forces the question of what assets are worth **now**, and doubts about that worth cause more withdrawals. The two problems feed each other.

---

### Contrasting Cases

Price changes per 100 for a 2-point rate move:

| Case | Rates fall | Rates rise | Verdict |
| --- | --- | --- | --- |
| Plain 5-year bond | +8.90 | −7.99 | Positive convexity |
| Toy mortgage bond | +3.77 | −11.49 | **Negative convexity and extension** |
| **Non-example:** plain 8-year bond | +13.47 | −11.49 | Long, but no extension |

The last two rows lose **exactly the same** when rates rise. The difference shows when rates fall. A plain 8-year bond was always long. The mortgage bond **became** long at the bad time.

**A callable bond** with final date in year 8, callable in year 2, behaves similarly. At 4% the issuer calls it. At 8% the issuer leaves it outstanding.

**When early repayment helps:** suppose you buy the mortgage bond after the rise, for 88.51, expecting year 8. Homeowners unexpectedly move and repay in year 2 while rates remain 8%. Its value rises to 96.43, because you receive 100 sooner. Early payment hurts a holder who paid above the value of getting 100 back, and helps one who bought below 100.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without using the word "convexity", explain why a mortgage bond can lose more from a rate rise than it gains from an equal fall.

> [!check]- Answer & Why  
> Borrowers control the timing. When rates rise they keep their cheap loans, so the holder's below-market payments last longer. When rates fall they refinance, so the holder's above-market payments end sooner. Both responses serve the borrower at the holder's expense.

> [!question] 2. Discrimination  
> Each bond costs 100. Rates move 1 point each way.
>
| Bond | Fall | Rise |
| --- | --- | --- |
| X | +6.2 | −5.7 |
| Y | +2.4 | −5.3 |
| Z | +7.0 | −7.0 |
>
> Which has negative convexity? Does the biggest loss identify it?

> [!check]- Answer & Why  
> **Y.** Its bumped prices average $(102.4+94.7)/2 = 98.55$, below 100. X averages 100.25 (positive). Z averages exactly 100 (no measured bend). Z has the biggest loss but not the negative bend. The **unevenness** between gain and loss matters, not the size of the loss alone.

> [!question] 3. Novel transfer  
> A school fund buys the toy mortgage bond with 100 it needs back in year 5 to pay for a building. What goes wrong if rates fall to 4%? What if they rise to 8%?

> [!check]- Answer & Why  
> **Fall:** the 100 returns in year 2 and must be reinvested at 4%. Over three years it grows to $100 \times 1.04^3 = 112.49$, compared with $100 \times 1.06^3 = 119.10$ at 6%.
>
> **Rise:** the principal is not due until year 8. To get cash at year 5, the fund sells the remaining three years. At 8% they are worth $6 \times 2.5771 + 100 \times 0.7938 = 94.85$, short of 100.
>
> **Why:** the fund's need has a fixed date but the bond's repayment does not.

> [!question] 4. Spiral link (ch03.it02 and ch03.it04)  
> (a) At 8%, why is the mortgage bond's balance point 6.5 years and not 8?  
> (b) An analyst uses only the original 5-year schedule, with modified duration 4.21. What does she predict for a 2-point move, and how wrong is she?

> [!check]- Answer & Why  
> (a) Coupons arrive before year 8. Their present values pull the balance point earlier than the final payment.
>
> (b) She predicts about ±8.42. The actual results are +3.77 and −11.49. She **overstates the price in both directions**: too much gain and too little loss. Her schedule never moved.

---

### Retention Anchors

**Lean primitives**

- **Prepayment or call right:** the borrower may repay early.
- **Extension risk:** higher rates push principal later.
- **Negative convexity:** losses from a rise exceed gains from an equal fall.

**Causal edges**

- Rates up → less refinancing → later principal → higher duration → deeper losses
- Rates down → more refinancing → earlier principal → lower duration → limited gains
- Price falls + withdrawals → forced sale → locked-in losses → possible further withdrawals and selling

**Refuted misconceptions**

- Not every bond has fixed payment dates.
- Falling rates do not help a mortgage bond as much as a comparable plain bond.
- A top rating does not rule out large price losses.
- A hedge can offset one sensitivity and leave the bend.
- In a panic, cash trouble and worth trouble cannot be judged separately.

**Next:** what happens when rates for different maturities move by different amounts.

## Twists and Buckets: Beyond Parallel Shifts

## Twists and Buckets: Beyond Parallel Shifts

### Advance Organizer

**A concrete failure first.** In March 2023, Silicon Valley Bank sold bonds at a large loss to raise cash, depositors rushed to withdraw, and the bank failed within days. Many of those bonds were high-quality, government-backed securities. Their prices had fallen because interest rates had risen, not because a borrower had missed a payment.

A natural response is "hedge it." This unit shows how a hedge that looks perfect on one number can still lose a great deal.

**Goal.** Split a portfolio's rate risk by maturity, estimate its gain or loss when different rates move by different amounts, and build a position that survives an equal move but loses when the curve changes shape.

**Prerequisite refreshers**

- **The yield curve:** each payment date has its own interest rate.
- **DV01 and portfolios:** DV01 is the dollar change in value for a 1 basis point (bp) rate move, and position DV01s add.

**Three new ideas**

| Term | Plain meaning |
| --- | --- |
| **Parallel shift** | Every maturity's rate moves by the same number of bp. |
| **Steepening / flattening** | The gap (long rate − short rate), called the **slope**, rises / falls. |
| **Maturity-bucket DV01** | DV01 listed separately for each maturity group ("bucket"), not only as one total. |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 240" role="img" aria-label="Three yield curve moves: parallel, steepening, flattening" style="width:100%;height:auto">  
<title>Curve moves (svg_diagram)</title>  
<g stroke="currentColor" fill="none" stroke-width="1.5">  
<path d="M25 30V170H205 M245 30V170H425 M465 30V170H645" />  
<g stroke-width="2.5">  
<polyline points="40,125 110,105 190,95" />  
<polyline points="260,125 330,105 410,95" />  
<polyline points="480,125 550,105 630,95" />  
<polyline points="40,90 110,70 190,60" stroke-dasharray="7 5" />  
<polyline points="260,120 330,85 410,50" stroke-dasharray="7 5" />  
<polyline points="480,75 550,75 630,80" stroke-dasharray="7 5" />  
</g>  
<path d="M40 125V90 M36 97L40 90L44 97 M190 95V60 M186 67L190 60L194 67" />  
<path d="M260 125V120 M410 95V50 M406 57L410 50L414 57" />  
<path d="M480 125V75 M476 82L480 75L484 82 M630 95V80 M626 87L630 80L634 87" />  
</g>  
<g fill="currentColor" font-size="13" text-anchor="middle">  
<text x="115" y="18" font-weight="bold">Parallel</text>  
<text x="335" y="18" font-weight="bold">Steepening</text>  
<text x="555" y="18" font-weight="bold">Flattening</text>  
<text x="40" y="188">2y</text><text x="190" y="188">10y</text>  
<text x="260" y="188">2y</text><text x="410" y="188">10y</text>  
<text x="480" y="188">2y</text><text x="630" y="188">10y</text>  
<text x="115" y="208">equal moves</text>  
<text x="335" y="208">long rate rises more</text>  
<text x="555" y="208">short rate rises more</text>  
<text x="330" y="232">solid = before, dashed = after (rate on vertical axis, maturity across)</text>  
</g>  
</svg>

The pictures show rising rates, but the definitions depend only on the **gap**. A curve can steepen while all rates fall, if short rates fall further.

**When this procedure applies:** fixed, known cash flows, modest rate moves, and a question about how value responds to interest rates.

**Two position words.** A **long** position means you own the bond, so you lose when its yield rises. A **short** position means you have borrowed a bond and sold it, so you must buy it back later. You gain when its yield rises and its price falls.

> [!question] Entry Prediction  
> A desk is long $10 million of 2-year zero-coupon bonds (DV01 = $1,900) and short $2 million of 10-year zeros (DV01 = −$1,900). Total DV01 is zero.
>
> Over 2022, the US 2-year yield rose about 368 bp and the 10-year about 236 bp. If moves of that size hit this desk, does it roughly break even, gain, or lose?

> [!check]- Answer & Why  
> **It loses, roughly $250,000.**
>
> - Long 2-year: −1,900 × 368 = −$699,200
> - Short 10-year: +1,900 × 236 = +$448,400
> - Net: **−$250,800**
>
> The tempting answer, "zero DV01, so zero loss," assumes both rates moved equally. They did not. This is only a rough estimate, because moves this large strain the straight-line rule, but the direction and cause of the loss are clear.

### Conceptual Why + Worked Example

#### Rates do not move as one block

| US Treasury yield (approx.) | End 2021 | End 2022 | Change |
| --- | --- | --- | --- |
| 2-year | 0.73% | 4.41% | +368 bp |
| 5-year | 1.26% | 3.99% | +273 bp |
| 10-year | 1.52% | 3.88% | +236 bp |
| Slope (10y − 2y) | +79 bp | −53 bp | −132 bp |

The curve flattened so far that it **inverted**: the 2-year rate ended above the 10-year rate. This connects to *The Boom That Turned*, where a turning credit cycle came with inversion.

#### Why buckets work

A bond's price is the sum of its discounted payments, and each payment is discounted at the rate for **its own date**. So a 2-year payment responds to the 2-year rate, and a 10-year payment to the 10-year rate.

For each bucket:

$$
\text{value change} \approx -(\text{bucket DV01}) \times (\text{that bucket's move in bp})
$$

Then add the buckets. Positive DV01 means you lose when that rate rises. Negative DV01 means you gain.

```mermaid
flowchart TD
    A["Positions and their cash flows"] --> B["Sort into maturity buckets"]
    B --> C["Signed DV01 per bucket: long is +, short is -"]
    C --> D{"Same move in every bucket?"}
    D -->|Yes| E["Change = -(total DV01) x move"]
    D -->|No| F["Change = sum of -(bucket DV01 x bucket move)"]
    E --> G["Zero total DV01 gives a zero estimate"]
    F --> H["Zero total DV01 can still gain or lose"]
```

#### Worked example: the "rate-neutral" desk

Assume both yields start at 5% with annual compounding. Modified durations are then about 1.9 (2-year zero) and 9.5 (10-year zero).

**Step 1. Compute each bucket's DV01** as market value × modified duration × 0.0001. *Why:* this turns each position into dollars per bp, so positions can be compared.

| Bucket | Position | Calculation | DV01 |
| --- | --- | --- | --- |
| 2-year | Long $10m | 10,000,000 × 1.9 × 0.0001 | +$1,900 |
| 10-year | Short $2m | −2,000,000 × 9.5 × 0.0001 | −$1,900 |
| **Total** |  |  | **$0** |

The 2-year position is five times larger because each of its dollars is one fifth as sensitive. Total portfolio duration is also zero.

**Step 2. Test a parallel shift of +50 bp.** *Why:* this is the one question the total answers.

- 2-year: −(1,900)(50) = −$95,000
- 10-year: −(−1,900)(50) = +$95,000
- Net: **$0**

**Step 3. Test other shapes.** *Why:* the total cannot see these.

| Scenario | 2y move | 10y move | 2y result | 10y result | Net |
| --- | --- | --- | --- | --- | --- |
| Flattening | +50 | +10 | −$95,000 | +$19,000 | **−$76,000** |
| Steepening | +10 | +50 | −$19,000 | +$95,000 | **+$76,000** |
| Opposite directions | +30 | −30 | −$57,000 | −$57,000 | **−$114,000** |

The last row is often called a **twist**: the two ends move in opposite directions.

**Step 4. Find what you are really exposed to.** Write the 10-year move as the 2-year move plus the slope change $g$, so $\Delta_{10} = \Delta_2 + g$. With bucket DV01s $B_2$ and $B_{10}$:

$$
\text{change} \approx -B_2\Delta_2 - B_{10}(\Delta_2 + g) = -(B_2 + B_{10})\Delta_2 - B_{10}\,g
$$

Because $B_2 + B_{10} = 0$, only $-B_{10}\,g$ remains. Here that is $1{,}900 \times g$.

The hedge did not remove rate risk. It **exchanged** risk from the overall level of rates for risk from the slope. This desk gains if the curve steepens and loses if it flattens.

#### Where coupon bonds go

A coupon bond belongs in **several** buckets, one for each payment. Take $1 million of a 2-year bond with a 5% annual coupon, priced at par:

| Payment | Present value | DV01 |
| --- | --- | --- |
| Year 1 coupon | $47,619 | about $4.5 |
| Year 2 coupon + principal | $952,381 | about $181.4 |
| Total | $1,000,000 | about $185.9 |

Each payment is treated as its own small zero-coupon bond.

### Faded Example

> [!question] Complete the three-bucket book  
> A fund is **long $4m** of 10-year zeros, **short $10m** of 2-year zeros, and **short $4m** of 5-year zeros. Use modified durations of 1.9, 4.75 and 9.5.
>
> The curve moves: 2-year −10 bp, 5-year +10 bp, 10-year +40 bp.
>
| Bucket | Signed DV01 | Move | Value change |
| --- | --- | --- | --- |
| 2-year | −$1,900 (given) | −10 | −(−1,900)(−10) = −$19,000 |
| 5-year | **(a)** ____ | +10 | **(b)** ____ |
| 10-year | **(c)** ____ | +40 | **(d)** ____ |
| Total | **(e)** ____ |  | **(f)** ____ |
>
> **(g)** What would a parallel +25 bp shift have done?

> [!check]- Answer & Why
>
> - **(a)** −4,000,000 × 4.75 × 0.0001 = **−$1,900**. It is short, so the sign is negative.
> - **(b)** −(−1,900)(10) = **+$19,000**
> - **(c)** 4,000,000 × 9.5 × 0.0001 = **+$3,800**
> - **(d)** −(3,800)(40) = **−$152,000**
> - **(e)** −1,900 − 1,900 + 3,800 = **$0**
> - **(f)** −19,000 + 19,000 − 152,000 = **−$152,000**
> - **(g)** +47,500 + 47,500 − 95,000 = **$0**
>
> **Why:** the parallel test passes, yet the book is long the far end and short the nearer dates. When the 10-year rate rises much more than the others, the loss on the long position is not offset.

### Boundary Conditions & Failure Modes

A zero estimate from bucket DV01 is **not** a promise of zero loss.

**1. Large moves.** DV01 is a straight-line estimate, and price–yield relationships are curved. Reprice the worked desk exactly, starting from 5%:

| Parallel move | First-order estimate | Full repricing |
| --- | --- | --- |
| +200 bp | $0 | about −$26,000 |
| −200 bp | $0 | about −$32,000 |

The desk is short the more convex 10-year bond, so it loses in both large moves.

**2. Moves inside a bucket.** If 7-year and 10-year bonds share one "long" bucket, you have assumed their rates move together. Finer buckets reveal more.

**3. Cash flows that change.** Prepayment and call rights can move a payment from one bucket to another when rates change. Buckets must then be recalculated.

**4. Credit spreads.** A **credit spread** is the extra yield a riskier borrower pays above a government bond. If you hedge a company's bonds by shorting government bonds, the DV01s may match, but a jump in the spread hits only your company bonds.

**5. Top ratings.** A rating such as AAA (the highest grade) is an opinion about the chance of non-payment. It does not say how far the price can fall when rates move, or how badly a large position in that bond can hurt in a rare, extreme week.

**6. Cash timing.** A hedge can require cash through a margin call before the asset it protects produces any cash. The second exit problem shows this.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Build it, then break it  
> You own $5 million of 10-year zeros (modified duration 9.5).
>
> 1. What position in 2-year zeros (modified duration 1.9) makes total DV01 zero?
> 2. Choose a curve move in which both rates rise but you still lose. Calculate the loss.
> 3. A colleague says, "Durations are matched, so rate risk is gone." Reply in two sentences.

> [!check]- Answer & Why  
> **1.** The 10-year DV01 is 5,000,000 × 9.5 × 0.0001 = $4,750. Each $1m of 2-year zeros has a DV01 of $190, so **short 4,750 / 190 = $25 million**.
>
> **2.** Any steepening works. For example, 2-year +10 and 10-year +30:
>
> - 10-year: −(4,750)(30) = −$142,500
> - 2-year: −(−4,750)(10) = +$47,500
> - Net: **−$95,000**
>
> **3.** "Matching removes the first-order effect of an equal move only. We still lose if the curve steepens, and large moves, spreads and cash calls are separate risks."
>
> **Why:** this position is the reverse of the worked desk. It is exposed to steepening, not flattening.

> [!question] Problem 2: A panic week  
> A bank owns $4m of AAA-rated 10-year government zeros (DV01 +$3,800) and is short $20m of 2-year zeros (DV01 −$3,800).
>
> In a panic, moves close to those of 8–13 March 2023 occur: 2-year **−100 bp**, 10-year **−40 bp**. The hedge loss must be paid in cash at once as a margin call. Depositors also withdraw $500,000. The bank has $300,000 of cash, cannot borrow, and no bond defaults.
>
> 1. What is the net value change?
> 2. How much must the bank raise by selling bonds?
> 3. What does the sale do to the hedge?
> 4. Can you treat the cash problem and the value problem separately? How could trouble spread?

> [!check]- Answer & Why  
> **1. Value**
>
> - Bonds: −(3,800)(−40) = +$152,000
> - Short position: −(−3,800)(−100) = −$380,000
> - Net: **−$228,000**
>
> **2. Cash.** It needs 380,000 + 500,000 = $880,000 and has $300,000, so it must sell **$580,000** of bonds. The gain on the bonds is a higher price, not cash in hand.
>
> **3. Hedge.** Selling $580,000 of 10-year bonds removes roughly 580,000 × 9.5 × 0.0001 ≈ $550 of long DV01. The short position is unchanged, so net DV01 is now about **−$550**. The bank loses further if rates keep falling in parallel.
>
> **4. No.** The net loss reduces equity (assets − liabilities). The cash shortage forces a sale, the sale unbalances the hedge, and news of losses may bring more withdrawals. Banks with similar positions could face margin calls at the same moment, and their depositors may start to worry too. That is a **contagion** path.
>
> **Lesson:** a top rating and a zero total DV01 did not prevent either the loss or the cash shortage.

### Retention Anchors

**Decision triggers**

- "Duration is matched" → ask, **"Matched in which buckets?"**
- Long and short positions at different maturities → test steepening and flattening.
- A very large move → reprice fully, or at least check convexity.
- A hedge with margin calls → map **cash timing** as well as value.

**Invariants**

- Bucket DV01s add up to total DV01.
- Value change ≈ −Σ (bucket DV01 × bucket move).
- With two buckets and zero total DV01, the estimate depends only on the change in slope.

**Common error traps**

| Trap | Correction |
| --- | --- |
| "All rates move together." | Each maturity can move by a different amount. |
| "Zero total DV01 means no rate risk." | It covers only a small parallel shift, to first order. |
| Putting a coupon bond entirely at maturity | Place each payment in its own bucket. |
| Dropping the minus sign on a short position | Short DV01 is negative. |
| "AAA and hedged means safe." | Curve shape, extreme moves and cash calls remain. |

## Chapter 3 Synthesis: Duration, Convexity and Portfolio Exposure

The chapter answers one question in layers: **if rates move, what happens to what I hold?** Start with *when* you get paid, turn that into a *percentage* sensitivity, then into *money*. Then check where the simple estimate breaks.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    CF["Cash flows: amounts and dates"] --> W["Present-value weights"]
    Y["Starting yield"] --> W
    W --> MAC["Macaulay duration: weighted average date"]
    MAC --> MOD["Modified duration: divide by 1 + y"]
    Y --> MOD
    MOD --> DV["Position DV01"]
    MV["Signed market value"] --> DV
    DV --> TOT["Portfolio DV01"]
    DV --> BK["DV01 by maturity bucket"]
    MOVE["Yield moves"] --> EST["First-order value change"]
    TOT -->|"parallel move"| EST
    BK -->|"twist: each bucket moves differently"| EST
    MOVE -->|"large move"| CONV["Convexity correction"]
    EST --> VAL["Estimated gain or loss"]
    CONV --> VAL
    MOVE --> OPT["Early repayment behaviour changes"]
    OPT -->|"moves payment dates"| CF
    OPT --> NEG["Possible negative convexity"]
    NEG --> VAL
    VAL --> CASH["Margin calls or withdrawals"]
    CASH --> SALE["Forced sale can lock in losses"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure if confused |
| --- | --- | --- | --- |
| **Maturity** vs **duration** | You need the final payment date | You need rate sensitivity | A coupon bond looks riskier than it is |
| **Macaulay** vs **modified** duration | You want a value-weighted date, in years | You want a percentage price change | The estimate is too large by a factor of $1+y$ (positive yields) |
| **Duration** vs **DV01** | You compare sensitivity per dollar held | You compare dollars at risk | A small long-bond holding is mistaken for the biggest risk, or a large short one is ignored |
| **Total DV01** vs **bucket DV01s** | All yields move by the same amount | Yields at different maturities move differently | A "matched" book loses money in a twist |
| **Duration estimate** vs **with convexity** | The move is small | The move is large or the bond is long | For plain bonds, losses are overstated and gains understated |
| **Convexity estimate** vs **full repricing** | A quick approximation is enough | Precision matters, or cash flows change with rates | A rough figure is treated as exact |
| **Positive** vs **negative convexity** | Payments are fixed (plain bond) | Borrower can repay early (typical mortgage bond) | You expect bigger gains and smaller losses than you get |
| **Rate risk** vs **credit risk** | Asking what a yield move does to price | Asking whether the borrower will pay | A top rating is read as price safety |
| **Value loss** vs **cash trouble** | Asking what the position is worth | Asking what must be paid, and when | A hedge that works on paper forces a sale |

### Interleaved Practice Set

Decide which tool each situation needs before calculating.

> [!question] 1. The small holding  
> You hold two zero-coupon bonds:
>
> - Bond S: market value $8,000,000, modified duration 2
> - Bond L: market value $2,000,000, modified duration 15
>
> (a) Which carries more rate risk?  
> (b) What is the portfolio's duration?  
> (c) Estimate the result if both yields rise 50 bp.  
> (d) Estimate the result if only Bond L's yield rises 50 bp.

> [!check]- Answer & Why  
> **(a)** Bond L, despite being only 20% of the money.
>
> - S: $2 \times 8{,}000{,}000 \times 0.0001 = \$1{,}600$ per bp
> - L: $15 \times 2{,}000{,}000 \times 0.0001 = \$3{,}000$ per bp
>
> **(b)** $0.8 \times 2 + 0.2 \times 15 = 4.6$. The weights are market values.
>
> **(c)** $-(1{,}600 + 3{,}000) \times 50 = -\$230{,}000$.
>
> **(d)** $-3{,}000 \times 50 = -\$150{,}000$.
>
> **Why:** The single figure of 4.6 is enough for (c), where both yields move together. It cannot answer (d), where you need to know *where* the DV01 sits. These are first-order estimates; convexity would make the losses somewhat smaller.

> [!question] 2. Three answers to one shock  
> A 20-year zero-coupon bond is worth $1,000,000 at a 5% yield (annual compounding). Its convexity is about 381. The yield jumps to 7%.
>
> Estimate the loss using duration only, then duration plus convexity. Compare both with exact repricing.

> [!check]- Answer & Why  
> Modified duration is $20/1.05 = 19.05$, and $\Delta y = 0.02$.
>
| Method | Calculation | Loss |
| --- | --- | --- |
| Duration only | $-19.05 \times 0.02 = -38.1\%$ | about $381,000 |
| Add convexity | $-38.1\% + \tfrac12(381)(0.02)^2 = -30.5\%$ | about $305,000 |
| Exact | $(1.05/1.07)^{20} - 1 = -31.4\%$ | about $314,000 |
>
> **Why:** The straight line overstates the loss by about $67,000. Convexity removes most of that error but not all of it. With a long bond and a 200 bp move, use exact repricing for decisions.

> [!question] 3. The matched hedge  
> You own $10,000,000 of Bond M and have sold short $10,000,000 of Bond P. Both have a duration of about 5 today.
>
| Yield change | Bond M price | Bond P price |
| --- | --- | --- |
| +100 bp | −5.9% | −4.85% |
| −100 bp | +4.1% | +5.15% |
>
> (a) Which bond is likely the mortgage bond?  
> (b) What happens to the hedged position in each scenario?

> [!check]- Answer & Why  
> **(a)** Bond M. It loses more on a rise than it gains on an equal fall, which is negative convexity.
>
> **(b)** A short position gains when the bond's price falls.
>
> - Rates up: $-590{,}000 + 485{,}000 = -\$105{,}000$
> - Rates down: $+410{,}000 - 515{,}000 = -\$105{,}000$
>
> **Why:** Matching DV01 cancels the first-order slope, not the bend. When rates rise, repayments slow and M gets longer. When rates fall, repayments speed up and M gets shorter. A complete analysis would also include the income earned and paid while holding both positions, and any cash calls.

> [!question] 4. Rates rose, so did we lose?  
> You hold $5,000,000 (market value) of a 2-year bond with a 10% annual coupon, priced at 100 to yield 10%.
>
> (a) Find its modified duration and DV01.  
> (b) Split the DV01 into 1-year and 2-year buckets.  
> (c) The 1-year yield **rises** 20 bp and the 2-year yield **falls** 10 bp. Estimate the result. Treat each payment as a zero-coupon bond, starting at 10%.

> [!check]- Answer & Why  
> **(a)** Present values per 100 are 9.09 (year 1) and 90.91 (year 2).
>
> - Macaulay duration: $(1 \times 9.09 + 2 \times 90.91)/100 = 1.909$ years
> - Modified duration: $1.909/1.10 = 1.736$
> - DV01: $1.736 \times 5{,}000{,}000 \times 0.0001 \approx \$868$
>
> **(b)**
>
> - 1-year: $(1/1.10) \times 454{,}545 \times 0.0001 \approx \$41$
> - 2-year: $(2/1.10) \times 4{,}545{,}455 \times 0.0001 \approx \$826$
>
> **(c)** $-[41.3 \times 20 + 826.4 \times (-10)] \approx +\$7{,}440$, a **gain**.
>
> **Why:** Most of the sensitivity sits at year 2. "Rates rose" is incomplete until you say which rates.

### Novel Transfer Challenge

> [!question] The promise-keeper  
> An insurer must make one payment to a client in 10 years. The promise is worth $10,000,000 today, and all yields are 4% (annual compounding). It backs the promise with zero-coupon bonds:
>
| Item | Value today | Modified duration | Convexity |
| --- | --- | --- | --- |
| 2-year zeros (owned) | $7,142,857 | 1.92 | 5.5 |
| 30-year zeros (owned) | $2,857,143 | 28.85 | 860 |
| 10-year promise (owed) | $10,000,000 | 9.62 | 102 |
>
> A manager says: "All AAA, DV01 matched, so we are safe."
>
> (a) Check the DV01 match.  
> (b) All yields rise 100 bp. Does the insurer gain or lose?  
> (c) Only the 30-year yield rises 50 bp. What happens?  
> (d) Now suppose the client may withdraw $10,000,000 at any time without penalty. Yields all jump 100 bp and the client leaves. What happens?

> [!check]- Answer & Why  
> Something you **owe** has a negative DV01 from your point of view.
>
> **(a)**
>
| Bucket | DV01 |
| --- | --- |
| 2-year | +$1,374 |
| 10-year | −$9,615 |
| 30-year | +$8,242 |
| **Total** | **about 0** |
>
> **(b)** A **small gain**. The assets have convexity of about 250 (weighted by value), against 102 for the promise. The estimate is $\tfrac12 (250 - 102)(0.01)^2 \times 10{,}000{,}000 \approx +\$74{,}000$. Exact repricing gives about +$64,000.
>
> **(c)** A **loss** of about $8{,}242 \times 50 \approx \$412{,}000$ by the DV01 estimate (about $383,000 exactly). The total DV01 was zero, but the bucket DV01s were not.
>
> **(d)** A **shortfall of about $850,000**. Exact repricing puts the assets at about $9,150,000, while the client takes $10,000,000.
>
> **Why:** The withdrawal right changes the date of the payment you owe. It is no longer reliably a 10-year promise: it shortens just when rates rise and your assets have fallen. The original hedge was built for the wrong cash flow. Selling assets to pay the client locks in the loss, and the 30-year zeros are a major source of it.
>
> A AAA rating speaks to whether the bond issuers are likely to pay. It does not address curve twists or the client's choice to leave.

**Four questions to carry forward:**

1. How many dollars move per basis point?
2. At which maturities?
3. How far could rates move, and do the payment dates change when they do?
4. Who must pay cash, and when?


# Leverage and Funding Fragility

## Leverage: Why Small Losses Become Ruin

## Leverage: Why Small Losses Become Ruin

### Advance Organizer

**Goal.** Given a balance sheet you have never seen, work out how hard an asset loss hits the owners, and state the exact loss that wipes them out.

**What you already have**

- From *Balance Sheets and the Equity Cushion*: equity is what is left after subtracting liabilities (debts) from assets (what the firm owns).
- From *The Bank That Bought Safe Bonds* and *One Skeleton, Three Wrecks*: safe-looking holdings can still sink a firm, and different failures can share one structure. This unit puts a number on one part of that structure.

**When to use this procedure.** Use it whenever something is bought partly with borrowed money and its value can fall: a bank, an investment fund, a company or a house.

> [!question] Entry Prediction  
> A bank has $100 of assets and owes $96, so its equity is $4. Its assets lose 3% of their value. By what percentage does its equity fall: about 3%, about 4%, or about 75%? Commit to an answer and a reason before opening.

> [!check]- Answer & Why  
> **About 75%.** A 3% fall on $100 is $3. The bank still owes $96, so the whole $3 comes out of the $4 of equity, and $3/4 = 75\%$.
>
> The tempting answer, 3%, measures the loss against the **assets**. The owners feel it against their **equity**, which is far smaller.

### Conceptual Why + Worked Example

#### Start concrete: same loss, two cushions

Two firms each own $100 of assets. Thick borrowed $80 and Thin borrowed $96. Each then loses $5.

<!-- tapestry-visual:start id=ch04.it01.v1 -->
![Two equal blocks each lose the same slice. The block on a thick cushion leaves it dented; the block on a thin cushion crushes it completely.](Attachments/ch04_it01_v1.jpg)
*Same assets, same loss: the thickness of the equity cushion decides who survives.*
<!-- tapestry-visual:end id=ch04.it01.v1 -->

In the picture, the block stands for assets, the cushion for equity and the slice for the loss. The analogy has limits. Debt is not drawn (it is the part of the assets that equity does not cover), and real equity is not a physical layer. It is a subtraction: assets minus debts.

|  | Thick | Thin |
| --- | --- | --- |
| Assets before | $100 | $100 |
| Debts owed | $80 | $96 |
| Equity before | $20 | $4 |
| Assets after losing $5 | $95 | $95 |
| Equity after | $15 | −$1 |
| Change in equity | −25% | −125% |

Thin's assets are now worth $1 less than it owes.

#### Three names for what you just saw

The **leverage ratio** $L$ is assets divided by equity: how many dollars of assets stand on each dollar of the owners' money.

$$
L = \frac{A}{E}
$$

Thick has $L = 100/20 = 5$. Thin has $L = 100/4 = 25$. Some sources use "leverage" for debts divided by equity, so check which is meant. Here it is always $A/E$.

**Loss magnification** means a small percentage loss on assets becomes a larger percentage loss on equity.

**Insolvency** means assets are worth less than liabilities, so equity is below zero. A firm that is *solvent* has assets worth more than its debts.

#### Why the rule works

Let assets lose a fraction $f$ (for 3%, $f = 0.03$). Call the debts $D$.

1. The dollar loss is $fA$. *Why: $f$ is measured against total assets.*
2. New equity is $E' = A(1-f) - D = E - fA$. *Why: lenders are still owed the full $D$, so equity absorbs every dollar.*
3. The fraction of equity lost is $\dfrac{fA}{E}$. *Why: owners compare the loss with what they had.*
4. Since $A/E = L$:

$$
\boxed{\text{fraction of equity lost} = L \times f}
$$

Equity is wiped out when $L \times f = 1$. Solving for $f$:

$$
\boxed{f^* = \frac{1}{L} = \frac{E}{A}}
$$

Here $f^*$ is the **wipe-out loss**. Any larger loss means insolvency.

```mermaid
flowchart TD
    A["Assets lose fraction f"] --> B["Debts owed stay the same"]
    B --> C["Equity absorbs the whole dollar loss"]
    C --> D["Equity falls by fraction L times f"]
    D -->|"f below 1/L"| E["Solvent, but leverage is now higher"]
    D -->|"f equals 1/L"| F["Equity is exactly zero"]
    D -->|"f above 1/L"| G["Insolvent: assets worth less than debts"]
```

| Leverage ratio $L$ | 2 | 5 | 10 | 25 | 33⅓ |
| --- | --- | --- | --- | --- | --- |
| Wipe-out loss $f^*$ | 50% | 20% | 10% | 4% | 3% |

So "a 3% fall" has no size until you know $L$. At $L = 2$ it costs 6% of equity. At $L = 33⅓$ it costs all of it. Lehman Brothers, the US investment bank that failed in 2008, reported about $691 billion of assets on about $22.5 billion of equity at the end of its 2007 financial year. That is $L \approx 31$, and $f^* \approx 3.3\%$.

#### Worked example: a rate shock

A bank has $500 million of assets: $200 million of bonds with modified duration 6, and $300 million of loans whose value we hold unchanged. It owes $460 million. Interest rates rise 1.5 percentage points (150 basis points).

| Step | Calculation | Why |
| --- | --- | --- |
| 1. Equity | $500 - 460 = 40$ million | Balance-sheet identity |
| 2. Leverage | $500/40 = 12.5$ | Sets the multiplier |
| 3. Bond price fall | $6 \times 1.5\% = 9\%$ | First-order price-change rule |
| 4. Dollar loss | $9\% \times 200 = 18$ million | Only the bonds moved |
| 5. Asset loss fraction | $f = 18/500 = 3.6\%$ | Divide by **total** assets |
| 6. Equity loss | $12.5 \times 3.6\% = 45\%$ | Magnification |
| 7. Check | $18/40 = 45\%$ | Same answer in dollars |
| 8. Wipe-out loss | $1/12.5 = 8\%$, or $40 million | The exact limit |
| 9. In rate terms | Bonds must fall $40/200 = 20\%$, so rates rise about $20/6 \approx 3.3$ points | Run steps 3 to 5 backwards |

Step 9 is rough, because a move that large needs the convexity correction.

**What is left afterwards.** Assets are $482 million and equity is $22 million, so $L$ has jumped to about 21.9. The wipe-out loss has shrunk from 8% to about 4.6%. One loss leaves the firm more fragile for the next.

#### "But the assets are high quality"

A *credit rating* is an agency's grade of how likely a borrower is to pay as promised, and AAA is the top grade. It does not promise that the market price will hold.

- **Rate risk remains.** A bond certain to repay still falls in price when rates rise, as in step 3.
- **The grade can be wrong.** In 2007–2009, many AAA-rated securities built from US home loans lost large parts of their value. A top grade did not mean low *tail risk*, the chance of a rare, very large loss.

Silicon Valley Bank is a real case of the safe-bonds pattern. At the end of 2022 it had about $212 billion of assets and $16 billion of equity, so $L \approx 13$. One large group of its bonds, mostly backed by the US government or its agencies, had a market value about $15 billion below the amount shown on its published balance sheet. That is about 7% of assets, or more than 90% of equity. (This rough reading ignores taxes and any change in the value of what the bank owed.) The bank failed in March 2023 after a run.

### Faded Example

> [!question] Fill in steps 2 to 6  
> A lender has $250 million of assets: $100 million of bonds with modified duration 5, and $150 million of other assets held unchanged. It owes $240 million. Rates rise 1.2 percentage points.
>
> 1. Equity $= 250 - 240 = 10$ million.
> 2. Leverage ratio $=$ ____
> 3. Dollar loss on the bonds $=$ ____
> 4. $f =$ ____, so equity falls by ____
> 5. Wipe-out loss $=$ ____, which needs a rate rise of about ____
> 6. Leverage ratio after the 1.2-point rise $=$ ____

> [!check]- Answer & Why  
> 2. $250/10 = 25$. Each dollar of equity carries $25 of assets.  
> 3. $5 \times 1.2\% = 6\%$, and 6% of $100 million is $6 million.  
> 4. $f = 6/250 = 2.4\%$. Equity falls $25 \times 2.4\% = 60\%$. Using 6% for $f$ would wrongly give 150%, because 6% is the loss on the bonds alone.  
> 5. $f^* = 1/25 = 4\%$, or $10 million. The bonds would have to fall 10\%, so rates would rise about $10/5 = 2$ points (first-order estimate).  
> 6. Assets are $244 million and equity is $4 million, so $L = 61$. A further loss of only about 1.6% of assets would wipe it out.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| The value of what is owed also changes | The rule assumed $D$ is fixed | Recompute assets minus liabilities directly; the next unit takes this up |
| Large rate move | The duration estimate of $f$ drifts | Apply convexity; with negative convexity the simple rule can understate the loss |
| $L \times f$ exceeds 100% | Owners of a company normally cannot lose more than their equity | Read the excess as the shortfall facing lenders |
| Assets rise | Nothing breaks: gains are magnified too | This is why firms borrow |

#### A hedge shrinks $f$, not $L$

Suppose an offsetting position cuts a loss from 8% of assets to 1%. At $L = 25$, equity still falls 25%. The hedge can also gain less than expected, or pay later than the loss must be met, as with a margin call.

Long-Term Capital Management, an investment fund, began 1998 with about $4.7 billion of equity and about $129 billion of assets, so $L \approx 27$. Many of its positions were designed to offset each other. It still lost most of its equity that year and needed a rescue organized among its lenders.

#### Running out of cash and running out of equity

A firm with assets of $100 and debts of $92 is solvent, with $8 of equity. A bank run demands $40 now. A rushed sale fetches 20% below the calm-market price.

- To raise $40, it must give up assets worth $40/0.8 = 50$.
- Remaining assets are $50 and remaining debts are $92 - 40 = 52$.
- Equity is now **−$2**.

The cash shortage created the insolvency. In a panic you cannot judge "only illiquid" (short of cash) apart from "insolvent" using calm-market prices. Also ask what must be sold, and at what price.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A bank holds $60 million of cash, $240 million of bonds with modified duration 7 and $300 million of loans (value held unchanged). It owes $570 million. Rates rise 80 basis points. A director says, "Under one percentage point is minor."
>
> Find the leverage ratio, $f$, the percentage fall in equity, the wipe-out loss in dollars and percent, and the approximate rate rise that causes it.

> [!check]- Answer & Why
>
> - **Equity:** assets are $600 million, so equity is $600 - 570 = 30$ million.
> - **Leverage:** $L = 600/30 = 20$.
> - **Loss:** $7 \times 0.8\% = 5.6\%$ of $240 million, which is $13.44 million.
> - **Asset loss fraction:** $f = 13.44/600 = 2.24\%$.
> - **Equity fall:** $20 \times 2.24\% = 44.8\%$.
> - **Wipe-out:** $f^* = 1/20 = 5\%$, or $30 million.
> - **Rate rise:** bonds must fall $30/240 = 12.5\%$, so rates rise about $12.5/7 \approx 1.8$ points. For ordinary bonds with no early-repayment rights, convexity means the true figure is somewhat higher.
>
> The director is wrong: a move under one point removes almost half the equity.

> [!question] Transfer: "AAA and hedged"  
> A fund has $50 billion of assets, all AAA-rated, and owes $48 billion. Its manager says it is safe because it is hedged. In one month the assets lose $3 billion and the hedge gains $2.2 billion.
>
> (a) How much equity is lost? (b) What if the hedge gains only $0.8 billion? (c) In case (a), what could still sink the fund if the hedge pays in three months but lenders want cash today?

> [!check]- Answer & Why  
> Equity is $2 billion and $L = 25$, so the wipe-out loss is 4\%, or $2 billion.
>
> **(a)** The net loss is $0.8 billion, so $f = 1.6\%$ and equity falls $25 \times 1.6\% = 40\%$. The hedge saved the fund from a 150% hit, but did not remove the risk.
>
> **(b)** The net loss is $2.2 billion, so $f = 4.4\%$ and equity falls 110\%. The fund is insolvent by $0.2 billion, despite the hedge and the ratings.
>
> **(c)** A gain–loss timing mismatch. The fund may be forced to sell assets at low prices before the hedge pays. That adds to the loss and can push $f$ past 4%.

### Retention Anchors

**Decision triggers**

- You hear "assets fell only $x$%": ask for $L$ before judging the size.
- You see a balance sheet: compute $E$, then $L = A/E$, then $f^* = E/A$.
- You hear "rates rose": convert to a dollar loss with duration, then divide by total assets.

**Invariants** (with debts fixed)

- Fraction of equity lost $= L \times f$.
- Wipe-out loss $= 1/L$.
- After a loss that leaves the firm solvent, its leverage ratio is higher (if it had any debt and nothing else changed).

**Error traps**

- Using the loss on one holding as $f$.
- Treating AAA as "cannot fall far in price".
- Treating "hedged" as $f = 0$.
- Treating a cash shortage in a panic as separate from solvency.

## Duration Gap: How Rate Shocks Reach Equity

## Duration Gap: How Rate Shocks Reach Equity

### Advance Organizer

In March 2023, Silicon Valley Bank (SVB) failed. A large share of its assets was in US government and government-backed mortgage bonds, where the risk of not being repaid was very low. But interest rates had risen sharply during 2022, so those bonds were worth much less than before. SVB sold about $21 billion of securities, announced a loss of about $1.8 billion after tax, and depositors then tried to withdraw about $42 billion in one day.

The pattern is older than SVB. Around 1980, many US savings-and-loan firms held long fixed-rate home loans funded by short-term savings. When rates jumped, the loans lost far more value than the savings owed.

**Goal.** Given a balance sheet and a rate change, you will estimate the effect on equity, say which direction hurts, and find the rough shock size that wipes equity out.

**What you need from earlier units:**

- **DV01 and portfolios:** a portfolio's modified duration is the value-weighted average of its pieces' modified durations, and $\text{DV01} = D \times V \times 0.0001$ is the money change for a one-basis-point move.
- **Leverage:** equity is $E = A - L$ (assets minus liabilities), losses on assets fall on equity first, and equity at or below zero means insolvency.

**When the procedure applies:** both what the firm owns and what it owes change in value when rates change. Banks, insurers and pension funds are the usual cases.

> [!question] Entry Prediction  
> Harbor Savings is an invented bank. All figures are in millions of dollars.
>
| Item | Value | Modified duration |
| --- | --- | --- |
| Cash | 10 | 0 |
| Short-term loans | 30 | 1 |
| Long fixed-rate AAA bonds | 60 | 7 |
| **Total assets** | **100** |  |
| Savings deposits | 60 | 0.5 |
| Fixed-term deposits | 30 | 2 |
| **Total liabilities** | **90** |  |
| **Equity** | **10** |  |
>
> *AAA* is the top grade a rating agency gives for a borrower's ability to repay.
>
> The bank earns 4% on its assets and pays 2% on its deposits. Its **net interest margin**, meaning interest received minus interest paid, is $4.0 - 1.8 = 2.2$ per year. All rates now jump by 2 percentage points. What happens to the value of equity?
>
> (a) It rises, because new loans earn more. (b) Little changes, because the margin is positive. (c) It falls about 9%. (d) It falls about 72%.

> [!check]- Answer & Why  
> **(d).** The long bonds keep paying their old rate for years, so their value today drops sharply. The deposits owed drop in value much less. The gap between those two changes lands on an equity of only 10.
>
> (a) and (b) look only at income. (c) is the size of the *asset* loss measured against total assets, which ignores both the deposits and the leverage.

### Conceptual Why + Worked Example

#### Why it works

The balance-sheet identity also holds in present values. The **economic value of equity (EVE)** is the present value of all cash the assets will pay in, minus the present value of all cash the liabilities require paying out, both at today's rates.

$$
\text{EVE} = A - L \quad\Rightarrow\quad \Delta E = \Delta A - \Delta L
$$

Each side has its own cash-flow timeline, so each has its own balance point and its own modified duration:

- **Asset duration** $D_A$ is the value-weighted modified duration of everything owned.
- **Liability duration** $D_L$ is the same calculation for everything owed.

Apply the first-order price-change rule to each side, then subtract:

$$
\Delta A \approx -D_A \times A \times \Delta y \qquad \Delta L \approx -D_L \times L \times \Delta y
$$

$$
\boxed{\Delta E \approx -(D_A \times A - D_L \times L) \times \Delta y}
$$

Here $\Delta y$ is the rate change written as a decimal, so 2 percentage points is 0.02.

The minus sign on $L$ matters. When rates rise, the present value of what you owe **falls**, and that helps equity. The question is whether it helps enough to offset the asset loss.

#### The gap as a picture

Value times duration is an area. Each area is that side's sensitivity to rates, and equity carries the difference.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 320" width="100%" role="img" aria-label="Asset area of 450 minus liability area of 90 leaves a gap area of 360">  
<title>Duration gap as an area (svg_diagram)</title>  
<rect x="70" y="45" width="400" height="225" fill="`#e07a3f`" fill-opacity="0.35" stroke="`#e07a3f`" stroke-width="2" />  
<rect x="70" y="220" width="360" height="50" fill="`#4a86c5`" fill-opacity="0.6" stroke="`#4a86c5`" stroke-width="2" />  
<line x1="70" y1="270" x2="490" y2="270" stroke="currentColor" />  
<line x1="70" y1="270" x2="70" y2="30" stroke="currentColor" />  
<g fill="currentColor" font-family="sans-serif" font-size="13">  
<text x="250" y="25" text-anchor="middle">Assets: 100 × 4.5 = 450 (whole rectangle)</text>  
<text x="270" y="130" text-anchor="middle" font-size="15">Orange area left over: 450 − 90 = 360</text>  
<text x="270" y="152" text-anchor="middle">this is what equity is exposed to</text>  
<text x="250" y="250" text-anchor="middle">Liabilities: 90 × 1.0 = 90</text>  
<text x="62" y="50" text-anchor="end">4.5</text>  
<text x="62" y="225" text-anchor="end">1.0</text>  
<text x="430" y="288" text-anchor="middle">90</text>  
<text x="475" y="288" text-anchor="middle">100</text>  
<text x="270" y="308" text-anchor="middle">value (millions)</text>  
<text x="20" y="160" text-anchor="middle" transform="rotate(-90 20 160)">modified duration (years)</text>  
</g>  
</svg>

The **duration gap** expresses the same leftover in years, per dollar of assets:

$$
\text{DGAP} = D_A - \frac{L}{A}D_L \qquad\Rightarrow\qquad \Delta E \approx -\text{DGAP}\times A \times \Delta y
$$

#### Harbor Savings, step by step

| Step | Calculation | Why |
| --- | --- | --- |
| 1. Check the balance sheet | $100 - 90 = 10$ | Assets are 10 times equity, so errors on $A$ are magnified. |
| 2. Asset duration | $\frac{10(0)+30(1)+60(7)}{100} = 4.5$ | Money sensitivities add, so weight by value. |
| 3. Liability duration | $\frac{60(0.5)+30(2)}{90} = 1.0$ | Divide by total liabilities (90), not assets. |
| 4a. Asset change | $-4.5 \times 100 \times 0.02 = -9.0$ | What the bank owns is worth less. |
| 4b. Liability change | $-1.0 \times 90 \times 0.02 = -1.8$ | What the bank owes is also worth less. |
| 5. Subtract | $-9.0 - (-1.8) = -7.2$ | Equity is the residual. |
| 6. Cross-check | $\text{DGAP} = 4.5 - 0.9(1.0) = 3.6$, so $-3.6 \times 100 \times 0.02 = -7.2$ | Both routes must agree. |

**Result:** EVE falls from 10 to about 2.8, a 72% loss.

**Direction:** the gap is positive, so rising rates hurt and falling rates help.

**DV01 link:** $360 \times 0.0001 = 0.036$ million, so equity loses about $36,000 per basis point of rise.

**Wipe-out size:** set the loss equal to equity and rearrange: $\Delta y = 10/360 \approx 0.0278$, or about 278 basis points. This is only a first-order estimate.

#### Why a positive margin did not protect the bank

Suppose cash, short loans and savings deposits move to the new rates right away.

| Moment | Interest in | Interest out | Margin |
| --- | --- | --- | --- |
| Before the shock | 4.0 | 1.8 | 2.2 |
| Just after | 4.8 | 3.0 | 1.8 |
| After fixed-term deposits renew | 4.8 | 3.6 | 1.2 |

The margin is still positive, yet EVE has lost 7.2. A margin describes one period. The long bonds stay at old rates for years while funding costs more, and EVE counts all those squeezed future years today.

### Faded Example

Pier Bank (invented, millions) faces a rise of 150 basis points.

- Assets: 80 with duration 1, and 120 with duration 6.
- Liabilities: 120 with duration 1, and 60 with duration 2.5.

> [!question] Fill the missing steps
>
> 1. Equity: $200 - 180 = 20$ *(done)*
> 2. $D_A = \frac{80(1) + 120(6)}{200} = 4.0$ *(done)*
> 3. $D_L =$ ______
> 4. $\Delta A \approx$ ______ and $\Delta L \approx$ ______
> 5. $\Delta E \approx$ ______, which is ______% of equity
> 6. DGAP $=$ ______ years. Which rate direction hurts?

> [!check]- Answer & Why  
> 3. $D_L = \frac{120(1)+60(2.5)}{180} = 1.5$. The weights use liability values only.  
> 4. $\Delta A \approx -4.0 \times 200 \times 0.015 = -12$. $\Delta L \approx -1.5 \times 180 \times 0.015 = -4.05$.  
> 5. $\Delta E \approx -12 - (-4.05) = -7.95$, about 40% of equity. The fall in liability value offsets only part of the asset loss.  
> 6. $\text{DGAP} = 4.0 - 0.9(1.5) = 2.65$. It is positive, so **rises** hurt. Check: $-2.65 \times 200 \times 0.015 = -7.95$.

### Boundary Conditions & Failure Modes

| Where it breaks | What goes wrong | What to do |
| --- | --- | --- |
| Large shocks | Duration is a straight-line estimate of a curved relationship. | Add the convexity correction to each side. |
| Prepayable mortgages | Borrowers repay more slowly when rates rise, so duration lengthens (extension risk). | Re-estimate $D_A$ at the higher rate. |
| Curve changes shape | One $\Delta y$ assumes a parallel shift. | Use maturity-bucket DV01s. |
| Depositors leave early | $D_L$ was an assumption about how long money stays. | Recalculate with a shorter $D_L$. |

For Harbor, if the long bonds' duration stretched from 7 to 8, $D_A$ would become 5.1. Using that longer figure for the whole move gives a loss of 8.4, so the loss including this effect would be roughly between 7.2 and 8.4.

#### A top rating does not remove large-loss risk

A rating speaks to repayment. It does not speak to the price before repayment. A AAA bond with duration 7 loses about 14% on a 2-point rise. At 10-to-1 leverage, a balance sheet made entirely of such bonds, with deposits that did not change in value, would lose about 140% of its equity. **Tail risk**, the chance of a rare but very large loss, can sit inside very safe credit.

#### In a panic, cash trouble and solvency trouble feed each other

A firm is **illiquid** when it cannot raise cash in time, and insolvent when what it owns is worth less than what it owes.

```mermaid
flowchart TD
    R["Rates rise"] --> V["Assets lose more value than liabilities"]
    V --> E["Economic value of equity shrinks"]
    E --> F["Depositors doubt they will be repaid"]
    F --> W["Withdrawals"]
    W --> S["Cash runs short, so bonds are sold at market value"]
    S --> C["Loss becomes visible and cheap funding is gone"]
    C --> F
```

Selling a bond at market value does not create the rate loss, which was already in EVE. But depositors leaving at full face value removes the offset from step 4b. With $D_L = 0$, Harbor loses 9 and keeps only 1. "It is only a cash problem" is therefore not a safe conclusion during a run.

#### A hedge changes which risks you carry

Harbor could add an offsetting position with dollar duration of $-360$, one that gains when rates rise. That closes the first-order gap. It leaves curve-shape and curvature mismatches. It also creates cash risk: if rates fall, the hedge loses and may trigger margin calls now, while the matching gain elsewhere brings in no immediate cash.

UK pension funds showed this in September 2022. Many had used borrowed money and rate-linked contracts to hedge their long-dated promises. When government bond yields jumped, they faced urgent cash demands and forced sales, and the Bank of England stepped in.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A lender has the following balance sheet (millions).
>
> - Assets: 100 cash (duration 0), 150 in medium loans (duration 2), 250 in long bonds (duration 6).
> - Liabilities: 300 with duration 0.5, and 150 with duration 3.
>
> Rates rise 250 basis points. Find $\Delta E$, the percentage loss of equity, the duration gap, and the rough wipe-out shock. Then answer the manager who says, "Our margin is positive, so a rise cannot hurt us."

> [!check]- Answer & Why
>
> - $E = 500 - 450 = 50$.
> - $D_A = (0 + 300 + 1500)/500 = 3.6$.
> - $D_L = (150 + 450)/450 = 1.333$.
> - $D_A A - D_L L = 1800 - 600 = 1200$.
> - $\Delta E \approx -1200 \times 0.025 = -30$, a 60% loss.
> - $\text{DGAP} = 3.6 - 0.9(1.333) = 2.4$ years.
> - Wipe-out: $50/1200 \approx 0.0417$, about 417 basis points (first-order).
>
> **Reply to the manager:** the margin measures current income. EVE measures all future cash flows at the new rates. Long assets locked at old rates can leave the margin positive today while equity's present value has already fallen heavily.

> [!question] Transfer case: a pension fund  
> A pension fund owes retirement payments far in the future. It holds assets of 100 (duration 5) against promised payments with a present value of 90 (duration 12).
>
> 1. Which rate direction hurts, and what happens on a 150 basis point move that way?
> 2. What dollar duration must a hedge add to close the gap?
> 3. After hedging, name one way the fund can still get into trouble.

> [!check]- Answer & Why
>
> 1. $D_A A - D_L L = 500 - 1080 = -580$. The gap is negative, so **falling** rates hurt. $\Delta E \approx -(-580)(-0.015) = -8.7$. Equity drops from 10 to 1.3. Assets gain 7.5, but the promises grow by 16.2.
> 2. $+580$, a position that gains when rates fall, worth about $58,000 per basis point.
> 3. If rates **rise**, the hedge loses and can demand cash immediately, while the matching gain (cheaper promises) delivers no cash. The fund could also be hurt by a change in curve shape or by curvature mismatch.

### Retention Anchors

**Decision trigger:** when you see rate-sensitive items on both sides of a balance sheet, compute $D_A A$ and $D_L L$ and compare them.

| Sign of $D_A A - D_L L$ | Typical shape | What hurts |
| --- | --- | --- |
| Positive | Long assets, short funding | Rates rising |
| Negative | Short assets, long promises | Rates falling |
| Zero | Matched to first order | Small parallel shifts roughly cancel; other risks remain |

**Invariant:** $\Delta E = \Delta A - \Delta L$. If a shortcut disagrees with this subtraction, the shortcut is wrong.

**Error traps:**

- **Using $D_A - D_L$ alone.** With $D_A = 2$, $D_L = 2.1$ and $L/A = 0.9$, the raw difference is $-0.1$, but the true gap is $+0.11$. Even the predicted direction flips.
- **Dividing $\Delta E$ by assets** when asked how much *equity* was lost.
- **Reading a positive margin or a top rating as protection** against a rate shock.
- **Treating $D_L$ as fixed** when depositors are free to leave.

## Hidden Losses: Book Value vs Market Value

## Hidden Losses: Book Value vs Market Value

### Advance Organizer

**Where this sits:** Chapter 4 is about how borrowed money makes institutions fragile. This unit asks whether the equity shown on a balance sheet is really there.

**Refreshers:**

- **The Bank That Bought Safe Bonds (ch01.it01):** A bond can be very likely to repay in full and still lose market value when interest rates rise.
- **Duration Gap (ch04.it02):** When assets are more rate-sensitive than liabilities, a rate rise lowers equity measured at market values.
- **Dollar Exposure (ch03.it03):** DV01 is the approximate money a position gains or loses when its yield moves by one basis point.

**Problem solved:** Published accounts may carry some assets at an older value. You will learn to restate them at today's prices and see what is left for the owners.

> [!question] Entry Prediction  
> Lantern Bank (made-up numbers, in millions of dollars) has cash of 9.4 and bonds bought for 90.6. It owes depositors 92.0, so its equity is 8.0.
>
> Interest rates jump, and identical bonds now sell for 78.4. Lantern sells nothing, and no bond payment has been missed.
>
> What equity does its balance sheet show? Could its assets repay every depositor today?

> [!check]- Answer & Why  
> **It can still show equity of 8.0, but it could not repay everyone.**
>
> Cash plus bonds at today's price is $9.4 + 78.4 = 87.8$. Depositors are owed 92.0, so the shortfall is 4.2.
>
> The accounts can show 8.0 because the rules may let Lantern keep reporting the bonds at what it paid, adjusted over time. The number on the page stayed still while the value of the thing it describes fell.

---

### Concrete-to-Abstract Model

#### The concrete case

Lantern's bonds are 5-year zero-coupon bonds that repay 100. When bought, their yield was 2%:

$$
\frac{100}{1.02^5} = 90.6
$$

The yield then jumps to 5%, a rise of 3 percentage points, or 300 basis points:

$$
\frac{100}{1.05^5} = 78.4
$$

Three terms describe what happens next.

| Term | Plain meaning | Lantern |
| --- | --- | --- |
| **Amortized-cost accounting** | Carry a bond at its purchase price, moved gradually toward its repayment value using the *original* yield. Today's rates are ignored. A bond the bank intends and is able to keep until maturity may be labelled **held-to-maturity** and treated this way. | 90.6 |
| **Mark-to-market** | Restate an item at what it would fetch at today's market price. | 78.4 |
| **Unrealized loss** | A fall in market value below the carrying value on an item not yet sold. | $90.6 - 78.4 = 12.2$ |

The **carrying value** (or **book value**) is the number written in the accounts.

#### The same bank, two ways

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 300" width="100%" role="img" aria-label="Lantern Bank at book value has equity of 8.0; at market value its assets fall 4.2 short of deposits">  
<title>Book versus market balance sheet (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="300" fill="`#ffffff`" />  
<g font-family="sans-serif" font-size="12" fill="`#111111`" text-anchor="middle">  
<text x="140" y="22" font-size="14" font-weight="bold">Book value (svg_diagram)</text>  
<text x="480" y="22" font-size="14" font-weight="bold">Market value</text>  
<text x="90" y="50">Assets</text><text x="190" y="50">Claims</text>  
<text x="430" y="50">Assets</text><text x="530" y="50">Claims</text>  
<rect x="40" y="60" width="100" height="18.8" fill="`#cfe8ff`" stroke="`#333333`" />  
<text x="90" y="74" font-size="11">Cash 9.4</text>  
<rect x="40" y="78.8" width="100" height="181.2" fill="`#9ec9f5`" stroke="`#333333`" />  
<text x="90" y="170">Bonds 90.6</text>  
<rect x="140" y="60" width="100" height="184" fill="`#ffe0a8`" stroke="`#333333`" />  
<text x="190" y="155">Deposits 92.0</text>  
<rect x="140" y="244" width="100" height="16" fill="`#b9e6b0`" stroke="`#333333`" />  
<text x="190" y="256" font-size="11">Equity 8.0</text>  
<rect x="380" y="60" width="100" height="18.8" fill="`#cfe8ff`" stroke="`#333333`" />  
<text x="430" y="74" font-size="11">Cash 9.4</text>  
<rect x="380" y="78.8" width="100" height="156.8" fill="`#9ec9f5`" stroke="`#333333`" />  
<text x="430" y="160">Bonds 78.4</text>  
<rect x="380" y="235.6" width="100" height="8.4" fill="`#f8b4b4`" stroke="`#b00020`" stroke-dasharray="4 2" />  
<text x="430" y="262" fill="`#b00020`" font-weight="bold">Shortfall 4.2</text>  
<rect x="480" y="60" width="100" height="184" fill="`#ffe0a8`" stroke="`#333333`" />  
<text x="530" y="155">Deposits 92.0</text>  
<text x="320" y="286">Deposits are the same size on both sides; only the bond value changed.</text>  
</g>  
</svg>

**Economic equity** is assets at market value minus liabilities at market value. Here it is $87.8 - 92.0 = -4.2$. Deposits stay at 92.0 because we assume they can be withdrawn at full value today.

#### A real case: Silicon Valley Bank (SVB)

- [Verified] At the end of 2022, SVB's parent company carried held-to-maturity securities at $91.3 billion, against a market value of $76.2 billion. The $15.1 billion gap was close to its $16.3 billion of total equity. [econbrowser](https://econbrowser.com/?p=48092)
- [Inference] Restating only that one line leaves about $1.2 billion, ignoring tax. That is a partial restatement, so it shows how thin the cushion was and is not a full solvency verdict.
- [Verified] Most of those securities were government or agency-issued mortgage-backed securities with long maturities, and the portfolio's weighted-average duration was 6.2 years. [federalreserve](https://www.federalreserve.gov/publications/2023-april-svb-evolution-of-silicon-valley-bank.htm)
- [Inference] Using your DV01 tool, and treating 6.2 as modified duration: $6.2 \times 76.2 \text{ billion} \times 0.0001$ is about $47 million lost per basis point.

#### The invariant

$$
\text{Economic equity} = \text{Book equity} + \text{asset value changes} - \text{liability value changes}
$$

Here each "change" means **market value minus book value**. An accounting label changes what is *reported*. It does not change what a buyer will pay.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: Harbor Bank (made-up, in millions)

| Line | Book | Market | Why |
| --- | --- | --- | --- |
| Cash | 20 | 20 | Cash does not reprice. |
| Securities already shown at market price | 30 | 30 | Restated already; do not deduct twice. |
| Held-to-maturity bonds | 100 | 80 | Fixed payments, now discounted at higher rates. |
| Variable-rate loans | 50 | 50 | Their interest resets with rates (assume borrowers can still pay). |
| **Total assets** | **200** | **180** |  |
| Deposits | 170 | 170 | Assumed withdrawable at full value today. |
| Long-term fixed-rate debt | 15 | 13 | Its fixed payments are also worth less now. |
| **Equity (assets − liabilities)** | **15** | **−3** |  |

1. **Check the reported sheet:** $200 = 170 + 15 + 15$. Start from accounts that balance.
2. **Find the stale lines:** ask which items have fixed payments and are not yet at market price.
3. **Restate assets:** they fall by 20.
4. **Restate liabilities:** they fall by 2, which *helps* equity because the bank's obligation is worth less.
5. **Reconcile:** $15 - 20 + 2 = -3$.

**Conclusion:** reported equity is positive (15), while economic equity is not (−3).

#### Faded practice: Cedar Bank

Cedar has cash of 10, held-to-maturity bonds carried at 120, and variable-rate loans of 70. It owes deposits of 188 and reports equity of 12. The bonds' DV01 is 0.05 million per basis point.

> [!question] Complete the missing steps
>
> 1. *(Done)* The reported sheet balances: $10 + 120 + 70 = 188 + 12 = 200$.
> 2. Rates rise 200 basis points. Estimated bond loss = ____. Economic equity = ____.
> 3. The rise that takes economic equity to zero = ____ basis points.
> 4. At a 300-basis-point rise, reported equity = ____ and economic equity = ____.

> [!check]- Answer & Why  
> 2. Loss $= 0.05 \times 200 = 10$. Economic equity $= 12 - 10 = 2$. It is still positive, but most of the cushion is gone.  
> 3. Set $12 - 0.05x = 0$, so $x = 240$. At this point the loss equals book equity.  
> 4. Reported equity stays **12**; economic equity is $12 - 15 =$ **−3**. Amortized cost does not respond to the rate move.
>
> **Limit:** DV01 is a straight-line estimate. For ordinary bonds with positive convexity, it overstates the loss from a large rise, so the true zero point is somewhat above 240. For bonds with negative convexity, such as many mortgage-backed securities, the loss can be *larger* than the estimate.

#### Misconception 1: "If it is not in the accounts, it has not happened"

The tempting argument is that Lantern will receive 100 at maturity, so nothing is lost. If rates stay at 5%, the reporting gap does close:

| Years after the shock | 0 | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- | --- |
| Amortized cost | 90.6 | 92.4 | 94.2 | 96.1 | 98.0 | 100 |
| Market value | 78.4 | 82.3 | 86.4 | 90.7 | 95.2 | 100 |
| Gap | 12.2 | 10.1 | 7.8 | 5.4 | 2.8 | 0 |

But compare what 90.6 could now grow into at 5%:

$$
90.6 \times 1.05^5 = 115.6
$$

Lantern will get only 100, which is **15.6 less**. Discount that shortfall back to today:

$$
\frac{15.6}{1.05^5} = 12.2
$$

That is exactly the unrealized loss. The loss can be taken now as a lower price, or lived through as five years of below-market earnings. If depositors require higher interest to stay, Lantern pays it while its bonds still earn 2%.

#### Misconception 2: "Top-rated bonds cannot produce a disastrous loss"

A **AAA rating** is a rating agency's top grade for the likelihood of being paid as promised. It does not rate how far the price can fall.

**Tail risk** means the chance of a rare, very large loss. Take a top-rated 20-year zero-coupon bond and the same 2% to 5% jump:

$$
\frac{100}{1.02^{20}} = 67.3 \quad\longrightarrow\quad \frac{100}{1.05^{20}} = 37.7
$$

That is a **44% loss with no missed payment**. For Lantern's shorter bonds the loss was 13.5%, which was still enough to erase equity equal to 8% of assets. High leverage turns a moderate price fall into insolvency.

#### Misconception 3: "We hedged, so the risk is gone"

Suppose Lantern had an offsetting position that gained 12.2 in this rate rise. Economic equity would be $-4.2 + 12.2 = 8.0$. The hedge would have worked for this move.

Now suppose rates **fall**, and the hedge loses 9.0:

- A margin call can demand that 9.0 **in cash today**.
- Lantern's cash drops from 9.4 to 0.4.
- The matching gain on the bonds is unrealized and pays no bills unless Lantern sells or borrows against them.

A hedge trades one exposure for others, including cash timing. A partial hedge also leaves the uncovered part exposed.

[Verified] The Federal Reserve's review found that SVB removed interest rate hedges while focusing on short-term profits and on protection against falling rates. [federalreserve](https://www.federalreserve.gov/publications/2023-april-svb-key-takeaways.htm)

#### Misconception 4: "It is only a cash problem, not a solvency problem"

**Illiquidity** means being unable to pay cash when due. **Insolvency** means owing more than your assets are worth.

At the 5% rate, depositors withdraw 30. Lantern has 9.4 in cash, so it sells bonds for the other 20.6 at the market price:

- The bonds sold were carried at about 23.8, so Lantern books a **loss of 3.2**.
- Reported equity falls from 8.0 to **4.8**.
- Economic equity stays at **−4.2**, because Lantern swapped bonds for cash of equal market value.

The sale **reveals** part of the loss; it did not create it. [Verified] Selling held-to-maturity securities can also "taint" the portfolio, forcing the remainder to market value. Lantern's reported equity would then drop to −4.2. [blogs.cfainstitute.org](https://blogs.cfainstitute.org/?p=25144)

```mermaid
flowchart TD
    A["Rates rise"] --> B["Bond market value falls"]
    B --> C["Book equity unchanged, economic equity falls"]
    C --> D["Depositors doubt full repayment"]
    D --> E["Withdrawals: urgent cash need"]
    E --> F["Forced sale of bonds"]
    F --> G["Unrealized loss becomes booked loss"]
    G --> D
    D --> H["Depositors check other banks with similar holdings"]
    H --> I["Possible contagion"]
```

[Inference] In a panic, the two problems cannot be handled separately. Doubt about solvency triggers the cash demand, and the cash demand exposes the solvency gap. Lantern's assets are worth 87.8 against 92.0 of deposits, so whoever waits longest may not be paid in full.

**SVB's sequence:** [Verified] On March 8, 2023, it announced it had sold $21 billion in available-for-sale (AFS) securities, was booking a $1.8 billion after-tax loss, and sought new capital. Deposit outflows were over $40 billion on March 9, and the bank was closed on March 10. [federalreserve](https://www.federalreserve.gov/publications/2023-april-svb-executive-summary.htm)[federalreserve](https://www.federalreserve.gov/publications/2023-april-svb-key-takeaways.htm)

Those *available-for-sale* securities were a separate pile, already shown at market value in the accounts. [Inference] The announcement drew attention to losses and cash pressure that did not begin that day.

---

### Exit Check (Production & Transfer)

> [!question] Northgate Savings (made-up, in millions)
>
| Assets | Book | Market | Liabilities and equity | Book | Market |
| --- | --- | --- | --- | --- | --- |
| Cash | 8 | 8 | Deposits | 180 | 180 |
| AAA held-to-maturity bonds | 150 | 126 | Fixed-rate debt | 10 | 9 |
| Variable-rate loans | 36 | 36 | Equity | 10 | ? |
| Hedge gain (not yet cash) | 6 | 6 |  |  |  |
>
> The manager says: "Our bonds are AAA, we are hedged, and we report positive equity. Any trouble would be only about cash."
>
> 1. Calculate economic equity.
> 2. Depositors withdraw 40. Northgate uses its 8 of cash and sells bonds at market value for the rest. Find reported equity and economic equity afterwards.
> 3. Explain causally why those two figures respond differently, and judge the manager's claim.

> [!check]- Answer & Why  
> **1.** Market assets are $8 + 126 + 36 + 6 = 176$. Market liabilities are $180 + 9 = 189$. **Economic equity is −13.** Check: $10 - 24 + 1 = -13$.
>
> **2.** Northgate must raise 32. Each 126 of market value is carried at 150, so the bonds sold were carried at $32 \times \frac{150}{126} = 38.1$. The booked loss is 6.1, giving **reported equity of 3.9**. **Economic equity stays at −13** (we assume no tax and no forced restatement of the unsold bonds).
>
> **3.** Before the sale, the accounts held the old value. Selling replaces that value with the actual cash price, so book equity falls. Market-value equity already used that price, so it does not change.
>
> **The claim fails:**
>
> - AAA speaks to payment, not to price.
> - The hedge gain of 6 is already counted and is far too small. It is also not spendable cash.
> - Positive reported equity rests on the old bond value.
> - The cash problem and the solvency problem feed each other: assets at market value cannot cover all the liabilities.
>
> If the accounting rules forced the remaining bonds to market value, reported equity would fall further. Including the debt at its market value of 9, it would match the −13; if the debt stayed at book, it would show −14.

---

### Retention Anchors

**Core primitives**

- **Amortized cost:** original price, adjusted toward repayment value at the original yield.
- **Mark-to-market:** value at today's price.
- **Unrealized loss:** value lost on something not yet sold.
- **Economic equity:** market value of assets minus market value of liabilities.

**Causal edges**

- Rates up → fixed payments are worth less today → economic equity can fall while book equity stays put.
- Cash demand → forced sale → hidden loss appears in the accounts.
- Doubt about solvency → withdrawals → more sales → more visible losses → more doubt.

**Boundary conditions**

- At maturity, amortized cost and market value meet if the issuer pays in full. The income given up along the way is still a cost.
- A liability's value can also fall when rates rise, so restate both sides.
- Keeping deposits at full value assumes they can be withdrawn today.
- The examples assume sales at the quoted market price; receiving less would make things worse.
- Positive reported equity alone does not establish that economic equity is positive.

## Sticky Money vs Flighty Money

## Sticky Money vs Flighty Money

### Advance Organizer

On 8 March 2023, Silicon Valley Bank (SVB) said it had sold $21 billion of securities at a loss of nearly $2 billion and wanted to raise new money from investors. The next day customers pulled over $40 billion, and the bank expected more than $100 billion more to go the day after. It was closed on 10 March. [banking.senate.gov](https://banking.senate.gov/imo/media/doc/letter_to_powell_on_svb_anniversary.pdf)[federalreserve](https://www.federalreserve.gov/publications/2023-April-SVB-Evolution-of-Silicon-Valley-Bank.htm)

Much of the bank's money was in bonds that had lost market value when interest rates rose. That loss built up over about a year. The collapse took about two days. The difference in speed comes from **who had lent the bank its money**.

A few plain terms:

- A **deposit** is money a customer lends to a bank. It is the bank's liability.
- A **demand deposit** can be taken out on any day.
- A **term deposit** is locked until an agreed date, sometimes breakable for a penalty.

**Where this fits.** In *Duration Gap* (ch04.it02), you measured how a rate shock reaches equity, using a duration for liabilities. In *Hidden Losses* (ch04.it03), you saw that book value can hide a market-value loss. This unit asks where the liability duration comes from. For many deposits no contract states it, so someone has to **assume** it.

---

### Entry Prediction

> [!question] Commit before reading on  
> A bank has 1,000 customers:
>
> - 990 households hold $20,000 each.
> - 10 companies hold $8,000,000 each.
>
> Deposit insurance covers each customer up to $250,000. So 99% of customers are fully protected.
>
> What share of the bank's **money** is unprotected: about 1%, 20%, 50% or 75%?

> [!check]- Answer & Why  
> About **78%**.
>
> - Household money: $990 \times 20{,}000 = \$19.8$ million, all covered.
> - Company money: $10 \times 8{,}000{,}000 = \$80$ million.
> - Uncovered company money: $10 \times (8{,}000{,}000 - 250{,}000) = \$77.5$ million.
> - Share: $77.5 / 99.8 \approx 77.7\%$.
>
> Counting customers says "very safe". Counting money says most of the funding has a reason to worry. A bank has to repay money, not headcount.

---

### Intuition to Formalism

#### Step 1: Who is protected?

**Deposit insurance** is a promise, usually backed by a government agency, to repay depositors if their bank fails. The **deposit insurance limit** is the most that promise covers. In the United States it is $250,000 per depositor, per insured bank, for each ownership category (an ownership category is the legal form of holding, such as a single or a joint account). Limits differ by country. [pymnts](https://www.pymnts.com/legal/bank-regulation/2026/fdic-deposit-rule-gives-banks-more-room-for-business-cash/)

A depositor with $1,000,000 in one account therefore has $250,000 insured and $750,000 **uninsured**. The insured part has little reason to flee. The uninsured part can be lost, and whoever leaves first gets paid in full.

#### Step 2: Do they leave together?

**Uninsured depositor concentration** asks two questions:

1. What share of deposits is above the limit?
2. Is that money held by a few depositors, or by a group that shares news and tends to act together?

SVB scored badly on both. About 94% of its deposits were uninsured at the end of 2022, and they were heavily concentrated in technology and life sciences companies backed by venture capital (investors who fund young firms). [federalreserve](https://www.federalreserve.gov/publications/2023-april-svb-evolution-of-silicon-valley-bank.htm)[banking.senate.gov](https://banking.senate.gov/imo/media/doc/letter_to_powell_on_svb_anniversary.pdf)

#### Step 3: Sort by why and how fast

| Type of money | Why it would leave | How fast |
| --- | --- | --- |
| Locked term deposit | The date arrives | Set by contract |
| Insured everyday household accounts | Needs the cash, or slowly finds a better rate | Slow |
| Insured money attracted by a top rate | A better rate appears | Medium to fast |
| Uninsured, many unrelated holders | Bad news or a better rate | Fast |
| Uninsured, few or connected holders | Fear of being last | Hours |

```mermaid
flowchart TD
    A["A block of deposits"] --> B{"Can it leave today?"}
    B -->|No| T["LOCKED: contract sets the clock"]
    B -->|Yes| C{"Above the insurance limit?"}
    C -->|No| D{"There mainly for a high rate?"}
    D -->|No| S["STICKY: tends to stay for years"]
    D -->|Yes| P["PRICE-DRIVEN: leaves for better offers"]
    C -->|Yes| E{"Few or connected holders?"}
    E -->|No| M["WATCHFUL: may leave on bad news"]
    E -->|Yes| F["FLIGHTY: can all leave at once"]
```

This is a first-pass sort. Real depositors can differ from their category.

#### Step 4: Put a clock on it

The **contractual maturity** of a demand deposit is today. Yet many such balances sit still for years. **Behavioral maturity** is how long the bank *expects* money to actually stay, judged from how depositors behave.

It is an estimate, not a fact. It goes straight into the liability duration.

#### Step 5: The general rule

Sort deposits into blocks. Give each block a duration based on its behavioral maturity. Take the value-weighted average:

$$
D_L = \sum_i w_i D_i
$$

Here $w_i$ is block $i$'s share of liabilities and $D_i$ its modified duration. Then, as before:

$$
\text{Gap} = D_A - \frac{L}{A}D_L \qquad \Delta E \approx -\,\text{Gap} \times A \times \Delta y
$$

($D_A$ is asset duration, $A$ assets, $L$ liabilities, $\Delta E$ the change in economic value of equity, $\Delta y$ the rate change.)

If one block is assumed to stay longer than it really will:

$$
\text{Gap understated by} = \frac{\text{that block}}{A} \times (D_{\text{assumed}} - D_{\text{true}})
$$

---

### Worked Example: Harbor Bank

All figures are in millions, and the block durations are illustrative assumptions.

| Assets |  | Liabilities and equity |  | Bank's assumed $D$ |
| --- | --- | --- | --- | --- |
| Cash ($D=0$) | 10 | Insured household deposits | 45 | 4 |
| Bonds ($D=5$) | 90 | Term deposits | 15 | 2 |
|  |  | Uninsured, connected firms | 30 | 3 |
|  |  | Equity | 10 |  |

**1. Asset duration.** $D_A = 0.1(0) + 0.9(5) = 4.5$. Cash does not change value when rates move, so only the bonds contribute.

**2. The bank's liability duration.** $(45 \times 4 + 15 \times 2 + 30 \times 3)/90 = 3.33$.

**3. The bank's gap.** $4.5 - 0.9 \times 3.33 = 1.5$.

**4. Sort the money honestly.** The 30 is uninsured and connected. On the day it matters it can leave at once, so its duration is about 0, not 3.

**5. Corrected gap.** $D_L = (180 + 30 + 0)/90 = 2.33$, so the gap is $4.5 - 0.9 \times 2.33 = 2.4$.

**6. Apply a 2-point rate rise.**

|  | Gap | Equity lost | Equity left |
| --- | --- | --- | --- |
| Bank's model | 1.5 | 3.0 | 7.0 |
| Honest sort | 2.4 | 4.8 | 5.2 |

No bond changed. One assumption hid 1.8 million of loss. The shortcut agrees: $\frac{30}{100} \times (3 - 0) = 0.9$ years of missing gap.

### Faded Example: Reef Bank

Assets are 200: cash 20, and bonds 180 with $D=6$. Deposits are 184: insured households 92 (assumed $D=4$) and uninsured connected firms 92 (assumed $D=3$). Equity is 16.

> [!question] Your turn
>
> 1. Find the bank's gap.
> 2. Find the gap if the uninsured block has $D=0$.
> 3. Rates rise 3 points. What equity does each version predict?

> [!check]- Answer & Why
>
> 1. $D_A = 0.9 \times 6 = 5.4$. $D_L = (4+3)/2 = 3.5$ because the blocks are equal. Gap $= 5.4 - 0.92 \times 3.5 = 2.18$.
> 2. $D_L = (4+0)/2 = 2$. Gap $= 5.4 - 0.92 \times 2 = 3.56$.
> 3. Model: $16 - 2.18 \times 200 \times 0.03 = 16 - 13.08 = +2.92$. Honest: $16 - 3.56 \times 200 \times 0.03 = 16 - 21.36 = -5.36$.
>
> **Why it matters:** the model says "badly hurt but solvent". The honest sort says **insolvent**. The sign of equity depends on the deposit assumption. (A 3-point move is large, so these first-order figures are approximate.)

---

### First-Principles Mechanism & Misconceptions

#### Why sticky money protects a bank

Suppose a bank pays little interest on money that really will stay for three years. When market rates rise, the present value of what it owes **falls**, just as a bond's price falls. That fall in the liability offsets part of the fall in the assets.

If the money leaves today, the bank must repay the full face amount. The offset disappears.

So stickiness needs two things: the money **stays**, and its rate **stays low**. Money that remains only because the bank keeps raising its rate gives much less protection.

#### Why concentration is dangerous

Take 100 equal deposits and two patterns of behavior:

| Pattern | A typical week | Long-run average leaving |
| --- | --- | --- |
| Each decides separately, 5% chance per week | About 5 leave | 5 per week |
| All move together, in 5 weeks out of 100 | Nobody leaves | 5 per week |

The averages match. Cash for 10 withdrawals would cover the first bank in nearly every week. It would fail the second bank every time the group moved.

#### Misconception 1: "Deposits are stable because most customers rarely withdraw"

> [!question] Predict  
> A bank's records show ten quiet years. Is that good evidence the money will stay next month?

> [!check]- Answer & Why  
> **Refute:** quiet years show behavior when depositors had no reason to move. In your entry puzzle, 990 calm households held only about 20% of the money.
>
> **Repair:** count money, not customers. Ask what each block would do on the bad day, not the typical day.

#### Misconception 2: "All deposits are equally likely to leave"

One $8,000,000 company balance and four hundred $20,000 household balances add to the same total. The company has $7,750,000 at risk and one person can move it. The households have nothing above the limit and would need four hundred separate decisions. **Repair:** sort first, then average.

#### Misconception 3: "Cash trouble and insolvency are separate problems"

*Illiquid* means unable to pay cash when asked. *Insolvent* means assets are worth less than liabilities. Take a bank with cash 10, bonds 90 ($D=5$), deposits 90 and equity 10. Rates rise 3 points.

> [!question] Predict  
> The bonds will repay in full at maturity. Can we say whether this bank is solvent without knowing about its depositors?

> [!check]- Answer & Why  
> **No.**
>
|  | Deposits stay ($D_L=3$) | Deposits leave now ($D_L=0$) |
| --- | --- | --- |
| Book equity before any sale | 10 | 10 |
| Fall in bond value | 13.5 | 13.5 |
| Offsetting fall in liability value | 8.1 | 0 |
| Economic value of equity | **+4.6** | **−3.5** |
>
> Check the right column directly: cash 10 plus bonds worth 76.5 gives 86.5, which cannot repay 90.
>
> **Repair:** during a panic, the funding decides what the assets must be worth *today*. Forced sales turn unrealized losses into recorded ones, and visible losses can frighten more depositors.

#### Misconception 4: "A hedge removes the risk"

A hedge is sized from a measured gap. Suppose Harbor Bank hedges away its modelled gap of 1.5 years. The honest gap was 2.4, so **0.9 years stay unprotected**. A hedge on bond values also does nothing to make a depositor stay.

SVB shows both errors in one place. According to the Federal Reserve's review, in 2022 the firm changed its deposit duration assumptions to deal with a breach of its risk limit instead of managing the real risk, and also removed rate hedges. [federalreserve](https://www.federalreserve.gov/publications/files/svb-review-20230428.pdf)

#### Boundary conditions

- Insurance weakens the motive to flee from fear. It does not stop depositors leaving for a better rate.
- Uninsured money is not always instant. Firms that rely on a bank for payroll and payments may be slower to move.
- Behavioral maturity can **shorten when rates rise**, because savers start looking for better offers. The offset can shrink just when it is needed.
- Governments sometimes protect uninsured depositors in an emergency, as the US did for SVB. A depositor cannot count on that in advance.
- **Contagion:** depositors at similar banks may ask whether theirs is next. Signature Bank, where almost 90% of deposits were uninsured, failed two days after SVB. [fdic](https://www.fdic.gov/system/files/2024-07/options-deposit-insurance-reform-section-2.pdf)

---

### Contrasting Cases

|  | Start-up bank | Town bank | Online high-rate bank | **Non-example:** 5-year bond the bank issued |
| --- | --- | --- | --- | --- |
| Funding | Large connected firms | Many households | Insured rate-seekers | Investors who cannot demand early repayment |
| Above limit? | Mostly | Mostly not | No | Insurance does not apply |
| Main exit reason | Fear | Cash needs | Price | Maturity date |
| Exit pattern | Sudden | Slow | As rivals outbid | Fixed |
| Behavioral maturity | Near 0 in a panic | Often long | Short unless the bank pays up | No estimate needed: contract sets it |

The bond is a non-example because there is no depositor behavior to guess. Its duration still follows from its cash-flow schedule.

---

### Exit Check

> [!question] 1. Mechanism recall  
> Why can running be sensible for an uninsured depositor, even one who thinks the bank is probably fine?

> [!check]- Answer & Why  
> Leaving early costs little: the hassle of moving. Staying and being wrong can cost the uninsured balance. Early leavers are paid in full while cash lasts. If others run, forced sales can make a weak bank fail, so each person's fear of others running is itself a reason to run.

> [!question] 2. Discrimination  
> Rank these from stickiest to flightiest:
>
> - (a) salary accounts of 40,000 households, all well under the limit
> - (b) 12 linked tech firms with $30 million each in demand accounts
> - (c) 5-year term deposits that cannot be broken
> - (d) insured savers who arrived last month for the top advertised rate

> [!check]- Answer & Why  
> **c, a, d, b.**
>
> - (c) cannot leave before the date.
> - (a) can leave but has little reason to.
> - (d) is insured, yet came for price and may go for price.
> - (b) is mostly uninsured, concentrated and connected.
>
> Note that (d) shows "insured" is not the same as "sticky".

> [!question] 3. Novel transfer  
> Cedar Bank has assets of 500 and equity of 20. Its model shows a gap of 1.0 year, and it has hedged that to zero. The model assumes 150 of deposits stay with $D=4$. These belong to a few connected property developers, far above the limit. Rates rise 2.5 points and the developers can leave at once. What loss was the bank missing, and what can the hedge not do?

> [!check]- Answer & Why  
> Missing gap: $\frac{150}{500} \times (4 - 0) = 1.2$ years.
>
> Loss: $1.2 \times 500 \times 0.025 = 15$. That takes equity from the modelled 20 down to about **5**.
>
> The hedge was sized to the wrong gap, and it cannot keep the developers from leaving. The bank still needs up to 150 in cash quickly, possibly by selling assets.

> [!question] 4. Spiral link (ch01.it01 and ch04.it03)  
> "The bank bought safe bonds, and the loss is only on paper." Which two hidden conditions does this sentence rely on?

> [!check]- Answer & Why
>
> 1. **"Safe" means safe from default, not from price falls.** A rate rise still lowers market value.
> 2. **"Only on paper" requires funding that stays** long enough, and cheaply enough, for the bank to hold the bonds.
>
> If depositors leave, the bank may have to sell, and the paper loss becomes a real one.

---

### Retention Anchors

**Primitives**

- **Deposit insurance limit:** the most that is protected, applied per depositor under the scheme's rules.
- **Uninsured depositor concentration:** how much money is unprotected, and whether its holders act together.
- **Behavioral maturity:** how long money is *expected* to stay. It is an assumption.

**Causal edges**

- Above the limit → reason to leave first.
- Few or connected holders → withdrawals arrive together.
- Overstated stay → overstated $D_L$ → understated gap → undersized hedge.
- Funding leaves → forced sales → hidden losses become real.

**Refuted**

- "Customers rarely withdraw, so deposits are stable." Count money on the bad day.
- "All deposits are alike." Sort by why and how fast.
- "Cash trouble is separate from solvency." In a panic, funding decides whether losses can be waited out.
- "We hedged, so we are safe." A hedge is only as good as the gap it was sized on.

**One line to keep:** sticky is a *reason to stay*, not just a *history of staying*.

## Repo and Haircuts: Borrowing Against Assets

## Repo and Haircuts: Borrowing Against Assets

### Advance Organizer

**Where you are:** Chapter 4, Leverage and Funding Fragility. This unit explains how borrowed money can be withdrawn or shrunk, even when the borrower owns good assets.

**Two refreshers:**

- **Debt contracts (ch00.it05):** a debt states who owes whom, how much, and *when*. The "when" drives this whole unit.
- **Leverage (ch04.it01):** leverage is assets divided by equity (your own stake). At 50 times leverage, a 2% fall in asset value wipes out 100% of equity.

**The problem, concretely:** in March 2008 the US investment bank Bear Stearns depended heavily on loans that had to be renewed every day. Within a few days, lenders stopped renewing, and its pool of ready cash fell from roughly $18 billion to about $2 billion. It was sold in an emergency rescue. How can loans backed by assets disappear that fast?

> [!question] Entry Prediction  
> A fund holds $100m of government bonds. It paid with $2m of its own money and $98m borrowed for one day. Tomorrow the lender will lend only 95% of the bonds' value instead of 98%. The bond price has not moved, and no new money is available.
>
> What share of the bonds must the fund sell: **3%, 5%, 30% or 60%**? Commit to one, with a reason.

> [!check]- Answer & Why  
> **60%.** With only $2m of its own, and now needing to supply 5\% of whatever it holds, the fund can hold at most $2 / 0.05 = 40$ million. It must go from $100m to $40m.
>
> "3%" treats the change as 3 percentage points of the holdings. The fund can indeed find no spare $3m, and each $1 of bonds sold frees only $0.05 of its own money, because the other $0.95 goes to repay the lender.

### Concrete-to-Abstract Model

#### 1. One trade: the repo

A **repo** (short for *repurchase agreement*) is a sale of an asset together with a promise to buy it back later at a slightly higher price. In economic terms it is a loan with the asset as collateral. The price difference is the interest.

Suppose the fund borrows $98m overnight at 3.6% a year, counting a year as 360 days:

$$
\text{interest} = 98{,}000{,}000 \times \frac{0.036}{360} = 9{,}800
$$

```mermaid
sequenceDiagram
    participant F as Fund (borrower)
    participant L as Cash lender
    Note over F,L: Today
    F->>L: Bonds worth 100,000,000
    L->>F: Cash 98,000,000
    Note over F,L: Tomorrow
    F->>L: Cash 98,009,800
    L->>F: Same bonds returned
    Note over F,L: A new loan must now be agreed, possibly on new terms
```

The $2m gap between the bonds' value and the cash lent is the lender's cushion. The **haircut** is that gap as a percentage of the collateral's value:

$$
h = \frac{\text{collateral value} - \text{cash lent}}{\text{collateral value}} = \frac{100 - 98}{100} = 2\%
$$

If the fund fails to pay, the lender keeps the bonds and sells them. Their price can fall about 2% before the lender loses money (ignoring interest).

#### 2. The same trade as a balance sheet

| Assets |  | Funded by |  |
| --- | --- | --- | --- |
| Bonds | $100m | Repo debt | $98m |
|  |  | Equity | $2m |

The haircut is the part of the purchase that **the borrower must pay for with equity**.

#### 3. The general rule: haircut sets maximum leverage

Let $A$ be assets, $E$ equity and $h$ the haircut. The lender provides at most $(1-h)A$, so you must provide at least $hA$:

$$
E \ge hA \quad\Longrightarrow\quad \frac{A}{E} \le \frac{1}{h}
$$

This is the **haircut-implied maximum leverage**: $1/h$. It assumes all the assets are financed in repo at that haircut.

| Haircut | Maximum leverage | Assets supported by $2m |
| --- | --- | --- |
| 1% | 100× | $200m |
| 2% | 50× | $100m |
| 5% | 20× | $40m |
| 10% | 10× | $20m |

The move from 2% to 5% is only 3 percentage points, but the equity required per dollar of bonds becomes **2.5 times** as large.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 290" role="img" aria-label="Holdings shrink from 100 to 40 when the haircut rises from 2 to 5 percent with equity fixed at 2">  
<title>(svg_diagram) Same equity, smaller balance sheet</title>  
<rect x="0" y="0" width="520" height="290" fill="`#ffffff`" />  
<text x="260" y="24" text-anchor="middle" font-size="15" fill="`#111111`">(svg_diagram) Same 2m equity, smaller balance sheet</text>  
<rect x="90" y="50" width="110" height="196" fill="`#9ec5fe`" stroke="`#1d4ed8`" />  
<rect x="90" y="246" width="110" height="4" fill="`#b91c1c`" />  
<text x="145" y="150" text-anchor="middle" font-size="13" fill="`#111111`">Borrowed 98</text>  
<text x="208" y="253" font-size="12" fill="`#b91c1c`">Equity 2</text>  
<text x="145" y="272" text-anchor="middle" font-size="13" fill="`#111111`">2% haircut: holds 100</text>  
<rect x="320" y="50" width="110" height="120" fill="none" stroke="`#6b7280`" stroke-dasharray="6 4" />  
<rect x="320" y="170" width="110" height="76" fill="`#9ec5fe`" stroke="`#1d4ed8`" />  
<rect x="320" y="246" width="110" height="4" fill="`#b91c1c`" />  
<text x="375" y="115" text-anchor="middle" font-size="13" fill="`#374151`">Must sell 60</text>  
<text x="375" y="212" text-anchor="middle" font-size="13" fill="`#111111`">Borrowed 38</text>  
<text x="438" y="253" font-size="12" fill="`#b91c1c`">Equity 2</text>  
<text x="375" y="272" text-anchor="middle" font-size="13" fill="`#111111`">5% haircut: holds 40</text>  
<path d="M225 140 L295 140 M285 133 L295 140 L285 147" fill="none" stroke="`#111111`" stroke-width="2" />  
</svg>

If you start at the maximum, equity is unchanged, no new equity arrives and bonds sell at their current market value:

$$
\text{share sold} = 1 - \frac{h_{old}}{h_{new}} = 1 - \frac{2\%}{5\%} = 60\%
$$

#### 4. Why the terms can change: rollover risk

**Rollover risk** is the risk that short-term borrowing comes due and cannot be renewed, or can be renewed only on worse terms. A one-day repo faces this test every day.

```mermaid
flowchart TD
    A[Repo comes due] --> B{Will the lender renew?}
    B -->|Same terms| C[Holdings unchanged]
    B -->|Bigger haircut| D[More equity needed per bond]
    B -->|Higher interest rate| E[Holding the bonds earns less or loses money]
    B -->|No| F[Repay the whole loan now]
    D --> G[Add equity or sell]
    F --> G
    E --> H[Pay the extra cost or sell]
```

The higher-rate branch links to rate inversion: if the daily borrowing rate rises above what the bonds yield, the borrower pays more than it earns.

Lending standards also swing. Haircuts tend to be low in calm periods, which permits high leverage, and higher when lenders become nervous. In 2007–08, one widely cited measure of haircuts on securities built from pooled loans (Gorton and Metrick) rose from near zero to around 45%. In another large part of the repo market, haircuts moved much less, and some lenders simply stopped lending to troubled firms.

### Worked -> Faded Practice + Misconception Repair

#### Worked example

A firm has $8m of equity and borrows as much as a 4% haircut allows. The haircut then rises to 10%.

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Starting holdings | $8 / 0.04 = 200$ | Equity must cover 4% of holdings |
| 2. Starting debt | $200 - 8 = 192$ | Balance-sheet identity |
| 3. New maximum holdings | $8 / 0.10 = 80$ | Same equity must now cover 10% |
| 4. Required sale | $200 - 80 = 120$, which is 60% | Excess holdings can no longer be financed |
| 5. Check the debt | $192 - 120 = 72 = 90\% \times 80$ | Remaining loan fits the new haircut |

The alternative to selling is new equity. Keeping all $200m needs $0.10 \times 200 = 20$ million, so the firm would have to find $12m more.

#### Your turn

> [!question] Faded step  
> A fund has $6m of equity at a 3\% haircut, borrowing the maximum. It therefore holds $6/0.03 = 200$ million. The haircut rises to 12%.
>
> Find (a) the new maximum holdings, (b) the share that must be sold, and (c) the new equity needed to sell nothing.

> [!check]- Answer & Why  
> (a) $6 / 0.12 = 50$ million, because the unchanged $6m must now be 12% of holdings.
>
> (b) $(200 - 50)/200 = 75\%$. Shortcut: $1 - 3/12 = 75\%$.
>
> (c) Keeping $200m needs $0.12 \times 200 = 24$ million of equity, so $18m more.
>
> Check: debt falls from 194 to $194 - 150 = 44$, which is 88% of 50.

#### Repair 1: "Good collateral means the loan cannot suddenly dry up"

**This is false.** Collateral reduces what a lender loses if you fail. It does not oblige the lender to lend again tomorrow.

A cautious cash lender may not want to end up owning bonds and having to sell them. Declining to renew is easier. Bear Stearns found that even high-quality collateral was not enough to keep some lenders.

For you, a refusal to lend is like a haircut of 100% from that lender. Unless another lender steps in, the $100m fund must repay $98m, which means selling 98% of its bonds.

#### Repair 2: "AAA-rated assets carry little risk of rare, large losses"

**AAA** is the top grade a credit rating agency gives. It is an opinion about repayment. It does not promise a stable price before maturity or a stable haircut.

- A long-maturity bond can be very likely to repay and still fall sharply when yields rise, because price and yield move in opposite directions.
- In 2007–08, many AAA-rated securities backed by mortgages lost substantial market value and became much harder to borrow against.

Rare but severe events (often called *tail risk*) therefore remain, and leverage magnifies them.

#### Repair 3: "A hedge removes the risk"

A hedge offsets **particular price changes**. It does not fix your haircut, renew your loan or guarantee that cash arrives when you need it.

In September 2022, many UK pension-related funds used repo and other contracts to hedge the effect of interest rates on future pension promises. UK government bond yields jumped by more than 100 basis points within days. The value of the pension promises fell too, which helped the schemes on paper. But the funds faced immediate calls for cash and collateral, while that benefit produced no cash. Many sold bonds, and the Bank of England stepped in to buy them temporarily. This is a gain–loss timing mismatch with leverage attached.

#### Repair 4: "Short of cash is one problem, insolvent is another"

The definitions differ: you are **illiquid** when you cannot raise cash in time, and **insolvent** when your debts exceed your assets. During a panic, however, raising cash may require a forced sale below market value.

Take the $100m fund with $2m equity facing a 5% haircut. Suppose each sale fetches a fixed discount below the earlier market value:

| Discount | Holdings that must be sold | Equity left |
| --- | --- | --- |
| 0% | $60m | $2m |
| 1% | $75m | $1.25m |
| 2% | $100m | $0 |

A discount makes the required sale larger, because each sale raises less cash and also uses up equity. At 2%, a problem that began as a cash shortage has consumed all the equity. A firm with a thick equity cushion could survive the same sale, so the two problems are distinct but **not safely separable** when equity is thin.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> The collateral is a high-quality government bond and its price has not changed. In three or four sentences, explain how the borrower can still be in serious trouble tomorrow.

> [!check]- Answer & Why  
> A strong answer links these steps:
>
> 1. The loan expires tomorrow, so the lender can choose new terms or decline.
> 2. A higher haircut raises the equity needed for each bond held.
> 3. Without new equity, holdings above $E/h$ must be sold to repay debt.
>
> The key point is that the trouble comes from the **short term of the funding**. It needs no change in the bond's price or repayment prospects.

> [!question] 2. Apply it to a new case  
> A fund has $10m of equity and $250m of bonds, financed in repo at a 4% haircut. The bonds have a modified duration of 4. In one day, their yield rises by 0.25 percentage points **and** the haircut rises to 6%.
>
> (a) How much must be sold, using the first-order price-change rule and assuming sales at the new market price?
>
> (b) Now suppose a hedge had offset the whole price loss and paid that cash immediately, with the cash used to repay debt. How much must be sold?

> [!check]- Answer & Why  
> **(a)** The price change is about $-4 \times 0.25\% = -1\%$, a loss of $2.5m.
>
> - Bonds are now worth $247.5m and equity is $7.5m.
> - Maximum holdings are $7.5 / 0.06 = 125$ million.
> - The sale is $247.5 - 125 = 122.5$ million, about **49.5%** of the holdings.
>
> Two effects add up. At the old 4% haircut, the price loss alone would have required selling $60m (maximum holdings of $187.5m). The higher haircut requires another $62.5m.
>
> **(b)** Equity stays at $10m, so maximum holdings are $10 / 0.06 \approx 166.7$ million. The sale is $247.5 - 166.7 \approx$ **$80.8m**.
>
> The hedge protected equity and reduced the sale. It did nothing about the higher haircut.

### Retention Anchors

**Core primitives**

- **Repo:** sell an asset now and promise to buy it back; in effect, a secured loan.
- **Haircut:** $h = (\text{collateral value} - \text{cash lent}) / \text{collateral value}$.
- **Maximum leverage:** $1/h$.
- **Rollover risk:** maturing debt is not renewed, or is renewed on worse terms.

**Causal edges**

- Haircut rises → more equity needed per asset → add equity or sell.
- Price falls → equity shrinks → maximum holdings shrink.
- Forced sale at a discount → equity shrinks further → a cash shortage can become insolvency.

**Boundary conditions**

- The shortcut $1 - h_{old}/h_{new}$ applies only if you start at maximum leverage, equity is unchanged, no new equity arrives and sales occur at market value.
- If you are below the maximum, compare your holdings with $E/h_{new}$. No sale is required if holdings are already at or below it.
- Longer-term funding delays the renewal test but does not by itself remove price risk, and contracts may still allow calls for more collateral.

**Carry forward:** this unit followed one borrower with a given sale price. Next, consider what happens when many borrowers have to sell the same assets at once.

## The Deleveraging Spiral

## The Deleveraging Spiral

### Advance Organizer

**Goal.** Given a borrower that must get its leverage back down, you will calculate how much it has to sell, what that selling does to prices, and whether the damage stops.

**What you already have**

- **Row rules (ch00.it02):** you write a formula once, then apply it row by row, with each row feeding the next.
- **Leverage (ch04.it01):** leverage $L$ is assets divided by equity, so a price fall of fraction $f$ costs equity about $L \times f$ of its value.
- **Repo and haircuts (ch04.it05):** a repo lender lends less than the collateral is worth, and that gap (the haircut) caps your leverage.

**Three new terms**

| Term | Plain meaning |
| --- | --- |
| **Forced deleveraging** | Selling assets to repay debt because a lender, a rule or a cash shortage leaves you little choice |
| **Price impact** | The fall in price caused by the selling itself |
| **Loss spiral** | A loop: loss → forced sale → price impact → new loss |

**A real case.** In September 2022, UK government bond yields jumped, so their prices fell sharply. Some pension-linked funds had used borrowed money to **hedge** (offset) the pensions' interest-rate risk. The funds faced urgent demands for cash and collateral. Selling bonds to meet them pushed prices down further, which triggered more demands. The Bank of England stepped in on 28 September and bought bonds to break the loop.

The hedge did not remove all risk. It left a need for cash *now*, the same timing problem you met in **The Hedge That Ran Out of Cash** (ch01.it03).

**When this procedure applies:** a holder is leveraged, must restore a limit or raise cash, and is selling enough to move the price.

> [!question] Entry Prediction  
> A fund holds $1,000m of bonds, funded by $100m of equity and $900m of debt (10× leverage). Bond prices fall 2%. The fund must get back to 10×.
>
> 1. Must it sell about $20m, $180m or $200m?
> 2. If its selling pushes prices down, is it finished after that sale?

> [!check]- Answer & Why
>
> 1. **$180m.** Equity falls to $80m, so 10× allows only $800m of assets. The fund holds $980m and must sell $180m. Selling only the $20m lost would leave $960m on $80m of equity, which is 12×.
> 2. **No.** A further price fall hits the $800m still held. Equity drops again, leverage is above 10× again, and another sale is needed.

### Conceptual Why + Worked Example

#### Step 1: One round, in numbers

The sale cash repays debt. We assume for now that the sold bonds fetch the current price.

| Balance sheet ($m) | Start | After 2% fall | After sale |
| --- | --- | --- | --- |
| Assets | 1,000 | 980 | 800 |
| Debt | 900 | 900 | 720 |
| Equity | 100 | 80 | 80 |
| Leverage | 10× | 12.25× | 10× |

Notice two things. The **price fall** reduces equity. The **sale** does not, at this instant: it removes $180m of assets and $180m of debt together.

#### Step 2: Why the sale is $(L-1) \times f \times A$

Start at leverage $L$ with assets $A$, so equity is $A/L$. Prices fall by fraction $f$.

1. The loss is $fA$, so new equity is $A/L - fA$. *Lenders are owed the same, so equity takes the whole loss.*
2. Allowed assets are $L \times \text{new equity} = A - LfA$. *This rearranges the leverage ratio.*
3. Assets currently held are $A - fA$. *The bonds are now worth less.*
4. The sale is what you hold minus what you may hold:

$$
S = (A - fA) - (A - LfA) = (L-1)\,f\,A
$$

Check: $(10-1) \times 0.02 \times 1000 = \$180\text{m}$.

In words, **each $1 of loss forces $(L-1)$ dollars of sales.** Here $20m of loss forces $180m of sales.

#### Step 3: Add price impact

Suppose each $100m the fund sells pushes the price down another 0.5\%. Per $1m sold, the fall is $k = 0.00005$ (that is, 0.005%).

The $180m sale therefore causes a fall of $180 \times 0.00005 = 0.9\%$. It hits the $800m still held, for a loss of $7.2m.

```mermaid
flowchart TD
    A["Outside price fall"] --> B["Loss reduces equity"]
    B --> C{"Any equity left?"}
    C -- No --> D["Insolvent: spiral ends in ruin"]
    C -- Yes --> E["Leverage above limit: sell (L-1) x loss"]
    E --> F["Selling pushes price down"]
    F --> G["Remaining assets lose value"]
    G --> B
```

#### Step 4: Write the row rules

For each round, with $A$ and $E$ taken from the start of that round:

| Order | Quantity | Rule |
| --- | --- | --- |
| 1 | Price fall $f$ | Round 1: the outside shock. Later: $k \times$ previous sale |
| 2 | Loss $X$ | $f \times A$ |
| 3 | Equity left | $E - X$. **If zero or less, stop.** |
| 4 | Sale $S$ | $(L-1) \times X$ |
| 5 | Next round's assets | $L \times$ equity left |

Applying them ($m, rounded):

| Round | Price fall | Assets at start | Loss | Equity left | Sale | Assets after |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 2.000% | 1,000.0 | 20.00 | 80.00 | 180.00 | 800.0 |
| 2 | 0.900% | 800.0 | 7.20 | 72.80 | 64.80 | 728.0 |
| 3 | 0.324% | 728.0 | 2.36 | 70.44 | 21.23 | 704.4 |
| 4 | 0.106% | 704.4 | 0.75 | 69.69 | 6.73 | 696.9 |
| 5 | 0.034% | 696.9 | 0.23 | 69.46 | 2.11 | 694.6 |
| Where it settles | → 0 | about 693.5 | total about 30.6 | about **69.4** | total about **276** | about 693.5 |

One 2% shock did not produce one $20m loss. It produced about **$30.6m** of losses and $276m of sales.

It stops here because each sale is much smaller than the one before. The ratio of the next sale to this one is $(L-1) \times k \times \text{assets remaining}$. In round 2 that is $9 \times 0.00005 \times 800 = 0.36$, and indeed $64.8 = 0.36 \times 180$.

#### Step 5: Did selling make the fund safer?

Compare with holding on, *if lenders would allow it*, and assuming no one else sells.

| After the 2% shock | Sell back to 10× | Hold |
| --- | --- | --- |
| Equity | about $69.4m | $80m |
| Assets | about $693.5m | $980m |
| Leverage | 10× | 12.25× |
| Sudden further fall that wipes out equity | 10% | about 8.2% |

Selling bought more distance from ruin, but it **cost about $10.6m of equity**. If the further fall were smaller than about 3.7%, the holder would end with more equity than the seller. If larger, the seller would be better off. So "selling always makes a leveraged firm safer" is false: it lowers leverage, but price impact can destroy the equity you are trying to protect.

### Faded Example

> [!question] Fill the missing steps  
> A fund has $500m of assets and $100m of equity, and must stay at 5×. Prices fall 4%. Each $50m it sells pushes the price down another 1\%, so $k = 0.0002$ per $1m.
>
| Round | Price fall | Assets at start | Loss | Equity left | Sale | Assets after |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 4% | 500 | 20 | 80 | ? | ? |
| 2 | ? | ? | ? | ? | ? | ? |
| 3 | ? | ? | ? | ? | ? | ? |
>
> Then decide: are the rounds dying out?

> [!check]- Answer & Why
>
| Round | Price fall | Assets at start | Loss | Equity left | Sale | Assets after |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 4% | 500 | 20 | 80 | 80 | 400 |
| 2 | 1.6% | 400 | 6.40 | 73.60 | 25.60 | 368 |
| 3 | 0.512% | 368 | 1.88 | 71.72 | 7.54 | 358.6 |
>
> - **Sale:** $(5-1) \times 20 = 80$. The multiplier is $L-1 = 4$, not $L = 5$.
> - **Next price fall:** $80 \times 0.0002 = 1.6\%$. It comes from the sale, not from the loss.
> - **Next loss:** apply 1.6% to the $400m *still held*, not to the original $500m.
> - **Dying out:** yes. $25.6 / 80 = 0.32$, and $7.54 / 25.6 \approx 0.29$. Equity settles near $71m.

### Boundary Conditions & Failure Modes

#### When the spiral kills

Take 20× leverage: $1,000m of assets, $50m of equity, a 2% fall, and $k = 0.00015$.

| Round | Price fall | Loss ($m) | Equity left ($m) | Sale ($m) |
| --- | --- | --- | --- | --- |
| 1 | 2% | 20 | 30 | 380 |
| 2 | 5.7% on $600m | 34.2 | **gone** | none possible |

The sale ratio is $19 \times 0.00015 \times 600 = 1.71$, so the next round is *bigger*. Without its own sale, and with no further price move, this fund would still have had $30m of equity. A ratio above 1 is a danger signal, not proof of ruin, because it falls as assets shrink. Run the rows.

#### When the simple formula changes

| What changes | What to do |
| --- | --- |
| Price fall $f \ge 1/L$ | Equity is already gone. Do not apply the sale formula as a rescue. |
| Lender raises the haircut | The leverage limit falls. Use $S = \text{current assets} - L_{new} \times \text{current equity}$. In the first example, moving from 10× to 8× gives $980 - 8 \times 80 = \$340\text{m}$, not $180m. |
| Others sell the same asset | Price fall $= k \times$ **everyone's** sales. |
| Sales fetch less than the current price | The seller takes an extra loss, so this model understates the damage. |
| New equity, patient lending or a large buyer arrives | The loop can weaken or stop, as with the Bank of England's purchases. |

#### Cash trouble and insolvency feed each other

**Illiquidity** means you cannot raise cash in time. **Insolvency** means assets are worth less than debts. In a panic you cannot treat them separately: a cash demand forces a sale, the sale lowers prices, and lower prices can erase equity.

Silicon Valley Bank in March 2023 shows a related loop. It announced a loss of about $1.8 billion from selling securities, together with a plan to raise equity. Depositors then tried to withdraw about $42 billion in a day, and the bank was closed the next morning. That loop ran mainly through **depositor confidence**, not the price-impact rule used here.

A safety label does not switch the loop off. A "AAA" grade is an opinion that the borrower is very unlikely to default. It does not promise that the price cannot fall sharply when many leveraged holders sell at once. Rare, very large losses (**tail risk**) can still occur.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: a bond fund after a rate shock  
> A fund holds $600m of bonds with modified duration 8, funded with $100m of equity and the rest by repo. It must stay at 6×. Yields rise by 0.50 percentage points. Each $100m the fund sells pushes yields up another 0.10 percentage points.
>
> Use the first-order price rule. Run rounds until a round's loss is below $1m. Report the equity left and total sales, and say whether the spiral is dying out.

> [!check]- Answer & Why  
> **Convert yields to prices.** The initial fall is $8 \times 0.50\% = 4\%$. Each $100m sold causes $8 \times 0.10\% = 0.8\%$, so $k = 0.00008$ per $1m.
>
| Round | Price fall | Assets at start | Loss | Equity left | Sale | Assets after |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 4% | 600.0 | 24.00 | 76.00 | 120.00 | 456.0 |
| 2 | 0.960% | 456.0 | 4.38 | 71.62 | 21.89 | 429.7 |
| 3 | 0.175% | 429.7 | 0.75 | 70.87 | 3.76 | 425.2 |
>
> After round 3, equity is about **$70.9m** and total sales about **$146m**. Each sale is under one fifth of the one before, so the spiral is dying out. Round 3's sale still has a small effect, and equity settles near $70.7m.
>
> **Why the steps matter:** duration turns a yield move into a price fall, and leverage turns the loss into a sale five times as large. The first-order rule ignores convexity, so these are approximations.

> [!question] Transfer: the fund that had no bad news  
> Fund X has just sold $180m and now holds $800m with $80m of equity (10×). Its sale pushes the price down 0.9\%. Fund Y holds $300m of the same bond with $15m of equity (20×). Y suffered no earlier shock.
>
> Each $100m sold by anyone lowers the price 0.5%.
>
> 1. What must Y sell after the 0.9% fall?
> 2. Both funds now sell what they need to restore their limits. What is the next price fall, and how does it compare with X selling alone?
> 3. Y's manager says, "We are still solvent. This is only a cash problem." What is wrong with relying on that?

> [!check]- Answer & Why
>
> 1. Y loses $0.9\% \times 300 = \$2.7\text{m}$, leaving $12.3m of equity. It sells $19 \times 2.7 = \$51.3\text{m}$ and keeps $246m.
> 2. X loses $0.9\% \times 800 = \$7.2\text{m}$ and sells $64.8m. Total sales are $64.8 + 51.3 = \$116.1\text{m}$, so the next fall is about **0.58%**. With X alone it would be about 0.32%. This is **contagion**: the shared price carries one fund's trouble to another, with no loan between them.
> 3. Y is solvent *now*, but selling lowers the value of what it and X still hold. Further rounds reduce equity, so a cash problem can become a solvency problem. Y needs to run the rows with everyone's sales included.

### Retention Anchors

**Decision triggers**

- "Must restore leverage," "margin call" or "lender raised the haircut": calculate the forced sale.
- "Many holders own the same thing": add up **all** sales before calculating price impact.
- "It is hedged": ask where cash comes from if the hedge demands it first.

**Invariants** (true under this model)

- With an unchanged limit, $S = (L-1) \times \text{loss}$.
- After a completed round, assets $= L \times$ equity.
- Next price fall $= k \times$ total sales.

**Error traps**

| Trap | Correction |
| --- | --- |
| "Sell the amount you lost." | Sell $(L-1)$ times the loss. |
| "Selling is always safer." | It cuts leverage but can cost equity, or all of it. |
| "One shock means one loss." | Each sale can start another round. |
| Applying the new price fall to the old assets | Apply it only to what is still held. |
| Continuing after equity reaches zero | Stop. The firm is insolvent. |

## Stress-Testing an Unseen Balance Sheet

## Stress-Testing an Unseen Balance Sheet

### Advance Organizer

In March 2023, Silicon Valley Bank held a large stock of bonds from very dependable borrowers. Rates had risen, those bonds were worth much less than the bank had paid, and on a single day depositors tried to withdraw about $42 billion. The bank was closed the next morning.

**Goal.** Given a balance sheet you have never seen and a shock, work out three numbers: **equity after the shock**, **leverage after the shock** and the **cash shortfall**. Then say what you assumed.

**What you already have**

- **Hidden losses:** an account can show a bond at book value while its market value is much lower.
- **Sticky vs flighty money:** some funding stays through bad news, and some leaves at once.
- **Deleveraging spiral:** forced sales push prices down, which can force more sales.

This unit joins the duration gap (how rate shocks reach equity) to repo and haircuts (how borrowing against assets can demand cash). It is the same skeleton you saw behind the three wrecks, now run as a calculation.

**Two new terms**

A **stress scenario** is a written-down "what if" with four settings: the shock, the time window, who takes money out, and what a rushed sale costs. It is not a forecast and says nothing about how likely the event is.

**Liquid buffer vs runnable funding** is a comparison made inside that time window.

- The *liquid buffer* is the cash you can actually get: cash on hand, plus assets not already pledged to a lender that can be sold in time, counted at their price *after* the shock and the sale discount.
- *Runnable funding* is money that can leave within the window, such as large uninsured deposits or repo loans that must be renewed daily.

**Use this procedure** whenever a firm owns things whose value can move and owes money that can be called back.

> [!question] Entry Prediction  
> Harbor Bank (invented, $ millions) faces a 2 percentage point rise in all interest rates.
>
| Assets | Value | Modified duration | Funding and equity | Value |
| --- | --- | --- | --- | --- |
| Cash | 8 | 0 | Insured deposits | 41 |
| Government bonds | 32 | 5 | Uninsured deposits | 50 |
| Loans | 60 | 2 | Equity | 9 |
| **Total** | **100** |  | **Total** | **100** |
>
> A manager says: "After the rate rise our equity is still positive, so we are safe." What could be wrong with that?

> [!check]- Answer & Why  
> Positive equity answers only one question: **are the assets worth more than the debts?** It does not answer the other: **can the bank pay the people asking for money this week?**
>
> The 50 of uninsured deposits can leave in days, while 60 of the assets are loans that cannot quickly be turned into cash. Surviving the rate test does not show that the bank survives withdrawals. You must run both tests, then check how one damages the other.

### Conceptual Why + Worked Example

#### Why the order matters

The shock changes **values** first. Values set equity, and they also set how much cash your bonds can raise. Lenders and depositors then ask for **cash**. If the buffer is too small, you sell in a hurry, and the discount takes another bite out of **equity**. Illiquidity (not enough cash now) and insolvency (assets worth less than debts) feed each other.

```mermaid
flowchart TD
    S["Stress scenario"] --> V["Asset values fall"]
    V --> E["Equity falls, leverage rises"]
    S --> D["Cash demand: withdrawals and margin calls"]
    E -->|"lenders and depositors lose confidence"| D
    D --> C{"Liquid buffer covers demand?"}
    C -->|"yes"| Y["Pay, then book any sale discount"]
    C -->|"no"| F["Forced sale of hard-to-sell assets"]
    Y --> E
    F -->|"sale discount"| E
    F -->|"price impact"| V
    F -->|"same assets repriced"| O["Other holders lose equity: contagion"]
```

#### Step 0: Write the scenario before calculating

*Why:* a verdict means nothing without its conditions, and writing them first stops you from choosing friendly assumptions after seeing the answer.

- Rates rise 2 percentage points at every maturity (a parallel shift).
- The window is one week.
- 80% of uninsured deposits leave, and insured deposits stay.
- Bonds sell at 5% below their new market price.
- Loans raise no cash in the normal course of the week. A rushed loan sale would cost 40%.
- Deposit values do not change with rates (a cautious simplification).

#### Step 1: Shock the values

Use the first-order price-change rule on each asset:

$$
\Delta P \approx -D_{mod}\times\Delta y\times P
$$

- Bonds: $5 \times 0.02 \times 32 = 3.2$ lost, leaving **28.8**.
- Loans: $2 \times 0.02 \times 60 = 2.4$ lost, leaving **57.6**.
- Cash: unchanged at **8**.

*Why loans too:* a fixed-rate loan that cannot be traded still loses economic value when new loans pay more.

#### Step 2: Solvency reading

Equity is what is left over, and leverage is assets divided by equity.

|  | Before | After |
| --- | --- | --- |
| Assets | 100 | 94.4 |
| Liabilities | 91 | 91 |
| Equity | 9 | **3.4** |
| Leverage | 11.1× | **27.8×** |

*Why both numbers:* equity says the bank is still solvent, and leverage says how little room is left. If these assets sit at amortized cost, the accounts may still show equity of 9.

#### Step 3: Cash demand and liquid buffer

- Demand: $80\% \times 50 = 40$.
- Buffer: $8 + 28.8 \times (1-0.05) = 8 + 27.36 = 35.36$.
- Shortfall: $40 - 35.36 = \mathbf{4.64}$.

*Why loans are left out:* owning something valuable is not the same as being able to spend it this week.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 130" width="100%" role="img" aria-label="Harbor Bank liquid buffer of 35.36 compared with cash demand of 40, leaving a gap of 4.64" font-family="sans-serif" font-size="13">  
<text x="0" y="16" fill="currentColor" font-weight="bold">One week, USD millions (svg_diagram)</text>  
<text x="0" y="60" fill="currentColor">Liquid buffer</text>  
<rect x="130" y="42" width="64" height="28" fill="`#1f776d`" />  
<rect x="194" y="42" width="218.9" height="28" fill="`#376482`" />  
<rect x="412.9" y="42" width="37.1" height="28" fill="none" stroke="`#e63946`" stroke-width="2" stroke-dasharray="4 3" />  
<text x="162" y="61" text-anchor="middle" fill="`#ffffff`">cash 8</text>  
<text x="303" y="61" text-anchor="middle" fill="`#ffffff`">bonds 27.36</text>  
<text x="431" y="36" text-anchor="middle" fill="`#e63946`">gap 4.64</text>  
<text x="0" y="110" fill="currentColor">Cash demand</text>  
<rect x="130" y="92" width="320" height="28" fill="`#8a430f`" />  
<text x="290" y="111" text-anchor="middle" fill="`#ffffff`">deposits leaving 40</text>  
</svg>

#### Step 4: Feed the forced sales back into equity

To raise cash $C$ by selling at a discount $d$, you must give up $C/(1-d)$ of value, so the extra loss is $C \times d/(1-d)$.

1. Selling all the bonds costs $28.8 \times 0.05 = 1.44$. Equity falls to **1.96**.
2. Raising the last 4.64 from loans means giving up $4.64/0.6 = 7.73$ of value, a loss of **3.09**.
3. Final equity is $1.96 - 3.09 = \mathbf{-1.13}$.

*Why this step decides the case:* the bank was solvent after the rate shock. The run forced sales, and the sales made it **insolvent**. During a panic you cannot judge cash and solvency separately.

#### Step 5: Trace contagion and state the verdict

Suppose Harbor's selling pushes those bond prices down a further 2%. Another bank holding 200 of them loses 4 without doing anything. Its depositors may then start asking the same questions.

**Verdict:** under this scenario Harbor passes the first solvency reading, has a cash shortfall of 4.64, and ends with equity of −1.13 if it sells loans to close the gap.

**How sensitive is it?** If only 50% of uninsured deposits leave, demand is 25. The bank needs 17 from bonds, loses about 0.89 on the sale and keeps equity of about **2.51**. The buffer runs out once withdrawals pass $35.36/50 \approx 71\%$. The withdrawal assumption changes the verdict, so it must be stated.

### Faded Example: A Leveraged Public Pool

In 1994 the Orange County Investment Pool held roughly $7.5 billion from local public bodies, borrowed about $13 billion through repo and owned about $20.5 billion of assets. Many holdings were notes from U.S. government-linked agencies. These were very dependable payers, yet the notes could still fall sharply in price. **Confidence that you will be repaid at maturity does not protect today's market value or your funding.**

The figures below are rounded and simplified for teaching. The cash, pledged split, haircuts, withdrawal request and sale discount are assumed.

| Assets ($ billions) | Before | Funding and equity | Before |
| --- | --- | --- | --- |
| Cash | 0.5 | Repo borrowing | 13.0 |
| Bonds pledged to repo lenders | 13.7 | Participants' money (equity) | 7.5 |
| Bonds not pledged | 6.3 |  |  |
| **Total** | **20.5** | **Total** | **20.5** |

**Scenario:** rates rise 3 percentage points. Bond modified duration is 2.7. Lenders renew only at a 10% haircut (previously about 5%). Participants ask for $5 billion back. Unpledged bonds sell at 3% below the new price.

**Done for you:** each bond falls about $2.7 \times 3\% = 8.1\%$. Pledged bonds become **12.59** and unpledged bonds become **5.79**.

> [!question] Fill the missing steps
>
> 1. Find post-shock equity and leverage.
> 2. How much will lenders now lend, and how large is the margin call?
> 3. Find total cash demand, the liquid buffer and the shortfall.
> 4. Participants' money is "equity". Why does it still belong in runnable funding?

> [!check]- Answer & Why  
> **1.** Assets are $0.5+12.59+5.79=18.88$. Equity is $18.88-13=\mathbf{5.88}$, a loss of 1.62. Leverage is $18.88/5.88\approx\mathbf{3.2\times}$, up from 2.7×.
>
> **2.** Lenders will lend $90\% \times 12.59 = 11.33$. The margin call is $13-11.33=\mathbf{1.67}$. Lower prices and the higher haircut both shrink what the collateral can borrow.
>
> **3.** Demand is $1.67+5=\mathbf{6.67}$. The buffer is $0.5+5.79\times0.97=\mathbf{6.12}$. The shortfall is **0.55**. Pledged bonds are excluded because lenders already hold them as security.
>
> **4.** It absorbs losses, but its owners can ask to leave. The label "equity" does not make money sticky.
>
> **Going one step further:** selling 1 of pledged bonds brings in 0.97, of which 0.90 repays the lender. Only 0.07 is free. Raising 0.55 therefore takes about $0.55/0.07\approx7.9$ of sales. After all sale discounts and the withdrawal, about **4.7 of assets sit on 0.47 of equity, roughly 10× leverage**, for the participants who stayed.

The real pool lost about $1.7 billion, and the county filed for bankruptcy in December 1994. A pool can still have more assets than debts and be unable to meet its lenders' demands.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Large rate shock, ordinary bond | The first-order rule overstates the loss | Add the convexity correction |
| Prepayable loans or callable bonds | Extension risk or negative convexity can make the simple estimate misleading | Re-estimate cash flows and duration under the shock |
| Short and long rates move differently, including inversion | One duration number hides where the damage is | Use maturity-bucket DV01s, and check funding costs separately |
| Scenario gives a price fall directly | A duration calculation is unnecessary | Apply the percentage fall to the holding |
| Long-lived "sticky" deposits | Treating their value as fixed may overstate the equity loss | Use behavioral maturity, and test what happens if they leave |
| Large seller or thin market | A fixed discount understates the damage | Raise the discount and simulate round by round |

#### A hedge is not a force field

A hedge offsets a particular exposure. It can be too small or too large, and it may demand cash on its losing side long before the protected asset pays you anything. Always run the shock in **both directions** and record when each gain and loss turns into cash.

### Exit Check (Unassisted Problem & Transfer)

Work both without looking back.

> [!question] Problem 1: Cedar Bank ($ millions)  
> Assets are cash 5, bonds 45 (modified duration 4) and loans 50 (modified duration 1). Funding is insured deposits 55, uninsured deposits 38 and equity 7.
>
> Rates rise 2 percentage points. In one week, 60% of uninsured deposits leave. Bonds sell at 2% below the new price, and loans raise no cash. Deposit values are unchanged.
>
> Find post-shock equity, leverage, shortfall and equity after any forced sales. Then estimate the rate rise that would wipe out equity before any withdrawals. State your assumptions.

> [!check]- Answer & Why  
> **Values:** bonds lose $4\times0.02\times45=3.6$ and loans lose $1\times0.02\times50=1.0$. Equity is $7-4.6=\mathbf{2.4}$. Leverage is $95.4/2.4\approx\mathbf{39.8\times}$.
>
> **Cash:** demand is $0.6\times38=22.8$. The buffer is $5+41.4\times0.98\approx45.57$. The shortfall is **zero**.
>
> **Feedback:** cash covers 5, so bonds must raise 17.8. The sale loss is $17.8\times0.02/0.98\approx0.36$, leaving equity of about **2.04**.
>
> **Wipe-out shock:** each percentage point costs $4\times0.01\times45+1\times0.01\times50=2.3$. So $7/2.3\approx\mathbf{3.0}$ percentage points.
>
> **Why it matters:** Cedar is liquid in this scenario but very thinly capitalized. Passing the cash test does not make it safe against a further rate rise.
>
> **Assumptions:** parallel shift, first-order pricing, unchanged deposit values, unpledged bonds and a sale discount that does not grow with size.

> [!question] Problem 2: A company with a hedge ($ millions)  
> Meridian Leasing owns leases worth 200 (modified duration 5) and cash of 8. It owes a floating-rate loan of 158, not due this year, and has equity of 50. The leases are already pledged and cannot raise more cash.
>
> A hedge gains 9 for each 1 point rise in rates and loses 9 for each 1 point fall. Losses must be paid in cash at once.
>
> Rates **fall** 1.5 points. Find equity, leverage and shortfall. Is Meridian safe because it is hedged? Count unpaid hedge losses as a liability.

> [!check]- Answer & Why  
> **Values:** the leases gain $5\times0.015\times200=15$. The hedge loses $9\times1.5=13.5$.
>
> **Solvency:** assets are $215+8=223$. Liabilities are $158+13.5=171.5$. Equity is **51.5**, and leverage is about **4.3×**.
>
> **Cash:** demand is 13.5 and the buffer is 8, so the shortfall is **5.5**.
>
> **Verdict:** Meridian is solvent, even slightly richer, and still cannot pay. The lease gain arrives over years through payments, while the hedge loss is due now.
>
> **Assumptions:** the floating-rate loan keeps its value and demands no extra cash, and no new credit is available in time. A dependable unused credit line of at least 5.5 would change the liquidity verdict.

### Retention Anchors

**Decision triggers**

- "Rates or prices move" means reprice assets, liabilities and hedges.
- "Money can leave" means compare the liquid buffer with runnable funding over a stated window.
- "Borrowed against collateral" means recompute the loan using the new price and the new haircut.
- "Must sell" means feed the discount back into equity and ask who else holds the asset.

**The chain to reproduce**

Scenario → new values → equity and leverage → cash demand → buffer and shortfall → sale losses → equity again → contagion → verdict with assumptions.

**Invariants**

- Equity = assets − liabilities.
- Shortfall = cash demand − liquid buffer, or zero if the buffer is larger.
- Repaying a loan with cash shrinks assets and liabilities equally. A sale **discount** reduces equity.

**Error traps**

- "Equity is positive, so withdrawals are no problem."
- "The borrower is dependable, so the bond cannot hurt us."
- "We are hedged, so no risk remains."
- "It is only a cash problem." A rushed sale can turn it into insolvency.
- Counting pledged or unsellable assets in the buffer.

Next, the course turns to the question held aside here: what happens to a lender's money when a borrower does not repay.

## Chapter 4 Synthesis: Leverage and Funding Fragility

This chapter follows one question: **can the firm survive both the loss in value and the demand for cash?** Leverage sets how hard a loss hits equity. Funding decides how much time the firm has.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    S["Shock: rates rise or prices fall"] --> R["Reprice assets, debts and hedges"]
    D["Duration gap"] --> R
    R --> E["Economic equity falls"]
    R -.->|"may not show at once"| B["Book equity can look unchanged"]
    E --> L["Leverage rises"]
    L --> W["Doubt about solvency"]
    W --> F["Flighty funding leaves"]
    W --> H["Lenders raise haircuts"]
    R --> H
    F --> C["Cash demand"]
    H --> C
    C --> Q{"Liquid buffer large enough?"}
    Q -->|"Yes"| T["Firm can wait"]
    Q -->|"No"| X["Forced sales"]
    L -->|"must restore leverage limit"| X
    X --> K["Sale discount and price impact"]
    K -->|"next round"| E
    K --> O["Other holders of the same asset lose"]
    O --> X
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when you ask... | Use B when you ask... | Failure if you mix them up |
| --- | --- | --- | --- |
| **A:** asset loss $f$ vs **B:** equity loss $L \times f$ | How much did assets fall? | How much of the owners' cushion is gone? | A "small" 4% fall at $L = 20$ is read as mild, though it removes 80% of equity. |
| **A:** book equity vs **B:** economic equity | What do the accounts report? | What is left at today's values? | Hidden losses are missed. |
| **A:** solvency vs **B:** liquidity | Do assets exceed debts? | Can cash due in this window be paid? | Positive equity is taken to mean withdrawals are harmless. |
| **A:** actual leverage $A/E$ vs **B:** maximum leverage $1/h$ | How stretched is the firm now? | How stretched will the lender allow it to be? | A sale is calculated when the firm still has spare room, or missed when it has none. |
| **A:** $S = (L-1) \times \text{loss}$ vs **B:** sell fraction $1 - h_{old}/h_{new}$ | Prices fell and the leverage limit is unchanged. | The haircut rose, you started at the limit and equity is unchanged. | The wrong trigger gives the wrong sale. If both happen, apply them in steps. |
| **A:** sticky vs **B:** flighty funding | Is there a reason to stay? | Is there a reason and a means to leave quickly? | A calm history is mistaken for protection, and $D_L$ is overstated. |
| **A:** hedge vs **B:** liquid buffer | Will values move together? | Can I pay a cash call today? | A value-matched firm is still forced to sell. |

### Interleaved Practice Set

All amounts are in millions of dollars. For each problem, decide which tool applies before calculating. Duration answers are first-order estimates.

> [!question] Problem 1: The calm-looking bank  
> A bank has assets of 100 (modified duration 4), deposits of 92 (assumed duration 1) and equity of 8. Assets are carried at amortized cost. Book and market values start out equal. Rates rise by 2 percentage points.
>
> 1. What are economic equity and economic leverage now?
> 2. What does book equity show, if nothing is sold or written down?
> 3. What changes if all depositors can leave today, so deposit duration is really 0?

> [!check]- Answer & Why
>
> 1. $\Delta A = -4 \times 100 \times 0.02 = -8$ and $\Delta L = -1 \times 92 \times 0.02 = -1.84$. So $\Delta E = -6.16$ and economic equity is **1.84**. Assets are worth 92, so leverage is $92 / 1.84 = $ **50**. A further 2% asset loss, with debts fixed, would wipe it out.
> 2. Book equity still shows **8**.
> 3. $\Delta L = 0$, so $\Delta E = -8$ and economic equity is **zero**.
>
> **Why:** the same assets and the same rate move give different answers because of one assumption about how long money stays.

> [!question] Problem 2: Two blows to a repo borrower  
> A fund holds 100 of bonds, financed with 96 of repo and 4 of equity. The haircut is 4%, so it is at its maximum.
>
> 1. Bond prices fall 1%. How much must it sell?
> 2. The lender then raises the haircut to 6%. How much more must it sell?
>
> Assume sales happen at market value and no new equity arrives.

> [!check]- Answer & Why
>
> 1. Loss is 1 and equity is 3. With $L = 25$, the sale is $S = (25-1) \times 1 = $ **24**. Holdings fall from 99 to 75.
> 2. Maximum holdings are $3 / 0.06 = 50$, so it sells **25** more. The shortcut agrees: $75 \times (1 - 4/6) = 25$.
>
> **Why:** total sales are 49, about half the original position, after a 1% price fall. The price loss and the haircut rise are separate triggers, and each needs its own step.

> [!question] Problem 3: Same run, two sale prices  
> A lender has 10 of cash and 90 of loans. It is funded by 50 of insured deposits, 42 of uninsured deposits from a few connected firms, and 8 of equity. In one week, 60% of the uninsured money and 2% of the insured money leaves. Loans are carried at 90 and must be sold to cover any shortfall.
>
> Is it solvent afterwards if the sale discount is 10%? If it is 40%?

> [!check]- Answer & Why  
> Cash demand is $25.2 + 1 = 26.2$. The shortfall is $26.2 - 10 = 16.2$.
>
| Discount | Loans given up (book value) | Sale loss | Equity after |
| --- | --- | --- | --- |
| 10% | $16.2 / 0.9 = 18$ | 1.8 | **6.2** (solvent) |
| 40% | $16.2 / 0.6 = 27$ | 10.8 | **−2.8** (insolvent) |
>
> **Why:** the withdrawal is identical in both cases. The price available under pressure decides whether a cash problem becomes a solvency problem. Dividing by $(1 - \text{discount})$ matters because you must raise 16.2 in *cash*.

> [!question] Problem 4: Crowded trade  
> Three identical funds each hold 100 of the same bond with 10 of equity, and each keeps leverage at 10. The price falls 1%. Each 1 of total sales pushes the price down a further 0.02%.
>
> 1. How large is the next price fall?
> 2. How much does each fund sell in the second round?

> [!check]- Answer & Why
>
> 1. Each loses 1 and sells $9 \times 1 = 9$. Total sales are 27, so the next fall is $27 \times 0.02\% = $ **0.54%**.
> 2. Each now holds 90 with equity of 9. The loss is $90 \times 0.54\% = 0.486$, so each sells $9 \times 0.486 \approx $ **4.37**.
>
> **Why:** a fund looking only at its own 9 of sales would expect a fall of 0.18%. The actual fall is three times as large because all three sell together.

### Novel Transfer Challenge

> [!question] The "fully hedged" pension scheme  
> A pension scheme has these items (millions of dollars):
>
| Assets |  | Obligations |  |
| --- | --- | --- | --- |
| Long government bonds (duration 20) | 60 | Promised pensions, present value (duration 15) | 80 |
| Property | 73 | Repo loan (duration about 0) | 45 |
| Cash | 2 | **Surplus (equity)** | **10** |
>
> The repo uses 50 of the bonds as collateral at a 10% haircut. The other 10 of bonds are free. The trustees say: "Our interest rate risk is hedged, so we are safe."
>
> Rates rise 1 point. The lender also raises the haircut to 20%. Cash or collateral is due tomorrow, and property takes months to sell. Assume property value is unchanged, durations stay the same and bonds sell at the new market price.
>
> 1. Did the hedge protect the surplus?
> 2. After posting all free bonds and using all cash, how large is the remaining shortfall?
> 3. How many bonds must be sold to meet the lender's terms?
> 4. After the sale, what happens if rates fall back by 1 point?
> 5. What if many schemes hold the same position?

> [!check]- Answer & Why  
> **1. Yes, for value.** Bonds fall by $20 \times 60 \times 0.01 = 12$. Pensions fall by $15 \times 80 \times 0.01 = 12$. The surplus stays at **10**.
>
> **2. Cash call.** The bonds are now worth 48. With all of them posted, the maximum loan is $48 \times 0.8 = 38.4$. The loan is 45, so 6.6 must be found. Cash covers 2, leaving **4.6**.
>
> **3. Sell 23 of bonds.** Each 1 sold repays 1 of loan but also removes 0.8 of borrowing capacity, so it closes only 0.2 of the gap. The sale is $4.6 / 0.2 = 23$. This leaves 25 of bonds supporting a loan of 20.
>
> **4. The hedge is broken.** The surplus is still 10 right after the sale ($25 + 73 - 68 - 20$). But $D_A A = 20 \times 25 = 500$, while $D_L L = 15 \times 68 = 1{,}020$. The gap is now negative. If rates fall 1 point, bonds gain 5 and pensions rise 10.2, so the surplus drops to about **4.8**.
>
> **5. A spiral.** Heavy selling lowers bond prices, which means rates rise further. That reduces collateral values again and can trigger another round of cash calls.
>
> **Why it matters:** the trustees were right about value and wrong about cash. Meeting the cash call removed much of the hedge. A sound verdict is: *solvent today, but exposed to a liquidity squeeze that can damage solvency later.* The fix to examine is a larger buffer of cash or unpledged bonds, or less repo borrowing, sized for a rate rise and a haircut rise together.

**One line to carry forward:** check value, then cash, then what the forced response does to value again.


# Credit Spreads, Ratings and Tail Risk

## Default Arithmetic

## Default Arithmetic

### Advance Organizer

**Goal.** Given money that someone owes, work out how much the lender loses *if* the borrower fails to pay, and how much it loses *on average*. Then use both numbers to compare borrowers.

**Refreshers**

- **Debt contracts (ch00.it05):** one party owes another a stated amount at a stated time, and **default** means failing to pay as promised.
- **Counting risk (ch00.it07):** a probability can be read as a frequency, and an average weights each outcome by how often it happens.

**When this applies.** Use it for any loan, bond, unpaid bill or deposit where the party owing you might not pay.

This is a different loss from a rate shock. Silicon Valley Bank failed in March 2023 after rising rates cut the market value of its government and government-backed securities and depositors ran. Those securities carried very little default risk. This unit measures the *other* route to loss: the money owed is not paid in full.

> [!question] Entry Prediction  
> A lender makes two loans of $500,000. Loan P has a 1% chance of default this year and Loan Q has a 4% chance. Which loan could cost the lender more money? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **You cannot tell yet.** The chance of default says *how often* loss happens, not *how much* is lost when it does. You also need to know how much the lender gets back after a default. The worked example shows a 1% loan that can lose far more than a 4% loan.

### Conceptual Why + Worked Example

#### Step 1: Count outcomes

A lender makes **1,000 loans of $10,000 each**. Over one year, 20 borrowers default. For each defaulted loan, the lender sells the collateral and collects $4,000. All borrower figures in this unit are invented for illustration.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 330" role="img" aria-label="Of 1,000 loans, 980 repay and 20 default. Each defaulted loan of 10,000 dollars splits into 4,000 recovered and 6,000 lost.">  
<title>Frequency tree of 1,000 loans (svg_diagram)</title>  
<rect width="640" height="330" fill="`#ffffff`" />  
<g font-family="sans-serif" font-size="13" fill="`#111111`" text-anchor="middle">  
<text x="320" y="22" font-weight="bold">Frequency tree of 1,000 loans (svg_diagram)</text>  
<rect x="220" y="36" width="200" height="38" fill="none" stroke="`#111111`" />  
<text x="320" y="60">1,000 loans of $10,000</text>  
<line x1="270" y1="74" x2="150" y2="125" stroke="`#111111`" />  
<line x1="370" y1="74" x2="470" y2="125" stroke="`#111111`" />  
<rect x="60" y="125" width="180" height="38" fill="none" stroke="`#111111`" />  
<text x="150" y="149">980 repay</text>  
<rect x="380" y="125" width="180" height="38" fill="none" stroke="`#111111`" />  
<text x="470" y="149">20 default (PD = 2%)</text>  
<text x="150" y="185">default loss: 0</text>  
<line x1="470" y1="163" x2="470" y2="200" stroke="`#111111`" />  
<text x="470" y="218">each defaulted $10,000 splits into</text>  
<rect x="320" y="230" width="120" height="38" fill="`#dbeafe`" stroke="`#111111`" />  
<rect x="440" y="230" width="180" height="38" fill="`#fecaca`" stroke="`#111111`" />  
<text x="380" y="254">back $4,000</text>  
<text x="530" y="254">lost $6,000</text>  
<text x="380" y="288">recovery = 40%</text>  
<text x="530" y="288">LGD = 60%</text>  
<text x="320" y="318" font-weight="bold">Total lost: 20 × $6,000 = $120,000</text>  
</g>  
</svg>

Spread the $120,000 over all 1,000 loans and the average loss is **$120 per loan**.

#### Step 2: Name the three quantities

| Term | Meaning | Here |
| --- | --- | --- |
| **Exposure at default (EAD)** | Amount owed to you at the moment of default | $10,000 |
| **Probability of default (PD)** | Fraction of similar borrowers who default within a stated period | 20 / 1,000 = 2% per year |
| **Recovery rate** | Fraction of the exposure you get back after default | 4,000 / 10,000 = 40% |
| **Loss given default (LGD)** | Fraction of the exposure you lose *if* default happens | 1 − 40% = 60% |
| **Expected loss (EL)** | Average loss per loan, counting those that repay | $120 |

A default therefore does **not** mean losing everything. Here the lender loses 60%, because 40% comes back.

#### Step 3: See why the three multiply

Total loss is (number of defaults) × (loss on each):

$$
\underbrace{(1000 \times 0.02)}_{\text{defaults}} \times \underbrace{(10{,}000 \times 0.60)}_{\text{loss on each}} = 120{,}000
$$

Divide by the 1,000 loans, and the loan count cancels:

$$
EL = EAD \times PD \times LGD = 10{,}000 \times 0.02 \times 0.60 = 120
$$

This is the weighted average from ch00.it07 with two outcomes: 98% of the time you lose 0, and 2% of the time you lose 6,000.

No single loan loses $120. Each one loses either **$0** or **$6,000**.

#### Step 4: Compare two borrowers

Borrower A owns a warehouse and pledges it as collateral. Borrower B is a software firm that pledges nothing (an **unsecured** loan). Both owe $500,000.

| Calculation | A | B | Why this step |
| --- | --- | --- | --- |
| PD, one year | 4% | 1% | How often |
| Recovery rate | 75% | 20% | A warehouse can be sold; B offers little to seize |
| LGD = 1 − recovery | 25% | 80% | Keep only the part lost |
| Loss if default = EAD × LGD | $125,000 | $400,000 | How much, on a bad outcome |
| EL = PD × loss if default | $5,000 | $4,000 | Average over good and bad outcomes |

**Reading the result.** A has the higher expected loss. B has one quarter of A's default probability, yet loses 3.2 times as much when it defaults. A lender who could not survive a $400,000 hit should worry about B despite its low PD.

### Faded Example

> [!question] Fill in the blanks  
> A delivery company owes $200,000. Its one-year PD is 3\%. If it defaults, the lender seizes its trucks, sells them for $130,000 and pays $10,000 in selling costs.
>
> 1. EAD = ______
> 2. Net amount recovered = ______
> 3. Recovery rate = ______ and LGD = ______
> 4. Out of 1,000 such loans, ______ default, for a total loss of ______
> 5. EL per loan = ______
> 6. A single defaulted loan loses ______

> [!check]- Answer & Why
>
> 1. **$200,000.** This is what is owed, not what the trucks are worth.
> 2. **$120,000** (130,000 − 10,000). Money spent collecting never reaches the lender.
> 3. **60% and 40%.** 120,000 / 200,000 = 0.60, and LGD is the rest.
> 4. **30 loans and $2,400,000** (30 × 80,000).
> 5. **$2,400** (2,400,000 / 1,000). Check: 200,000 × 0.03 × 0.40 = 2,400.
> 6. **$80,000.** That is 33 times the expected loss, because EL averages in the 970 loans that lose nothing.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| PD has no time period | "2%" per year and over five years are very different claims | State the period every time |
| One-year PD used for a three-year loan | The figure covers only the first year | If 2% of *survivors* default each year, the three-year PD is $1 - 0.98^3 \approx 5.88\%$ |
| Collateral worth more than the debt | The formula appears to give negative LGD | The lender is repaid only what it is owed, so LGD stops at 0 |
| Borrower draws more before failing | Today's balance understates EAD | On a credit line (borrowing allowed up to a limit), estimate the balance at default |
| Forced sale of collateral | Price impact lowers recovery, especially when many sell at once | Test a lower recovery rate |
| Recovery arrives late | Later money is worth less today | Discount it: $4,000 received in two years at 5\% is worth about $3,628 now, so LGD rises from 60% to about 63.7% |
| Market value falls with no default | EL does not measure this loss | Assess rate sensitivity separately |

Two further limits matter:

- **PD and LGD are estimates.** They usually come from past borrowers or models, and conditions can change.
- **EL is an average, not a ceiling.** In a given year, far more than 20 of the 1,000 borrowers could default.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Borrower M owes $40,000, has a one-year PD of 5\%, and would repay $30,000 after default. Borrower N owes $150,000, has a one-year PD of 0.8\%, and would repay $30,000 after default.
>
> 1. Which has the larger expected loss in dollars?
> 2. Which has the larger expected loss per dollar lent?
> 3. Which can cost the lender more in a single default?

> [!check]- Answer & Why
>
|  | M | N |
| --- | --- | --- |
| LGD | 25% | 80% |
| Loss if default | $10,000 | $120,000 |
| EL | $500 | $960 |
| EL / EAD | 1.25% | 0.64% |
>
> 1. **N**, because its larger exposure and LGD outweigh its lower PD.
> 2. **M**, because dividing by EAD removes the effect of loan size.
> 3. **N**, by a factor of 12. PD plays no part in this figure.
>
> "Which is riskier?" needs a follow-up: in total, per dollar, or in one bad event?

> [!question] Transfer: a bank deposit  
> A company keeps $900,000 in one bank. Assume deposit insurance covers $250,000. The bank's one-year PD is 0.5%. If it fails, the company eventually gets back 70% of the uninsured amount.
>
> 1. Find the LGD on the whole deposit and the expected loss.
> 2. The company must pay $400,000 in wages next week. The bank fails today, the insured money is available at once, and the rest arrives in a year. Does your expected loss capture the problem?

> [!check]- Answer & Why
>
> 1. A deposit is a debt the bank owes the company, so EAD = $900,000. Recovery is 250,000 + 0.70 × 650,000 = $705,000. The loss is $195,000, so **LGD ≈ 21.7\%**. Expected loss is 0.005 × 195,000 = **$975**.
> 2. **No.** The company has $250,000 available against $400,000 of wages, a shortfall of **$150,000**, even though $455,000 more will arrive later. EL measures money ultimately lost, not whether cash is there when needed. Unless it can borrow or raise the cash elsewhere, the company may miss its own payments.

### Retention Anchors

**Decision trigger.** Whenever someone owes money and might not pay, ask:

1. **How much** is owed at default? (EAD)
2. **How often** does default happen, over what period? (PD)
3. **What fraction** is lost when it does? (LGD)

**Invariants**

$$
LGD = 1 - \text{recovery rate}
$$

$$
\text{loss if default} = EAD \times LGD
$$

$$
EL = PD \times \text{loss if default}
$$

**Error traps**

| Trap | Correction |
| --- | --- |
| "Default means total loss" | Recovery can return part or all of the exposure |
| "Low PD means little can be lost" | PD sets frequency; EAD × LGD sets the size of the hit |
| Using recovery rate where LGD belongs | 40% recovered means 60% lost |
| Treating EL as what one loan will lose | One loan either loses nothing or suffers its default loss |
| Comparing PDs over different periods | Put them on the same period first |

## What a Spread Pays For

## What a Spread Pays For

### Advance Organizer

**Where you are:** Chapter 5 of 9, unit 30 of 56. You can already work out what a default costs on average. Now you will ask whether a bond **pays you enough** for it.

**The problem:** Two bonds promise $100 in one year. One is cheaper, so it offers a higher rate. What is that extra rate paying for?

| You need this first | Refresher | Why it comes first |
| --- | --- | --- |
| Default Arithmetic | Expected loss = amount exposed × probability of default (PD) × loss given default (LGD, the share lost if default happens). | It prices the damage. |
| Yield | The yield is the one rate that turns a bond's promised payments into its price. | It turns two prices into two comparable rates. |
| Small-change shortcut | When $x$ is small, $\frac{1}{1-x} \approx 1 + x$. | It gives the quick rule at the end. |

**Your path:** credit spread → breakeven spread → risk and liquidity premiums.

All firms, banks and example numbers here are invented for teaching. Research findings carry citations.

> [!question] Entry Prediction  
> A one-year government bond, which we treat as unable to default, yields 4%. A one-year bond from Harbor Co. yields 7%. You estimate Harbor's PD at 2%. If it defaults, you recover 40 cents of each dollar owed.
>
> 1. Is 7% too little, just enough, or more than enough to match the government bond on average?
> 2. Does the 3-point gap mean "a 3% chance of default"?
>
> Write down both answers and one reason for each.

> [!check]- Answer & Why
>
> 1. **More than enough**, on your estimates. About 5.26% would be enough.
> 2. **No.** The gap mixes together how often default happens, how much is lost, and extra pay for bearing the risk. One number cannot be read as a probability.
>
> You will build both answers below.

### Concrete-to-Abstract Model

#### Step 1: Two prices become one gap

Each bond promises $100 in one year and nothing before then.

| Bond | Price today | Yield hidden in the price |
| --- | --- | --- |
| Government | $96.15 | $100 / 96.15 - 1 \approx 4\%$ |
| Harbor Co. | $93.46 | $100 / 93.46 - 1 \approx 7\%$ |

The **credit spread** is the yield on a bond that can default minus the yield on a safe bond with the same maturity (and the same currency). Here it is $7\% - 4\% = 3$ percentage points, or **300 basis points (bp)**.

Harbor's 7% is a **promised** rate. You earn it only if Harbor pays in full.

#### Step 2: Count both outcomes

Picture 100 possible versions of next year. In 98, Harbor pays $100. In 2, it defaults and you get $40.

$$
\text{Average payoff} = 0.98 \times 100 + 0.02 \times 40 = 98.80
$$

Putting the same $93.46 into the government bond gives $93.46 \times 1.04 \approx 97.20$.

```mermaid
flowchart LR
    A["Pay $93.46 today"] --> B{"One year later"}
    B -->|"98 in 100: paid"| C["Receive $100"]
    B -->|"2 in 100: default"| D["Receive $40"]
    C --> E["Average: $98.80"]
    D --> E
    E --> F["Safe choice gives $97.20"]
    F --> G["Harbor averages $1.60 more"]
```

So Harbor covers its average loss and leaves **$1.60 extra on average**.

#### Step 3: Find the point where the two tie

What price would make Harbor only just match the government bond?

$$
\text{Breakeven price} = \frac{98.80}{1.04} = 95.00
$$

At $95.00, Harbor's yield is $100/95 - 1 \approx 5.26\%$. The **breakeven spread** is the spread at which the risky bond's *average* payoff equals the safe bond's payoff. Here it is about **126 bp**.

The market offers 300 bp, which is **174 bp more than breakeven**.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 325" role="img" aria-label="Harbor yield split into safe yield, breakeven spread and premium (svg_diagram)">  
<title>Harbor yield stack (svg_diagram)</title>  
<rect x="40" y="20" width="120" height="70" fill="`#d99a2b`" />  
<rect x="40" y="90" width="120" height="50" fill="`#c96a6a`" />  
<rect x="40" y="140" width="120" height="160" fill="`#6b8fb5`" />  
<g font-family="sans-serif" font-size="14" fill="currentColor">  
<text x="176" y="50">Premium: 174 bp</text>  
<text x="176" y="70">pay beyond the average loss</text>  
<text x="176" y="112">Breakeven spread: 126 bp</text>  
<text x="176" y="132">covers the average loss</text>  
<text x="176" y="224">Safe yield: 4%</text>  
<text x="40" y="320">Harbor yield: 7% (svg_diagram)</text>  
<text x="460" y="76">spread</text>  
<text x="460" y="94">300 bp</text>  
</g>  
<path d="M 438 20 H 450 V 140 H 438" fill="none" stroke="currentColor" />  
</svg>

#### Step 4: The rule behind the example

Let $p$ be PD, $L$ be LGD, $r$ the safe yield and $y$ the risky yield. Here $L$ is the share lost of **everything due at maturity**.

Invest $1 and set the two-outcome average equal to the safe payoff:

$$
\underbrace{(1-p)(1+y)}_{\text{paid in full}} + \underbrace{p(1-L)(1+y)}_{\text{default}} = 1+r
$$

Factor out $(1+y)$:

$$
(1+y)(1-pL) = 1+r
$$

Solve for $y$, then subtract $r$:

$$
\text{breakeven spread} = y - r = \frac{(1+r)\,pL}{1-pL}
$$

Now use the small-change shortcut with $x = pL$. Then $1+y \approx (1+r)(1+pL)$. Expanding gives $1 + r + pL + r \cdot pL$. The last term is small × small, so drop it:

$$
\boxed{\text{breakeven spread} \approx PD \times LGD}
$$

| Case (safe yield 4%) | Shortcut | Exact |
| --- | --- | --- |
| PD 2%, LGD 60% | 120 bp | 126 bp |
| PD 20%, LGD 60% | 1,200 bp | 1,418 bp |

The shortcut is close when $PD \times LGD$ is small. It drifts badly when it is large.

> [!question] Checkpoint 1  
> The safe yield is 5%, PD is 1% and LGD is 50%. Find the breakeven spread both ways.

> [!check]- Answer & Why  
> Shortcut: $0.01 \times 0.50 = 50$ bp. Exact: $1.05 \times 0.005 / 0.995 \approx 52.8$ bp.
>
> The exact figure is a little higher because the survivors' payments must make up both the lost principal and the lost interest. If this is unclear, redo Step 3 with these numbers before going on.

#### Step 5: What the excess pays for

A **premium** here means extra yield paid to you for accepting something unpleasant. (This differs from a bond priced at a "premium" above par.)

**Risk premium: when the loss arrives matters.** Take two bonds, each with PD 2% and LGD 60%. Out of 100 possible years, suppose 10 are hard times, when your own income is down and cash is scarce.

|  | Bond A | Bond B |
| --- | --- | --- |
| Default years in 100 | 2 | 2 |
| When they happen | Ordinary years | Hard years |
| Expected loss | Same | Same |
| How much it hurts you | Less | More |

A hole in your money hurts more when you cannot easily fill it. Buyers therefore pay less for B, so B offers a higher spread. A Wharton finance researcher similarly explains this premium by pointing to corporate bonds suffering defaults during a major economic crisis. [wharton.upenn.edu](https://knowledge.wharton.upenn.edu/?p=42625)

**Liquidity premium: pay for a bond that is hard to sell.** Suppose there is a 25% chance you need cash before maturity. A rarely traded bond would then fetch 2% less than an easily traded one. The average cost is $0.25 \times 2\% = 0.5\%$, or about 50 bp for a one-year holding. You would want extra yield to cover at least that. This is a simplified sketch, not a full pricing model.

A study of 68 firms over 2001–2002 found that most of the spread was tied to default risk, and the remainder was closely linked to how hard individual bonds were to trade. Its "default" portion includes pay for bearing the risk as well as expected loss. [nber](https://www.nber.org/papers/w10418.pdf)

**A limit you must remember:** one price gives one spread. It does not tell you how much is risk premium and how much is liquidity premium. Splitting them needs extra data and assumptions. Errors in your PD or LGD estimate also hide inside the "excess".

> [!question] Checkpoint 2  
> Bonds C and D have the same maturity, PD and LGD. C's spread is 180 bp and D's is 250 bp. Give two explanations that do not require D to be more likely to default.

> [!check]- Answer & Why
>
> - D may be harder to sell, so buyers demand a larger liquidity premium.
> - D's defaults may tend to arrive when money is scarce, so buyers demand a larger risk premium.
>
> Equal PD and LGD give equal breakeven spreads. The 70 bp difference must come from something beyond average loss.

### Worked → Faded Practice + Misconception Repair

#### Worked example: Lantern Co.

The safe yield is 3%. Lantern's one-year promise of $100 costs $92.59. PD is 4% and LGD is 50%.

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Find the yield | $100/92.59 - 1 = 8\%$ | A price cannot be compared with a rate, so convert it. |
| 2. Find the spread | $8\% - 3\% = 500$ bp | This removes what the safe bond already pays. |
| 3. Find breakeven | $1.03 \times 0.02 / 0.98 \approx 210$ bp | This is the part needed for average loss. |
| 4. Find the excess | $500 - 210 = 290$ bp | This is pay beyond average loss. |
| 5. Check in dollars | $98 / 1.03 \approx 95.15$ | The market price of $92.59 is below the breakeven price, which agrees with step 4. |

#### Your turn: Quarry Co.

> [!question] Faded Practice  
> The safe yield is 5%. Quarry's one-year promise of $100 costs $90.91. PD is 3% and LGD is 70%.
>
> Step 1 is done: the yield is $100/90.91 - 1 = 10\%$. Complete steps 2 to 5.

> [!check]- Answer & Why  
> 2. Spread: $10\% - 5\% = 500$ bp.  
> 3. Breakeven: $pL = 0.021$, so $1.05 \times 0.021 / 0.979 \approx 225$ bp (shortcut: 210 bp).  
> 4. Excess: $500 - 225 = 275$ bp.  
> 5. Average payoff: $0.97 \times 100 + 0.03 \times 30 = 97.90$. Breakeven price: $97.90/1.05 \approx 93.24$. The market charges $90.91, about $2.33 less.
>
> Quarry and Lantern have the same 500 bp spread but different breakevens. The spread alone did not tell you how risky either one was.

#### Misconception 1: "The spread is the market's probability of default"

Test this on Harbor.

| Reading of the 300 bp | Implied PD | What is wrong |
| --- | --- | --- |
| "Spread = PD" | 3% | It ignores LGD. |
| Spread ÷ LGD (shortcut) | 5% | It assumes there is no premium at all. |
| Exact version of the line above | 4.67% | It makes the same assumption. |
| Your estimate from the start | 2% | It comes from outside the price. |

The 4.67% is a **breakeven PD**: the default rate that would use up the whole spread. It comes from $(100 - 97.20)/60$. It is not automatically a forecast.

History shows why this matters. For corporate bonds from 1866 to 2008, one study found that spreads averaged about twice default losses, leaving a premium of roughly 80 bp. That is a long-run average, not a rule for any one bond. [gsb.stanford.edu](https://www.gsb.stanford.edu/index%2ephp/node/326936)

#### Misconception 2: "No default yet, so the extra yield is free income"

Invest a fresh $1,000 each year. The government bond earns $40. Harbor earns $70 if it pays, which is $30 extra.

If Harbor defaults, you get back 40% of $1,070, or $428. That is **$612 less** than the government bond's $1,040.

Here is one possible run:

| Year | Result | Running total against the safe choice |
| --- | --- | --- |
| 1 to 5 | Paid | +$150 |
| 6 | Default | −$462 |

One default erases more than 20 good years of extra income. It can also arrive in year 1.

At the breakeven yield of 5.26%, the extra would be about $12.63 a year, and 49 good years would exactly pay for 1 default year. So of Harbor's $30, about **$12.63 is cover for loss that has not happened yet**. The other $17.37 is your average reward for bearing risk. Neither part is free.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In your own words, why can a bond with PD 2% and LGD 60% reasonably offer a 300 bp spread instead of about 126 bp?

> [!check]- Answer & Why  
> A complete answer has three links:
>
> - About 126 bp only makes the **average** payoff match the safe bond.
> - A buyer who is only matched on average has no reward for losses that may hit at a bad time.
> - That buyer also has no reward for the chance of having to sell a hard-to-sell bond at a discount.
>
> The other 174 bp can pay for these. The price alone cannot say how much goes to each, and part may reflect a PD or LGD estimate that differs from other buyers' estimates.

> [!question] 2. Apply it to a new case  
> Cedar Bank is funded largely by uninsured deposits that can leave at any time. The safe yield is 2%. A rarely traded one-year bond yields 4.5%. The treasurer estimates PD at 5% and LGD at 60%, and says: "95 times in 100 we earn an extra 2.5 points. It is easy income."
>
> (a) Find the breakeven spread. (b) Judge the treasurer's claim. (c) Name a second danger that comes from the bank's funding.

> [!check]- Answer & Why  
> **(a)** $pL = 0.05 \times 0.60 = 0.03$. Breakeven spread: $1.02 \times 0.03 / 0.97 \approx 315$ bp.
>
> **(b)** The spread is only 250 bp, **below breakeven**. The average return is $1.045 \times 0.97 - 1 \approx 1.37\%$, less than the safe 2%. The bank would usually see a gain and still lose on average, because the rare loss is large. The bond offers no premium on these estimates.
>
> **(c)** If depositors leave, the bank may have to sell this thinly traded bond at a discount before maturity. The discount becomes a real loss that reduces equity, even if the bond never defaults. A shortage of cash can therefore push a weak bank toward insolvency.
>
> **What could change the verdict:** a lower, well-supported PD or LGD. At LGD 60%, the PD that just breaks even here is about 4% (the exact value is $(1 - 1.02/1.045)/0.6 \approx 3.99\%$).

### Retention Anchors

**Core primitives**

- **Credit spread:** risky yield minus safe yield at the same maturity.
- **Breakeven spread:** the spread that only covers average default loss, about PD × LGD.
- **Risk premium:** extra pay for bearing uncertain losses, especially ones that arrive at bad times.
- **Liquidity premium:** extra pay for holding a bond that may be costly to sell.

**Causal edges**

- Higher PD or LGD → higher breakeven spread.
- Loss more likely in hard times, or bond harder to sell → buyers pay less → higher spread.
- Lower price for the same promise → higher yield → wider gap over the safe yield.

**Boundary conditions**

- The formula here is for one year with two outcomes. Longer bonds need a year-by-year cash-flow schedule.
- PD × LGD is a shortcut for small values.
- A spread is observed from a price. PD, LGD and the premium split are estimates.
- A year without default does not show that the extra yield was free.

## Spread Blowouts Without a Single Default

## Spread Blowouts Without a Single Default

### Advance Organizer

**Start with two real episodes.**

- **2023, Silicon Valley Bank.** Interest rates had risen, so the market value of its long-term bonds had fallen. These were mainly US government and government-agency securities. Depositors ran, and the bank had to deal with losses that its accounting had partly left out of view.
- **March 2020, corporate bonds.** In about five weeks, the extra yield on bonds of large, well-regarded US companies went from about 1 percentage point to about 4. Government bond yields *fell* over the same weeks, yet corporate bond prices dropped sharply. Most of these companies went on making every payment.

The first episode was mainly about government interest rates. The second was about the extra yield on top of them.

**Three words to know first**

| Term | Plain meaning |
| --- | --- |
| **Government yield** ($r$) | The yield on a government bond of the same maturity, treated here as the baseline |
| **Credit spread** ($s$) | The extra yield a corporate bond pays above that baseline |
| **Spread widening** | The spread gets bigger. A large, fast widening is often called a *blowout*. |

So a corporate bond's yield is $y = r + s$.

**Goal.** Given a bond portfolio and a market shock, you will split the price change into a **rate loss** and a **spread loss**, and check whether the holder survives it.

**What you already have**

- **DV01** is the dollar change in value when a yield moves by 1 basis point (0.01 percentage point).
- **Market value** is what a bond would sell for now. **Book value** under amortized-cost accounting can ignore that change.
- **A spread pays for** expected default loss, plus a premium for bearing risk, plus a premium for being hard to sell.

**When to use this procedure:** whenever a holding's yield contains a spread, especially if the holder borrows money, can face withdrawals, or has hedged "the interest rate risk."

---

> [!question] Entry Prediction  
> A fund owns $100 million of 5-year corporate bonds. Government yields fall by 0.50 points. The bonds' spread widens by 3 points. No company misses any payment.
>
> Does the fund gain, lose, or break even? Commit to a rough dollar figure before reading on.

> [!check]- Answer & Why  
> It **loses about $11 million**. The bond's yield is government yield plus spread, so it rises by $-0.50 + 3.00 = 2.50$ points. A higher yield means a lower price today.
>
> The tempting answer is "no default, so no loss." That confuses the *promised payments*, which have not changed, with *what those promises are worth today*, which has.

---

### Conceptual Why + Worked Example

#### See it with one bond

Take a zero-coupon bond that promises $100 in five years. The government yield is 3% and the spread is 1%.

|  | Before | After |
| --- | --- | --- |
| Promised payment in year 5 | $100 | $100 |
| Government yield $r$ | 3.00% | 2.50% |
| Spread $s$ | 1.00% | 4.00% |
| Total yield $y$ | 4.00% | 6.50% |
| Price today, $100/(1+y)^5$ | $82.19 | $72.99 |

The top row did not change. The bottom row fell by about 11%. Buyers now demand a higher return for holding the same promise, so they pay less for it.

Demand for a higher return can come from any part of the spread: a higher chance of default, more reluctance to bear risk, or more difficulty selling. A wider spread therefore does not show that any default has happened, or that one will.

#### Two legs, one price

```mermaid
flowchart TD
    G["Government yield moves"] --> RL["Rate leg of price change"]
    S["Spread moves"] --> SL["Spread leg of price change"]
    H["Government bond hedge"] -. "offsets only this" .-> RL
    RL --> V["Change in market value"]
    SL --> V
    D["Actual default: broken payment promise"] -. "separate source of loss, not needed" .-> V
    V --> E["Holder's equity = assets minus liabilities"]
    E --> Q{"Is the loss bigger than equity?"}
    Q -- "Yes" --> I["Insolvent at market value"]
    Q -- "No" --> C["Solvent, but check cash needs"]
```

#### Naming the sensitivities

You know **modified duration**: the approximate percentage price change for a 1-point move in yield. Call it $D_r$ when the thing moving is the government yield.

**Spread duration** ($D_s$) is the approximate percentage price change for a 1-point move in the *spread*, with the government yield held still.

For a plain fixed-rate bond with no early-repayment rights, $D_s$ equals $D_r$. The price depends only on the sum $r+s$, so it does not matter which part moved. Some instruments break this equality, as you will see later.

This gives the **rate vs spread loss decomposition**, where $V$ is market value:

$$
\Delta V \approx \underbrace{-D_r \, V \, \Delta r}_{\text{rate leg}} \; \underbrace{- \, D_s \, V \, \Delta s}_{\text{spread leg}}
$$

The dollar version per basis point is the **spread DV01** $= D_s \times V \times 0.0001$.

#### Complete worked example

The fund holds $100 million of the bond above.

**Step 1: Split the shock.** $\Delta r = -0.50$ points $= -50$ bp. $\Delta s = +3.00$ points $= +300$ bp.  
*Why:* the two moves have different causes and different hedges.

**Step 2: Find the sensitivities.** For a zero-coupon bond, $D_r = 5/1.04 = 4.81$, and here $D_s = 4.81$.  
*Why:* use the duration at the *starting* yield, because that is where the shock begins.

**Step 3: Convert to DV01.** $4.81 \times 100{,}000{,}000 \times 0.0001 \approx$ $48,077 per bp, for both rate and spread.  
*Why:* dollars can be added across holdings, while percentages cannot be added directly.

**Step 4: Compute each leg.**

| Leg | Calculation | Result |
| --- | --- | --- |
| Rate | yields fell 50 bp: $+50 \times 48{,}077$ | **+$2.40m** |
| Spread | spread rose 300 bp: $-300 \times 48{,}077$ | **−$14.42m** |
| Total, first estimate | sum | **−$12.02m** |
| Default loss | no promise broken | **$0** |

*Why report them separately:* the total hides that the spread did all the damage while government yields were helping.

**Step 5: Check the size of the shock.** A 250 bp net move is large. This bond's convexity of about 27.7 adds back $\tfrac12 \times 27.7 \times (0.025)^2 \approx 0.87\%$. The estimate becomes −$11.15m. Exact repricing gives **−$11.20m**.  
*Why:* the straight-line estimate overstates losses for plain bonds when moves are large.

**Step 6: Ask who is holding it.** Suppose the fund bought the $100m with $10m of its own equity and $90m of repo borrowing. Equity is now $10 - 11.20 = -1.20$ million.

The fund is **insolvent at market value with zero defaults**. Its lender will also see weaker collateral and demand cash, which can force sales before any recovery in price.

---

### Faded Example

A fund holds two plain fixed-rate bonds. Government yields **fall 40 bp** at every maturity. The fund had hedged its rate risk with an offsetting position in government bonds that has the same total rate DV01.

|  | Bond A | Bond B |
| --- | --- | --- |
| Market value | $60m | $40m |
| $D_r = D_s$ | 3 | 7 |
| Rate DV01 | $18,000 | $28,000 |
| Spread widening | 150 bp | 250 bp |

> [!question] Fill in the missing steps
>
> 1. Spread loss on A = ______
> 2. Spread loss on B = ______
> 3. Rate gain on the two bonds = ______
> 4. Gain or loss on the hedge = ______
> 5. Total change for the hedged fund = ______
> 6. Did the hedge help in this scenario?

> [!check]- Answer & Why
>
> 1. $18{,}000 \times 150 =$ **$2.7m loss**. Spread DV01 equals rate DV01 for these plain bonds.
> 2. $28{,}000 \times 250 =$ **$7.0m loss**. B is the smaller holding but does most of the damage, because it has both a longer duration and a wider move.
> 3. $(18{,}000 + 28{,}000) \times 40 =$ **+$1.84m**.
> 4. **−$1.84m**. The hedge is built to move opposite to the bonds when government yields move, so it loses when yields fall.
> 5. $-9.7 + 1.84 - 1.84 =$ **−$9.70m**.
> 6. **No.** Without it the loss would have been $7.86m. The hedge did its job, which was to cancel the rate leg. It was never able to cancel the spread leg.
>
> A hedge removes the risk it is matched to. It does not remove all risk. Here the rate leg happened to be helping, so removing it made this outcome worse.

---

### Boundary Conditions & Failure Modes

#### 1. Averaging the spread moves carelessly

In the faded example, the portfolio spread duration is $0.6 \times 3 + 0.4 \times 7 = 4.6$. The value-weighted average widening is $0.6 \times 150 + 0.4 \times 250 = 190$ bp. Multiplying them gives a loss of $8.74m, but the correct figure is $9.70m.

The longer bond also had the bigger move. **Compute each holding's loss first, then add.**

#### 2. Large shocks blur the split

The total exact loss is well defined. How it divides between the two legs depends on which you apply first. For the worked example:

| Order of repricing | Rate leg | Spread leg | Total |
| --- | --- | --- | --- |
| Rate first, then spread | +$2.44m | −$13.64m | −$11.20m |
| Spread first, then rate | +$2.06m | −$13.25m | −$11.20m |

State your order, or show the convexity adjustment as its own line.

#### 3. Spread duration can differ from rate duration

Some loans have a coupon that **resets** every few months to follow short-term rates. Their price barely reacts to rate moves, so $D_r$ is near zero. The extra margin over those rates is usually fixed for years, so $D_s$ can still be large.

"Low duration" may therefore mean low *rate* duration only. Bonds with call or prepayment rights also need care, because the expected payment dates can shift when rates or spreads move.

#### 4. A borrower near or in default

The price then depends mostly on how much will be recovered. A small-change duration estimate is no longer a reliable tool. Use default and recovery analysis instead.

#### 5. "It's only a paper loss"

If the issuer pays in full and you can hold to maturity, you will receive the promised cash. That condition matters a great deal.

- A forced seller turns the lower price into a realized loss.
- Selling a large amount when buyers are scarce can push the price down further.
- Lenders and depositors may act on market value even when the books do not show it.

In a panic, a shortage of cash and a shortage of equity can feed each other, so you cannot safely judge one without the other.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Unassisted  
> A fund holds:
>
| Holding | Value | $D_r$ | $D_s$ | Spread move |
| --- | --- | --- | --- | --- |
| Fixed-rate bonds | $120m | 4 | 4 | +200 bp |
| Resetting-coupon loans | $80m | 0.2 | 4.5 | +300 bp |
>
> Government yields **rise 100 bp**. No borrower misses a payment. Using first-order estimates, find the rate loss, spread loss, total loss and percentage loss. How much could a perfect government-bond rate hedge have offset?

> [!check]- Answer & Why  
> **Rate leg**
>
> - Bonds: $4 \times 120 \times 0.01 =$ $4.80m
> - Loans: $0.2 \times 80 \times 0.01 =$ $0.16m
> - Total: **$4.96m loss**
>
> **Spread leg**
>
> - Bonds: $4 \times 120 \times 0.02 =$ $9.60m
> - Loans: $4.5 \times 80 \times 0.03 =$ $10.80m
> - Total: **$20.40m loss**
>
> **Total:** $25.36m, or **12.68\%** of $200m, with zero defaults.
>
> A perfect rate hedge offsets only the **$4.96m**, leaving $20.40m. The loans have almost no rate sensitivity, yet they produce the larger spread loss.

> [!question] Problem 2: Transfer  
> A bank has this balance sheet:
>
| Assets |  | Liabilities and equity |  |
| --- | --- | --- | --- |
| Cash | $10m | Uninsured deposits | $60m |
| Corporate bonds (amortized cost) | $90m | Insured deposits | $32m |
|  |  | Equity | $8m |
>
> Market value equals book value at the start. Rate risk is fully hedged. The bonds have $D_s = 6$, and spreads widen 200 bp with no defaults. Depositors then withdraw $20m.
>
> Assume deposits are worth their face amount, ignore convexity, and ignore any extra price drop from selling.
>
> (a) What is equity at market value before the withdrawals? (b) What do the books show after the bank meets them? (c) Is the bank safe?

> [!check]- Answer & Why  
> **(a)** Spread loss $= 6 \times 90 \times 0.02 =$ $10.8m. Market-value equity $= 8 - 10.8 =$ **−$2.8m**. The books still show +$8m.
>
> **(b)** The bank pays $10m from cash and must sell bonds to raise another $10m. Bonds now sell for 88% of book value, so it gives up $10/0.88 =$ $11.36m of book value. The realized loss is $1.36m, and **book equity falls to $6.64m**.
>
> **(c)** **No.** The remaining bonds carry an unrealized loss of $10.8 - 1.36 =$ $9.44m, which exceeds the $6.64m of book equity. Market-value equity is still $6.64 - 9.44 = -2.80$ million. It also has no cash left, while $40m of uninsured deposits could still leave.
>
> The sale did not create the economic loss. It moved part of it onto the books. The rate hedge could not help, because the loss came from the spread. Allowing for convexity would shrink the estimated loss somewhat, probably by less than $1m, which would not rescue the $8m of equity. Extra price drops from selling would make things worse.

---

### Retention Anchors

**Decision triggers**

- You see a corporate yield: split it into $r + s$.
- You hear "rate risk is hedged": ask what happens if spreads widen.
- You hear "duration is low": ask whether that means rate duration or spread duration.
- You find a loss: compare it with equity and with the cash that could be demanded.

**Invariants**

- A wider spread lowers the price of a plain fixed-rate bond, even if every payment arrives.
- Rate loss, spread loss and default loss are separate lines.
- The two legs can point in opposite directions.

**Common error traps**

| Trap | Correction |
| --- | --- |
| "No default means no loss" | Market value can fall heavily with every payment made |
| "Government yields fell, so my bonds rose" | Only if the spread did not widen by more (for plain bonds where $D_r = D_s$) |
| "The hedge covers it" | A government-bond hedge covers the rate leg only |
| Averaging duration and spread moves separately | Add each holding's dollar loss |
| "The books show equity, so it is solvent" | Check market value and who can demand cash |

## Ratings: What the Letters Measure

## Ratings: What the Letters Measure

### Advance Organizer

In March 2023, Silicon Valley Bank failed while holding a large stock of US government and government-agency bonds, which carried very high ratings. Interest rates had risen sharply, so the bonds' market value had fallen. When the bank sold some at a loss, large depositors without insurance cover ran.

How can highly rated bonds sit at the centre of a failure? A rating answers only one of the questions a bondholder faces.

Two refreshers:

- **Default Arithmetic:** expected loss = probability of default × loss given default × exposure.
- **Spread Blowouts Without a Single Default:** a bond's price can fall because buyers demand a wider spread, even when every payment still arrives.

| Question about a bond | Does the rating answer it? |
| --- | --- |
| Will the borrower fail to pay, and how bad might that be? | **Yes**, as a ranking |
| What would it sell for today? | No |
| Could I sell it quickly without cutting the price? | No |
| Would many of my borrowers get into trouble at once? | Not from the letters on each bond |

> [!question] Entry Prediction  
> A bond has the highest rating. It pays $100 once, in 20 years. Its yield rises from 2% to 4%, and the rating does not change. About how far does its price fall?  
> (a) Almost nothing (b) About 2% (c) About 30%

> [!check]- Answer & Why  
> **(c).** The price is the present value of $100. A higher discount rate over 20 years shrinks that value a lot. The rating concerns whether the $100 gets paid, not what it is worth today.

### Chunk 1: The Rating Scale

A **rating agency** (such as S&P, Moody's or Fitch) is a company that grades borrowers and their bonds. A **rating** is its opinion of how risky a borrower or bond is **compared with others**, in terms of default or loss from default. The ordered list of grades is the **rating scale**.

| Group | S&P / Fitch | Moody's | Plain reading |
| --- | --- | --- | --- |
| **Investment grade**, top | AAA, AA | Aaa, Aa | Very strong |
| **Investment grade**, middle | A, BBB | A, Baa | Strong to adequate |
| **High yield**, upper | BB, B | Ba, B | Weaker, more easily hurt by bad conditions |
| **High yield**, bottom | CCC, CC, C, D | Caa, Ca, C | Close to default or already in it |

- **The dividing line:** BBB− (Moody's Baa3) is the lowest **investment grade**. BB+ (Ba1) is the highest **high yield** grade, also called speculative grade or "junk".
- **Notches:** small steps within a letter, written +/− or 1, 2, 3 (where 1 is strongest).
- **The name "high yield":** buyers usually demand a wider spread for these weaker borrowers, so the yield is higher.
- **A ranking, not a ruler:** A ranks safer than BBB, but the letter is not a probability, and the steps are not equal in size.

Broadly, S&P and Fitch borrower ratings focus on the likelihood of default, while Moody's bond ratings also weigh how much would be lost.

### Chunk 2: What the Letters Leave Out

#### Price: a worked example

Take the top-rated 20-year bond from your prediction. It has a single payment, so it is a zero-coupon bond.

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Price at 2% | $100 / 1.02^{20} \approx 67.30$ | Price is the present value |
| 2. Price at 4% | $100 / 1.04^{20} \approx 45.64$ | Only the discount rate changed |
| 3. Change | $(45.64 - 67.30)/67.30 \approx -32\%$ | Loss relative to the starting price |
| 4. Repayment | Still $100 at maturity | Default risk was not the cause |

In general, a small price change splits into a rate part and a spread part:

$$
\frac{\Delta P}{P} \approx -D_{\text{mod}} \times \Delta r \;-\; D_{\text{spread}} \times \Delta s
$$

Here $D_{\text{mod}}$ is modified duration, $D_{\text{spread}}$ is spread duration, $\Delta r$ is the rate change and $\Delta s$ is the spread change. **The rating appears nowhere as a limit on either part.** A top rating means default is judged very unlikely. It does not mean the worst possible price loss is small.

#### Liquidity and clustering

**Liquidity:** two bonds with the same letter can differ greatly in how easily they sell. One may have buyers every day, the other almost none.

**Clustering** means many borrowers getting into trouble at the same time. Suppose two portfolios each hold 10 bonds, and each bond has a 1-in-100 chance of default this year.

|  | Portfolio A | Portfolio B |
| --- | --- | --- |
| Borrowers | 10 different industries | 10 hotels in one town |
| Expected defaults | $10 \times 0.01 = 0.1$ | $10 \times 0.01 = 0.1$ |
| Chance of many failing together | Lower | Higher: one local disaster hits all |

The individual grades can match while the danger to the holder differs.

A rating can also change. An agency may cut it, sometimes by several notches at once, and the market price often moves before the letter does.

### Chunk 3: Who Must Sell After a Downgrade

A **downgrade** is a cut in a rating. **Downgrade-forced selling** happens when a rule or contract pushes a holder to sell because of that cut. The push comes from the holder's rules, not from the letter itself.

| Holder of a bond cut from BBB− to BB+ | What pushes them | Result |
| --- | --- | --- |
| Fund limited to investment grade | Its written rules on what it may hold | Must sell, often by a set deadline |
| Insurer or bank | Regulations may require more capital (equity) for lower grades | Pressure to sell, not always a ban |
| Borrower who pledged the bond in a repo | Lender may raise the haircut | Must add cash or sell |
| Investor with no rating rule or borrowing | Nothing forces a sale | May hold, or buy |

(svg_diagram) is not needed here; the loop is shown as a flowchart.

```mermaid
flowchart TD
    A["Downgrade: BBB- to BB+"] --> B["Investment-grade-only funds must sell"]
    A --> C["Lenders raise haircuts"]
    C --> D["Borrowers must add cash or sell"]
    B --> E["Many sellers, few ready buyers"]
    D --> E
    E --> F["Price falls further"]
    F --> G["Holders' equity shrinks"]
    G --> D
```

#### Worked example, part 1: the downgrade itself

These numbers are invented. A $100 bond has spread duration 6 and recovery of 40%, so loss given default is 60%.

|  | Before (BBB−) | After (BB+) |
| --- | --- | --- |
| Yearly probability of default | 0.3% | 0.6% |
| Breakeven spread ≈ PD × LGD | 0.18% | 0.36% |

The market spread widens by 150 basis points, so the price change is about $-6 \times 1.50\% = -9\%$. The price is now about **$91**.

Why so much? The breakeven spread rose by only 18 basis points. The other 132 reflect higher risk and liquidity premiums, including buyers demanding a discount to absorb forced sales.

#### Worked example, part 2: a borrower caught in the loop

A holder owns $100 of these bonds, funded with $80 of repo debt and $20 of equity. The haircut is 10%, so equity must be at least 10% of the bond value.

| Stage | Bonds | Debt | Equity | Why |
| --- | --- | --- | --- | --- |
| Start | 100 | 80 | 20 | Requirement of 10 is met |
| Price falls 9% | 91 | 80 | 11 | Equity absorbs the whole loss |
| Haircut rises to 20%, sell 36 | 55 | 44 | 11 | Largest position is $11 / 0.20 = 55$ |
| Price falls another 10% | 49.5 | 44 | 5.5 | Others are selling too |
| Sell 22 | 27.5 | 22 | 5.5 | Largest position is $5.5 / 0.20 = 27.5$ |

One more fall of 20% would wipe out the equity. The table also assumes each sale gets the quoted price. If the first 36 of bonds fetched only 30, equity would drop from 11 to 5.

In a panic, **"cannot fund the position" and "owes more than it owns" feed each other**: lost funding forces sales, sales cut prices, and lower prices destroy equity.

#### Your turn: faded example

> [!question] Complete the steps  
> A holder has $200 of bonds, $170 of repo debt and $30 of equity. After a downgrade the price falls 8% and the haircut rises to 20%.
>
> 1. New bond value = ?
> 2. New equity = ?
> 3. Largest position allowed = ?
> 4. Amount to sell = ?
> 5. What further price fall would wipe out equity after the sale?

> [!check]- Answer & Why
>
> 1. $200 \times 0.92 = 184$.
> 2. $184 - 170 = 14$. The debt does not shrink when the price falls.
> 3. $14 / 0.20 = 70$. Equity must cover 20% of the position.
> 4. $184 - 70 = 114$. The cash repays debt, leaving 56.
> 5. $14 / 70 = 20\%$. An 8% price fall forced the sale of most of the position and left little room for another.

### Discriminative Contrast

| Confusable pair | First | Second |
| --- | --- | --- |
| **Rating vs price** | Opinion on default or loss, revised from time to time | What buyers will pay now |
| **Downgrade vs default** | The opinion got worse; payments may continue | A promised payment is missed or the terms are broken |
| **Default risk vs price risk** | Will the money arrive? | What is the claim worth before it arrives? |
| **Illiquidity vs insolvency** | Cannot raise cash in time | Liabilities exceed assets (in a panic, one can cause the other) |

### Exit Check (Retrieval & Discrimination)

> [!question] 1. Which falls more?  
> Bond X is AAA with modified duration 15. Bond Y is BB with modified duration 1.8. Rates rise 2 points and spreads stay the same. Which price falls more, and which bond is judged more likely to default?

> [!check]- Answer & Why  
> X falls about $15 \times 2\% = 30\%$, and Y about $1.8 \times 2\% = 3.6\%$. Y is judged more likely to default. Duration drives the rate loss; the rating does not. The 30% is a first-order estimate, and convexity would make the actual fall somewhat smaller.

> [!question] 2. The hedged holder  
> You own a $100 bond with modified duration 6 and spread duration 6. An offsetting position cancels its rate moves exactly. The bond is downgraded, its spread widens 150 basis points, and rates **fall** 1 point. Using first-order estimates, what do you gain or lose overall, and what new cash problem might appear?

> [!check]- Answer & Why  
> The bond gains about $6 from rates and loses about $9 from spread, a net loss of $3. The hedge loses about $6. **The total loss is about $9.** The hedge removed the rate effect but not the spread effect. Its $6 loss may also bring a margin call, so cash can be due today.

> [!question] 3. Same letters, same risk?  
> Two portfolios have identical ratings bond by bond. One lends to many industries, the other only to oil drillers. Is their risk the same?

> [!check]- Answer & Why  
> No. The oil portfolio is more exposed to many borrowers weakening together, for example after a large drop in the oil price. The list of letters does not show how the borrowers are linked.

> [!question] 4. Say the model  
> From memory, state what a rating estimates, three things it leaves out, and who must sell after a downgrade.

> [!check]- Answer & Why  
> It estimates **relative** likelihood of default or loss. It leaves out **price, liquidity and clustering**. Those who **must** sell are holders whose rules or funding terms require it, such as investment-grade-only funds or borrowers who cannot meet a higher haircut.

### Retention Anchors

- **A rating ranks; it does not price.**
- **AAA means default is judged very unlikely, not that price losses are small.**
- **The line:** BBB− / Baa3 is investment grade; BB+ / Ba1 is high yield.
- **Three blind spots:** price, liquidity, clustering.
- **Forced sellers come from rules and funding terms.**
- **Downgrade ≠ default**, but a downgrade can still cause large losses.
- **The loop:** downgrade → forced sales → lower price → less equity → more sales.

## The Credit Cycle: Why Calm Can Be Dangerous

## The Credit Cycle: Why Calm Can Be Dangerous

### Advance Organizer

You have three tools to build on:

- **Credit cycle (ch01.it02):** a boom in easy lending can push borrowing up until lenders pull back and the boom inverts.
- **Leverage (ch04.it01):** when much of an asset is funded with debt, a small fall in its value takes a large share of the owner's equity.
- **Credit spread (ch05.it02):** the extra yield over a safe bond pays for expected loss, plus premiums for bearing risk and for being hard to sell.

This unit turns those into a diagnostic. **The problem:** a lending market can look its healthiest (few defaults, cheap loans, eager lenders) while it is becoming easier to break. You will learn to read where a market sits in the cycle and to say what a turn would break first.

> [!question] Entry Prediction  
> You must lend to one of two markets for the next four years.
>
> - **Market A:** almost no defaults lately. Risky borrowers pay a spread of 250 basis points.
> - **Market B:** many defaults last year. Risky borrowers pay a spread of 800 basis points.
>
> Which is riskier *for a new lender*? Write down your answer and the one extra fact you would most want.

> [!check]- Answer & Why  
> You cannot tell yet, and A may well be the worse deal. Past defaults describe loans already made. Your risk depends on how much the borrower owes, what protections you get, and when the debt must be repaid. B's lenders have just been hurt, so new loans there are often smaller and stricter, and you are paid more for them. That is a tendency to check, not a guarantee.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one company, three moments

All figures are invented. **Northwind Clinics** earns $100 million a year before paying interest. Its **debt multiple** is debt divided by those yearly earnings. It is one way to measure how leveraged a borrower is.

A **covenant** is a promise written into a loan, such as "debt will stay below 5 times earnings." Breaking it lets the lender step in before any payment is missed, for example to demand changes or repayment.

|  | Year 1: cautious market | Year 4: hot market |
| --- | --- | --- |
| Debt | $400m | $700m |
| Debt multiple | 4× | 7× |
| Base rate + spread | 4% + 5% = 9% | 3% + 2.5% = 5.5% |
| Yearly interest | $36m | $38.5m |
| Earnings ÷ interest | 2.8 | 2.6 |
| Covenant | Debt at most 5× earnings | None |

Look at the two interest bills. Debt rose by 75%, but interest rose by only about 7%. **Cheap borrowing hid the extra debt.**

The Year-4 loan must be repaid in full in Year 7. Northwind does not expect to have $700 million in cash. It plans to refinance, which means borrowing anew to repay the old loan.

Now Year 7 arrives in a bad market:

1. Earnings slip 10%, to $90m.
2. The base rate is 5% and the spread is 8%, so a new $700m loan would cost $91m a year. That is more than Northwind earns.
3. Lenders will now lend only 4.5× earnings, which is $4.5 \times 90 = 405$, or $405m.
4. Northwind is **$295m short** on the day its loan is due.

In Year 4, buyers would have paid 10 times earnings for the whole business ($1,000m), well above its $700m debt. In Year 7, a rushed sale fetches 6 times $90m, or $540m. That is less than the debt.

"It only had a cash problem" no longer separates cleanly from "it was insolvent." The inability to refinance forces a sale, and the sale price leaves assets below liabilities.

#### Representational: the maturity wall

Northwind is rarely alone. Loans made in the same hot years tend to fall due in the same later years. A **refinancing wall** is a large block of debt maturing within a short period.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 320" width="100%" role="img" aria-label="Bar chart of debt maturing in Years 5 to 9 compared with calm and crunch lending capacity">  
<title>Refinancing wall (svg_diagram)</title>  
<text x="320" y="22" text-anchor="middle" font-size="14" fill="currentColor">Debt falling due vs. new lending, bn (svg_diagram)</text>  
<line x1="60" y1="280" x2="630" y2="280" stroke="currentColor" />  
<rect x="90" y="258" width="60" height="22" fill="`#5b8def`" />  
<rect x="195" y="236" width="60" height="44" fill="`#5b8def`" />  
<rect x="300" y="214" width="60" height="66" fill="`#5b8def`" />  
<rect x="300" y="82" width="60" height="132" fill="`#d9654a`" />  
<rect x="405" y="214" width="60" height="66" fill="`#5b8def`" />  
<rect x="405" y="137" width="60" height="77" fill="`#d9654a`" />  
<rect x="510" y="225" width="60" height="55" fill="`#5b8def`" />  
<line x1="60" y1="60" x2="630" y2="60" stroke="currentColor" stroke-dasharray="7 5" />  
<line x1="60" y1="214" x2="630" y2="214" stroke="currentColor" stroke-width="2" />  
<text x="630" y="52" text-anchor="end" font-size="13" fill="currentColor">Calm: 200</text>  
<text x="630" y="207" text-anchor="end" font-size="13" fill="currentColor">Crunch: 60</text>  
<text x="330" y="152" text-anchor="middle" font-size="12" fill="`#ffffff`">gap 120</text>  
<text x="435" y="180" text-anchor="middle" font-size="12" fill="`#ffffff`">gap 70</text>  
<text x="120" y="300" text-anchor="middle" font-size="12" fill="currentColor">Y5: 20</text>  
<text x="225" y="300" text-anchor="middle" font-size="12" fill="currentColor">Y6: 40</text>  
<text x="330" y="300" text-anchor="middle" font-size="12" fill="currentColor">Y7: 180</text>  
<text x="435" y="300" text-anchor="middle" font-size="12" fill="currentColor">Y8: 130</text>  
<text x="540" y="300" text-anchor="middle" font-size="12" fill="currentColor">Y9: 50</text>  
</svg>

The horizontal lines show how much lenders will newly lend for refinancing each year. In a calm market, every bar fits underneath. In a bad one, Years 7 and 8 leave $190bn with no new loan to replace it.

That bad market has a name. A **credit crunch** is a sharp fall in the supply of new lending, so that even sound borrowers struggle to get loans on workable terms. A higher spread changes the *price* of a loan. A crunch also cuts the *quantity* available.

#### Abstract: the four gauges

Two more terms describe how the hot market got there:

- **Spread compression:** spreads shrink, and the gap between strong and weak borrowers narrows. For example, strong borrowers go from 120 to 80 basis points while weak ones go from 650 to 250. The gap falls from 530 to 170.
- **Covenant erosion:** loan protections weaken. Limits are loosened or removed, or "earnings" is redefined to include hoped-for gains. If Northwind's lender counts $125m of "adjusted" earnings instead of $100m, the 7× debt multiple appears to be 5.6×.

| Gauge | Ask | Cautious phase | Hot phase | Turn |
| --- | --- | --- | --- | --- |
| **Spreads** | What is risk paid? | Wide | Compressed | Jumping wider |
| **Leverage** | How much is owed? | Lower | Rising | Exposed as earnings or prices fall |
| **Terms** | What protects lenders? | Strict | Eroded | Tightening sharply on new loans |
| **Maturities** | When must it be repaid? | Manageable | Wall building, often unnoticed | Wall meets scarce lending |

> **Invariant rule:** judge fragility from all four gauges together. A low default count is not one of them.

---

### First-Principles Mechanism & Misconceptions

#### Why calm can produce danger

```mermaid
flowchart TD
    A["Calm: few defaults"] --> B["Lenders feel safe and compete"]
    B --> C["Spreads compress"]
    B --> D["Covenants erode"]
    C --> E["Borrowers take on more debt"]
    D --> E
    E --> F["Weak borrowers refinance easily"]
    F -->|"holds defaults down"| A
    E --> G["Refinancing wall builds"]
    G --> H["Trigger: rates rise or earnings fall"]
    H --> I["Spreads widen, lenders lose money"]
    I --> J["Credit crunch"]
    J --> K["Maturing debt cannot be replaced"]
    K --> L["Forced sales and defaults"]
    L -->|"more losses"| J
    L --> M["Repair: less debt, strict terms, wide spreads"]
    M -->|"eventually"| A
```

Four forces drive the upper loop:

1. **Recent history looks clean.** Lenders who estimate default probability from recent years get a low number and accept a low spread.
2. **Competition punishes caution.** A lender who insists on strict covenants may lose the deal to one who does not.
3. **Rising asset prices flatter leverage.** When collateral is worth more, the same loan looks safer, so a bigger one gets approved.
4. **Easy refinancing hides weakness.** A borrower who cannot repay simply borrows again. Low defaults are then partly a *result* of easy credit, not proof that borrowers are strong.

#### Misconception 1: "Tight spreads prove risk is low"

> [!question] Predict  
> A loan pays a 250 basis point spread. You expect to lose 60% of the money if the borrower defaults. Ignoring other premiums, what yearly default probability would use up the whole spread?

> [!check]- Answer & Why  
> The breakeven condition is spread = probability of default × loss given default.
>
> $$
> p = \frac{0.025}{0.60} \approx 4.2\%
> $$
>
> Above about 4.2% a year, expected loss alone exceeds the extra yield. The spread tells you how much cushion you are being paid. It does not tell you what the default probability will turn out to be.

**Refute.** Suppose lenders assume a 1% default probability and a 60% loss. Expected loss is 60 basis points, so 250 looks generous. In a turn, default probability is 8% and the loss is 70%. Expected loss is then 560 basis points, far above the 250 being paid.

A historical case: the spread on a widely followed US high-yield bond index was below 300 basis points in mid-2007 and above 2,000 in December 2008.

**Repair.** A spread is the market's current *price* of risk. It can be wrong, and a low price leaves little room for error. It also leaves prices lopsided. Take a bond with a spread duration of 4, starting at 250:

| Spread moves to | Approximate price change |
| --- | --- |
| 150 (tighter by 100) | +4% |
| 900 (wider by 650) | −26% |

These are first-order estimates, so the large move is rough. The point stands: from an already tight level, there is usually much more room to widen than to tighten.

The boundary also matters. Tight spreads do not prove risk is *high* either. They may be reasonable if debt is modest, terms are strong and maturities are spread out.

The same care applies to ratings. A top rating such as AAA is a judgment about credit quality made with current information. It is not a promise that the price cannot fall hard or that the rating will survive a turn.

#### Misconception 2: "Good times make lenders steadily more careful"

> [!question] Predict  
> A lender has had five years with almost no losses. Is its sixth-year lending more likely to be stricter or looser than its first?

> [!check]- Answer & Why  
> Often looser. Experience could teach caution, but clean results raise confidence, boost capital available to lend, and put pressure on staff to match competitors. Each loosened deal that performs well appears to justify the next.

**Refute.** Northwind's Year-4 lender had more years of good data than its Year-1 lender, yet lent nearly twice the multiple, with no covenant, at half the spread.

**Repair.** Caution often rises most sharply *after* losses, exactly when borrowers most need loans. This is a strong tendency, not a law. Individual lenders and regulators can and do resist it.

#### What a turn breaks first

A common order is below. [Inference] It follows from how quickly each item gets tested, and a particular crisis can differ.

1. **Prices** of risky debt fall as soon as spreads widen. No default is needed.
2. **Leveraged holders with short funding** come next. A fund with $10 of equity, $90 of repo borrowing and $100 of bonds is at 10× leverage. A 26\% price fall loses $26, more than all its equity.
3. **Borrowers with near maturities and thin earnings** fail to refinance.
4. **Borrowers with distant maturities** are tested only if the trouble lasts.

Repo speeds up step 2. A 5% haircut permits up to 20× leverage, but a 20% haircut permits only 5×. A fund at 20× must then add equity or sell, and selling pushes prices down for other holders.

---

### Contrasting Cases

|  | Case 1 | Case 2 | Case 3 | Non-example |
| --- | --- | --- | --- | --- |
| Spreads | Tight | Tight | Wide | One firm's spread jumps |
| Borrower leverage | Low | High | Falling | Others unchanged |
| Terms | Strict | Eroded | Strict | Others unchanged |
| Maturities | Spread out | Wall in 2 years | Already pushed out | Others unchanged |
| Diagnosis | Thinly paid, structurally sturdy | Late cycle, fragile | Repair after a turn | Not a market turn |

- **Cases 1 and 2** have the same spreads and very different fragility. Spreads alone cannot separate them.
- **Case 3** *feels* most frightening, but its fragility may be falling.
- **The non-example:** if one company's accounting fraud is revealed, its spread can soar with no credit crunch. A crunch is a pull-back in lending across many borrowers.

#### Worked example: placing a market

**Facts:** A property lending market has spreads down from 500 to 200. Debt multiples are up from 5× to 8×. Most new loans dropped their debt limit. Half of all debt falls due in two years. Lenders are funded largely by short-term borrowing.

| Step | Reading | Why this step |
| --- | --- | --- |
| 1. Spreads | Compressed | Little cushion against losses, and room to widen |
| 2. Leverage | Up sharply | A smaller fall in value leaves debt above assets |
| 3. Terms | Eroded | Lenders cannot act early |
| 4. Maturities | Wall in two years | There is a date by which lending must still be open |
| 5. Funding | Short-term | Lenders themselves may face a run |
| **Place it** | Late cycle | All gauges point the same way |
| **First break** | Loan prices, then the short-funded lenders, then borrowers at the wall | Order follows how soon each is tested |

#### Faded example: your turn

**Facts:** Spreads have just jumped from 250 to 700. Borrower leverage is high. Old loans have no covenants. Very little debt matures for four years. One large holder funds its loans with overnight repo.

> [!question] Complete the diagnosis
>
> 1. Where in the cycle is this market?
> 2. What breaks first, and why?
> 3. Does the distant maturity date make everyone safe?

> [!check]- Answer & Why
>
> 1. **At the turn.** Spreads are widening sharply, while the leverage and weak terms built earlier are still in place.
> 2. **The overnight-funded holder.** Its losses show up in market prices immediately, and its lender can raise the haircut or refuse to renew the next day.
> 3. **No.** It gives borrowers time, but holders still face price losses and funding pressure. Forced sales can also make new lending scarcer. If conditions recover within four years, many borrowers may refinance. If not, the wall arrives.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Explain how a very low default rate can coexist with, and even result from, rising fragility.

> [!check]- Answer & Why  
> Easy credit lets weak borrowers refinance instead of defaulting, so measured defaults stay low. Those low figures encourage tighter spreads and looser terms, which allow still more debt. The weakness is postponed and enlarged, and it shows when new lending stops.

> [!question] 2. Discrimination  
> Which is a credit crunch?
>
> - **(a)** Spreads rise by 150 basis points, but sound firms can still borrow what they need.
> - **(b)** Banks cut new loans sharply, and profitable firms with little debt cannot renew their credit.

> [!check]- Answer & Why  
> **(b).** The defining feature is a sharp fall in the supply of credit that reaches sound borrowers. Case (a) is a repricing: loans cost more but remain available. It could develop into a crunch, but it is not yet one.

> [!question] 3. Novel transfer  
> A bank holds long-dated bonds of highly leveraged companies. It has offset its interest-rate risk with a hedge. Its deposits are mostly uninsured and concentrated among a few large customers. Credit spreads are very tight, covenants are weak, and the companies must refinance in 18 months.
>
> Name what the hedge does not protect against, and trace one path by which this bank could fail.

> [!check]- Answer & Why  
> A hedge against interest rates does not cover **spread widening**, **defaults** or **deposit flight**. It can also create its own cash demands if gains and losses arrive at different times.
>
> One path: spreads widen, so bond values fall. Large uninsured depositors notice and withdraw. The bank sells bonds into a weak market or borrows against them at higher haircuts. Sales lock in losses and push prices lower, equity shrinks, and more depositors leave. What began as a need for cash becomes insolvency. The companies' maturity wall adds a second wave of losses if they cannot refinance.

> [!question] 4. Spiral link: yield curve and repo  
> The yield curve is inverted, spreads are tight, and a fund buys 5-year corporate bonds using overnight repo. A colleague says, "Inversion gives us the exact date of the turn, and until then the spread is free income." Correct both claims.

> [!check]- Answer & Why  
> **Timing:** an inverted curve has preceded several recessions, but the delay has varied widely and it is not certain. It is a warning signal, not a timer. With short rates above long rates, overnight funding can also cost a large share of what the bonds earn, or more.
>
> **"Free income":** the spread is payment for risk. The fund must renew its borrowing every day while holding a five-year asset. A wider spread cuts the bond's value, and a higher haircut demands more equity at the same moment. Either can force a sale.

---

### Retention Anchors

**Primitives**

- **Spread compression:** risk earns less, and weak borrowers are priced closer to strong ones.
- **Covenant erosion:** lenders lose their early-warning and early-action rights.
- **Refinancing wall:** much debt falls due close together.
- **Credit crunch:** the supply of new credit drops sharply, even for sound borrowers.

**Causal edges**

- Calm → competition → cheaper and looser credit → more debt.
- Easy refinancing → fewer defaults today → more confidence → more fragility.
- Trigger + leverage + short funding → forced sales → lower prices → tighter credit.
- Failure to refinance + forced-sale prices → a cash problem can become insolvency.

**Refuted**

- ~~Tight spreads prove low risk.~~ They show that risk is cheaply priced today.
- ~~Good times make lenders steadily more careful.~~ Calm often loosens standards.

**Field question:** *What is paid, what is owed, what protects the lender, and when is it due?*

## Independent vs Common-Cause Defaults

## Independent vs Common-Cause Defaults

### Advance Organizer

In **Default Arithmetic** you priced the *average* damage from lending:

$$
\text{expected loss} = \text{probability of default} \times \text{loss given default} \times \text{exposure}
$$

That is the chance of non-payment, times the share you fail to recover, times the amount at risk. In **Counting Risk**, you read a probability as "how many times out of many tries" and averaged cases by how often each occurs.

This unit asks a question the average cannot answer: **do the defaults arrive a few at a time, or all at once?** A lender can survive the first pattern and be destroyed by the second, even when both have the same long-run average. The next unit, on pooling and tranching loans, builds on this.

> [!question] Entry Prediction  
> Two lenders each make 100 loans of $1 million. Each has a $12 million equity cushion and loses $0.6 million per default, so **20 defaults in one year wipe it out**. On average, 10% of each lender's loans default per year.
>
> - **Lender A:** borrowers fail for their own separate reasons.
> - **Lender B:** borrowers share one economy. In 4 years out of 5, each has a 5% chance of default. In 1 year out of 5, each has a 30% chance.
>
> Out of 1,000 years, roughly how often is each lender wiped out? Write down two numbers.

> [!check]- Answer & Why  
> **A: about 2 years in 1,000. B: about 200 years in 1,000.**
>
> The averages match, but B's borrowers get into trouble *together*. In a bad year B expects about 30 defaults, well past the fatal 20. If you guessed similar numbers, you were using the average to answer a question about clustering. The rest of the unit shows how to count the difference.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete (two towns and fire)

Two towns each have 20 houses, and burned houses are rebuilt before the next year.

- **Town A** loses 2 houses every year to separate accidents: a stove here, faulty wiring there.
- **Town B** loses 1 house a year for four years. Then a dry, windy season arrives and 6 houses in one district burn.

Over five years, each town loses 10 houses. A fire brigade sized for 2 houses a year copes in Town A and is overwhelmed in Town B.

<!-- tapestry-visual:start id=ch05.it06.v1 -->
![Two rows of five town snapshots. Town A loses two scattered houses every year. Town B loses one house in each of the first four years and six neighboring houses in the fifth. Both lose ten houses in total.](Attachments/ch05_it06_v1.jpg)
*Same total damage, different arrival: Town B's losses bunch into one year.*
<!-- tapestry-visual:end id=ch05.it06.v1 -->

**How the picture maps to lending:** a house is a loan, a burned house is a default, and the dry windy season is a shared cause. **Where it breaks:** fire jumps from house to house, but in the lending numbers below, borrowers do not infect one another. They only share the same kind of year. Also, the bad year has no schedule. It can come first, or twice in a row.

#### Step 2: Name the three ideas

- **Common (systematic) shock:** one event that raises the default chance of many borrowers at once, such as a recession, a jump in interest rates or a major employer closing.
- **Default correlation:** the tendency of borrowers to default in the same period more often than separate causes would produce (positive correlation). If one borrower's default tells you nothing about another's, they are **independent** (zero correlation). Negative correlation, where they fail together *less* often, is possible but not our focus.
- **Tail outcome:** a result far out at the bad end of what could happen, much worse than average. "20 or more defaults out of 100" is one.

#### Step 3: Representational (worked example with two loans)

Take just two loans, A and B, each with a 10% average chance of default. Count over 1,000 years.

**World 1: independent.**

1. A defaults in 10% of 1,000 years, which is **100 years**.
2. A's trouble says nothing about B, so B defaults in 10% of *those* 100 years. **Both default in 10 years.**

**World 2: common shock.** There are 200 bad years (30% chance each) and 800 calm years (5% chance each).

1. **Check the average.** A defaults in $200 \times 0.30 + 800 \times 0.05 = 60 + 40 = 100$ years. It is still 10%.
2. **Count joint defaults in bad years.** Once you know the year is bad, each borrower's remaining luck is separate, so you can apply the 30% twice: $200 \times 0.30 \times 0.30 = 18$.
3. **Count joint defaults in calm years:** $800 \times 0.05 \times 0.05 = 2$.
4. **Add:** both default in **20 years**, double World 1.

Filling in the other possibilities the same way gives this:

| Per 1,000 years | Neither defaults | Exactly one | Both default | Total defaults |
| --- | --- | --- | --- | --- |
| Independent | 810 | 180 | **10** | 200 |
| Common shock | 820 | 160 | **20** | 200 |

The total is unchanged. The shared shock creates **more years with no defaults and more years with both**, and fewer in between. It pushes results toward the extremes.

Here is another way to see the correlation. In World 2, A defaults in 100 years, and B also defaults in 20 of them. So once you hear that A has defaulted, B's chance is 20%, not 10%. A's default is a clue that this is probably a bad year.

#### Step 4: Your turn (faded example)

> [!question] Three loans, all default  
> Use the same two worlds, now with three loans, over **10,000 years**. How often do all three default?
>
> - Independent: $10{,}000 \times 0.10 \times 0.10 \times 0.10 = \ ?$
> - Common shock, bad years: $2{,}000 \times 0.30^3 = 54$
> - Common shock, calm years: $\ ? \times \ ?^3 = \ ?$
> - Common shock total: $\ ?$

> [!check]- Answer & Why
>
> - Independent: **10 years**.
> - Calm years: $8{,}000 \times 0.05^3 = 1$.
> - Common shock total: $54 + 1 = 55$ **years**, or 5.5 times as often.
>
> Almost all the triple defaults come from bad years. Calm years make up 80% of history but contribute 1 case out of 55.

#### Step 5: Abstract (the invariant rule)

Let $w$ be the share of years that are bad. The average default chance is a weighted average:

$$
\bar p = w\,p_{\text{bad}} + (1-w)\,p_{\text{calm}}
$$

The chance that two particular loans both default is:

$$
\text{independent: } \bar p^{\,2} \qquad \text{common shock: } w\,p_{\text{bad}}^2 + (1-w)\,p_{\text{calm}}^2
$$

**The rule:** an average fixes *how many* defaults occur in the long run. It does not fix *how they bunch*. When the two kinds of year have different default chances, joint defaults are more frequent than in the independent world.

---

### First-Principles Mechanism & Misconceptions

#### Why more loans help in one world and stall in the other

With many independent loans, one borrower's bad luck is offset by another's good luck. The share that defaults settles close to 10%.

A common shock is **one draw applied to every loan**, so there is nothing for it to cancel against. More loans smooth out individual luck, leaving a default share near 30% in bad years and near 5% in calm ones.

> [!question] Predict: does adding loans remove the danger?  
> The disaster is "20% or more of loans default in a year." Guess what happens to its chance in each world as the number of loans rises from 20 to 100 to 1,000.

> [!check]- Answer & Why  
> These are computer-calculated values, rounded. You are not expected to derive them.
>
| Number of loans | Independent | Common shock |
| --- | --- | --- |
| 20 | 13% | 19% |
| 100 | 0.2% | 20% |
| 1,000 | effectively 0 | 20% |
>
> **Refuted:** "Holding many loans always rules out a large loss."
>
> **Repair:** more loans shrink the risk from *separate* bad luck. They do not shrink the chance of the *shared* bad year. Here the disaster chance levels off at $w = 20\%$. Even independent loans do not make a large loss impossible, only very unlikely when there are many of them.

#### Same expected loss, different fate

> [!question] Predict: are Lenders A and B equally risky?  
> Each has an expected loss of $100 \times 0.10 \times \$0.6\text{m} = \$6\text{m}$ per year. A colleague says, "Same expected loss, same risk." What does B lose in a calm year and in a bad year, using the expected default counts?

> [!check]- Answer & Why
>
> - Calm year: $5 \times \$0.6\text{m} = \$3\text{m}$.
> - Bad year: $30 \times \$0.6\text{m} = \$18\text{m}$, more than the $12 million of equity.
> - Average: $0.8 \times \$3\text{m} + 0.2 \times \$18\text{m} = \$6\text{m}$.
>
> **Refuted:** "Portfolios with equal expected loss are equally risky." (A *portfolio* is the collection of loans a lender holds.)
>
> **Repair:** expected loss is the long-run average. Survival depends on whether any single year's loss exceeds the cushion. These figures ignore interest earned, which would add some protection in both worlds.

#### A top rating is not a promise about bunching

A rating grades how likely a borrower is to fail to pay, and some agencies also weigh how much would be lost. AAA is the top grade. A grade for one borrower does not, by itself, tell you who else fails in the same year.

> [!question] Predict: two very safe loans  
> Each has only a 0.1% average chance of default (an illustrative figure, not an agency statistic). Independently, both default in 1 year per million. Now suppose all the risk sits in a 1-in-100 shock year, when each has a 10% chance, and there is no risk otherwise. How often do both default?

> [!check]- Answer & Why  
> The average is unchanged: $0.01 \times 10\% = 0.1\%$.
>
> Both default in $0.01 \times 0.10 \times 0.10 = 0.0001$ of years, which is **1 in 10,000**, or 100 times as often.
>
> **Refuted:** "AAA means low tail risk."
>
> **Repair:** a low chance for each loan can coexist with a much higher chance of joint failure than independence suggests. Ask what would make highly rated borrowers fail together.

#### How clustered defaults become a run

```mermaid
flowchart TD
    S["Common shock: one cause"] --> A["Borrower A weakens"]
    S --> B["Borrower B weakens"]
    S --> C["Borrower C weakens"]
    A --> M["Many defaults in one year"]
    B --> M
    C --> M
    M --> E["Lender's equity shrinks"]
    E --> R["Depositors and repo lenders pull cash"]
    R --> F["Forced sales at lower prices"]
    F -->|"further losses"| E
```

Suppose Lender B suffers 15 defaults. It loses $9 million and has $3 million of equity left, so it is still solvent (assets exceed liabilities). Worried funders then withdraw $30 million. If loans can be sold only at 85 cents per dollar of recorded value, raising that cash means selling about $35.3 million of loans at a loss of about $5.3 million. That exceeds the remaining $3 million.

A cash shortage has created insolvency. During a panic you cannot judge the two separately, because the sale price and the funders' willingness to stay both affect whether the lender survives.

#### Boundary conditions

- **Very low thresholds can reverse the comparison.** A shared shock also creates more unusually good years. The clear warning concerns *large* clusters.
- **Inside each kind of year we assumed separate luck.** Defaults can also pass directly between firms, as when a supplier fails because its main customer did. That contagion adds more bunching.
- **A hedge does not remove all of this.** A position that gains when interest rates jump does nothing for a factory closure unrelated to rates. It can also demand cash through margin calls before any offsetting benefit arrives.
- **Two states are a simplification.** Real economies have many shades between calm and bad.

---

### Contrasting Cases

| Case | What links the borrowers | Verdict |
| --- | --- | --- |
| **1. One-factory town:** 100 home loans to workers at one plant | The plant closing hits incomes and local house prices together | Strong common shock |
| **2. "Diversified" firms:** 100 industries, but every debt comes due next year | A rate jump or credit crunch hits all their refinancing at once | Common shock despite the variety |
| **3. Non-example:** 100 risky borrowers, 20% default chance each, separate causes | No shared driver | Many defaults every year, but **no correlation** |

Case 3 matters because **risky and correlated are different properties**. Its losses are large but fairly predictable, so a lender can plan a cushion and a loan price around them. Cases 1 and 2 might look safer for years and then fail badly.

A large real example is the US in 2007–2009, when house prices fell across much of the country and mortgage defaults rose in many regions together. Spreading loans across cities offered less protection than separate local luck would have implied.

The same logic applies to withdrawals. At Silicon Valley Bank in March 2023, many large uninsured depositors belonged to the same technology and venture-capital circle. Rising rates had cut the value of the bank's bonds, and those connected depositors rushed to leave together. These were withdrawals, not loan defaults, but "many customers" again did not mean many independent decisions.

---

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> Explain in two or three sentences why adding loans reduces disaster risk for independent borrowers but cannot remove it under a common shock.

> [!check]- Answer & Why  
> Independent borrowers' separate luck offsets, so the default share settles near its average. A common shock moves every borrower's chance in the same direction at once, so nothing offsets it. In a large portfolio, the chance of disaster approaches the chance of the shared bad state, provided that state's default rate exceeds the disaster threshold.

> [!question] 2. Discrimination  
> Which portfolio gives the strongest sign of default correlation, and why?
>
> - **X:** 15% of loans default every single year, for scattered reasons.
> - **Y:** 1% default in most years, but 25% defaulted in the year oil prices collapsed, mostly firms that depend on oil.
> - **Z:** one very large borrower defaulted and nobody else did.

> [!check]- Answer & Why  
> **Y.** Defaults bunched in one period and have an identifiable shared cause. X is high risk without evidence of bunching. Z is a large single exposure: dangerous, but one default cannot show that borrowers fail together.

> [!question] 3. Novel transfer  
> A parts maker sells on credit to 500 customers. In 1 year in 10, each customer has a 22% chance of not paying. Otherwise the chance is 2%.
>
> 1. What is the average chance?
> 2. Per 10,000 years, how often do two particular customers both fail to pay, compared with independent customers at the same average?
> 3. Roughly how often do more than 10% of all 500 fail to pay, in each world?

> [!check]- Answer & Why
>
> 1. $0.1 \times 22\% + 0.9 \times 2\% = 4\%$.
> 2. Common shock: $1{,}000 \times 0.22^2 + 9{,}000 \times 0.02^2 = 48.4 + 3.6 = 52$. Independent: $10{,}000 \times 0.04^2 = 16$. Joint failure is 3.25 times as frequent.
> 3. Common shock: about **1 year in 10**, because bad years sit near 22% and calm years near 2%. Independent: **almost never**, because the share stays near 4%.
>
> The calculation carries over because unpaid sales on credit are exposures that can default.

> [!question] 4. Spiral link: counting risk and the credit cycle  
> Treat each year in Lender B's world as a fresh draw, with a 0.8 chance of being calm. What is the chance of five calm years in a row? What might the lender wrongly conclude, and how could the credit cycle make that mistake costlier?

> [!check]- Answer & Why  
> $0.8^5 \approx 0.33$, about **1 chance in 3**.
>
> The lender would see a 5% default rate for five years and might conclude it is safer than Lender A at 10%, although both average 10%. Calm can encourage looser lending standards, thinner spreads and more leverage. The shared bad year would then meet weaker borrowers and a smaller cushion. Real good and bad years tend to come in stretches, so fresh yearly draws are a simplification.

---

### Retention Anchors

**Primitives**

- **Common shock:** one cause, many borrowers.
- **Default correlation:** defaults bunch more (or less) than separate causes would produce.
- **Tail outcome:** a result far worse than average.

**Causal edges**

- Shared cause → default chances rise together → clustered losses → equity shrinks.
- Shrinking equity → funding flees → forced sales → further losses.
- More loans → less separate-luck risk, while the shared-shock risk remains.

**Refuted**

- "Many loans rule out a large loss." They do not if the loans share a cause.
- "Equal expected loss means equal risk." The timing and bunching of losses decide survival.
- "A top rating means low tail risk." A single borrower's grade does not show who fails alongside it.

**One question to carry forward:** *What single event could hurt many of these borrowers, and their lender's funding, at the same time?*

## Pooling and Tranching: Manufacturing AAA

## Pooling and Tranching: Manufacturing AAA

### Advance Organizer

**A concrete case first.** Before 2008, US lenders made many risky home loans, bundled them, and sold slices of the bundles to investors. Many slices carried the top rating, AAA. The US Financial Crisis Inquiry Commission reported that 83% of the mortgage securities Moody's rated triple-A in 2006 were later downgraded (given a lower rating). A downgrade is not the same as a money loss, but it raises the question: how can risky loans produce a top-rated slice at all?

**Goal.** For any loss on a bundle of loans, work out who loses how much, and choose where a slice must start so that it rarely loses.

**Refreshers**

- **Ratings (ch05.it04):** a rating is an opinion about how likely or how costly a default is, not a promise, a market price or a guarantee that you can sell.
- **Common-cause defaults (ch05.it06):** when borrowers share a shock such as a recession, many can default together, so extreme totals become far more likely than under independence.
- **Default arithmetic (ch05.it01):** expected loss = probability of default × loss given default × exposure.

**Three new ideas**

1. **Securitized loan pool:** many loans placed in a separate legal box, which sells investors claims on whatever the loans pay back. Each slice of those claims is called a **tranche**.
2. **Loss waterfall:** the rule giving losses to tranches in a fixed order, lowest-ranked first.
3. **Attachment and detachment points:** the pool loss at which a tranche *starts* losing, and the pool loss at which it is *completely* lost.

**When this applies:** whenever several claimants share one pile of assets in a strict order of who takes losses first.

> [!question] Entry Prediction  
> Three investors fund a $100m pool of loans. Investor A agrees to absorb the first $5m of losses, B the next $10m, and C (who put in $85m) anything beyond that. The pool loses $10m, which is 10%.
>
> Does each investor lose 10% of their money? If not, what fraction does each lose?

> [!check]- Answer & Why  
> No. **A loses 100%** ($5m of $5m), **B loses 50%** ($5m of $10m), and **C loses 0%**.
>
> The tempting step is to share the loss in proportion to size. The agreement instead shares it **in order**. The total is still $10m: nothing vanished, but it landed on particular people.

### Conceptual Why + Worked Example

#### The picture: a flooding tower

Think of the pool as a tower. Each tranche is a group of floors, and the water level is the share of the pool that has been lost.

<!-- tapestry-visual:start id=ch05.it07.v1 -->
![A flooding tower in three sections. The bottom first-loss section is fully underwater, the middle section is half underwater, and the tall senior section is dry.](Attachments/ch05_it07_v1.jpg)
*Loss rises from the bottom: a tranche is untouched until the water passes its sill, and lost once the water reaches its ceiling.*
<!-- tapestry-visual:end id=ch05.it07.v1 -->

**Mapping:** water height is pool loss, a section's sill is its attachment point, and its ceiling is its detachment point. **Where the picture breaks:** real floodwater drains away, but realized loan losses do not. Also, a "dry" tranche can still fall in market price, which the tower cannot show.

#### Why the arithmetic works

The tranches cut the line from 0% to 100% of the pool into pieces that do not overlap and leave no gaps. Every dollar of loss therefore lands in exactly one tranche.

Let $L$ be the pool loss, $A$ the attachment point and $D$ the detachment point, all as **percentages of the original pool**. The tranche's **thickness** is $D-A$.

$$
\text{fraction of tranche lost}=\frac{\min(\max(L-A,\,0),\;D-A)}{D-A}
$$

In words:

- $\max(L-A,0)$ means "how far the water is above the sill, or zero if it is below."
- $\min(\ldots,\,D-A)$ means "but never count more than the tranche's own thickness."

#### Worked example 1: one pool, three loss levels

The pool holds 100 loans of $1m each. Each default loses 50%. The slices are first-loss 0–5%, middle 5–15% and senior 15–100%.

Take 20 defaults:

| Step | Calculation | Why |
| --- | --- | --- |
| 1. Pool loss | $20\% \times 50\% = 10\%$ | Half of each defaulted loan is recovered |
| 2. First-loss | water above sill $10-0=10$, limited to 5, so $5/5=100\%$ | It cannot lose more than it put in |
| 3. Middle | $10-5=5$, so $5/10=50\%$ | Only the part above its sill counts |
| 4. Senior | $10-15<0$, so $0\%$ | Water is below its sill |
| 5. Check | $\$5\text{m}+\$5\text{m}+0=\$10\text{m}$ | Tranche losses must add to pool loss |

The same steps at other levels:

| Defaults | Pool loss | First-loss | Middle | Senior |
| --- | --- | --- | --- | --- |
| 8 | 4% | 80% | 0% | 0% |
| 20 | 10% | 100% | 50% | 0% |
| 40 | 20% | 100% | 100% | 5/85 ≈ 5.9% |

#### Worked example 2: building the senior slice

Each loan here is risky, with a 10% chance of default. If defaults were independent, the chance of more than 30 out of 100 defaulting (enough to reach a 15% sill) would be less than one in a million. But borrowers share an economy. Use this invented model:

| Economy | Probability | Defaults | Pool loss |
| --- | --- | --- | --- |
| Good | 80% | 5 | 2.5% |
| Bad | 15% | 20 | 10% |
| Severe | 5% | 60 | 30% |

The average is still $0.80(5)+0.15(20)+0.05(60)=10$ defaults, and expected pool loss is $5\%$, or $5m.

**Step 1: test the 15% sill.** Only the severe state passes it. The senior slice loses with probability 5%, and then loses $(30-15)/85 \approx 17.6\%$.

**Step 2: set a requirement.** Suppose we want the senior slice to lose with probability at most 1%. (This is our teaching rule, not a rating agency's threshold.) The severe state alone has probability 5%, so the slice must lose nothing even then.

**Step 3: place the sill.** We need $A \ge 30\%$. At exactly 30%, the water only touches the sill.

**Result:** from loans that each default 10% of the time, $70m of the $100m becomes a slice that loses **in none of the three listed states**. That is the "manufacturing": the lower $30m stands in front of it.

**Step 4: find where the risk went.**

| Tranche | Good | Bad | Severe | Expected loss |
| --- | --- | --- | --- | --- |
| First-loss, $5m | $2.5m | $5m | $5m | $3.00m |
| Middle, $10m | 0 | $5m | $10m | $1.25m |
| Upper-middle, $15m (15–30\%) | 0 | 0 | $15m | $0.75m |
| Senior, $70m (30–100%) | 0 | 0 | 0 | 0 |
| **Total** | **$2.5m** | **$10m** | **$30m** | **$5.00m** |

> [!question] Self-check  
> A colleague says, "Pooling and slicing got rid of the risk on $70m." Which number in the table answers this?

> [!check]- Answer & Why  
> The **$5.00m total**. It equals the expected loss of the unsliced pool. The lower $30m now carries all of it, an expected $5/30 \approx 16.7\%$ of its size, against 5% for the pool as a whole. That is why buyers of lower slices demand a wider credit spread. Slicing **moves** losses; it does not remove them.

### Faded Example

A new pool has 200 loans of $1m each, and each default loses 60%. The tranches are first-loss 0–6%, middle 6–12% and senior 12–100%. There are 50 defaults.

> [!question] Fill the gaps
>
> 1. Pool loss: $50 \times \$1\text{m} \times 60\% = \$30\text{m}$, which is **15%** of $200m. *(given)*
> 2. First-loss: water above sill is 15, thickness is 6, so it loses **100%**, or $12m. *(given)*
> 3. Middle: loses ____%, or $____.
> 4. Senior: loses ____%, or $____.
> 5. Conservation check: ____
> 6. Reverse it: how many defaults does it take to bring the water exactly to the senior sill?

> [!check]- Answer & Why  
> 3. **100%, $12m.** The loss of 15% is past the middle ceiling of 12%.  
> 4. **3/88 ≈ 3.4%, $6m.** Only the 3 points above the 12\% sill count, spread over a thickness of 88 points ($176m).  
> 5. $\$12\text{m}+\$12\text{m}+\$6\text{m}=\$30\text{m}$. ✓  
> 6. **40 defaults.** A 12% loss is $24m, and each default costs $0.6m, so $24/0.6=40$. The sill is a level of **money lost**, not a default rate: 12% loss corresponds to 20% of loans defaulting.

### Boundary Conditions & Failure Modes

**1. Mixing up default rate and loss.** $A$ and $D$ are compared with pool **loss**. Recovery sits between the two. Lower recovery raises the water even if the number of defaults is unchanged.

**2. Forgetting that losses accumulate.** Compare the sill with total losses to date, not with this year's losses alone.

**3. Treating "zero in the listed states" as zero risk.** The states are assumptions. If 80 of the original 100 loans default, pool loss is 40% and the 30–100% senior slice loses $10/70 \approx 14\%$. A top letter mainly says losses are expected to be rare or small. It does not set a limit on how large they can be.

**4. Treating "no loss yet" as "holder is safe."** Suppose a firm buys the $70m senior slice with $1.4m of its own money and $68.6m of overnight repo (a 2% haircut).

- The price falls just 1%, to $69.3m. Equity drops to $0.7m, although no loan loss has reached the slice.
- The lender raises the haircut to 10% and will now lend only $62.37m.
- The firm must find $6.23m at once. If it cannot, it must sell.
- If the forced sale fetches less than 98% of the original $70m, the proceeds cannot repay $68.6m. The firm is **insolvent**.

In a panic, a funding problem can create the solvency problem. A downgrade can add pressure if some holders are required to sell.

**5. Using the skeleton as the full contract.** Real deals can include spare interest income that absorbs some losses, fees, and rules that change who gets paid as conditions worsen. Read those before applying the simple waterfall.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem  
> A $500m pool has 500 loans of $1m each, with loss given default of 40%. The tranches are junior 0–4%, middle 4–14% and senior 14–100%.
>
| State | Probability | Default rate |
| --- | --- | --- |
| Calm | 85% | 4% |
| Stress | 12% | 20% |
| Severe | 3% | 50% |
>
> (a) Find each tranche's fractional loss in each state.  
> (b) Find each tranche's expected dollar loss and check the total.  
> (c) What is the lowest senior attachment point that keeps its chance of any loss at or below 1%?

> [!check]- Answer & Why  
> **(a)** Pool loss = default rate × 40%, giving 1.6%, 8% and 20%.
>
| Tranche | Calm | Stress | Severe |
| --- | --- | --- | --- |
| Junior ($20m) | 40% | 100% | 100% |
| Middle ($50m) | 0% | 40% | 100% |
| Senior ($430m) | 0% | 0% | 6/86 ≈ 7.0% |
>
> **(b)**
>
> - Junior: $0.85(8)+0.12(20)+0.03(20)=\$9.8\text{m}$
> - Middle: $0.12(20)+0.03(50)=\$3.9\text{m}$
> - Senior: $0.03(30)=\$0.9\text{m}$
> - Total: **$14.6m**, which matches the pool: $500 \times (0.85\times1.6\%+0.12\times8\%+0.03\times20\%) = 500 \times 2.92\%$.
>
> **(c) 20%.** The severe state has probability 3%, above the 1% limit, so the senior slice must not lose in it. The sill must be at least the severe pool loss. The senior slice then shrinks from $430m to $400m: more safety means less of the pool qualifies.

> [!question] Transfer: a bank as a tower  
> A bank has $100bn of loans, funded by $86bn of deposits, $6bn of junior bonds (repaid only after depositors) and $8bn of equity. Loan losses reach $11bn.
>
> (a) Who loses what?  
> (b) Depositors have lost nothing. Why might uninsured depositors still run, and how could that change the answer?

> [!check]- Answer & Why  
> **(a)** The order is equity 0–8%, junior bonds 8–14%, deposits 14–100%. Equity loses all $8bn. Junior bonds lose $3bn, or 50%. Deposits lose nothing.
>
> **(b)** Only $3bn of cushion is left in front of them. If they fear further losses, leaving early is sensible. A run can force the bank to sell loans below their previous value. If those sales add more than $3bn of losses, the water reaches the deposits. The waterfall tells you **who takes a given loss**; it does not fix **how large the loss will be**, especially during forced selling.

### Retention Anchors

**Decision triggers**

- You see "first loss", "senior", "subordinated" or "ranks behind": draw the tower.
- You are given defaults: convert to pool loss **before** looking at tranches.
- You want a safer slice: raise its attachment point, and accept a smaller slice.

**Invariants**

- Tranche dollar losses add up to the pool loss in every state, and so in expectation (in this simplified structure).
- A tranche loses nothing at or below $A$ and everything at or above $D$.

**Error traps**

- "Every tranche loses the pool percentage." Losses go in order, not in proportion.
- "Slicing destroyed the risk." It reassigned the risk.
- "AAA means it cannot lose much." A rating is not a limit on loss.
- "No credit loss means no danger." Price falls and short-term funding can sink a holder first.

**Next:** ch05.it08 looks more closely at why a AAA slice can behave very differently from what its letter suggests.

## Why AAA Can Hide a Cliff

## Why AAA Can Hide a Cliff

### Advance Organizer

**Where you are.** A lender can pool many loans and slice the losses so that the top slice looks extremely safe. This unit asks what that safety depends on.

**Two refreshers.**

- A **rating** is a letter ranking credit risk (chance of default or expected loss, depending on the agency). It does not measure price swings or ease of selling.
- **Tranching** cuts a pool's losses into ordered slices, so a senior slice loses nothing until the slices below it are used up.

**The problem.** Two securities can carry the same letter and fail in very different ways. One loses money here and there, in good years and bad. The other loses nothing for years, then a great deal, just when banks, lenders and markets are already in trouble.

This happened at scale. The US Financial Crisis Inquiry Commission reported that 83% of the mortgage securities Moody's rated triple-A in 2006 were later downgraded. A downgrade is not the same as a cash loss, but it showed that the top letter had rested on assumptions that did not hold.

**Three words used below.**

- A **state** is a kind of year, here either *calm* or *crisis*.
- **Pool loss** is the share of all money lent that is lost.
- A **model** is the set of assumptions used to calculate the risk.

> [!question] Entry Prediction  
> A pool holds 100 loans of $1 million each. Each has a 10% chance of default in a year, and half the money is lost on each default. A senior slice loses only if the pool loses **more than 15%**, which takes more than 30 defaults.
>
> First the model assumes defaults are unrelated. Then you learn they share a common cause: a crisis in 1 year out of 20. Each loan's *average* chance of default is still 10%.
>
> Predict: (a) does the average pool loss change? (b) Does the chance that the senior slice is hit stay about the same, double, or grow far more?

> [!check]- Answer & Why  
> (a) No. It is 10% × 50% = 5% both times.
>
> (b) It grows far more: from about 6 in 1,000,000,000 to about 5 in 100, roughly 8 million times larger. The average did not move. What changed is whether bad luck arrives **one loan at a time** or **all together**.

---

### Intuition to Formalism

#### Step 1: Concrete scene

Picture the 100 loans as 100 local shops.

- **Unrelated troubles:** one owner falls ill, another has a fire. About 10 fail each year. Thirty-one failing at once would be an extraordinary run of bad luck.
- **Shared cause:** all the shops depend on one large factory. In most years slightly fewer than 10 fail. In the year the factory closes, nearly half fail.

The shops, the loans and the slicing are the same. Only the way failures travel together is different.

#### Step 2: Worked example, changing only the correlation assumption

We keep fixed the average default chance (10%), the loss per default (50%) and the slices.

**(1) Set up the two states.** Crisis years are 5% of years. Let calm-year default chance be 8% and crisis-year chance be 48%. Check the average:

$$
0.95 \times 8\% + 0.05 \times 48\% = 7.6\% + 2.4\% = 10\%
$$

*Why check?* If the average moved, we could not say that correlation caused the difference.

**(2) Find the pool loss in each state.** For hand calculation, use the average number of defaults in each state.

| State | Defaults out of 100 | Pool loss |
| --- | --- | --- |
| Unrelated model, any typical year | 10 | 5% |
| Shared-cause model, calm | 8 | 4% |
| Shared-cause model, crisis | 48 | 24% |

*Why split by state?* The shared cause moves every loan's chance at once, so each state has its own pool loss.

**(3) Run the loss down the waterfall.**

| Slice (share of pool) | Calm: 4% loss | Crisis: 24% loss |
| --- | --- | --- |
| Junior, 0–5% | 4 of 5 lost | 5 of 5 lost |
| Mezzanine (middle), 5–15% | 0 | 10 of 10 lost |
| **Senior, 15–25%** (rated AAA) | **0** | **9 of 10 lost (90%)** |
| Top, 25–100% | 0 | 0 |

*Why in this order?* Each slice takes losses only after everything beneath it is gone.

**(4) Average over the states.** The senior slice's expected loss is $0.95 \times 0 + 0.05 \times 9 = 0.45$ million on 10 million, or **4.5%** a year. Under the unrelated model it was almost zero.

**(5) Count how often it is hit.** Counting the year-to-year scatter in defaults (calculated for you):

| Model | Chance the senior slice loses anything |
| --- | --- |
| Unrelated defaults | about 0.0000006% |
| Shared cause | about 5% (nearly every crisis year) |

The rating was built on the first row. The investor lives in the second.

#### Step 3: Picture the cliff

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 380" role="img" aria-label="Tranche loss against pool loss: a thin senior slice rises steeply after 15 percent, a wide one rises gently">  
<title>Cliff loss: same starting point, different thickness (svg_diagram)</title>  
<rect width="640" height="380" fill="`#ffffff`" />  
<text x="320" y="20" text-anchor="middle" font-size="14" font-weight="bold" fill="`#111111`">Cliff loss: same starting point, different thickness (svg_diagram)</text>  
<line x1="70" y1="320" x2="600" y2="320" stroke="`#333333`" stroke-width="1.5" />  
<line x1="70" y1="320" x2="70" y2="40" stroke="`#333333`" stroke-width="1.5" />  
<line x1="140.7" y1="320" x2="140.7" y2="40" stroke="`#2a7f62`" stroke-dasharray="4 4" />  
<line x1="335" y1="320" x2="335" y2="40" stroke="`#777777`" stroke-dasharray="4 4" />  
<line x1="494" y1="320" x2="494" y2="40" stroke="`#b33a3a`" stroke-dasharray="4 4" />  
<polyline points="70,320 335,320 511.7,40 600,40" fill="none" stroke="`#b33a3a`" stroke-width="3" />  
<polyline points="70,320 335,320 600,270.6" fill="none" stroke="`#1f5fa8`" stroke-width="3" />  
<circle cx="494" cy="68" r="5" fill="`#b33a3a`" />  
<circle cx="494" cy="290.4" r="5" fill="`#1f5fa8`" />  
<text x="145" y="55" font-size="12" fill="`#2a7f62`">calm: 4%</text>  
<text x="330" y="55" font-size="12" text-anchor="end" fill="`#555555`">losses start: 15%</text>  
<text x="488" y="72" font-size="12" text-anchor="end" fill="`#b33a3a`">thin slice 15–25%: 90% lost</text>  
<text x="488" y="280" font-size="12" text-anchor="end" fill="`#1f5fa8`">wide slice 15–100%: 11% lost</text>  
<text x="499" y="313" font-size="12" fill="`#b33a3a`">crisis: 24%</text>  
<text x="70" y="338" font-size="12" text-anchor="middle" fill="`#111111`">0</text>  
<text x="335" y="338" font-size="12" text-anchor="middle" fill="`#111111`">15</text>  
<text x="600" y="338" font-size="12" text-anchor="middle" fill="`#111111`">30</text>  
<text x="335" y="362" font-size="13" text-anchor="middle" fill="`#111111`">Pool loss (%)</text>  
<text x="62" y="324" font-size="12" text-anchor="end" fill="`#111111`">0</text>  
<text x="62" y="184" font-size="12" text-anchor="end" fill="`#111111`">50</text>  
<text x="62" y="44" font-size="12" text-anchor="end" fill="`#111111`">100</text>  
<text x="20" y="180" font-size="13" text-anchor="middle" transform="rotate(-90 20 180)" fill="`#111111`">Share of slice lost (%)</text>  
</svg>

The flat line is why the slice looks safe. The steep line is why it is not.

#### Step 4: The abstract rule

Let $L$ be the pool loss, $A$ the **attachment point** (where the slice starts losing) and $D$ the **detachment point** (where it is used up). The share of the slice lost is

$$
\frac{L - A}{D - A}
$$

read as 0 if the result is below 0, and as 1 if it is above 1.

Three named ideas follow.

- **Cliff loss:** a slice loses nothing up to $A$, then loses very quickly. In a slice 10 points thick, each extra 1 point of pool loss destroys 10% of the slice.
- **Correlation-assumption risk:** the danger that you have assumed the wrong degree of "failing together". Each loan's default chance can be right while the slice's risk is badly wrong.
- **Crisis-state loss concentration:** how much of a security's expected loss falls in crisis years. For our senior slice it is **100%**.

#### Faded example: your turn

> [!question] Complete the missing steps  
> Same pool and slices. Now a crisis occurs in **10%** of years, and the calm default chance is **6%**. The average stays 10%.
>
> 1. Solve for the crisis default chance $k$: $0.90 \times 6\% + 0.10 \times k = 10\%$
> 2. Find the pool loss in each state.
> 3. Find the share of the 15–25% slice lost in each state.
> 4. Find its expected loss.

> [!check]- Answer & Why
>
> 1. $5.4\% + 0.10k = 10\%$, so $k = 46\%$. Fewer failures in calm years must be balanced by more in crisis years.
> 2. Calm: $6\% \times 50\% = 3\%$. Crisis: $46\% \times 50\% = 23\%$.
> 3. Calm: 0, since 3% is below 15%. Crisis: $(23-15)/10 = 80\%$.
> 4. $0.90 \times 0 + 0.10 \times 80\% = 8\%$.
>
> All of that expected loss sits in crisis years.

---

### First-Principles Mechanism & Misconceptions

#### Why it happens

1. **Unrelated failures offset each other.** Bad luck at one shop is matched by good luck at another, so the total stays near its average. A slice far above that average is rarely reached.
2. **A shared cause removes the offsetting.** Adding more loans does not help if the same factory sits behind all of them.
3. **A thin slice turns a jump in pool loss into a much bigger jump in slice loss.**
4. **The timing compounds it.** The event that breaks the slice also weakens its owners and their lenders.

```mermaid
flowchart TD
    S["Shared shock: crisis state"] --> P["Many defaults together"]
    P --> A["Pool loss passes attachment point"]
    A --> T["Senior slice loses heavily"]
    T --> E["Leveraged holder's equity shrinks"]
    S --> F["Lenders turn cautious everywhere"]
    E --> H["Higher haircuts and withdrawn funding"]
    F --> H
    H --> V["Forced sales push prices down"]
    V --> E
```

#### How much the assumption matters

Average pool loss is 5% in every row. Crisis years remain 5% of years.

| Assumed crisis default chance | Calm default chance | Crisis pool loss | Senior slice lost in a crisis |
| --- | --- | --- | --- |
| 10% (no shared cause) | 10% | 5% | 0% |
| 29% | 9% | 14.5% | 0% |
| 38.5% | 8.5% | 19.25% | 42.5% |
| 48% | 8% | 24% | 90% |

These figures use state averages. With scatter, some crisis years in the 29% row would still cross 15%.

**Boundaries.**

- If the shared shock is too mild to push losses near $A$, the senior slice stays safe.
- Stronger correlation does not hurt every slice. It moves expected loss **up** the stack: the junior slice can gain, because there are more quiet years, while the senior slice suffers.
- Two states are a teaching device. Real economies have many shades between calm and crisis.

#### Misconception 1: "AAA means low tail risk"

> [!question] Predict  
> A security is rated AAA using a careful estimate of every loan's default chance. Can you conclude that a severe loss is remote?

> [!check]- Answer & Why (Refute → Repair)  
> **No.** In the worked example, the 10% average was correct in both models, yet the chance of hitting the slice moved from nearly zero to about 5%.
>
> **Repair:** ask what the rating assumed about loans failing together, how thick the slice is, and how large a shared shock reaches $A$.

#### Misconception 2: "Illiquidity and insolvency are separate problems"

> [!question] Predict  
> A bank holds $100m of the senior slice and $4m cash. It owes $98m in overnight repo (borrowing against the slice as collateral), so equity is $6m.
>
> Bad news arrives. The slice's price falls to 96, and the haircut rises from 2% to 10%. Equity is still $2m. Is this only a cash problem?

> [!check]- Answer & Why (Refute → Repair)  
> **No.** The bank can now borrow $96 \times 0.90 = 86.4$ million, so it must repay $98 - 86.4 = 11.6$ million. It has 4, leaving it **7.6 short**.
>
> It must sell. If forced selling pushes the price to 90, assets are $90 + 4 = 94$ against debt of 98. Equity is **−$4m**: insolvent.
>
> **Repair:** fear about solvency raised the haircut, the haircut forced the sale, and the sale created the insolvency. In a panic, each feeds the other.

#### Misconception 3: "A hedge removes the risk"

> [!question] Predict  
> The same bank also holds an offsetting position, sized using the unrelated-defaults model. Is it protected?

> [!check]- Answer & Why (Refute → Repair)  
> **No.** That model says loss is nearly impossible, so it calls for almost no offset. A hedge sized from a model inherits the model's assumption. Even a larger offsetting position can demand cash through margin calls before its gains arrive.
>
> **Repair:** test the hedge in the crisis state, for both size and timing of cash.

---

### Contrasting Cases

#### Case A: same default chance, same loss, different timing

**Bond X** has a 5% yearly chance of losing 90%, unrelated to the economy. **Slice Y** loses 90% in crisis years, which are 5% of years. Count 2,000 years:

|  | Bond X | Slice Y |
| --- | --- | --- |
| Loss years in 1,900 calm years | 95 | 0 |
| Loss years in 100 crisis years | 5 | 100 |
| Total loss years | 100 | 100 |
| Expected loss | 4.5% | 4.5% |
| **Expected loss in a crisis year** | **4.5%** | **90%** |
| Share of expected loss from crisis years | 5% | 100% |

A measure built only on default chance or expected loss gives these two the same score. Their behaviour in a crisis is completely different. This refutes the idea that equally rated securities behave alike.

#### Case B: same starting point, different thickness

At a 24% pool loss, the 15–25% slice loses 90%. A 15–100% slice loses $9/85 \approx 10.6\%$. Both are hit equally often, but the damage differs greatly. The wide slice is still not harmless: 10.6% can wipe out a highly leveraged owner.

#### Non-example: a rate shock

In 2023, Silicon Valley Bank held large amounts of high-grade securities whose market values fell as interest rates rose. Uninsured depositors then ran.

|  | Correlation cliff | Rate shock on high-grade bonds |
| --- | --- | --- |
| What causes the loss | Defaults arriving together | Higher discount rates |
| Shape | Flat, then steep | Gradual, set mainly by duration |
| Do borrowers need to default? | Yes | No |
| Shared danger | Leverage or runnable funding | Leverage or runnable funding |

The bank case is **not** a cliff loss, although it also shows that high credit quality does not make a holder safe.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain how a pool's average loss can stay the same while its senior slice goes from nearly untouchable to badly damaged.

> [!check]- Answer & Why  
> A shared cause makes defaults cluster: fewer in calm years, many more in crisis years. The two changes balance in the average. The senior slice depends on how far losses can reach in a bad year, not on the average, so clustering carries losses past its attachment point.

> [!question] 2. Discrimination  
> Which is a correlation-driven cliff?  
> (i) A single company's AAA bond loses value after a fraud found only at that company.  
> (ii) A government bond's price falls after rates jump.  
> (iii) A top slice of a pool of property loans is untouched for years, then loses most of its value when property prices fall nationwide.

> [!check]- Answer & Why  
> **(iii).** It has all the ingredients: many loans, a shared cause, an attachment point and a steep loss beyond it. (i) is a problem specific to one borrower. (ii) is interest-rate sensitivity and needs no default.

> [!question] 3. Novel transfer  
> A pool of vehicle loans loses 60% on each default. In a crisis, 40% of loans default. An insurer holds $50m of the 18–28\% slice, rated AAA, and has $8m of equity.
>
> What happens in the crisis? Would $50m of an 18–100% slice give the same result? Name one route by which trouble could spread.

> [!check]- Answer & Why  
> Pool loss is $40\% \times 60\% = 24\%$.
>
> **Thin slice:** $(24-18)/10 = 60\%$ lost, or $30m. Equity is $8 - 30 = -22$ million, so the insurer is insolvent.
>
> **Wide slice:** $6/82 \approx 7.3\%$ lost, or about $3.7m. About $4.3m of equity remains, so it survives these losses, though much weakened.
>
> **Spread:** forced sales lower the price of similar slices, which cuts other holders' equity and raises their haircuts. Lenders to the insurer could also take losses.

> [!question] 4. Spiral link  
> Two securities have the same rating. Using *independent vs common-cause defaults* and *what ratings measure*, name what may differ and two questions you would ask.

> [!check]- Answer & Why  
> Their losses may differ in **when** they arrive and **how large** they are in a crisis. Common-cause defaults thicken the chance of extreme outcomes, and a single letter does not report which states produce the loss.
>
> Good questions: "What shared shock would cause losses?" and "How much would be lost in that state, and could the holder fund itself through it?"

**Next:** *Map the Exposure Before the Hedge* starts from the habit used here: identify what can lose money, in which state and when, before choosing anything to offset it.

---

### Retention Anchors

**Primitives**

- **Cliff loss:** nothing until the attachment point, then rapid loss.
- **Correlation-assumption risk:** right loan-level estimates, wrong view of failing together.
- **Crisis-state loss concentration:** expected loss packed into bad years.

**Causal edges**

- Shared shock → defaults cluster → pool loss passes $A$ → senior loss.
- Thinner slice → steeper cliff.
- Crisis loss + leverage + short-term funding → haircuts and forced sales → insolvency and contagion.

**Refuted**

- "AAA means low tail risk." It depends on the assumptions behind the letters.
- "Equal ratings behave alike in a crisis." Timing and severity can differ sharply.
- "Illiquidity is separate from insolvency." In a panic, each can cause the other.
- "A hedge removes the risk." It can be wrongly sized or need cash at the wrong time.

## Chapter 5 Synthesis: Credit Spreads, Ratings and Tail Risk

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    CALM["Calm period"] --> LOOSE["Competition: tight spreads, weak covenants"]
    LOOSE --> FRAG["More debt, short funding, refinancing wall"]

    SHOCK["Common shock"] --> RISK["PD and LGD rise for many borrowers"]
    RISK --> CLUSTER["Defaults cluster"]
    RISK --> SPREAD["Spreads widen: expected loss plus premiums"]

    CLUSTER --> POOL["Pool loss: EAD × LGD on each default"]
    POOL --> TOWER["Junior loses first, then senior past its attachment point"]

    RISK --> DOWN["Rating downgrades"]
    TOWER --> DOWN
    SPREAD --> PRICE["Prices fall"]
    TOWER --> EQUITY["Equity shrinks"]
    PRICE --> EQUITY

    DOWN --> FORCED["Forced sales"]
    EQUITY --> FORCED
    FRAG --> FORCED
    FORCED -->|"feedback loop"| PRICE

    FRAG --> CRUNCH["Credit crunch: refinancing fails"]
    EQUITY --> CRUNCH
    CRUNCH -->|"more borrowers fail"| RISK
```

**How to read it:** default arithmetic tells you the size of a loss. A common cause tells you when losses arrive together. Leverage and funding tell you whether the holder survives them.

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when asking | Use the second when asking | Failure if you swap them |
| --- | --- | --- | --- |
| **Expected loss** vs **loss if default** | "What is the average cost?" | "How big is the hit if it happens?" | A small average hides a loss that can wipe out equity |
| **Breakeven spread** vs **observed spread** | "What pay just covers average default loss?" | "What is the market paying now?" | You treat the whole spread as expected loss |
| **Rate move** vs **spread move** | "Did the safe yield change?" | "Did the extra yield for this borrower change?" | A rate hedge is mistaken for a credit hedge |
| **Price loss** vs **default loss** | "What is the bond worth today?" | "Which promised payments will be missed?" | "All payments made" is read as "no loss" |
| **Rating** vs **spread** | "How does default risk rank?" | "What price is put on the risk?" | A letter grade is treated as a price or a loss limit |
| **Downgrade** vs **default** | "Has the assessment changed?" | "Has the borrower failed to meet its obligation?" | You miss forced selling, or call a solvent borrower defaulted |
| **Independent** vs **common-cause defaults** | "Do borrowers fail for separate reasons?" | "Can one event hit many at once?" | Counting loans is mistaken for diversification |
| **Illiquidity** vs **insolvency** | "Can the cash be raised in time?" | "Are assets worth less than debts?" | You miss how forced sales turn the first into the second |
| **Attachment point** vs **tranche thickness** | "How much pool loss comes before this slice is hit?" | "Once hit, how fast is the slice used up?" | A protected slice is assumed to lose slowly |

### Interleaved Practice Set

> [!question] 1. Same average, different danger  
> A lender with $5m of equity will lend $10m to **one** of two borrowers for one year.
>
|  | PD | Recovery | Spread offered |
| --- | --- | --- | --- |
| X | 1% | 20% | 1.5% |
| Y | 4% | 80% | 2.5% |
>
> (a) Find the expected loss and breakeven spread for each. (b) Which default could wipe out the lender? (c) Does Y's extra spread have to come from expected loss?

> [!check]- Answer & Why  
> **(a)**
>
> - X: loss if default = 10m × 80% = $8m. EL = 1\% × 8m = **$80,000**. Breakeven ≈ **0.8%**.
> - Y: loss if default = 10m × 20% = $2m. EL = 4\% × 2m = **$80,000**. Breakeven ≈ **0.8%**.
>
> **(b)** X. An $8m loss exceeds $5m of equity. Y's $2m loss does not.
>
> **(c)** No. Expected loss is the same. The spread above breakeven is 0.7% for X and 1.7% for Y. Possible reasons are that Y tends to fail in bad times (risk premium) or is harder to sell (liquidity premium). The data given cannot split the two.
>
> **Why it matters:** the higher spread does not make Y the more dangerous loan *for this lender*.

> [!question] 2. The hedge that "worked"  
> A fund owns $200m of plain corporate bonds, funded by $180m of overnight borrowing and $20m of equity. Rate duration and spread duration are both 5. Government yields **fall** 1 percentage point and spreads **widen** 3 points. Every coupon is paid.
>
> (a) What happens to equity with no hedge? (b) What if the fund had fully hedged rate risk by shorting government bonds?

> [!check]- Answer & Why  
> Use the first-order estimate: price change ≈ −(rate duration × rate change) − (spread duration × spread change).
>
> - Rate leg: −5 × (−1%) = +5%, or **+$10m**.
> - Spread leg: −5 × 3% = −15%, or **−$30m**.
>
> **(a)** Net loss is $20m. Equity falls from $20m to **zero**.
>
> **(b)** The hedge loses $10m as government yields fall, cancelling the rate gain. The fund is left with the −$30m spread loss, so equity is **−$10m**.
>
> **Why:** the hedge did its job on rates and did nothing for spreads. Overnight lenders can also demand cash at once, forcing sales before prices have any chance to recover.

> [!question] 3. One average, two worlds  
> A pool holds 100 loans of $1m each, with 40% recovery. The tranches are junior 0–5%, middle 5–12% and senior 12–100%. In a normal year (95% chance), 4 loans default. In a recession (5% chance), 30 default.
>
> (a) Find the senior loss in each state and its expected loss. (b) Suppose instead that exactly the long-run average number of loans defaulted every year. What would the senior slice lose?

> [!check]- Answer & Why  
> Each default loses $0.6m.
>
> **(a)**
>
> - Normal: pool loss = 4 × 0.6 = $2.4m (2.4%). This is below 12%, so the senior loses **nothing**.
> - Recession: pool loss = 30 × 0.6 = $18m (18\%). The senior absorbs 18 − 12 = **$6m**, about **6.8%** of its $88m.
> - Expected senior loss = 5% × 6.8% ≈ **0.34%**.
>
> **(b)** Average defaults = 0.95 × 4 + 0.05 × 30 = 5.3 loans. Pool loss = 3.18%, so the senior loses **nothing, ever**.
>
> **Why:** the average pool loss is 3.18% in both worlds. Only the bunching differs. Senior risk lives in the bad state, and a small expected loss can hide a much larger loss that arrives in a recession.

> [!question] 4. Profitable, then stuck  
> A firm owes $400m, all due in 12 months. It borrowed when the safe yield was 4\% and its spread was 2\%. It earns $30m a year before interest, holds $20m of cash and has no protective covenants. A downturn follows: its rating falls from BBB− to BB+, and lenders now ask a 7% spread. The safe yield is unchanged.
>
> (a) Has it defaulted? (b) Can profits cover interest after refinancing? (c) Why might its bond price fall sharply now?

> [!check]- Answer & Why  
> **(a)** No. A downgrade is not a default.
>
> **(b)** Old interest = 6% × 400 = $24m, which profits cover. New interest = 11\% × 400 = **$44m**, leaving a **$14m** yearly shortfall. That assumes anyone will lend at all. The $20m of cash cannot repay $400m.
>
> **(c)** The firm has crossed from investment grade to high yield. Some holders may have rules that make them sell. Buyers also want more pay for default, risk and illiquidity.
>
> **Why it matters:** calm conditions let the debt build up without early warning. The refinancing date turns a price change into a possible default. Covenants might have forced action sooner, though they would not have created cash.

### Novel Transfer Challenge

> [!question] The solar panel notes  
> A pool holds 2,000 home solar loans of $10,000 each ($20m in total), spread across many regions. One company, SunCo, installs and repairs every system.
>
> - **Normal year:** 2% of households default and recovery is 50%.
> - **The notes:** a junior slice takes the first 8% of pool loss. A AAA-rated senior slice takes the rest.
> - **A holder:** a fund owns $10m of the senior notes, funded with $9m of one-week borrowing and $1m of equity.
>
> SunCo then fails. Broken systems go unrepaired, 20% of households stop paying, and recovery drops to 20%. The senior notes now trade at 88 cents per dollar of face value. The fund bought at 100.
>
> 1. Why did 2,000 borrowers in many regions not give protection?
> 2. Compare senior credit losses in the normal year and after SunCo fails. Treat all losses as falling in one period.
> 3. Is the fund in trouble on credit losses alone? At market price?
> 4. Name two changes that would have helped, and what each would not fix.

> [!check]- Answer & Why  
> **1. Hidden common cause.** Geography differed, but every loan depended on SunCo. Its failure raised PD **and** LGD together, as repossessed or broken panels became worth less.
>
> **2. Losses through the tower**
>
|  | Normal year | SunCo fails |
| --- | --- | --- |
| Pool loss rate | 2% × 50% = 1% | 20% × 80% = 16% |
| Pool loss | $0.2m | $3.2m |
| Junior loss (of $1.6m) | $0.2m | $1.6m |
| Senior loss (of $18.4m) | 0 | $1.6m, about 8.7% |
>
> **3.** The fund's share of credit loss is about 8.7% × $10m = **$0.87m**, leaving only about $0.13m of equity. At 88 cents, the market loss is **$1.2m**, so equity is **−$0.2m**. The notes are worth $8.8m against $9m of debt. If lenders refuse to renew within the week, the fund must find cash or sell, which may push the price lower still.
>
> **4. Possible changes**
>
| Change | What it helps | What it does not fix |
| --- | --- | --- |
| A backup repair company arranged in advance | Weakens the link from SunCo's failure to missed payments | Other common shocks, or a backup that cannot cope |
| A higher attachment point, such as 16% | Absorbs this credit stress | Worse stresses or market price falls |
| More equity | Absorbs bigger price losses | The loans still share a cause |
| Longer-term funding | Reduces pressure to sell this week | The credit losses themselves |
>
> **The chapter in one line:** find the common cause, turn it into pool loss, pass it through the tranches, then check whether the holder's equity and funding can take it.


# Hedging: Moving Risk, Not Deleting It

## Map the Exposure Before the Hedge

## Map the Exposure Before the Hedge

### Advance Organizer

**A bank that bet without trading a bet.** [Confirmed] Silicon Valley Bank, a US bank, failed in March 2023. It held a very large amount of long-maturity bonds, many backed by the US government or its agencies, and in 2022 it removed much of its protection against rising interest rates. Rates rose, the bonds lost market value, and uninsured depositors ran.

The danger did not need a **derivative** (a side contract whose cash payments are worked out from some price or rate). Owning long bonds funded by deposits that could leave was already a **market bet**: the result depended on where a rate went.

**Goal.** For a firm you have never seen, write how its profit changes with a price or rate, first without any offsetting contract and then with it.

**When to use this.** Use it before judging any hedge. You cannot say whether a contract reduces a risk until you have written down the risk.

**What you bring:**

- **Row rules (ch00.it02):** you write your own formula, substitute values, and lay the results out row by row.
- **The hedge that ran out of cash (ch01.it03):** an offsetting position can gain overall and still fail if its losses must be paid before the matching gains arrive.
- **One skeleton, three wrecks (ch01.it04):** exposure, leverage and a liquidity need can combine and spread trouble to others.

> [!question] Entry Prediction  
> A bakery will sell 10,000 loaves at $5 each. It needs 2,000 kg of flour, bought at the market price. Its other costs are $30,000. The owner says: "I trade no derivatives, so I am not betting on flour."
>
> Predict what happens to profit if flour goes from $6 to $9 per kg.

> [!check]- Answer & Why  
> Let $P$ be the flour price per kg.
>
> $$
> \text{profit} = 50{,}000 - 30{,}000 - 2{,}000P = 20{,}000 - 2{,}000P
> $$
>
> At $P = 6$, profit is $8,000. At $P = 9$, profit is $2,000. A 50% rise in flour cuts profit by 75%.
>
> The owner is wrong. The flour bill puts $P$ inside the profit rule, whether or not any contract was signed. The bakery gains when flour is cheap and loses when it is dear.

### Conceptual Why + Worked Example

#### Three names for what you just did

- **Natural exposure:** how much profit changes when the price or rate rises by one unit, from the ordinary business alone. For the bakery it is −$2,000 per $1 rise in flour.
- **Exposure profile:** profit at every level of the price or rate, written as a rule, a table or a graph. For the bakery it is $20{,}000 - 2{,}000P$.
- **Net position:** how much *total* profit changes per one-unit rise after adding every offsetting contract. With no contract, it equals the natural exposure.

The sign gives the direction. A positive number means the firm gains when $P$ rises. A negative number means it loses.

#### The procedure, and why each step is there

| Step | Do this | Why |
| --- | --- | --- |
| 1 | Name one price or rate and its unit | An exposure is always *to* something |
| 2 | Write the business profit as a row rule | This finds risk that exists without any contract |
| 3 | Read the natural exposure, with its sign | This is what there is to offset |
| 4 | Write the contract's cash from the firm's side | Money in is positive, money out is negative |
| 5 | Add the two rules and read the net position | The firm lives on the total |
| 6 | Test low, middle and high levels | This catches sign errors and shows what is given up |

#### Worked example: a coffee grower

A grower expects to harvest 20,000 kg of coffee and sell it at the market price. Costs are $50,000 whatever the price does. She also signs an agreement covering 15,000 kg: at harvest she receives the difference for each kg if the price is below $4, and pays the difference if it is above $4.

**Step 1.** $P$ is the coffee price in dollars per kg.

**Step 2.** Sales minus costs:

$$
\text{business} = 20{,}000P - 50{,}000
$$

**Step 3.** The natural exposure is **+$20,000 per $1 rise**. The grower is hurt by *falling* prices.

**Step 4.** The contract pays her when $P$ is below 4:

$$
\text{contract} = 15{,}000 \times (4 - P) = 60{,}000 - 15{,}000P
$$

Sign check: at $P = 6$ this gives −$30,000. She pays when the price is high, as the terms say.

**Step 5.** Add the two rules:

$$
\text{total} = (20{,}000P - 50{,}000) + (60{,}000 - 15{,}000P) = 5{,}000P + 10{,}000
$$

The net position is **+$5,000 per $1 rise**. The contract offsets 15,000 of 20,000, or 75% of the natural exposure. The other 25% remains.

```mermaid
flowchart LR
    P["Coffee price rises $1 per kg"] --> B["Crop sales: +$20,000<br/>natural exposure"]
    P --> C["Contract cash: -$15,000"]
    B --> N["Net position: +$5,000"]
    C --> N
```

**Step 6.** Test three prices.

| $P$ | Business | Contract | Total |
| --- | --- | --- | --- |
| $2 | −$10,000 | +$30,000 | $20,000 |
| $4 | $30,000 | $0 | $30,000 |
| $6 | $70,000 | −$30,000 | $40,000 |

The same three rows as a picture. A steeper line means a bigger bet on the price.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 380" role="img" aria-label="Coffee grower exposure profiles (svg_diagram): business alone rises steeply, contract falls, total rises gently" width="100%">  
 <title>Coffee grower exposure profiles (svg_diagram)</title>  
 <g stroke="currentColor" stroke-width="1" opacity="0.25">  
 <line x1="90" y1="30" x2="520" y2="30" />  
 <line x1="90" y1="130" x2="520" y2="130" />  
 <line x1="90" y1="330" x2="520" y2="330" />  
 </g>  
 <line x1="90" y1="230" x2="520" y2="230" stroke="currentColor" stroke-width="1.5" />  
 <line x1="90" y1="30" x2="90" y2="330" stroke="currentColor" stroke-width="1.5" />  
 <line x1="90" y1="255" x2="520" y2="55" stroke="currentColor" stroke-width="2.5" stroke-dasharray="10 6" fill="none" />  
 <line x1="90" y1="155" x2="520" y2="305" stroke="currentColor" stroke-width="2.5" stroke-dasharray="2 5" fill="none" />  
 <line x1="90" y1="180" x2="520" y2="130" stroke="currentColor" stroke-width="4.5" fill="none" />  
 <g fill="currentColor" font-family="sans-serif" font-size="13">  
 <text x="82" y="34" text-anchor="end">$80k</text>  
 <text x="82" y="134" text-anchor="end">$40k</text>  
 <text x="82" y="234" text-anchor="end">$0</text>  
 <text x="82" y="334" text-anchor="end">−$40k</text>  
 <text x="90" y="350" text-anchor="middle">$2</text>  
 <text x="305" y="350" text-anchor="middle">$4</text>  
 <text x="520" y="350" text-anchor="middle">$6</text>  
 <text x="305" y="372" text-anchor="middle">Coffee price per kg</text>  
 <text x="528" y="59">Business alone</text>  
 <text x="528" y="134">Total (net)</text>  
 <text x="528" y="309">Contract</text>  
 </g>  
</svg>

**Read the result.** At $6 the contract loses $30,000, yet total profit is at its highest of the three rows. Judge a contract together with the thing it offsets. Also notice the price paid for protection: she does better at $2 and worse at $6 than she would have without the contract.

### Faded Example

A delivery company owes $2,000,000. The loan must be renewed every year at whatever the one-year rate is then. Profit before interest is $180,000. Let $r$ be that rate in percent, so $r = 5$ means 5%.

It also has an agreement: at year end it receives $12,000 for every percentage point that $r$ is above 5, and pays $12,000 for every point below 5.

Steps 1 to 3 are done for you:

$$
\text{business} = 180{,}000 - 20{,}000r
$$

The natural exposure is −$20,000 per percentage point, which is −$200 per basis point.

> [!question] Fill in steps 4 to 6
>
> 1. contract = ______
> 2. total = ______
> 3. net position = ______ per percentage point
> 4. Total profit at $r = 3$ is ______ and at $r = 8$ is ______

> [!check]- Answer & Why
>
> 1. $\text{contract} = 12{,}000 \times (r - 5) = 12{,}000r - 60{,}000$. It is $(r - 5)$, not $(5 - r)$, because the company *receives* money when the rate is high.
> 2. $\text{total} = 180{,}000 - 20{,}000r + 12{,}000r - 60{,}000 = 120{,}000 - 8{,}000r$
> 3. **−$8,000.** The company still loses when rates rise, but by less: $-20{,}000 + 12{,}000 = -8{,}000$.
> 4. At $r = 3$: **$96,000** (business $120,000, contract −$24,000). At $r = 8$: **$56,000** (business $20,000, contract +$36,000).
>
> The contract narrows the range of profit between these two rates from $100,000 to $40,000. It does not remove it.

### Boundary Conditions & Failure Modes

#### The quantity is wrong

The grower's rule assumed 20,000 kg. If bad weather leaves 16,000 kg while costs and contract stay the same:

$$
\text{total} = 16{,}000P - 50{,}000 + 60{,}000 - 15{,}000P = 1{,}000P + 10{,}000
$$

The net position is now +$1,000, not +$5,000. Recalculate for each quantity you think is plausible. If quantity itself depends on price, write that link into the rule.

#### The business already offsets itself

Suppose the bakery can raise its bread price by $0.20 whenever flour rises $1, and still sell 10,000 loaves. Revenue rises $2,000 and the flour bill rises $2,000, so the natural exposure is zero. A flour contract added here would *create* a bet. Always do step 3 before step 4.

#### A zero net position is not zero risk

- **Other prices.** The rule covers only the variable you named. Wages, fuel and borrowing rates can still move.
- **Cash timing.** A contract may demand a margin call before the crop is sold. A table of year-end profit does not show whether the firm survives until year end.
- **Top ratings.** A AAA rating is an opinion about default. It does not remove rate exposure: a long AAA bond still falls in price when its yield rises. Nor does the label rule out a rare, severe default loss.
- **Runs.** If depositors or lenders leave, a forced sale turns a market-value loss into a real one. In a panic, "short of cash" and "short of assets" feed each other and cannot be judged separately.

#### The rule is not a straight line

The rules above change by the same amount for every one-unit step. Bond values do not, because of price–yield curvature. $\text{DV01} \times \text{basis points}$ is a small-change estimate. For a large shock, add the convexity correction or reprice the cash flows.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: the ferry operator  
> A ferry firm will sell 40,000 tickets at $30. It will burn 300,000 litres of fuel at market price $P$ per litre. Other costs are $750,000. An agreement pays it $200{,}000 \times (P - 1.00)$; a negative result means the firm pays.
>
> 1. Write the business rule and state the natural exposure.
> 2. Write the total rule and state the net position.
> 3. Find total profit at $P = 0.80$ and $P = 1.50$.
> 4. A director says: "At $0.80 the contract lost money, so signing it was a mistake." Respond.

> [!check]- Answer & Why
>
> 1. $\text{business} = 1{,}200{,}000 - 750{,}000 - 300{,}000P = 450{,}000 - 300{,}000P$. Natural exposure: **−$300,000 per $1**, or −$30,000 per $0.10.
> 2. $\text{total} = 450{,}000 - 300{,}000P + 200{,}000P - 200{,}000 = 250{,}000 - 100{,}000P$. Net position: **−$100,000 per $1**.
> 3. At $0.80: **$170,000** (business $210,000, contract −$40,000). At $1.50: **$100,000** (business $0, contract +$100,000).
> 4. The contract loss came with cheap fuel, which helped the business. Total profit is higher at $0.80 than at $1.50. The contract was there to reduce dependence on fuel, and it did. Whether that was worth giving up some gain is a choice to judge from what was known at signing, not from which way the price later went.

> [!question] Transfer: "We only own safe bonds"  
> A small bank paid $10,000,000 for 10-year AAA government bonds at a 4\% yield. They pay $400,000 of coupon a year, and their modified duration is about 8. The bank is funded by $9,000,000 of deposits and $1,000,000 of equity. The deposit rate $r$ (in percent) is reset every year, currently at 2. Ignore other costs and treat the deposits' value as unchanged.
>
> The chair says: "We trade no derivatives, so we have no market bet."
>
> 1. Write yearly income as a rule in $r$. State the natural exposure.
> 2. Estimate the change in bond value if bond yields rise by 200 basis points. Compare it with equity.
> 3. A one-year agreement would pay the bank $60,000 for each point $r$ is above 2, and charge it $60,000 for each point below. Find the net position of yearly income, and income at $r = 5$.
> 4. Does the agreement make the bank safe from a run?

> [!check]- Answer & Why
>
> 1. $\text{income} = 400{,}000 - 90{,}000r$. Natural exposure: **−$90,000 per point**. Income is $220,000 at $r = 2$ and −$50,000 at $r = 5$. The chair is wrong.
> 2. $\text{DV01} = 8 \times 10{,}000{,}000 \times 0.0001 = 8{,}000$. A 200 basis point rise gives about $8{,}000 \times 200 = $ **$1,600,000** of loss. Full repricing gives about $1,470,000, smaller because of curvature. Either figure exceeds the $1,000,000 of equity.
> 3. $\text{total} = 400{,}000 - 90{,}000r + 60{,}000(r - 2) = 280{,}000 - 30{,}000r$. Net position: **−$30,000 per point**. Income at $r = 5$ is **$130,000**.
> 4. **No.** The agreement protects part of one year's income. Nothing given here shows that it repairs the fall in bond value. After the 200 basis point rise, the bonds are worth less than the $9,000,000 owed to depositors. A bank can report positive income and still be insolvent at market value. If depositors run, it must sell at the lower prices.
>
> The transfer lesson: one firm can have two exposure profiles, one for **income** and one for **value**. Say which one you are measuring.

### Retention Anchors

**Decision triggers**

- "We don't trade derivatives": write the business profit rule and look for the price or rate inside it.
- "The hedge lost money": add the business result before judging.
- "We are hedged": ask which variable, what quantity, income or value, and when the cash is due.

**Invariants**

- Net position = natural exposure + the exposure of every offsetting contract, with signs.
- Cash into the firm is positive and cash out is negative.
- A net position belongs to one variable, one quantity and one time period.

**Error traps**

| Trap | Correction |
| --- | --- |
| Starting with the contract | Start with the business |
| Dropping the sign | Say who gains when the price rises |
| Treating planned quantity as certain | Recalculate at other quantities |
| Reading zero net position as no risk | Check other variables and cash timing |
| Reading AAA as no market risk | Rating and rate sensitivity are different questions |

## Forwards and Futures: Locking a Price

## Forwards and Futures: Locking a Price

### Advance Organizer

**Where you are.** Chapter 6 is about hedging, which moves risk from one party to another without making it disappear. You have mapped an exposure. Now you meet the first contracts that offset one.

**What you bring.**

- **The Hedge That Ran Out of Cash:** a hedge can gain value later and still sink you if it demands cash first.
- **Map the Exposure Before the Hedge:** before choosing a hedge, write down which price move hurts you, and on what quantity.
- **Debt Contracts: Who Owes Whom, and When:** a contract is read by asking who must hand over what, and on which date.

**The problem.** A bakery must buy flour in three months, and a price jump could wipe out its profit. It wants to know *today* what it will pay.

> [!question] Entry Prediction  
> The bakery agrees today to buy 1,000 sacks in three months at $20 each. When the date arrives, flour sells for $16.
>
> 1. Did the hedge fail?
> 2. Suppose the price dips and then recovers before that date. Could the bakery need cash along the way?
>
> Commit to both answers before reading on.

> [!check]- Answer & Why
>
> 1. **No.** It pays $20,000 in total, which is exactly what it set out to lock. It misses the cheaper price, and that is what it gave up in exchange for protection against a dearer one.
> 2. **It depends on the contract.** A plain forward asks for nothing until the date. A futures contract collects losses day by day.

### Concrete-to-Abstract Model

#### Case 1: the forward

A **forward contract** is a private agreement made today to trade a set quantity, at a set price, on a set later date. Both sides must go through with it. In the plain version used here, no money changes hands until that date.

Name three quantities:

- $K$ = the agreed price per unit ($20)
- $Q$ = the quantity (1,000 sacks)
- $S$ = the market price per unit on the delivery date (unknown today)

The buyer agreed to pay $K$ for something worth $S$, so:

$$
\text{buyer's gain} = (S - K)\times Q
$$

The seller's gain is the same amount with the opposite sign, $(K-S)\times Q$. A negative gain is a loss. The gain can be paid by handing over the goods at price $K$, or by paying the difference in cash. The economic result is the same.

Now add the gain to the bakery's real exposure, which is buying flour at the market price:

| Market price $S$ | Flour bought at market | Forward gain | **Net cost** |
| --- | --- | --- | --- |
| $16 | $16,000 | −$4,000 | **$20,000** |
| $20 | $20,000 | $0 | **$20,000** |
| $24 | $24,000 | +$4,000 | **$20,000** |

The algebra shows why the last column never moves:

$$
\text{net cost} = SQ - (S-K)Q = SQ - SQ + KQ = KQ
$$

The unknown price $S$ cancels out.

#### The shape: a straight line

A forward has a **linear payoff**: every $1 rise in market price changes the gain by the same amount, here +$1,000 for the buyer, whether the price starts at $16 or at $23. Plotted against price, the gain is a straight line. (This is straight against the *price* of the item. A bond's price plotted against its *yield* is still curved.)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 300" width="100%" role="img">  
<title>Linear exposure plus forward gain equals a flat result (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="300" fill="`#ffffff`" />  
<line x1="80" y1="30" x2="80" y2="250" stroke="`#444444`" stroke-width="1" />  
<line x1="80" y1="250" x2="480" y2="250" stroke="`#444444`" stroke-width="1" />  
<line x1="80" y1="240" x2="480" y2="40" stroke="`#1f5fbf`" stroke-width="3" />  
<line x1="80" y1="40" x2="480" y2="240" stroke="`#c2410c`" stroke-width="3" stroke-dasharray="9 6" />  
<line x1="80" y1="140" x2="480" y2="140" stroke="`#111111`" stroke-width="5" />  
<g font-family="sans-serif" font-size="14" fill="`#111111`">  
<text x="72" y="45" text-anchor="end">+4,000</text>  
<text x="72" y="145" text-anchor="end">0</text>  
<text x="72" y="245" text-anchor="end">−4,000</text>  
<text x="80" y="268" text-anchor="middle">16</text>  
<text x="280" y="268" text-anchor="middle">20</text>  
<text x="480" y="268" text-anchor="middle">24</text>  
<text x="280" y="290" text-anchor="middle">Market price per sack at delivery</text>  
<text x="490" y="45" fill="`#1f5fbf`">Forward gain</text>  
<text x="490" y="145">Combined: flat</text>  
<text x="490" y="245" fill="`#c2410c`">Unhedged effect</text>  
</g>  
</svg>

*Both sloped lines measure gain or loss in dollars compared with paying $20 a sack. They are mirror images, so they add to zero at every price.*

**Invariant:** *exposure + offsetting linear gain = locked result, on the quantity covered.*

#### Case 2: the same lock, using futures

A **futures contract** is the standardized cousin of a forward. It is traded on an exchange (an organized marketplace), and a **clearing house** (a middle organization that stands between buyers and sellers) handles the money.

Its key feature is **daily margining**: each day's gain or loss is paid in cash that day. For the buyer, the row rule is:

$$
\text{today's cash} = (\text{today's futures price} - \text{yesterday's}) \times Q
$$

Real exchanges also require an up-front deposit and set rules for when it must be topped up. We leave those out and assume every loss is paid the same day. A demand to pay is a margin call.

The bakery locks $20. Follow one price path over four days, with day 4 as the delivery date:

| Day | Price | Futures cash today | Running total | Forward cash today |
| --- | --- | --- | --- | --- |
| 0 | $20 | — | $0 | $0 |
| 1 | $18 | −$2,000 | −$2,000 | $0 |
| 2 | $17 | −$1,000 | **−$3,000** | $0 |
| 3 | $19 | +$2,000 | −$1,000 | $0 |
| 4 | $22 | +$3,000 | +$2,000 | +$2,000 |

Both contracts end at $(22-20)\times 1{,}000 = +2{,}000$, and both give a net cost of $22,000 − $2,000 = $20,000 (ignoring interest on the daily cash). The **journey** differs: the futures buyer needed $3,000 in hand by day 2.

```mermaid
flowchart TD
    A["Today: agree price K and quantity Q"] --> B{"When is the gain or loss paid?"}
    B -->|"Forward"| C["Nothing until the delivery date"]
    C --> D["One payment for the whole difference"]
    B -->|"Futures"| E["Cash moves after each daily price change"]
    E --> F{"Can the losing side pay today?"}
    F -->|"Yes, every day"| G["Daily payments add up to the same total"]
    F -->|"No"| H["Position closed early and the lock is lost"]
    D --> I["Gain plus real purchase gives the locked cost"]
    G --> I
```

### Worked -> Faded Practice + Misconception Repair

#### Worked example: the cash runs out

**Problem.** The bakery uses the futures path above but has only $2,500 of spare cash, and cannot borrow more.

| Step | Calculation | Why |
| --- | --- | --- |
| 1. Day 1 | Pays $2,000, leaving $500 | Losses are collected now, not at delivery |
| 2. Day 2 | Owes $1,000 but has $500 | The *running* loss of $3,000 exceeds the cash |
| 3. Close-out | Position ended at $17; total loss $3,000, with $500 still owed | A failed margin call ends the hedge |
| 4. Day 4 | Buys flour at market: $22,000 | Nothing offsets the price rise any more |
| 5. Total cost | $22,000 + $3,000 = **$25,000** | It took the loss and missed the later gain |

The result is worse than the locked $20,000 and worse than never hedging ($22,000). Test a futures hedge against the **lowest point of the running total**, as well as the final total.

This happened at large scale. In 1993 a US oil subsidiary of the German firm Metallgesellschaft had promised customers fuel at set prices for years ahead, and had bought futures and similar contracts as protection. Oil prices fell, cash demands arrived at once, while the benefit on the customer promises lay years away. The parent needed a rescue of about $1.9 billion. Economists still dispute how sound the hedge design was.

#### Faded example: your turn

A grower will sell 5,000 bushels (a standard measure of grain) and sells futures at $6.00. For a **seller**, today's cash is (yesterday's price − today's price) × 5,000.

> [!question] Complete the blanks
>
| Day | Price | Cash today | Running total |
| --- | --- | --- | --- |
| 0 | $6.00 | — | $0 |
| 1 | $6.40 | −$2,000 | −$2,000 |
| 2 | $7.00 | ____ | ____ |
| 3 (delivery) | $6.60 | ____ | ____ |
>
> Then find: the spare cash needed, the net sale revenue, and the cash a forward would have required on days 1 and 2.

> [!check]- Answer & Why
>
> - **Day 2:** (6.40 − 7.00) × 5,000 = −$3,000; running total −$5,000.
> - **Day 3:** (7.00 − 6.60) × 5,000 = +$2,000; running total −$3,000.
> - **Spare cash needed:** $5,000, the deepest point, not the final $3,000 loss.
> - **Net revenue:** 6.60 × 5,000 − 3,000 = $30,000, which equals 6.00 × 5,000. The lock holds.
> - **Forward:** $0 on days 1 and 2. Its whole −$3,000 is settled at delivery.

#### Misconception repair

**"A hedge that loses money has failed."** At $16, the bakery's forward loses $4,000 while its flour is $4,000 cheaper than $20. Judge the **combined** result against what you meant to lock. A loss on the hedge leg alone is the expected partner of a gain on the exposure.

**"Futures and forwards demand cash at the same times."** They can reach the same final total on very different schedules. The plain forward settles once; futures settle daily. Some real private contracts also write in cash demands before delivery, so read the terms.

**"Hedging removes all risk."** It offsets one price on the covered quantity, and leaves other things behind:

- **Lost upside:** the bakery no longer benefits from cheap flour.
- **Uncovered amount:** cover only 600 sacks and, at $24, the cost is 24,000 − (4 × 600) = $21,600.
- **Cash timing:** futures can require payment long before the offsetting benefit arrives.

**"A sound firm can ride out a margin call."** Assets worth more than liabilities do not pay today's bill. Even a top (AAA) rating is an opinion about default risk, not cash in hand, and does not rule out rare severe outcomes. If a firm must sell in a hurry at low prices to raise cash, those losses eat equity. A cash shortage can then turn into insolvency, especially in a panic when many firms sell together.

### Exit Check (Production & Transfer)

> [!question] A hedged bond holding  
> A fund owns 2,000 bonds and must sell them at the end of month 3. The price today is $98. To lock it, the fund sells futures at $98 on these same bonds. Ignore coupons and interest on cash.
>
| End of month | 0 | 1 | 2 | 3 (sale) |
| --- | --- | --- | --- | --- |
| Price per bond | $98 | $101 | $103 | $95 |
>
> For simplicity, treat each month's price change as one margin payment (real futures settle every trading day).
>
> 1. What happened to yields between month 0 and month 2?
> 2. How much spare cash does the hedge require, and what is the final net revenue if every call is met?
> 3. The fund has $7,000 and cannot borrow. What happens, and what does it end up with?
> 4. At month 2 a director says, "The hedge lost $10,000, so it failed." Reply.
> 5. Explain how many funds in this position could make the problem worse for each other.

> [!check]- Answer & Why
>
> 1. **Yields fell**, because bond prices rose and the two move in opposite directions.
> 2. Seller's cash is −$6,000, then −$4,000, then +$16,000. The running totals are −$6,000, −$10,000 and +$6,000, so it needs **$10,000**. Net revenue is 2,000 × 95 + 6,000 = **$196,000**, which equals 2,000 × 98.
> 3. It pays $6,000, has $1,000 left, and cannot meet the $4,000 call. The position closes at $103 with a total loss of $10,000. It later sells at $95 for $190,000, keeping **$180,000** after that loss. This is below both the locked $196,000 and the unhedged $190,000.
> 4. At month 2 the bonds were worth $10,000 more than at the start, matching the futures loss. The combined position was on target. The real weakness was that the bond gain was not yet cash, while the futures loss had to be paid.
> 5. Closing a sold futures position means buying futures back. Many forced buyers at once can push the price higher (price impact), which creates further margin calls and more close-outs. That is a loss spiral, and it spreads stress from one holder to others.
>
> **Why a forward differs:** a plain forward would have asked for no cash at months 1 or 2, so this close-out would not have occurred. The final price lock would be the same.

### Retention Anchors

**Core primitives**

- **Forward:** private agreement; price $K$, quantity $Q$, later date; settled at that date in the plain version.
- **Buyer's gain:** $(S-K)Q$. **Seller's gain:** $(K-S)Q$.
- **Linear payoff:** equal price steps give equal gain steps.
- **Futures daily margining:** each price change is paid in cash as it happens.

**Causal edges**

- Exposure + offsetting gain → the unknown price cancels → locked cost or revenue.
- Price moves against the futures position → margin call → cash need, even when the combined value is on target.
- Missed call → close-out → exposure returns → possible double loss.

**Boundary conditions**

- The lock covers only the hedged quantity.
- The examples assume the contract matches the item and the date exactly.
- "Same final total as a forward" ignores interest on daily cash and assumes every call is met.

**One line to keep:** *A hedge can fix the price and still leave you to find the cash.*

## Swaps and DV01 Matching

## Swaps and DV01 Matching

### Advance Organizer

During 2022, Silicon Valley Bank held a large stock of long-dated, fixed-rate bonds while interest rates climbed sharply. The bonds lost market value. The Federal Reserve's 2023 review found that the bank had also removed interest-rate hedges that would have offset some of that damage. In March 2023, uninsured depositors ran and the bank failed.

This unit covers the main tool for that kind of hedge and how to size it.

**Goal.** You will be able to:

1. Turn floating-rate debt into fixed-rate debt, or the reverse.
2. Size a swap so that its DV01 offsets a portfolio's DV01.
3. Test the hedge when different maturities move by different amounts.

**Refreshers**

- **Yield curve:** there is a separate interest rate for each maturity, and those rates can move by different amounts.
- **DV01:** the dollar change in value when a rate moves by one basis point (0.01 percentage points).
- **Forward:** an agreement today that locks a price for a later exchange.

**When this applies.** Use it when someone's payments or asset values depend on interest rates and they want to change that exposure without selling the asset or replacing the loan.

#### Two new terms: fixed and floating

- A **fixed rate** stays the same for the life of the contract. A 6% loan costs 6% every year.
- A **floating rate** resets at regular dates to follow a published short-term rate, called the **reference rate**. A loan at "reference rate + 2%" costs 5% when the reference rate is 3%, and 8% when it is 6%.

> [!question] Entry Prediction  
> A bank owns $50 million of bonds with a modified duration of 7. To protect itself, it signs a $50 million, 5-year contract that gains value when rates rise. The contract gains $450 per basis point for each $1 million of its size.
>
> All rates rise by 100 basis points. Sizes match, $50 million against $50 million. Is the bank protected?

> [!check]- Answer & Why  
> No. The bond DV01 is $50,000,000 × 7 × 0.0001 = $35,000. The contract's DV01 is 50 × $450 = $22,500.
>
> Over 100 basis points, the bonds lose about $3.5 million and the contract gains about $2.25 million. The bank still loses about $1.25 million.
>
> Equal size does not mean equal sensitivity. A dollar of these bonds reacts more to rates than a dollar of this contract.

---

### Conceptual Why + Worked Example

#### The swap: trading one kind of payment for another

An **interest-rate swap** is an agreement between two parties to exchange interest payments for a set number of years. One side pays a fixed rate. The other pays the floating reference rate. Both are calculated on an agreed dollar amount called the **notional**.

The notional is only a multiplier for working out interest. It is not lent or handed over. On each date, only the difference between the two payments changes hands.

For the side paying fixed, each payment date works like this:

$$
\text{net amount received} = \text{notional} \times (\text{floating rate} - \text{fixed rate}) \times \text{fraction of a year}
$$

A negative result means you pay. This is a linear payoff, like a forward. A swap behaves like a string of forwards on an interest rate, one for each date.

The two directions have names:

| Position | You pay | You receive | Value when rates rise |
| --- | --- | --- | --- |
| **Pay-fixed** | Fixed | Floating | Gains |
| **Receive-fixed** | Floating | Fixed | Loses, like owning a fixed-rate bond |

#### Worked Example 1: turning floating debt into fixed

Northpier Logistics owes $20 million for 5 years at reference rate + 2%. A rise in rates would squeeze its cash. It enters a swap with a dealer (a firm whose business is taking the other side of such contracts). Northpier pays 4% fixed and receives the reference rate.

Assume one payment a year and that the loan and swap use the same reference rate.

```mermaid
flowchart LR
    C["Northpier (borrower)"]
    L["Lender"]
    D["Swap dealer"]
    C -->|"Loan: reference rate + 2%"| L
    C -->|"Swap: 4% fixed"| D
    D -->|"Swap: reference rate"| C
```

**Step 1: Match the notional to the loan: $20 million.**  
*Why:* the aim is to cancel the floating payment dollar for dollar, so both must be calculated on the same amount.

**Step 2: Choose pay-fixed.**  
*Why:* Northpier needs to *receive* the floating rate to cover the floating rate it owes.

**Step 3: Add the rates.**

$$
(\text{reference} + 2\%) + 4\% - \text{reference} = 6\%
$$

*Why:* the reference rate appears once as a cost and once as income, so it cancels.

**Step 4: Check with numbers.**

| Reference rate | Loan interest | Swap net | Total cost |
| --- | --- | --- | --- |
| 1% | $0.6m | pay $0.6m | **$1.2m** |
| 3% | $1.0m | pay $0.2m | **$1.2m** |
| 6% | $1.6m | receive $0.4m | **$1.2m** |

The total stays at $1.2 million, which is 6\% of $20 million.

**Going back the other way.** A firm with 6% fixed debt can receive 4% fixed and pay the reference rate. Its net cost is 6% − 4% + reference = reference + 2%, so it now floats.

#### "Fixed" does not mean "risk-free"

It is tempting to say that Northpier has no interest-rate risk left. Look at what remains.

- **Regret cost.** At a 1% reference rate, it pays $1.2 million when the loan alone would have cost $0.6 million.
- **Value risk.** The swap loses value when rates fall. Suppose its DV01 is 20 × $450 = $9,000. A 200 basis point fall, soon after signing, leaves it about $1.8 million under water. Leaving the swap early would mean paying roughly that amount.
- **Refinancing risk.** The swap fixes the rate for this loan only. The credit spread on the next loan, after year 5, is still unknown.

The swap made the *payments* predictable and made the *market value* of the position sensitive to rates. The risk moved.

#### Why a swap has a DV01

Think of the swap as two pieces.

- The **fixed side** behaves like a fixed-rate bond. When rates rise, the present value of those locked payments falls.
- The **floating side** barely moves in value. Its payments rise along with rates, which offsets the heavier discounting. Only the already-set payment up to the next reset is exposed.

So the swap's DV01 is the fixed side's DV01 minus the small floating side's DV01. For example, $470 − $20 = $450 per $1 million.

The fixed rate is normally chosen so that the swap is worth about zero on the day it starts, given that day's yield curve. It therefore reflects rates across all the dates up to maturity, not only today's short rate. If the curve is inverted, a fixed payer may receive money on the first date. That is not free profit, because the pricing allows for short rates to fall later.

This unit uses these illustrative net figures:

| Swap maturity | DV01 per $1 million notional |
| --- | --- |
| 2-year | $190 |
| 5-year | $450 |
| 10-year | $800 |

A longer swap has more fixed payments further away, so it reacts more.

#### Worked Example 2: sizing by DV01

A bank holds $10 million of 2-year bonds (modified duration 2) and $40 million of 10-year bonds (modified duration 8.25). It wants to remove its exposure to an equal rise in all rates.

**Step 1: Measure the portfolio's DV01.**

| Holding | Value × duration × 0.0001 | DV01 lost if rates rise |
| --- | --- | --- |
| 2-year bonds | $10m × 2 × 0.0001 | $2,000 |
| 10-year bonds | $40m × 8.25 × 0.0001 | $33,000 |
| **Total** |  | **$35,000** |

*Why:* you cannot offset what you have not measured. The portfolio's average duration is 7.

**Step 2: Choose the direction: pay-fixed.**  
*Why:* the bonds lose when rates rise, so the hedge must gain when rates rise.

**Step 3: Apply the DV01 hedge ratio.** This is the DV01 you want to remove divided by the DV01 of one unit of the hedge. With a $1 million unit:

$$
\text{notional in \$ millions} = \frac{\text{DV01 to remove}}{\text{swap DV01 per \$1 million}}
$$

Using the 5-year swap:

$$
\frac{35{,}000}{450} \approx 77.8 \quad\Rightarrow\quad \$77.8 \text{ million}
$$

**Step 4: Check a parallel shift of +100 basis points.** The bonds lose about $3.5 million. The swap gains about $3.5 million. The net is close to zero.

**The notional is larger than the portfolio, and that is correct.** The 5-year swap is less sensitive per dollar than the bonds, so more of it is needed. A 10-year swap would need only 35,000 ÷ 800 = $43.75 million, which is smaller than the portfolio.

So there are two jobs with two sizing rules:

| Job | What you match |
| --- | --- |
| Cancel a loan's floating payments | Notional to loan principal |
| Offset a portfolio's value changes | DV01 to DV01 |

#### Worked Example 3: testing the hedge against a curve twist

The $77.8 million hedge has the right *total* DV01. Now place each DV01 in its maturity bucket. A minus sign means a loss when that rate rises.

The curve **steepens**: the 2-year rate is unchanged, the 5-year rises 20 basis points and the 10-year rises 60. Assume bond and swap rates of the same maturity move together.

| Bucket | Net DV01 per +1 bp | Rate move | Result |
| --- | --- | --- | --- |
| 2-year (bonds) | −$2,000 | 0 bp | $0 |
| 5-year (swap) | +$35,000 | +20 bp | +$700,000 |
| 10-year (bonds) | −$33,000 | +60 bp | −$1,980,000 |
| **Total** | **$0** |  | **−$1,280,000** |

A total DV01 of zero still lost $1.28 million. The hedge sits at 5 years while most of the risk sits at 10.

If the curve instead flattens (2-year +60, 5-year +40, 10-year +10), the same position *gains* $950,000. A leftover that can win or lose like this is a bet on the curve's shape.

**The repair is to match bucket by bucket:**

- 2-year pay-fixed swap: 2,000 ÷ 190 ≈ $10.5 million
- 10-year pay-fixed swap: 33,000 ÷ 800 = $41.25 million

Each bucket is now close to zero, so the twists above largely cancel.

---

### Faded Example

A credit union holds $30 million of bonds with a modified duration of 4. Their sensitivity sits at the 5-year point. Management wants to keep $3,000 of DV01 and remove the rest, using a **10-year** swap.

**Step 1 (done for you).** Portfolio DV01 = $30m × 4 × 0.0001 = $12,000.

> [!question] Complete Steps 2 to 5  
> 2. Pay-fixed or receive-fixed?  
> 3. What notional is needed?  
> 4. What is the net result if all rates rise 50 basis points?  
> 5. What is the net result if the 5-year rate rises 40 basis points and the 10-year rises only 10?

> [!check]- Answer & Why  
> **2. Pay-fixed.** The bonds lose when rates rise, so the swap must gain.
>
> **3. $11.25 million.** The DV01 to remove is 12,000 − 3,000 = $9,000, and 9,000 ÷ 800 = 11.25. You subtract the amount you intend to keep before dividing.
>
> **4. A loss of $150,000.** Bonds lose 12,000 × 50 = $600,000. The swap gains 9,000 × 50 = $450,000. The leftover is the $3,000 DV01 you chose to keep.
>
> **5. A loss of $390,000.** Bonds lose 12,000 × 40 = $480,000. The swap gains only 9,000 × 10 = $90,000. The rate your bonds depend on moved much more than the rate your hedge depends on. A 5-year swap would have put the offset in the right bucket.

---

### Boundary Conditions & Failure Modes

DV01 matching offsets *small* moves in *particular rates* at *one moment*. Each of those limits can break it.

| What happens | Why the hedge fails | What to check |
| --- | --- | --- |
| Large rate move | DV01 is a first-order estimate, and bonds and swaps can curve differently | Reprice, or add the convexity correction |
| Curve twist | Total DV01 hides opposite bucket exposures | DV01 in each bucket |
| Time passes or rates move | Both DV01s drift | Recalculate and resize |
| Mortgage-type assets | Extension risk lengthens them as rates rise, so the hedge becomes too small | DV01 after the shock |
| Credit spreads widen | A swap on the reference rate does not offset a bond's credit spread | Spread duration, separately |
| Hedged asset or loan disappears early | The swap remains and becomes an exposure of its own | Prepayment and repayment plans |

A high rating does not close the spread or default gap. A rate-hedged AAA slice of a securitized loan pool can still suffer a spread blowout or a cliff loss in its tail.

#### A hedge can be right on value and still demand cash

Many swaps require losses in value to be settled in cash as they occur, much like futures daily margining. The gain on the thing being hedged may arrive years later.

In September 2022, this hit UK pension funds using **liability-driven investment** (arranging investments to move with the value of future pension promises). Many used swaps and borrowed money to gain when long-term rates fell. Rates jumped instead, and they faced urgent margin calls. Forced sales of government bonds pushed rates up further, until the Bank of England intervened.

The value of the pension promises had fallen too, so many schemes were not worse off overall. They still needed cash immediately.

In a panic, a cash shortage and insolvency cannot be treated as separate problems. Raising cash through forced sales can push prices down, create losses and eat into equity.

#### Accounting can hide one side

A swap is normally marked to market. A held-to-maturity bond is carried at amortized cost. Reported figures can therefore show only one half of an economic offset. The reverse also holds: an unreported bond loss is still a real loss of economic value.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem: the bank's equity  
> A bank has $200 million of assets (modified duration 5) and $180 million of liabilities (modified duration 1). Equity is $20 million. It wants to cut the DV01 of its economic value of equity to $10,000 using 5-year swaps.
>
> 1. What swap direction and notional are needed?
> 2. Compare the equity loss with and without the hedge if all rates rise 200 basis points.
> 3. Depositors turn out to leave faster than assumed, so liability duration is really 0.25. What is the true remaining DV01?
> 4. Rates instead *fall* 100 basis points. What problem can the hedge create?

> [!check]- Answer & Why  
> **1. Pay-fixed, $160 million.** Asset DV01 is $100,000 and liability DV01 is $18,000, so equity loses $82,000 per basis point. Remove 82,000 − 10,000 = $72,000, and 72,000 ÷ 450 = 160. You hedge the *net* exposure, because the liabilities already offset part of the assets.
>
> **2. About $16.4 million without the hedge and $2 million with it.** Unhedged, that is 82% of equity. These are first-order estimates, and a move this large needs a full repricing check.
>
> **3. $23,500.** Liability DV01 falls to $4,500, so unhedged net DV01 is $95,500. Subtract the swap's $72,000. At +200 basis points the loss is about $4.7 million, not $2 million. A hedge is only as good as its behavioral maturity assumption.
>
> **4. A cash call of about $7.2 million** (72,000 × 100), if the swap is settled as values change. The economic gain on assets net of liabilities is largely not cash in hand. The bank needs a liquid buffer for the hedge as well as for withdrawals.

> [!question] Transfer: the building is sold  
> A developer borrowed $40 million at a floating rate and swapped it to fixed for 5 years. Two years later it sells the building and repays the loan. Rates for the remaining 3 years have fallen 150 basis points since signing. A 3-year swap has a DV01 of $280 per $1 million.
>
> The developer says, "The loan is gone and we were hedged, so we have no rate exposure." Evaluate this.

> [!check]- Answer & Why  
> The claim is wrong. Repaying the loan does not cancel the swap.
>
> The developer still pays fixed and receives floating on $40 million. Its DV01 is 40 × 280 = $11,200. After a 150 basis point fall, it is about $1.68 million under water (first-order estimate).
>
> While the loan existed, the swap offset the loan's changing payments. With the loan gone, the same contract is an open position that gains if rates rise and loses if they fall. Ending it means paying about its negative value. Keeping it means carrying a rate bet.

---

### Retention Anchors

**Decision trigger.** First ask what you are protecting.

```mermaid
flowchart TD
    Q{"What must be protected?"}
    Q -->|"Interest payments"| A["Match notional and dates to the loan"]
    Q -->|"Market value"| B["Measure net DV01 by bucket"]
    B --> C["Notional = DV01 to remove / DV01 per unit"]
    C --> D["Shock the curve: parallel and twist"]
    A --> E["Check: value swings, cash calls, early repayment"]
    D --> E
```

**Invariants**

- Pay-fixed gains when rates rise. Receive-fixed gains when rates fall.
- The notional is a multiplier. It is not a measure of rate risk.
- Longer swaps have more DV01 per dollar, so they need less notional.
- A hedge changes which risks you carry. It does not remove all of them.

**Common traps**

| Trap | Correction |
| --- | --- |
| "We pay fixed, so rates can't hurt us." | Value, cash calls, refinancing and early repayment can still hurt. |
| "Hedge $50 million of bonds with $50 million of swaps." | Match DV01. |
| "Net DV01 is zero, so we're safe." | Check each bucket. |
| "The hedge works on value, so cash is fine." | Test margin calls separately. |
| "Our rate hedge covers our bonds." | It does not cover their credit spread. |

## Options: Paying for a Floor or a Ceiling

## Options: Paying for a Floor or a Ceiling

### Advance Organizer

In 2022, interest rates rose sharply. Silicon Valley Bank held a large stock of US government and government-agency bonds, which carried very little default risk. Their market value still fell. By the end of 2022, the unrealized loss on the bonds it held to maturity was about $15 billion, close to the size of its entire equity. A bank run followed in March 2023.

A strong rating speaks to **default**. It puts no limit on how far the **price** can fall when rates move. Nor does a top rating rule out a bad tail outcome: many AAA-rated mortgage securities lost heavily in 2007–2009.

Locking a price has its own danger. In 1993 the German firm Metallgesellschaft lost over $1 billion on an oil hedging programme. Prices moved against its futures, and margin calls demanded cash long before the offsetting gains could arrive.

**Refresher:** a forward or future locks a price, so you are *obliged* to trade at it whether the market later moves for you or against you.

This unit answers a different question: **can you pay to cut off the bad side and keep the good side?**

Your map so far:

1. Find the natural exposure (what moves, and which direction hurts).
2. Choose a hedge shape: a lock (previous units) or a one-sided limit (this unit).
3. Ask what risk is still left.

> [!question] Entry Prediction  
> A bank owns a bond worth $100 today. It pays $2 now for the right, but not the duty, to sell that bond for $96 in one year.
>
> 1. If the bond is worth $84 in a year, what does the bank end up with, after the $2?
> 2. If the bond is worth $108, what does it end up with? Was the $2 wasted?
>
> Write down your answers before reading on.

> [!check]- Answer & Why
>
> 1. **$94.** The bank uses its right, sells at $96, and has already paid $2.
> 2. **$106.** It ignores the right, since selling at $96 would be foolish, and keeps a $108 bond minus the $2.
>
> The $2 was not wasted. It bought the guarantee of at least $94 during a year when nobody knew which price would arrive.

---

### Intuition to Formalism (Concreteness Fading)

#### The words, attached to the bank's deal

| Term | Plain meaning | In the bank's deal |
| --- | --- | --- |
| **Option** | A right without an obligation: you *may* trade, you don't *have to* | May sell the bond |
| **Strike** | The agreed price or rate in the option | $96 |
| **Expiry** | The date the right is decided and then ends | One year from now |
| **Premium** | The price paid for the option, not refunded | $2 |
| **Payoff at expiry** | What the right is worth on that date, *before* subtracting the premium | $12 if the bond is at $84 |
| **Put** | A right to **sell** at the strike | This deal |
| **Call** | A right to **buy** at the strike | The mirror image |

"Premium" here means the price of an option. It is not the "risk premium" in a yield, or a bond priced at a premium to par.

Three simplifications apply throughout. Premiums are made-up numbers (this unit does not price options). Interest on the premium is ignored. The right can be used only on the expiry date.

#### Worked Example 1: a put puts a floor under a bond

**Step 1. Map the exposure.** The bank owns the bond, so a falling price hurts. A rising price helps.

**Step 2. Ask what must be kept.** The bank wants to keep the gain if rates fall and the price rises. A forward sale would give that up.

**Step 3. Choose the right.** The fear is a low selling price, so the bank buys a right to *sell*: a put with strike $96.

**Step 4. Build the table, one possible price at a time.** The bank uses the put only when $96 beats the market price. Assume a forward sale was also available at $100, for comparison.

| Bond price at expiry | Put payoff | Bond + payoff − $2 premium | Forward sale instead |
| --- | --- | --- | --- |
| $84 | $12 | **$94** | $100 |
| $90 | $6 | **$94** | $100 |
| $96 | $0 | **$94** | $100 |
| $102 | $0 | **$100** | $100 |
| $108 | $0 | **$106** | $100 |

**Step 5. Read the shape.** Below $96, each dollar the bond loses is replaced by a dollar of payoff, so the total stops falling at $94. Above $96, the put is worth nothing and the total rises with the bond.

The forward does better in bad years, and the put does better once the price ends above $102.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 330" role="img" aria-label="Bond outcomes at expiry under three hedging choices (svg_diagram)" width="100%" font-family="sans-serif" font-size="13">  
<title>Bond outcomes at expiry: unhedged, forward, put (svg_diagram)</title>  
<path d="M60 30 V270 H420" fill="none" stroke="currentColor" stroke-width="1.5" />  
<line x1="60" y1="270" x2="420" y2="30" stroke="`#888888`" stroke-width="2" stroke-dasharray="8 5" />  
<line x1="60" y1="110" x2="420" y2="110" stroke="`#d97706`" stroke-width="2.5" stroke-dasharray="2 4" />  
<polyline points="60,170 240,170 420,50" fill="none" stroke="`#2563eb`" stroke-width="4" />  
<line x1="240" y1="170" x2="240" y2="270" stroke="currentColor" stroke-width="1" stroke-dasharray="3 3" />  
<circle cx="240" cy="170" r="5" fill="`#2563eb`" />  
<circle cx="330" cy="110" r="4" fill="currentColor" />  
<g fill="currentColor">  
<text x="48" y="174" text-anchor="end">94</text>  
<text x="48" y="114" text-anchor="end">100</text>  
<text x="48" y="274" text-anchor="end">84</text>  
<text x="60" y="290" text-anchor="middle">84</text>  
<text x="240" y="290" text-anchor="middle">96 (strike)</text>  
<text x="330" y="290" text-anchor="middle">102</text>  
<text x="420" y="290" text-anchor="middle">108</text>  
<text x="240" y="315" text-anchor="middle">Bond price at expiry, in dollars</text>  
<text x="60" y="18">What you end with, in dollars</text>  
<text x="80" y="160">floor at 94</text>  
<text x="470" y="84">Bond + put</text>  
<text x="470" y="114">Forward sale</text>  
<text x="470" y="144">Unhedged</text>  
</g>  
<line x1="435" y1="80" x2="462" y2="80" stroke="`#2563eb`" stroke-width="4" />  
<line x1="435" y1="110" x2="462" y2="110" stroke="`#d97706`" stroke-width="2.5" stroke-dasharray="2 4" />  
<line x1="435" y1="140" x2="462" y2="140" stroke="`#888888`" stroke-width="2" stroke-dasharray="8 5" />  
</svg>

The solid line **bends at the strike**. That bend is the visual signature of an option.

#### Worked Example 2: a cap puts a ceiling over a borrowing cost

From early 2022 to mid-2023, the US policy rate rose from near 0% to above 5%, and short-term rates moved above long-term rates (an inverted curve). Borrowers on floating rates saw their interest bills jump.

A firm owes one year of floating interest on $10,000,000. It buys a **cap**: a right that pays when the floating rate ends above a strike rate. Its strike is 5\% and its premium $60,000. The $10,000,000 used to calculate the payment is called the **notional** amount.

**Why this shape?** The firm *pays* the rate, so a rise hurts and a fall helps. It wants the rise cut off and the fall kept.

| Rate at expiry | Loan interest | Cap pays the firm | Interest − payoff + premium | Swapped to 4% fixed instead |
| --- | --- | --- | --- | --- |
| 3% | $300,000 | $0 | **$360,000** | $400,000 |
| 5% | $500,000 | $0 | **$560,000** | $400,000 |
| 7% | $700,000 | $200,000 | **$560,000** | $400,000 |
| 10% | $1,000,000 | $500,000 | **$560,000** | $400,000 |

The cost can never exceed $560,000, which is 5.6% of the notional. A real multi-year loan would use a series of these, one for each interest date.

A **floor** is the reverse: it pays when the rate ends *below* the strike. It suits a lender who receives a floating rate and fears rate cuts.

#### The abstract rule

Let $S$ be the price at expiry, $K$ the strike price, $r$ the rate at expiry, $K_r$ the strike rate, and $N$ the notional (for one year of interest). The expression $\max(a,0)$ means "take $a$ if it is positive, otherwise take zero".

$$
\text{Call}=\max(S-K,\;0)\qquad\text{Put}=\max(K-S,\;0)
$$

$$
\text{Cap}=N\times\max(r-K_r,\;0)\qquad\text{Floor}=N\times\max(K_r-r,\;0)
$$

**Invariant:** for the holder, *net result of the option = payoff at expiry − premium*. A cap works like a call on a rate, and a floor works like a put on a rate.

> [!question] Faded Example: the call  
> An insurer will buy a bond in six months and fears its price will rise first. It buys a call with strike $104 for a premium of $1.50. Complete the last two rows.
>
| Price at expiry | Call payoff | Total cost = price − payoff + premium |
| --- | --- | --- |
| $92 | $0 | $93.50 |
| $104 | ? | ? |
| $112 | ? | ? |

> [!check]- Answer & Why
>
| Price at expiry | Call payoff | Total cost |
| --- | --- | --- |
| $104 | $0 | $105.50 |
| $112 | $8 | $105.50 |
>
> At $104, buying through the call is no better than buying in the market, so the payoff is zero. Above $104, each extra dollar of price is matched by a dollar of payoff. The ceiling is strike plus premium: $104 + $1.50.

---

### First-Principles Mechanism & Misconceptions

#### Why the line bends, and why it costs money

A forward binds you in every outcome, so your gains and losses on it form a straight line. An option holder uses the right only when it helps. Every harmful use is dropped, which leaves zero on one side and a payoff on the other.

The seller has the opposite position. The seller receives the premium and **must** pay whenever the holder's payoff is positive.

$$
\text{seller's result} = \text{premium} - \text{payoff}
$$

The bad outcomes have not vanished. They have **moved** to the seller, and the premium is what the holder pays to move them.

There is also a cash difference. In the usual pay-upfront form, a bought option costs the premium once and brings no later margin calls. A futures hedge can demand cash repeatedly on the way to expiry.

#### Collars: selling one side to pay for the other

A **collar** combines a bought option with a sold one. The floating-rate borrower keeps the 5% cap (pays $60,000) and **sells** a 3\% floor (receives $40,000). The net premium is $20,000.

**Worked row, rate ends at 8%:** interest is $800,000, the cap pays the firm $300,000, and the floor pays nothing. Cost = 800,000 − 300,000 + 20,000 = **$520,000**.

> [!question] Faded Example: the collar  
> Find the firm's total cost if the rate ends at (a) 2% and (b) 4%. Then state the range its cost can fall in.

> [!check]- Answer & Why
>
> - **(a) 2%:** interest $200,000, plus $100,000 owed on the sold floor, plus $20,000 net premium = **$320,000**.
> - **(b) 4%:** neither option pays, so $400,000 + $20,000 = **$420,000**.
> - **Range:** $320,000 to $520,000.
>
> The cheaper hedge is paid for partly in cash and partly by giving up the benefit of rates below 3%. The sold floor is an obligation, so it can require margin cash, much as a future can.

#### Where the protection stops

A hedge does not remove all risk. After the bank buys its put:

| What remains | Why |
| --- | --- |
| The drop from $100 to $94 | The strike sits below today's value, and the premium is spent |
| Losses before expiry | The $94 floor applies on the expiry date. The bond's market value can be lower in between, and the put's own interim value is not calculated here |
| Any uncovered amount | A put on $60 million of a $100 million holding leaves $40 million exposed |
| Other exposures | A rate cap does not promise that a loan will be renewed, or at what credit spread |

#### Misconception: "An unused option was wasted money"

> [!question] Predict  
> The firm's cap expires unused because the rate ended at 3%. The finance director says, "We threw away $60,000. Don't renew it." Is that sound reasoning?

> [!check]- Answer & Why  
> **No.**
>
> **Refute.** When the firm paid, the rate could have ended at 3% or at 10%. The cap covered both. By the director's test, the premium is "well spent" only when rates spike, which is the year the firm pays the most ($560,000 instead of $360,000). An unused cap means the feared event did not happen.
>
> **Repair.** The premium buys a **shape across all possible outcomes**, not a bet on one of them. Judge it with what was knowable at purchase: could the firm bear the uncapped bad outcome, and was the price of removing it acceptable?
>
> **Limits.** The premium is still a real cost, and a particular option can be overpriced. "Unused" alone proves neither.

It resembles fire insurance: a year without a fire does not make the policy pointless. The comparison breaks in one place. An option pays according to a market price or rate, whether or not you own anything or suffered a loss.

---

### Contrasting Cases

Start from the fear, then pick the shape.

```mermaid
flowchart TD
    A["Map the exposure: what moves and which way hurts?"] --> B{"Must you keep the good side?"}
    B -->|"No"| C["Lock it: forward, future or swap"]
    B -->|"Yes"| D{"What hurts?"}
    D -->|"Price falls"| E["Buy a put"]
    D -->|"Price rises"| F["Buy a call"]
    D -->|"Rate rises"| G["Buy a cap"]
    D -->|"Rate falls"| H["Buy a floor"]
    E --> I{"Give up some good side to cut the premium?"}
    F --> I
    G --> I
    H --> I
    I -->|"Yes"| J["Also sell the opposite option: a collar"]
    I -->|"No"| K["Keep the bought option alone"]
```

| Case | Stated fear | Shape | Upfront premium | Good side |
| --- | --- | --- | --- | --- |
| Bank holding bonds | Price falls | Put | Yes | Kept |
| Insurer about to buy bonds | Price rises | Call | Yes | Kept |
| Floating-rate borrower | Rate rises | Cap | Yes | Kept |
| Floating-rate lender | Rate falls | Floor | Yes | Kept |
| Borrower on a tight budget | Rate rises | Collar | Smaller, sometimes zero | Partly given up |
| **Non-example:** forward sale | Price falls | Obligation, **not an option** | None for a standard forward | Given up |

**Watch the word "floor".** The bank's put creates a floor under its bond *price*. The bank's fear, in rate terms, is that rates *rise*. An interest-rate floor pays when rates *fall*, so it would be the wrong product. Always ask: a floor on **what**?

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why a bought put gives a bent outcome line while a forward sale gives a flat one.

> [!check]- Answer & Why  
> A forward obliges you to sell at the agreed price in every outcome, so your total is the same whatever the market does. A put lets you choose: sell at the strike when the market is below it, otherwise keep the market price. That choice creates the bend at the strike.

> [!question] 2. Discrimination  
> Choose a shape for each.
>
> - (a) A fund will buy bonds next quarter. It fears yields will fall first, but wants to benefit if they rise.
> - (b) A lender receives floating interest and fears rate cuts.
> - (c) A dealer must receive a known amount for a bond and does not care about any gain above it.

> [!check]- Answer & Why
>
> - **(a) Call.** Falling yields mean rising prices, so the fund needs a ceiling on its purchase price.
> - **(b) Floor.** It pays when the rate ends below the strike, supporting the lender's income.
> - **(c) Forward sale.** A known amount is wanted and the good side has no value to the dealer, so there is no reason to pay a premium to keep it.

> [!question] 3. Novel transfer  
> A pension fund owns a bond worth $100. It buys a put with strike $95 for $2.50 and sells a call with strike $105 for $2.50. Find its ending value if the bond finishes at $85, $100 and $115. A trustee says, "This hedge was free and removed our risk." Respond.

> [!check]- Answer & Why  
> The two premiums cancel.
>
| Bond at expiry | Put payoff received | Call payoff owed | Fund ends with |
| --- | --- | --- | --- |
| $85 | $10 | $0 | **$95** |
| $100 | $0 | $0 | **$100** |
| $115 | $0 | $10 | **$105** |
>
> **Not free:** the fund paid by surrendering every gain above $105. **Not risk-free:** it can still lose $5 by expiry, and its value can move outside this range before then.

> [!question] 4. Spiral link: prepayment  
> A mortgage borrower may repay the loan early at its face amount. Who holds the option, is it a call or a put on the loan, and what does it do to the investor who owns the loan?

> [!check]- Answer & Why  
> The **borrower** holds a **call**: the right to buy back their own debt at face value. The investor is on the seller's side.
>
> When rates fall, the loan would be worth more, but borrowers refinance and repay at face value. This limits the investor's gain, which is the source of negative convexity. When rates rise, borrowers repay more slowly (extension), and the call gives the investor no floor. The investor is typically compensated through a higher yield rather than a separate premium payment.

---

### Retention Anchors

**Primitives**

- **Option:** a right without an obligation for the holder, and an obligation for the seller.
- **Premium:** paid for the right, and not returned.
- **Payoff at expiry:** zero or positive for the holder. Subtract the premium to get the net result.
- **Put / call:** a right to sell / to buy.
- **Cap / floor / collar:** pays above a rate / pays below a rate / buy one and sell the other.

**Causal edges**

- Holder chooses → harmful uses are dropped → the outcome line bends at the strike.
- Premium paid → bad outcomes move to the seller.
- Sold leg → lower net premium → some good side is lost.
- Exposure mapped → fear named → shape chosen.

**Refuted**

- "An unused option was wasted." It covered outcomes that could have happened.
- "Hedged means riskless." Gaps, premium, interim value changes and uncovered exposures remain.
- "A safe rating means a safe price." Ratings address default, and rates can still move prices sharply.

## Credit Default Swaps: Insurance Against Default

## Credit Default Swaps: Insurance Against Default

### Advance Organizer

**Two failures, two different dangers**

- **Silicon Valley Bank, March 2023.** Interest rates had risen, so its long-term government and government-backed bonds had lost market value. Depositors rushed to withdraw, and the bank failed. Those bonds had not defaulted, so insurance against default would not have covered that loss.
- **AIG, September 2008.** A unit of this insurance group had promised to cover losses on large amounts of mortgage-linked debt, much of it rated AAA. As values fell and AIG's own rating was cut, its contracts required it to hand over cash it could not readily raise. The Federal Reserve stepped in with a loan of up to $85 billion.

AIG had sold **credit default swaps** (CDS). A CDS is a contract in which one side pays a regular fee, and the other pays compensation if a named borrower defaults.

**Where you are:** Chapter 6 is about moving risk rather than deleting it. A CDS moves default risk from one balance sheet to another.

**What you need from earlier units**

- **Default arithmetic (ch05.it01):** loss given default is the share not recovered, so it equals $1 - \text{recovery rate}$.
- **Ratings (ch05.it04):** letter grades rank credit quality, but they do not tell you how far market values can fall before any default.
- **Options (ch06.it04):** you can pay a premium for protection that pays only in bad outcomes, and a CDS shares that basic shape.

> [!question] Entry Prediction  
> A seller has promised to cover default on $100 million of a company's debt for a fee of $1 million a year. No payment has been missed, but the market now sees the company as much riskier, and the seller's own rating has been cut.
>
> Does the seller owe (A) nothing, (B) the full default compensation, or (C) something in between? Commit to one, with a reason.

> [!check]- Answer & Why  
> **Usually C, if the contract requires collateral.** Collateral here means cash or safe assets handed to the buyer as security. No default has happened, so no compensation is due yet. But the promise has become more valuable to the buyer and the seller looks less able to keep it. A contract can require security for both reasons.

### Concrete-to-Abstract Model

#### The concrete case

Harbor Pension owns $100 million of five-year bonds issued by Northfield Freight. It worries that Northfield might default, so it signs a CDS with Atlas Insurance.

| Role | Who | What they do |
| --- | --- | --- |
| **Protection buyer** | Harbor | Pays the fee and receives compensation after a credit event |
| **Protection seller** | Atlas | Collects the fee and pays compensation after a credit event |
| Named borrower | Northfield | Its debt is what the contract refers to; it is not a party to the CDS |

A **credit event** is a trigger defined in the contract, typically bankruptcy or failure to pay, and in some contracts a forced change to the debt's terms. A wider spread or a rating downgrade of the borrower is ordinarily **not** a credit event.

#### The structure

```mermaid
flowchart TD
    Q{"Has the named borrower had a credit event?"}
    Q -->|No| F["Buyer keeps paying the fee"]
    Q -->|Yes| P["Fee stops. Seller pays the compensation, less collateral already held"]
    F --> V{"Is the contract's value to the buyer above the seller's allowance?"}
    W["Borrower's spread widens"] -->|raises the value| V
    D["Seller is downgraded"] -->|can shrink the allowance| V
    V -->|Yes| C["Seller posts collateral"]
    V -->|No| N["No collateral needed"]
```

#### The rules

Let $N$ be the protected amount, $R$ the recovery rate and $s$ the yearly spread written in the contract.

**Yearly fee**

$$
\text{Fee} = s \times N
$$

**Credit-event payout:** what the seller owes once default is triggered. In practice $R$ is usually set by a market auction of the defaulted debt.

$$
\text{Payout} = N \times (1 - R)
$$

**Contract value to the buyer before default.** If new protection now costs more than the buyer locked in, the old contract is worth money. Using spread duration $D_s$ as a first-order estimate:

$$
V \approx (s_{\text{now}} - s) \times D_s \times N
$$

**Collateral posting trigger:** a contract condition that forces security to be handed over before any default. In our teaching contract, the seller has an **allowance** $T$, the value it may owe without posting anything. A lower seller rating means a smaller allowance.

$$
\text{Collateral required} = \max(0,\; V - T)
$$

This reads: take $V - T$, but never less than zero.

**The invariant:** collateral is an advance security deposit against the seller's obligation, not an extra fee. At default, collateral already held counts toward the payout.

### Worked → Faded Practice + Misconception Repair

#### Worked example A: who pays what

Terms: $N$ = $100m, $s$ = 100 basis points (1\%), $R$ = 40\%. The fee is therefore $1m a year. For simplicity, fees are paid once a year.

1. **If there is no default in five years,** Harbor pays $5m and receives no payout. Atlas earns $5m.
2. **If Northfield defaults at the end of year 3,** the payout is $100 \times (1 - 0.40) = 60$, or $60m.
3. **Harbor's position:** it recovers $40m on the bonds and $60m from Atlas, having paid $3m in fees.
4. **Atlas's position:** $3 - 60 = -57$, a $57m loss.

**Why this matters:** without the CDS, Harbor would have lost $60m of principal. With it, Harbor loses $3m and Atlas loses $57m. Together that is still $60m. The loss moved; it did not disappear.

#### Worked example B: cash due before default

In year 1, Northfield's spread jumps from 100 to 500 basis points. There is no credit event. Take $D_s = 4$.

**Step 1: value the promise.**

$$
V \approx (0.05 - 0.01) \times 4 \times 100 = 16
$$

Harbor's contract is now worth about $16m, because it pays 1% for protection that would now cost 5%. (For a move this large, the estimate is rough.)

**Step 2: apply the trigger at each seller rating.**

| Atlas's rating | Allowance | Total collateral | New cash call |
| --- | --- | --- | --- |
| AA | $10m | $6m | $6m |
| Cut to A | $4m | $12m | $6m more |
| Cut to BBB | $0 | $16m | $4m more |

**Why:** the downgrades raise the cash demand even though nothing further has happened to Northfield.

#### Worked example C: a cash need damages equity

Atlas starts with $8m cash and $112m of other assets, $100m of liabilities, and therefore $20m of equity.

1. **Mark the contract to market.** Atlas now has a $16m obligation, so equity is $120 - 100 - 16 = 4$. It is still solvent.
2. **Post $16m.** It has only $8m cash, so it needs $8m more.
3. **Sell assets quickly.** Suppose price impact means each $1 of book value sells for $0.80. Raising $8m requires giving up $10m of assets, a $2m loss.
4. **Recompute equity:** $4 - 2 = 2$.

Posting collateral is not itself a loss, since Atlas still owns it. The losses come from the higher value of its promise and from selling at reduced prices.

If Northfield now defaults with 40% recovery, Atlas owes $60m, of which $16m is already posted. It must find **$44m more**. Its obligation also rises from $16m to $60m, leaving equity at $2 - 44 = -42$. Atlas is insolvent.

#### Faded practice

> [!question] Complete the calculation  
> Beacon sells protection on $N$ = $50m at 200 basis points with $D_s = 3.5$. The borrower's spread rises to 600 basis points. Beacon's allowance is $3m at rating A and $0 at BBB.
>
> **Given:** the yearly fee is $0.02 \times 50 = 1$, or $1m.
>
> 1. What collateral is required while Beacon is rated A?
> 2. What additional call follows a cut to BBB?
> 3. The borrower then defaults, after two fees have been paid, with 30% recovery. How much more cash must Beacon deliver?
> 4. What is Beacon's net gain or loss on the contract?

> [!check]- Answer & Why
>
> 1. $V \approx (0.06 - 0.02) \times 3.5 \times 50 = 7$. Collateral is $7 - 3 = 4$, or **$4m**.
> 2. The allowance falls to zero, so total collateral is $7m. The additional call is **$3m**.
> 3. The payout is $50 \times 0.70 = 35$. With $7m already held, Beacon delivers **$28m** more.
> 4. $2 - 35 = -33$, a **$33m loss**. Collateral is not subtracted a second time because it is part of the $35m paid.

#### Misconception repair: "Payouts are rare, so selling protection is safe income"

Use frequencies (ch00.it07). Atlas writes 100 contracts like Northfield's, each on a different borrower. Assume any defaults happen at the end of year 5, so all fees are collected: **$500m**. Each default costs $60m.

On average, 5 borrowers in 100 default. But suppose a common shock produces two kinds of world:

| World | Chance | Defaults | Seller's result |
| --- | --- | --- | --- |
| Calm | 90% | 3 | $500 - 180 = +320$ |
| Crisis | 10% | 23 | $500 - 1380 = -880$ |
| **Weighted average** | 100% | 5 | $0.9(320) + 0.1(-880) = +200$ |

All results are in millions. The average is positive, yet one world in ten brings an $880m loss. The fee pays for expected loss plus risk and liquidity premiums (ch05.it02). It is payment for bearing this outcome, not proof that the outcome cannot happen. A seller also needs cash for collateral **before** the final default count is known.

Three related traps:

- **"The debt is AAA, so the tail is safe."** A top tranche can rarely default and still take heavy losses when many loans fail together. Its market value can also fall long before that, triggering calls, as AIG found.
- **"The buyer is hedged, so its risk is gone."** Harbor still pays fees and still bears interest-rate risk. If risk-free rates rise 2 percentage points and its bonds have modified duration 4.5, they lose about 9%, or $9m. The CDS pays nothing for that rate move.
- **"Running short of cash is separate from insolvency."** Example C shows the link: a collateral call forced a sale, and the sale reduced equity. In a panic, many forced sellers can push prices lower and spread losses to other holders.

**Scope note:** the allowance table is a simplified contract. Actual collateral terms vary. Since 2008, many CDS have been subject to central processing or stricter margin rules, often with daily calls based on value. Rating triggers are not universal.

### Exit Check (Production & Transfer)

> [!question] Explain and apply  
> Cobalt has sold protection on 10 borrowers, $20m each, at 150 basis points. It has $12m cash, $113m of other assets, $100m of liabilities and $25m of equity.
>
> A common shock moves every spread to 450 basis points, with $D_s = 4$. Cobalt is downgraded, and its total allowance drops to zero. Selling assets quickly raises $0.75 per $1 of book value. **No borrower defaults.**
>
> 1. How much collateral is required, and how large is the cash shortfall?
> 2. Is Cobalt solvent before and after selling assets?
> 3. Explain the causal chain, including how it could spread beyond Cobalt.
> 4. A bank insures its government bonds with CDS, then rates rise sharply without any default. What protection does it get against that price fall?

> [!check]- Answer & Why
>
> 1. $V \approx (0.045 - 0.015) \times 4 \times 200 = 24$. Cobalt must post **$24m** and is short $24 - 12 = 12$, or **$12m**.
> 2. Before the sale, equity is $25 - 24 = 1$, so it is barely solvent. Raising $12m requires giving up $12 / 0.75 = 16$ of assets, a $4m loss. Equity becomes **−$3m**, so it is insolvent.
> 3. Wider spreads raise the value of Cobalt's promises. The smaller allowance turns that value into a large cash call. The shortfall forces sales, and the reduced sale price wipes out the remaining equity. If other firms hold similar assets, lower prices reduce their equity too and may force further sales.
> 4. **Essentially none.** The CDS responds to default risk, while this loss comes from the interest-rate shock. It would gain value only if the market also saw the government's default risk as higher, and it pays out only after a credit event.

### Retention Anchors

**Core primitives**

- The **protection buyer** pays the fee; the **protection seller** takes the default loss on the protected amount.
- **Payout** $= N \times (1 - R)$.
- **Collateral** in the teaching contract $= \max(0, V - T)$.

**Causal edges**

- Borrower's spread widens → contract value $V$ rises → collateral call can grow.
- Seller is downgraded → allowance $T$ can shrink → more collateral is due.
- Cash shortfall → forced sale at a reduced price → equity falls → possible insolvency.

**Boundary conditions**

- A spread move can create a collateral call without creating a payout.
- Collateral already posted counts toward the payout.
- A CDS covers the defined credit event, not every way a bond can lose value.
- A rare payout can still be a very large one that arrives alongside many others.

## What Every Hedge Leaves Behind

## What Every Hedge Leaves Behind

### Advance Organizer

You can now size a hedge: forwards, swaps, options and credit default swaps (CDS) each offset an exposure. A rate-shock failure such as Silicon Valley Bank in 2023 shows what unprotected rate exposure can contribute to. The natural reply is "so hedge it." This unit asks **what is still there after you do.**

**Quick refresher:**

- A **forward or futures contract** locks a price today for a later date, and futures settle gains and losses in cash daily.
- A **swap** can exchange fixed payments for floating ones, and **DV01 matching** sizes it so that a small rate move changes hedge and exposure by equal and opposite amounts.
- A **CDS** is bought protection: you pay a premium, and the seller pays you if a named borrower has a credit event.

> [!question] Entry Prediction  
> Northgate Bank (fictional) owns $100m of 10-year corporate bonds. They lose $75,000 for each 1 bp rise in their yield. It adds a swap that gains $75,000 for each 1 bp rise in the swap market's rate.
>
> What is the worst this hedge allows?  
> **A.** Nothing, because gains and losses cancel.  
> **B.** A small loss, always less than with no hedge.  
> **C.** A loss *bigger* than with no hedge.

> [!check]- Answer & Why  
> **C.** The bonds follow the *corporate bond yield*, while the swap follows the *swap rate*. These are different numbers and can move in opposite directions. Then both positions lose at once. A matched DV01 says how much each side moves per basis point, not that both rates will move together.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: Northgate's bad days

Northgate **pays fixed and receives floating** on the swap, so the swap gains when swap rates rise and loses when they fall. It has $3m of spare cash. All figures are first-order estimates (convexity is ignored).

**The day the hedge was built for.** Both rates rise 100 bp. The bonds lose $7.5m and the swap gains $7.5m. Net: zero.

**Bad day 1: the rates part ways.** In a panic the swap rate *falls* 50 bp while the bond yield *rises* 100 bp, because the credit spread has blown out. The bonds lose $7.5m and the swap loses another $3.75m. Total loss: $11.25m, compared with $7.5m if Northgate had never hedged.

This is **basis risk**: the thing you own and the thing your hedge tracks are similar but not identical, and the gap between them (the *basis*) can change.

**Bad day 2: the cash leaves first.** Both rates fall 100 bp. The bonds gain $7.5m and the swap loses $7.5m, so net value is unchanged. But the swap requires the losing side to hand over cash **collateral** now. The bond gain is only on paper. Northgate needs $7.5m and has $3m.

This is **collateral-cash risk**: the hedge demands cash before the offsetting gain turns into cash.

**Bad day 3: the other side fails.** Both rates rise 100 bp, so the swap owes Northgate $7.5m. The firm on the other side defaults. Under this contract's terms Northgate holds only $2m of collateral, and it recovers 40% of the rest:

$$
\text{Loss} = (\$7.5\text{m} - \$2\text{m}) \times (1 - 0.40) = \$3.3\text{m}
$$

It also has no hedge from that moment on. This is **counterparty risk**: the other side of your contract may not pay what it owes you.

**Bad day 4: the wrong length.** Suppose Northgate had instead used **2-year** swaps, with the same total DV01. The 10-year rate rises 100 bp but the 2-year rate rises only 20 bp. The bonds lose $7.5m, the swaps gain $1.5m, and the net loss is $6.0m.

This is **tenor mismatch**. *Tenor* means how long a contract runs. The mismatch hurts in two ways: the two maturities sit at different points on the yield curve, and the 2-year hedge also **ends** while the bonds have 8 years left.

#### The physical picture

<!-- tapestry-visual:start id=ch06.it06.v1 -->
![A hand squeezes a balloon. The pressed spot, marked price risk, shrinks, while four smaller bulges appear, marked basis, counterparty, cash calls and tenor mismatch.](Attachments/ch06_it06_v1.jpg)
*The hedge presses price risk down; other risks bulge out around it.*
<!-- tapestry-visual:end id=ch06.it06.v1 -->

**How the picture maps:** the hand is the hedge, the dent is the price risk you removed, and each bulge is a risk that remains or arrived with the hedge contract.

**Where it breaks:** a balloon keeps the same air, so squeezing never reduces the total. A good hedge usually *does* reduce total risk, often by a lot. The bulges have no fixed size, and they may stay invisible until a bad day.

#### Representational: the same days in one table

Amounts are in $ millions. Bad day 4 uses the 2-year swap.

| Day | Bonds | Hedge | Net value | Cash to hand over |
| --- | --- | --- | --- | --- |
| Designed-for | −7.5 | +7.5 | 0 | 0 |
| Basis | −7.5 | −3.75 | −11.25 | 3.75 |
| Collateral cash | +7.5 | −7.5 | 0 | 7.5 |
| Counterparty | −7.5 | +4.2 | −3.3 | 0 |
| Tenor | −7.5 | +1.5 | −6.0 | 0 |

Read the last two columns separately. **Value can be fine while cash is not.**

#### Abstract: the invariant

A hedge cancels only what it matches, only for as long as it lasts, only if the other side pays, and only if you survive its cash demands.

$$
\text{Net result} = \text{change in exposure} + \text{change promised by hedge} - \text{counterparty shortfall}
$$

$$
\text{Cash gap} = \text{cash due now} - \text{cash you can raise now}
$$

A positive cash gap is a crisis even when the net result is zero.

| Residual risk | Question to ask | How to build the bad scenario |
| --- | --- | --- |
| Basis | Same underlying thing? | Move the two rates or prices differently |
| Tenor mismatch | Same length and curve point? | Twist the curve, or let the hedge end early |
| Counterparty | Will they pay? | Make the hedge valuable, then weaken the payer |
| Collateral cash | Can I pay while waiting? | Move against the hedge and count today's cash |

### Worked Example: a floating-rate borrower

A company borrows $50m for 5 years at its **bank's base rate + 2%**. It signs a **3-year** swap: pay 4% fixed, receive a published **market benchmark rate**.

**Step 1. Find what the hedge does when terms match.** If the base rate and the benchmark are equal, the floating parts cancel. The cost is 4% + 2% = 6%, or $3.0m a year. *Why start here:* you need the intended result to measure each failure against.

**Step 2. Basis: separate the two rates.** The base rate is 6.5% and the benchmark is 5.0%. The loan costs 8.5%. The swap returns 5.0% − 4% = 1%. Net cost is 7.5%, or $3.75m. *Why:* only the benchmark is hedged, so the 1.5-point gap lands on the company.

**Step 3. Tenor: go past the hedge's end.** In year 4 the base rate is 7%. The loan costs 9%, or $4.5m, with no swap payment to offset it. *Why:* the debt lasts 5 years and the protection lasts 3.

**Step 4. Collateral cash: move against the hedge.** After year 1, the market's fixed rate for the remaining 2 years drops to 2%. The company is stuck paying 2 points above market, which is $1.0m a year:

$$
\text{Swap loss} \approx \frac{\$1.0\text{m}}{1.02} + \frac{\$1.0\text{m}}{1.02^2} \approx \$1.94\text{m}
$$

If the contract requires full collateral, $1.94m is due **now**. The cheaper loan interest arrives over two years. *Why:* the loss is a present value, collected today.

**Step 5. Counterparty: make the hedge valuable.** Instead, the market fixed rate rises to 6%. The swap is then worth about $1.83m to the company. If the other side fails with no collateral posted and 40\% recovery, the loss is $0.60 \times \$1.83\text{m} \approx \$1.10\text{m}$. *Why:* only someone who owes you money can cause this loss.

### Faded Example: protection with gaps

A lender holds $20m of **7-year** bonds issued by Cobalt Services. It buys **3-year** CDS protection from a dealer on Cobalt's **parent company**, which does not guarantee the bonds. Recovery on either company's debt is 40%. Ignore premiums.

**Step 1 (done for you): basis.** Cobalt Services defaults and the parent does not. The bonds lose $20m × 60\% = $12m. The CDS pays nothing, because its named borrower did not default.

> [!question] Step 2: tenor  
> Both companies default in year 5. What does the lender lose, and why?

> [!check]- Answer & Why  
> **$12m.** The CDS ended after year 3, so it pays nothing. The protection was correct about *whom* but too short about *when*.

> [!question] Step 3: counterparty  
> Both companies default in year 2, and the dealer fails that same week. The lender holds $3m of collateral from the dealer and recovers 20% of the rest of its claim. What is the net loss?

> [!check]- Answer & Why  
> The CDS owes $12m. After the $3m collateral, $9m is unpaid, and 20\% of that is $1.8m. The lender receives $4.8m, so its net loss is **$12m − $4.8m = $7.2m**. The dealer's failure matters most exactly when the CDS is owed a large payout.

> [!question] Step 4: collateral cash  
> The parent's credit spread narrows sharply, and the contract requires collateral on losses. Who may have to post, and why can that hurt even if the Cobalt Services bonds rise?

> [!check]- Answer & Why  
> **The lender, as protection buyer.** Its contract locks in a premium that is now expensive compared with the market, so the contract has lost value. A rise in the bonds is a paper gain, while the collateral is cash due now.

### First-Principles Mechanism & Misconceptions

#### Why residual risk exists

A hedge is a **second contract with its own terms**: what it tracks, how long it runs, who must pay, and when cash moves. Every difference between those terms and your needs is a gap.

Closing one gap can widen another:

- **Demanding more collateral** from each other reduces counterparty risk but raises the cash you may need on a bad day.
- **A custom contract** can match your asset and dates closely, but leaves you relying on whoever writes it.
- **A standard exchange-traded contract** reduces counterparty risk through a central body that stands between traders, but may not match your asset or dates, and it calls margin daily.

**Boundary conditions.** If the hedge tracks exactly your rate on exactly your dates, basis risk and tenor mismatch can be near zero. If you **buy** an option, such as a rate cap, and pay the premium up front, you normally face no margin calls on it. You still face the risk that its seller fails.

#### The risks can arrive together

One common shock can trigger several gaps. Here is Northgate's panic, assuming it has $10m of equity:

```mermaid
flowchart TD
    S["Panic"] --> A["Swap rate falls"]
    S --> B["Credit spread widens more"]
    S --> C["Swap counterparty may weaken"]
    A --> D["Swap loses 3.75m"]
    B --> E["Bond yield rises: bonds lose 7.5m"]
    D --> F["Cash call 3.75m against 3m held"]
    D --> G["Total loss 11.25m exceeds 10m equity"]
    E --> G
    F --> H["Forced sale or emergency borrowing"]
    H --> I["Further losses if prices or terms are poor"]
```

Running short of cash and being insolvent (assets worth less than liabilities) are different measurements, but in a panic they are hard to keep apart. A cash shortage can force sales at depressed prices, which destroys equity. Doubts about equity can make lenders refuse to lend cash.

**A high rating does not remove this.** AIG held a AAA rating until 2005 and needed a government rescue in 2008 after heavy collateral demands on protection it had sold. Several bond insurers rated AAA lost that rating in 2008. A rating is an opinion about default likelihood, and it can be cut during the very event you hedged against.

#### Misconception: "We are fully hedged, so we have no risk"

> [!question] Predict, then test  
> Northgate's treasurer says: "Our DV01 is matched one for one. There is nothing left to monitor." Name one day that proves this wrong on **value** and one that proves it wrong on **cash**.

> [!check]- Answer & Why  
> **Refute.** On value: the panic day, with an $11.25m loss, worse than not hedging. On cash: the day all rates fall 100 bp, when net value is unchanged but $7.5m is due and only $3m is available.
>
> **Repair.** "Fully hedged" means one sensitivity has been offset under an assumed move. The accurate statement is: "We are protected if these two rates move together, for this period, while the other side pays and we can fund the calls."

### Contrasting Cases

| Case | What happened | What broke |
| --- | --- | --- |
| **Metallgesellschaft, 1993.** A US subsidiary promised fixed-price oil for up to 10 years and hedged with short-term contracts it kept renewing. | Oil prices fell. The hedges demanded cash now, while gains on customer contracts lay years ahead. The parent closed positions, with losses of about $1.3 billion. | Tenor mismatch and collateral cash |
| **Lehman Brothers, 2008.** Many firms had swaps with Lehman. | Lehman failed. Those firms had to replace hedges, and those still owed money became claimants in bankruptcy. | Counterparty |
| **Northgate's panic day** | Safe rates fell while corporate yields rose. | Basis (then cash) |
| **Non-example: an unused cap.** A borrower pays for a rate cap, and rates fall. | The cap expires worthless, and the borrower enjoys cheaper interest. | **Nothing.** The premium was the known price of protection. |

Economists still disagree about whether Metallgesellschaft's strategy was sound and whether closing it made things worse. The cash strain itself is the lesson to keep.

A loss **on the hedge leg** is not evidence of failure. Judge the exposure and hedge together, then check cash.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, name the four residual risks and explain why each exists.

> [!check]- Answer & Why
>
> - **Basis:** the hedge tracks something different from what you hold.
> - **Tenor mismatch:** the hedge has a different length or curve point.
> - **Counterparty:** the payment is a promise from someone who can default.
> - **Collateral cash:** hedge losses can require cash before offsetting gains arrive.
>
> Each comes from a difference between the hedge contract's terms and your needs.

> [!question] 2. Discrimination  
> Classify each, including any that is **not** a hedge failure.
>
> - **P.** Your loan's rate rises 2 points and your swap's floating rate rises 1 point.
> - **Q.** A swap loses $6m, your bonds gain $6m, and you hold $1m of cash. Collateral is due.
> - **R.** Your hedge ends in year 3 and your obligation runs to year 12.
> - **S.** You paid for a cap, and rates never reached it.
> - **T.** A bank owes you $5m on a forward and then defaults.

> [!check]- Answer & Why
>
> - **P: basis.** The two rates moved by different amounts.
> - **Q: collateral cash.** Value offsets, but cash does not.
> - **R: tenor mismatch.** Nine years are left unprotected.
> - **S: not a failure.** The protection was available and not needed.
> - **T: counterparty.** The gain existed only as a promise.

> [!question] 3. Novel transfer  
> A firm will issue $40m of 10-year bonds in **6 months** and fears higher borrowing costs. The present-value cost of a 1 bp rise is $32,000. It sells **3-month** futures on **5-year government bonds**, matched at $32,000 per bp. These gain when 5-year government yields rise, and are margined daily.
>
> (a) Build a loss or cash scenario for each residual risk.  
> (b) Before issue, the 5-year government yield falls 60 bp, the 10-year government yield falls 20 bp, and the firm's spread widens 50 bp. Compute the hedged result, the unhedged result and the cash needed.

> [!check]- Answer & Why  
> **(a)**
>
> - **Basis:** government yields fall while the firm's spread widens, so the futures lose as borrowing gets dearer.
> - **Tenor:** the 10-year yield rises while the 5-year stays flat, so the hedge gains nothing. Also, the futures end at month 3. Unless renewed, a jump in month 5 is unhedged.
> - **Counterparty:** small for exchange-traded futures but not zero, since a broker or the central body could fail while owing money.
> - **Collateral cash:** government yields fall, and margin is due daily while any cheaper borrowing cost is felt only over the bonds' 10 years.
>
> **(b)** The firm's borrowing yield changes by −20 + 50 = **+30 bp**, costing $30 \times \$32{,}000 = \$0.96\text{m}$. The futures lose $60 \times \$32{,}000 = \$1.92\text{m}$.
>
> - Hedged: **−$2.88m**
> - Unhedged: **−$0.96m**
> - Cash needed for margin: **$1.92m**

> [!question] 4. Spiral link: buckets and cash  
> Return to Northgate with 2-year swaps and total DV01 matched. The 2-year rate **falls** 30 bp and the 10-year rate **rises** 30 bp. What happens to value and cash? Connect this to *Twists and Buckets* and *The Hedge That Ran Out of Cash*.

> [!check]- Answer & Why  
> The bonds lose $30 \times \$75{,}000 = \$2.25\text{m}$. The swaps also lose $2.25m, for a total of **−$4.5m**, and up to $2.25m of collateral is due.
>
> **Buckets:** total DV01 nets to zero, but the 10-year bucket and the 2-year bucket each remain exposed, so a twist can hit both. **Cash:** the swap leg can demand money on the same day that the portfolio is losing value.

### Retention Anchors

**Primitives**

- **Basis risk:** *similar* is not *identical*.
- **Tenor mismatch:** wrong length or wrong curve point.
- **Counterparty risk:** a hedge gain is a promise.
- **Collateral-cash risk:** pay now, benefit later.

**Causal edges**

- Rates diverge → both legs can lose.
- Hedge ends or curve twists → exposure reappears.
- Common shock → counterparty weakens when payment matters most.
- Hedge loses → collateral due → cash gap → forced action → possible lasting loss.

**Refuted**

- "Matched DV01 means no risk." It offsets one assumed move.
- "Net value unchanged means safe." Check cash separately.
- "A AAA counterparty cannot be the problem." Ratings can be cut in a crisis.

**The four questions:** *Same thing? Same time? Will they pay? Can I pay?*

## Hedge or Hidden Bet?

## Hedge or Hidden Bet?

### Advance Organizer

**Where you are:** Chapter 6, *Hedging: Moving Risk, Not Deleting It*. You can already size a hedge and name what it leaves behind.

**Two refreshers:**

- **The deleveraging spiral:** losses raise leverage, which forces sales that push prices down and cause more losses.
- **What every hedge leaves behind:** a hedge can remove one risk while keeping or adding basis risk, counterparty risk, collateral-cash risk or tenor mismatch.

**The problem solved here:** someone shows you a program labeled "hedge". Does it protect them, or is it a bet or a cash trap? You will decide by building a table of **net value** and **cash need** across several futures.

> [!question] Entry Prediction  
> A pension scheme buys government bonds that gain and lose value pound-for-pound with the pensions it owes. It pays for part of those bonds with borrowed money. Long-term interest rates suddenly jump.
>
> Which is most likely, and why?  
> **A.** The two sides cancel, so nothing important happens.  
> **B.** The two sides cancel in value, yet the scheme may be forced to sell.  
> **C.** The pensions owed become more expensive, so the scheme is immediately poorer.

> [!check]- Answer & Why  
> **B.** Higher rates lower the present value of both the pensions owed and the bonds, so net value barely changes. But the lender cares about the bonds, which have fallen, and asks for cash **now**. A smaller pension debt is a real gain, but it is not cash you can hand to a lender.
>
> A looks only at value. C gets the direction backward: higher rates make a future payment worth *less* today.

---

### Concrete-to-Abstract Model

#### The grounded case

In late September 2022, long-term UK government bond yields jumped by more than a percentage point within days. (UK government bonds are called **gilts**.) Many pension schemes had hedged with borrowed money. They received urgent demands for cash and sold gilts to meet them. The Bank of England began temporary gilt purchases on 28 September to interrupt the spiral.

Here is a **stylized** version with invented round numbers. A **pension scheme** is a pot of assets set aside to pay retirees.

| The scheme owns | Value | The scheme owes | Value |
| --- | --- | --- | --- |
| Stake in a bond fund | £40m | Pensions (present value) | £100m |
| Cash buffer | £8m |  |  |
| Shares and property (weeks to sell) | £52m |  |  |

The pensions have a modified duration of 20, so their value moves about £20m for each 1 percentage point change in rates.

To match that, the scheme needs £100m of bonds with the same duration. It has only £40m to spare. So the bond fund takes the £40m, **borrows £60m** through repo, and buys £100m of gilts. Leverage is 100 ÷ 40 = **2.5×**.

This is **leveraged hedging**: getting a hedge larger than the money you put into it, using borrowing or derivatives. The value protection is full size, but the cushion against cash demands is much smaller.

#### One shock, two channels

```mermaid
flowchart TD
    R["Long-term rates jump"] --> D["Pension debt falls in value"]
    R --> B["Hedge bonds fall in value"]
    D --> N["Net value about unchanged"]
    B --> N
    B --> C["Cash demanded now"]
    C --> Q{"Buffer covers it?"}
    Q -->|Yes| K["Hedge stays in place"]
    Q -->|No| S["Forced sale of bonds"]
    S --> U["Hedge now smaller than the debt"]
    S --> P["Price impact pushes yields higher"]
    P --> B
```

The upper path is the **value channel**, where the hedge works. The lower path is the **cash channel**, where it can break. The loop back to the bonds is contagion: one fund's sales lower the prices that every other holder depends on.

#### The invariant

A **scenario test of hedge effectiveness** asks two questions in *every* scenario, including those where rates move the "wrong" way:

1. **Value:** is the net change acceptably small compared with having no hedge?
2. **Cash:** can every payment be met when it falls due, without a forced sale?

$$
\text{net change} = \text{effect of exposure} + \text{effect of hedge}
$$

$$
\text{cash gap} = \text{cash due} - \text{cash available in time}
$$

A positive cash gap means something has to be sold.

The size of the hedge is measured by the hedge ratio:

$$
h = \frac{\text{DV01 of hedge}}{\text{DV01 of exposure}}
$$

**Over-hedging** means $h > 1$: the hedge is more sensitive than the thing it protects. The extra part offsets nothing, so it is a bet.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: test the pension hedge

**Given:** the bond fund requires its own equity to be at least 40% of the bonds it holds (leverage no higher than 2.5×). This works like a repo haircut. The scheme has £8m available in time. Shares and property are assumed not to move, to isolate the rate effect. All price changes are first-order estimates.

**Step 1: choose scenarios in both directions.** Use −1.0, 0, +0.5 and +1.5 points. Testing only the move you fear hides what the hedge costs in the other direction.

**Step 2: find each side's effect.** Each moves £20m per point. A shrinking debt helps the scheme (+); falling bonds hurt it (−).

**Step 3: find the cash due.** At +1.5 points, the bonds fall from 100 to 70. The loan is still 60, so fund equity is 10. The rule demands 40% × 70 = 28. Cash due is 28 − 10 = **18**.

| Rate move | Debt effect | Bond effect | Net, hedged | Net, unhedged | Cash due | Cash gap |
| --- | --- | --- | --- | --- | --- | --- |
| −1.0 | −20 | +20 | 0 | −20 | 0 | none |
| 0 | 0 | 0 | 0 | 0 | 0 | none |
| +0.5 | +10 | −10 | 0 | +10 | 6 | none |
| +1.5 | +30 | −30 | 0 | +30 | 18 | **10** |

*(All money in £m.)*

**Step 4: judge value.** The net change is zero in every row. As a value hedge, it works.

**Step 5: judge cash.** It survives +0.5 but fails at +1.5.

**Step 6: follow the failure.** The scheme delivers its £8m, lifting fund equity to 18. At 40%, that equity supports only 18 ÷ 0.4 = 45 of bonds. The fund holds 70, so it must sell **25**.

**Step 7: follow the path.** Suppose rates then fall all the way back. The pension debt climbs back by 30. The fund now holds only 45 of its former 70 bonds, so it recovers about 30 × 45/70 ≈ 19.3. The net loss is about **£10.7m**, even though rates ended where they started.

**Verdict:** a sound value hedge with a fragile cash design. Lower leverage or a larger buffer would fix it, at the price of tying up more money in low-risk assets.

#### Faded practice: the shrinking borrowing plan

> [!question] Complete the table  
> A company plans to borrow £200m at a fixed rate in six months. It fears rates will rise, so it enters a hedge that gains £16m per 1-point rise and loses £16m per 1-point fall. The planned borrowing has the matching sensitivity: £16m per point.
>
> Then the company **halves** the plan to £100m and leaves the hedge unchanged. The hedge is margined daily.
>
| Rate move | Borrowing effect | Hedge effect | Net | Cash due on hedge |
| --- | --- | --- | --- | --- |
| +1 point | −8 | +16 | +8 | 0 |
| 0 | 0 | 0 | 0 | 0 |
| −1 point | ? | ? | ? | ? |
>
> Fill the last row. Then give $h$ and say what the company now holds.

> [!check]- Answer & Why
>
| Rate move | Borrowing effect | Hedge effect | Net | Cash due on hedge |
| --- | --- | --- | --- | --- |
| −1 point | +8 | −16 | **−8** | **16** |
>
> $h = 16 / 8 = 2$. The company is over-hedged.
>
> Half the hedge still offsets the borrowing. The other half is a **bet that rates will rise**. With no hedge, the swing was ±8; now it is ±8 in the opposite direction, so risk has not shrunk at all. There is also a new demand for £16m of cash, while the £8m benefit of cheaper borrowing arrives gradually through lower interest bills.
>
> **Fix:** cut the hedge in half when the plan is cut in half. A hedge must be resized when the exposure changes.

#### Misconception repair

**"It is labeled a hedge, so it reduces risk."** When hedge and exposure follow the same rate, the remaining swing is $|1-h|$ times the unhedged swing. At $h = 1$ it is zero. At $h = 2$ it equals having no hedge. Above 2, the "hedge" is riskier than doing nothing.

**"If it works at maturity, the path does not matter."** It matters if you cannot stay in the trade until maturity. The pension example lost £10.7m on a round trip because the sold bonds could not recover for their former owner.

**"Running short of cash is one problem; insolvency is another."** In a panic they can be one event seen at two moments. A cash call forces sales, price impact deepens losses, and losses consume equity. In the example, a 2-point rise would wipe out the bond fund's entire £40m equity, even while the scheme's pension debt was falling.

**"AAA-rated holdings mean little tail risk."** A rating is an opinion about credit loss, not a ceiling on price falls. A 30-year zero-coupon bond loses about 25% when its yield goes from 4% to 5%, however highly it is rated. A AAA slice of a securitized pool can also suffer cliff losses if defaults cluster more than assumed.

---

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> Two positions cancel each other in value. In four or five sentences, explain how their owner can still end up with a permanent loss.

> [!check]- Answer & Why  
> The losing side can demand cash immediately, while the gaining side may produce no usable cash until later. If the buffer is too small, the owner must sell or close part of the hedge. That sale locks in the loss on the closed part. It also leaves less hedge to recover if the market reverses, and it exposes the owner if the market moves again. If many holders sell at once, price impact makes the next cash demand larger.
>
> A complete answer links **timing → shortfall → forced sale → lost protection**. Saying only "hedges have costs" misses the mechanism.

> [!question] Apply it to a new case  
> A fund holds £100m of corporate bonds. Both their rate duration and spread duration are 6. To "be extra safe", the manager sells government bond futures with **1.5 times** the portfolio's rate DV01. The fund has £5m of cash available for margin.
>
> Test two scenarios using first-order estimates:
>
> - **S1:** government yields rise 1 point; spreads are unchanged.
> - **S2:** government yields fall 1 point; spreads widen 2 points.
>
> Tabulate hedged net value, unhedged net value and cash gap. Judge the program, then name one contagion path.

> [!check]- Answer & Why  
> The bonds move £6m per point of rate or spread. The futures move £9m per point of government yield.
>
| Scenario | Bond effect | Futures effect | Net, hedged | Net, unhedged | Cash due | Cash gap |
| --- | --- | --- | --- | --- | --- | --- |
| S1 | −6 | +9 | +3 | −6 | 0 | none |
| S2 | +6 − 12 = −6 | −9 | **−15** | −6 | 9 | **4** |
>
> **Judgment:** this is over-hedged on rates ($h = 1.5$) and unhedged on spreads. The government futures do nothing about the £12m spread loss. In S2 the program loses 2.5 times as much as no hedge and also runs out of cash.
>
> **Would $h = 1$ solve it?** No. S1 would net to zero, but S2 would still lose £12m, with £6m due against £5m of cash. Without the futures, the bonds' rate gain would have cushioned part of the spread loss. A matched rate hedge can be correct for rate risk and still make this particular scenario worse.
>
> **Contagion path:** the cash gap forces corporate bond sales → price impact widens spreads → other holders of similar bonds lose value → leveraged holders face their own cash demands and sell.

---

### Retention Anchors

**Core primitives**

- **Scenario test:** tabulate net value *and* cash need, in both directions and in combined shocks.
- **Over-hedging:** $h > 1$; the excess is a bet.
- **Leveraged hedging:** full-size value protection resting on a smaller cash cushion.

**Causal edges**

- Rate or spread move → hedge loss → cash call.
- Cash call above buffer → forced sale → smaller hedge and locked-in loss.
- Many forced sales → price impact → larger calls elsewhere.
- Exposure shrinks while the hedge stays fixed → $h$ rises.

**Boundary conditions**

- The $|1-h|$ shortcut assumes hedge and exposure follow the same rate. Otherwise, add basis risk as its own scenario.
- Duration estimates grow less accurate for large moves; add the convexity correction when size matters.
- A matched total DV01 can still fail when the yield curve steepens or flattens; check by maturity bucket.
- Passing a test covers only the scenarios and deadlines you put in it.

## Chapter 6 Synthesis: Hedging: Moving Risk, Not Deleting It

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Business profit rule"] --> B["Map exposure: variable, quantity, time, sign"]
    B --> C{"What must be protected?"}
    C -->|"A known price"| D["Forward or futures: lock it"]
    C -->|"Loan payments or market value"| E["Swap: match notional and dates, or DV01"]
    C -->|"Only the bad side"| F["Option, cap or floor: pay a premium"]
    C -->|"A borrower's default"| G["CDS: transfer default loss"]
    D --> H["Leftover risk"]
    E --> H
    F --> H
    G --> H
    H --> I["Basis and tenor: the hedge may not fit"]
    H --> J["Counterparty: they may not pay"]
    H --> K["Collateral cash: you may not be able to pay"]
    I --> L{"Scenario test: value AND cash"}
    J --> L
    K --> L
    L -->|"Passes"| M["Hedge, within the tested cases"]
    L -->|"Fails"| N["Resize, change tool or add cash"]
    N --> C
    B -->|"Exposure shrinks, hedge stays"| O["h above 1: the excess is a bet"]
    O --> L
```

### Side-by-Side Discrimination Table

| Confusable pair | Use or suspect A when | Use or suspect B when | Failure if you mix them up |
| --- | --- | --- | --- |
| **A:** Forward / **B:** Futures | You want a private contract, settled at the end in the plain version | You accept daily cash settlement through margin | You lock the price but miss a margin call |
| **A:** Lock (forward or swap) / **B:** Option or cap | The exposure is fairly certain and you will give up the good side | You want to keep the good side, or the exposure may vanish | A lock with no exposure becomes a bet |
| **A:** Match notional / **B:** Match DV01 | You are protecting interest payments | You are protecting market value | Equal face amounts can leave large rate risk |
| **A:** Interest rate swap / **B:** CDS | The danger is a move in the benchmark rate | The danger is the borrower's credit | A rate hedge leaves credit spread exposure open |
| **A:** CDS collateral call / **B:** CDS payout | Contract value moves past the allowance | A defined credit event happens | You expect a payout when only the spread widened |
| **A:** Basis risk / **B:** Tenor mismatch | The hedge follows a similar but different variable | The hedge has the wrong length or curve point | You fix the wrong part of the hedge |
| **A:** Counterparty risk / **B:** Collateral-cash risk | They owe you and may not pay | You must pay before your benefit arrives | You check their rating and forget your own cash |

### Interleaved Practice Set

> [!question] 1. The shrinking order  
> A bakery expects to buy 10,000 kg of wheat in three months. It buys futures on 10,000 kg at $2.00 per kg and has $3,000 of spare cash.
>
> After one month the futures price is $1.60. Later, a lost customer cuts the need to 6,000 kg. At the end, the futures and market prices are both $1.70.
>
> Assume the bakery meets every margin call, and ignore interest.
>
> 1. Is the spare cash enough after month one?
> 2. What is the final cost per kg actually bought?
> 3. How much of the result comes from the hidden bet?

> [!check]- Answer & Why
>
> 1. **No.** The call is $(2.00-1.60)\times10{,}000=\$4{,}000$, so the bakery is $1,000 short. It must find that money or be closed out.
> 2. The total futures loss is $(2.00-1.70)\times10{,}000=\$3{,}000$. Wheat costs $6{,}000\times1.70=\$10{,}200$. Total cost is $13,200, or **$2.20 per kg**.
> 3. The hedge ratio is $h=10{,}000/6{,}000\approx1.67$. The extra 4,000 kg lost $4{,}000\times0.30=\$1{,}200$.
>
> A 6,000 kg hedge would have locked $2.00 per kg. Its month-one call would have been $2,400, within the spare cash.

> [!question] 2. The "fully hedged" bond  
> A fund holds $10 million of a company's bonds with a DV01 of $4,500. A suitable pay-fixed swap has a DV01 of $900 per $1 million of notional.
>
> 1. What swap notional matches the DV01?
> 2. Benchmark and swap rates then **fall** 20 bp while the company's credit spread **widens** 60 bp. Estimate the combined result. Assume the bond's spread DV01 is also $4,500.
> 3. What kind of contract targets the part the swap missed?

> [!check]- Answer & Why
>
> 1. $4{,}500/900=5$, so the notional is **$5 million**.
> 2. The bond yield changes by $-20+60=+40$ bp, so the bond loses $40\times4{,}500=\$180{,}000$. The pay-fixed swap loses $20\times4{,}500=\$90{,}000$ because rates fell. The **combined loss is about $270,000**.
> 3. **Bought CDS protection** on the company targets its credit risk. It gains value when the CDS spread widens, even without a default. Basis risk remains because the CDS and bond spreads need not move equally.
>
> The DV01 match worked for the move it was built for. It never covered the credit spread. The swap may also require $90,000 of collateral.

> [!question] 3. The loan that might disappear  
> A firm has a $2,000,000 floating-rate loan for one year, with one interest payment at the end. It may repay early. Ignore the loan's credit margin and the time value of money.
>
> - **Swap:** pay 5% fixed and receive floating.
> - **Cap:** strike 5%, premium $15,000.
>
> Compare both when the floating rate is 3% and when it is 8%, first with the loan in place and then with the loan repaid before the year starts. Assume both contracts stay in place.

> [!check]- Answer & Why  
> **Loan in place (total cost)**
>
| Floating rate | Swap | Cap |
| --- | --- | --- |
| 3% | $100,000 | $75,000 |
| 8% | $100,000 | $115,000 |
>
> **Loan repaid (gain or loss on the contract left behind)**
>
| Floating rate | Swap | Cap, after premium |
| --- | --- | --- |
| 3% | −$40,000 | −$15,000 |
| 8% | +$60,000 | +$45,000 |
>
> The swap fixes the cost while the loan exists. Without the loan, it is a two-way bet. The leftover cap is also a position without an exposure, but its further loss is limited to the premium already paid.
>
> Neither is best in every case. The choice depends on how likely early repayment is and how much cost uncertainty the firm can bear.

> [!question] 4. The protection seller's bad week  
> A fund sold CDS protection on $10,000,000. Collateral is $\max(0,V-T)$, where $V$ is the contract's value to the buyer.
>
> At first, $V=\$300{,}000$ and $T=\$500{,}000$. Then spreads widen so that $V=\$900{,}000$, and the seller is downgraded so that $T=\$200{,}000$. The fund has $400,000 of spare cash. It can sell other assets at only 80% of fair value.
>
> 1. What happens to its cash and equity?
> 2. A default then occurs with 40% recovery. What is still owed after the posted collateral?
> 3. Why should the buyer still worry?

> [!check]- Answer & Why
>
> 1. Collateral rises from zero to $900{,}000-200{,}000=\$700{,}000$. The cash gap is $300,000. Raising it requires selling $300{,}000/0.80=\$375{,}000$ of assets at fair value, an extra **$75,000 loss of equity**.
> 2. The payout is $10{,}000{,}000\times(1-0.40)=\$6{,}000{,}000$. After $700,000 of collateral, **$5,300,000** remains.
> 3. That $5.3 million depends on the seller being able to pay. Default risk on the borrower has been exchanged partly for **counterparty risk** on the seller.

### Novel Transfer Challenge

> [!question] The wind farm on a calm day  
> A wind farm expects to produce 10,000 MWh next quarter. It sells all of it forward at $60 per MWh. Its costs and loan payments for the quarter total $450,000, and it has $150,000 of spare cash.
>
| Scenario | Output | Market price |
| --- | --- | --- |
| Windy | 10,000 MWh | $40 |
| Calm | 6,000 MWh | $100 |
>
> Calm weather across the region cuts supply, which raises the price. The contract requires collateral equal to any current loss on the forward, due before electricity revenue arrives.
>
> 1. Test the 10,000 MWh hedge in both scenarios.
> 2. Compare it with hedging 3,000 MWh.
> 3. Does passing these two scenarios make the smaller hedge safe?

> [!check]- Answer & Why  
> Result = electricity sales + forward gain − $450,000.
>
| Forward size | Windy | Calm | Collateral if price is $100 |
| --- | --- | --- | --- |
| 10,000 MWh | +$150,000 | −$250,000 | $400,000 |
| 3,000 MWh | +$10,000 | +$30,000 | $120,000 |
| None | −$50,000 | +$150,000 | $0 |
>
> 1. **The full hedge fails.** In the calm case, $h=10{,}000/6{,}000\approx1.67$. The farm must cover 4,000 MWh it did not produce. The collateral call also exceeds spare cash by $250,000.
> 2. **The smaller hedge passes both.** Low output tends to come with a high price here, so sales revenue already has a partial natural offset. A large forward removes that offset and then adds a bet.
> 3. **No.** With low output (6,000 MWh) *and* a low price ($40), the 3,000 MWh hedge leaves $240{,}000+60{,}000-450{,}000=-\$150{,}000$. That could happen if mild weather cut demand while wind was weak.
>
> **Transfer lesson:** when quantity is uncertain, hedging 100% of the *expected* amount is not automatically the safest choice. Test price and quantity together, then check the cash deadline.

**Chapter line to keep:** *Name the exposure, pick the shape of protection, then ask what is left and whether you can pay for it.*


# Runs: When Illiquidity Becomes Insolvency

## Why a Healthy Bank Can Be Run

## Why a Healthy Bank Can Be Run

### Advance Organizer

In March 2023, Silicon Valley Bank (SVB) in the United States had put much of its depositors' money into bonds that carried very little risk of default. Interest rates then rose, and the bonds' market value fell. On 8 March the bank announced a loss from selling some securities and a plan to raise new money from investors. On 9 March customers withdrew about $42 billion, with far more requests expected the next morning. Regulators closed the bank on 10 March.

SVB was already weakened, so it raises a sharper question: **could a run destroy a bank that would have been fine if everyone had waited?**

| You already have | What this unit adds |
| --- | --- |
| **Equity cushion:** equity is assets minus liabilities, and it absorbs losses first. | The size of the cushion can depend on whether the bank is able to wait. |
| **Safe bonds, rate shock:** a bond likely to repay in full can still sell today for less. | The loss becomes urgent when depositors want cash now. |
| **Sticky vs flighty money:** some depositors stay put, while others leave quickly. | Why even a sensible, calm person may choose to leave. |

> [!question] Entry Prediction  
> A bank owns more than it owes. Every borrower will repay in full, on time. Can a depositor who does nothing wrong still end up with nothing? Choose **yes** or **no**, and write one sentence saying why.

> [!check]- Answer & Why  
> **Yes.** "Borrowers will repay" describes money arriving *later*. Depositors may be able to demand money *today*. If the bank cannot turn its later money into enough cash today, those at the back of the line can get nothing.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: Riverside Bank

These numbers are invented to keep the arithmetic clean.

- Ten people each deposit $10. Any of them may take it back **today**, or wait one year and receive $10.50.
- The bank keeps $20 in cash.
- It lends $90 to local shops. In one year the shops will repay $99.
- A **deposit** is money the bank owes, so it is a liability. None of these deposits is insured, meaning no outside guarantor will repay them if the bank cannot.

| Assets today |  | Liabilities and equity today |  |
| --- | --- | --- | --- |
| Cash | $20 | Deposits | $100 |
| Loans (at the amount lent) | $90 | Equity | $10 |
| **Total** | **$110** | **Total** | **$110** |

The bank has turned money that can be asked back today into loans that pay back in a year. This is **maturity transformation**: funding long-dated assets with short-dated money. It is useful, because shops get a full year to repay while depositors keep access to their cash.

The catch is that a loan to a bakery is hard to sell in a hurry. A new buyer has to check it, and on short notice will pay only a low price. Suppose the whole $90 loan book would fetch just **$60** today.

This is **illiquidity**. An *asset* is illiquid when it cannot quickly be turned into cash without accepting much less than it would be worth if held. A *bank* is illiquid when it cannot pay what is being demanded now, even though its assets might be enough later.

One more rule matters. Deposits are paid by **first-come, first-served payout**: each request is paid in full, in the order it arrives, until the money is gone.

#### Worked example 1: two depositors withdraw

| Step | Calculation | Why it matters |
| --- | --- | --- |
| 1. Cash needed today | $2 \times 10 = 20$ | The bank must pay on request. |
| 2. Loans sold | none | Cash on hand covers it. |
| 3. Money in one year | $99 from loans | Waiting lets the loans repay in full. |
| 4. Owed to the eight who stayed | $8 \times 10.50 = 84$ | This is the promise for waiting. |
| 5. Left for owners | $99 - 84 = 15$ | Everyone is paid. The bank is healthy. |

#### Worked example 2: all ten ask today

| Step | Calculation | Why it matters |
| --- | --- | --- |
| 1. Cash needed today | $10 \times 10 = 100$ | All deposits are demanded at once. |
| 2. Cash on hand | $20 | It is $80 short. |
| 3. Forced sale of all loans | $+\,60$ | The bank cannot wait for $99. |
| 4. Total cash raised | $20 + 60 = 80$ | This is all there is. |
| 5. People paid in full | $80 \div 10 = 8$ | The first eight get $10 each. |
| 6. Last two in line | $0 | The money has run out. |
| 7. Equity after the sale | $80 - 100 = -20$ | The loss on sale is $30, three times the $10 cushion. |

The bank, the shops and the loans are the same in both examples. Only the depositors' behavior changed. In the picture below, compare the calm crowd that waits with the queue that empties the till, and notice who is left at the back. The folders stand for loan contracts.

<!-- tapestry-visual:start id=ch07.it01.v1 -->
![Two identical bank branches. In the left one, depositors wait calmly while a borrower repays a loan. In the right one, a queue has emptied the till, loan folders are being sold for little cash, and the people at the end of the line receive nothing.](Attachments/ch07_it01_v1.jpg)
*Same bank, different crowd, different ending. Waiting lets loans repay; a rush forces them to be sold early for less.*
<!-- tapestry-visual:end id=ch07.it01.v1 -->

#### Representational: your choice as one depositor

Now stand in one depositor's shoes. You cannot control the other nine.

| Your action | The other nine wait | The other nine withdraw |
| --- | --- | --- |
| **You wait** | **$10.50** | $0 |
| **You withdraw today** | $10 | **$8 on average** |

- **If others wait:** $10.50 beats $10, so you stay.
- **If others leave:** staying gets you $0, because all $80 goes to people in the queue. If you join, and your place among the ten is random, you have an 8-in-10 chance of $10. The expected value is $0.8 \times 10 = 8$. You leave, and you try to be first.

The rule for one person is: **stay if others stay; leave first if others leave.** Since everyone faces the same table, two outcomes can each hold themselves in place.

```mermaid
flowchart TD
    A["One balance sheet: cash 20, loans 90, deposits 100"] --> B["Each depositor expects others to wait"]
    A --> C["Each depositor expects others to withdraw"]
    B --> D["Waiting pays 10.50, more than 10"]
    D --> E["People wait, loans repay 99"]
    E --> F["Bank healthy: expectation confirmed"]
    C --> G["Waiting pays 0, queuing pays 8 on average"]
    G --> H["People queue, loans sold for 60"]
    H --> I["Bank insolvent: expectation confirmed"]
```

A **self-fulfilling run** is a run that happens because people expect it, and that creates the very shortfall they feared.

#### Faded example: your turn on Harbour Bank

Five depositors each put in $40 and may withdraw today or receive $42 in a year. The bank holds $50 cash and $180 of loans that will repay $198. Sold today, the loans fetch $110. Requests are paid in order.

**Given step:** equity today is $50 + 180 - 200 = 30$.

> [!question] Faded Step A: everyone waits  
> How much is left for the owners after one year?

> [!check]- Answer & Why  
> Money available is $50 + 198 = 248$. Depositors are owed $5 \times 42 = 210$. Owners keep $248 - 210 = 38$. Nothing is sold early, so the bank collects the full repayment.

> [!question] Faded Step B: everyone withdraws today  
> How many are paid in full, and what is equity after the sale?

> [!check]- Answer & Why  
> Cash raised is $50 + 110 = 160$, enough for $160 \div 40 = 4$ people. The fifth gets nothing. Equity is $160 - 200 = -40$. Selling loans carried at $180 for $110 loses $70, which is more than the $30 cushion.

> [!question] Faded Step C: your choice  
> If the other four withdraw, what do you expect from waiting, and from joining a randomly ordered queue of five?

> [!check]- Answer & Why  
> Waiting gives **$0**, because the other four take all $160. Joining gives a 4-in-5 chance of $40, an expected $32. Joining is better for you, even though five people waiting would each have received $42.

#### Abstract: the invariant

Call the cash on hand $C$, what the other assets sell for today $S$, and the deposits that can be demanded today $D$.

A self-fulfilling run is possible when all of these hold:

1. **Fine if it waits:** what the assets repay later, plus cash, covers what will then be owed.
2. **Short if it cannot wait:** $C + S < D$
3. **Order matters:** requests are paid first-come, first-served.
4. **Loss falls on the depositor:** the money is not protected by insurance.

For Riverside, $C + S = 20 + 60 = 80$, which is less than $D = 100$.

---

### First-Principles Mechanism & Misconceptions

#### The causal chain

1. Long-dated assets are funded with money that can leave today.
2. Raising cash early means accepting the market value, which may be far below the repayment value.
3. Each withdrawal that is paid leaves less behind for those who wait.
4. So the expectation that others will leave gives you a reason to leave.
5. Forced sales turn a gap in *timing* into an actual *loss*, and the loss can use up all the equity.

This logic was set out by Douglas Diamond and Philip Dybvig in 1983. It was part of the work recognized by the 2022 Nobel prize in economics, which they shared with Ben Bernanke.

#### Misconception 1: "Only banks that were already insolvent get run."

- **Predict:** If this were true, Riverside could never fail, since it starts with $10 of equity and fully repaying borrowers.
- **Refute:** When all ten ask today, it raises $80 against $100 owed. It becomes insolvent *during* the run.
- **Repair:** A run can strike an insolvent bank, but it can also *make* a solvent bank insolvent. Seeing that a bank failed does not tell you which happened.

#### Misconception 2: "Joining a run is always irrational."

- **Predict:** If this were true, a sensible depositor would wait even while the other nine queued.
- **Refute:** Waiting pays $0 and joining pays $8 on average.
- **Repair:** Joining can be rational for each person and still harmful for the group. Calm gives depositors $105 and owners $14 after a year. A full run gives depositors $80 and owners nothing.

#### Misconception 3: "Illiquidity is only a cash-timing problem, separate from insolvency."

- **Predict:** If so, Riverside's equity would stay at $10 however many people asked for cash.
- **Refute:** Equity of $10 assumes the loans can be held until they repay. Selling them for $60 turns it into $-\$20$.
- **Repair:** In calm times the two can be examined separately. In a panic, the need for cash decides which asset value the bank actually gets.

#### Boundary conditions

- **Possible does not mean certain.** The balance sheet shows that both outcomes can occur. It does not say which one will.
- **A top credit rating is not run protection.** A rating is an opinion about default risk. It does not promise today's sale price, rule out extreme outcomes, or make depositors stay.
- **A rate hedge covers only part of the problem.** An interest-rate swap (trading fixed interest payments for floating ones) can offset losses caused by rising rates. It does not stop depositors asking for cash, and it does not make a shop loan easy to sell.
- **SVB was not the clean "healthy bank" case.** At the end of 2022, the unrecorded loss on bonds it planned to hold to maturity was about $15 billion, against about $16 billion of equity. Its bonds were also easy to sell, but only at the lower market price. Roughly nine in ten of its deposit dollars were uninsured. A weak cushion and flighty money existed together.

---

### Contrasting Cases

Start with Riverside and change one feature at a time.

| Case | What changes | Can all requests today be met? | What should you do? | Outcomes |
| --- | --- | --- | --- | --- |
| **A. Riverside** | Nothing | No: $80 for $100 | Depends on the others | **Two:** calm or run |
| **B. Easy-to-sell assets** | Loans sell today for $90 | Yes: $110 for $100 | Wait | One: calm |
| **C. Insured deposits** | A credible guarantor covers every deposit, including the $10.50 | Not from the bank alone | Wait, since you are paid either way | One: calm |
| **D. Bad loans** | Shops will repay only $75 | No | Leave, since $95 cannot cover $100 | Calm does not hold |

Case D is a run too, but its root cause is different. The money is missing even if everyone is patient.

**Non-example:** A company builds a warehouse using a five-year loan, and the warehouse earns back its cost within four years. The lender cannot demand repayment today. The asset may be very hard to sell, but with no early claim there is no queue and no run.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain in four links how a solvent bank can become insolvent because depositors expect other depositors to leave.

> [!check]- Answer & Why  
> (1) Depositors can claim cash now, while the bank's assets pay later. (2) Selling those assets early raises less than the deposits owed. (3) Because requests are paid in order, anyone expecting others to leave wants to be ahead of them. (4) The resulting forced sales create losses larger than the equity. An answer that leaves out the order of payment misses why people *race*.

> [!question] 2. Discrimination  
> Which one is exposed to a self-fulfilling run?  
> (a) A solvent bank with five-year loans and large uninsured deposits withdrawable any day; the loans sell today for much less than the deposits.  
> (b) A firm with a hard-to-sell factory, funded by ten-year bonds with no early repayment right.  
> (c) A bank with the same loans as (a), but every deposit is credibly insured.  
> (d) A bank whose borrowers will repay far less than it owes.

> [!check]- Answer & Why  
> **(a).** It is fine if it waits, short if it cannot, and its depositors bear the loss. In (b), nobody can demand cash early. In (c), depositors gain nothing by racing. In (d), a run is likely and sensible, but expectations do not create the shortfall: it already exists.

> [!question] 3. Novel transfer  
> A town savings cooperative has 20 members who each put in $500. It keeps $2,000 cash and lends $9,000 to motorcycle taxi drivers, who will repay $10,350 in a year. Members may withdraw any day, or receive $525 after a year. The loans would sell today for $6,000. Requests are paid in order, with no insurance. Predict **both** outcomes, then state one member's best choice in each.

> [!check]- Answer & Why  
> **Calm:** the cooperative has $2{,}000 + 10{,}350 = 12{,}350$ and owes $20 \times 525 = 10{,}500$, leaving $1,850. Waiting pays $525 rather than $500, so wait.
>
> **Run:** it raises $2{,}000 + 6{,}000 = 8{,}000$, enough for 16 members. Four get nothing, and equity is $8{,}000 - 10{,}000 = -2{,}000$. If the others are leaving, waiting pays $0, while a random place in line pays $0.8 \times 500 = 400$ on average, so queue.
>
> The legal form does not need to be a bank. The structure produces the two outcomes.

> [!question] 4. Spiral link  
> A bank holds bonds recorded at $100 (amortized cost, meaning the books do not follow daily market prices). They will repay $100 at maturity. Rates rise and their market value drops to $85. Deposits are $90, mostly large and uninsured. Ignore interest payments. What is equity on the books, what is it if everything must be sold today, and why does the type of depositor matter?

> [!check]- Answer & Why  
> On the books, equity is $100 - 90 = 10$. After a full forced sale it is $85 - 90 = -5$. The bonds may be very likely to repay, but that pays $100 only if the bank can wait. Large uninsured deposits are more likely to be flighty because their owners have money at risk, so the bank may not get the chance to wait.

---

### Retention Anchors

**Primitives**

- **Maturity transformation:** long-dated assets funded by short-dated money.
- **Illiquidity:** not enough cash now without giving up much of the value.
- **First-come, first-served payout:** early requests are paid in full, and late ones may get nothing.
- **Self-fulfilling run:** expecting withdrawals causes the withdrawals that break the bank.

**Causal edges**

- Short money and long assets → exposure to early demands.
- Early sale below repayment value → a timing gap becomes a loss.
- Payment in order → a reason to get out first.
- Loss larger than equity → insolvency.

**Refuted**

- "Only already-insolvent banks get run." A solvent bank with illiquid assets can be broken by the run itself.
- "Running is always irrational." It can be each person's best reply and the group's worse result.
- "Illiquidity and insolvency stay separate in a panic." Forced sales can turn one into the other.

**One line:** *Stay if others stay; leave first if others leave.*

Next comes the question this unit leaves open: **how many depositors can leave before Riverside breaks?**

## The Fire-Sale Threshold

## The Fire-Sale Threshold

### Advance Organizer

**A real case first.** Interest rates rose sharply in 2022, and Silicon Valley Bank's long-term bonds lost market value. Most of its deposits were above the insurance limit. On 8 March 2023 it announced that it had sold about $21 billion of securities at an after-tax loss of about $1.8 billion. On 9 March depositors withdrew about $42 billion, with over $100 billion more expected the next day. Regulators closed it on 10 March.

That announced loss came mainly from **higher rates**, which had already lowered what the bonds were worth. A bank in a run can face a second loss on top: the price cut for having to sell **now**.

**Goal.** Given a balance sheet and a schedule of sale prices, you will find the size of withdrawal that turns a solvent bank into an insolvent one.

**What you already have**

- **Leverage:** when equity is thin relative to assets, a small percentage loss on assets wipes out a large share of equity.
- **Deleveraging spiral:** forced sales push prices down, which can force further losses and sales.
- **Bank runs:** a healthy bank can be run because its assets are slow to turn into cash, while depositors can leave on demand and are paid first-come, first-served.

**New terms**

| Term | Plain meaning |
| --- | --- |
| **Fire-sale discount** $d$ | The fraction below the normal price that you accept in order to sell immediately |
| **Critical withdrawal level** $W^*$ | The withdrawal at which forced-sale losses have used up all the equity |
| **Liquidity–solvency feedback** | Raising cash causes losses, and the threat of losses causes more demand for cash |

The "normal price" is today's market price with time to find buyers. Suppose a bond repays 100, rates have risen so that it normally sells for 80, and a rushed seller gets 72. The fire-sale discount is $8/80 = 10\%$. The fall from 100 to 80 is a separate rate loss.

**When to use this procedure:** an institution owes money that can be demanded quickly, holds less cash than that amount, and would have to sell assets to pay.

---

> [!question] Entry Prediction  
> Harbor Bank has cash 10, bonds 90, deposits 92 and equity 8 (all in $ millions, bonds at normal market prices). The bonds can be sold in slices of 20: the first at 5% below normal, the second at 15% below, the third at 25% below.
>
> Depositors ask for 60. A director says: "We need 50 from sales. At a 5% discount that costs under 3. Our equity is 8, so we are fine." Is the director right?

> [!check]- Answer & Why  
> **No. Harbor ends about 0.67 short.**
>
> The first two slices raise $19 + 17 = 36$ and lose $1 + 3 = 4$. The remaining 14 must come from the third slice, which means selling $14/0.75 = 18.67$ of bonds and losing 4.67. Total loss is 8.67, more than the equity of 8.
>
> The director applied the price of the **first** sale to **all** the sales.

---

### Conceptual Why + Worked Example

#### Step 1: Start at normal prices

| Assets |  | Liabilities and equity |  |
| --- | --- | --- | --- |
| Cash | 10 | Deposits | 92 |
| Bonds (market value) | 90 | Equity | 8 |
| **Total** | **100** | **Total** | **100** |

*Why:* use market values. If the books carry bonds at an older, higher value, subtract the unrealized loss from both bonds and equity before doing anything else.

At these prices Harbor is solvent, since assets exceed deposits by 8. It is also illiquid for any withdrawal above 10.

#### Step 2: Spend cash first, then price the sale

Paying 10 out of cash lowers assets and deposits equally, so equity does not move. *Why this matters:* only withdrawals **beyond cash** can cause fire-sale losses.

Each 1 of bonds sold at discount $d$ brings in $1-d$ of cash and destroys $d$ of equity. To raise $W - C$ (withdrawal minus cash), the bank must therefore sell

$$
S=\frac{W-C}{1-d}
$$

*Why divide:* each bond sold delivers less than its normal value, so you have to sell **more** than the cash you need.

#### Step 3: Find the breaking point

The loss is $S \times d$. The bank reaches zero equity when the loss equals equity $E$:

$$
(W-C)\times\frac{d}{1-d}=E
$$

Rearranging to isolate $W$ gives the critical withdrawal level:

$$
\boxed{W^* = C + E\times\frac{1-d}{d}}
$$

Read it as **cash, plus the extra withdrawals that equity can pay for**. Each 1 of equity covers $(1-d)/d$ of forced-sale cash.

#### Step 4: Change the discount and watch

With $C=10$ and $E=8$:

| Discount on every bond sold | Cash raised per 1 of equity lost | $W^*$ | Can withdrawals break Harbor? |
| --- | --- | --- | --- |
| 5% | 19 | 162 | No, deposits are only 92 |
| 10% | 9 | 82 | Yes |
| 20% | 4 | 42 | Yes |
| 40% | 1.5 | 22 | Yes |

Check the 20% row. A withdrawal of 42 needs 32 from sales, so Harbor sells $32/0.8 = 40$ and loses $40 \times 0.2 = 8$. Equity is exactly zero.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 380" width="100%" role="img" aria-label="Breaking withdrawal falls as the fire-sale discount rises (svg_diagram)">  
<title>Harbor Bank: breaking withdrawal versus fire-sale discount (svg_diagram)</title>  
<line x1="70" y1="320" x2="610" y2="320" stroke="currentColor" stroke-width="1.5" />  
<line x1="70" y1="320" x2="70" y2="30" stroke="currentColor" stroke-width="1.5" />  
<line x1="70" y1="62.4" x2="610" y2="62.4" stroke="currentColor" stroke-width="1.2" stroke-dasharray="7 5" />  
<line x1="70" y1="292" x2="610" y2="292" stroke="currentColor" stroke-width="1.2" stroke-dasharray="2 4" />  
<polyline points="166.1,62.4 178,90.4 199.6,127.7 232,165.1 286,202.4 340,224.8 394,239.7 502,258.4 610,269.6" fill="none" stroke="`#e8590c`" stroke-width="3" />  
<circle cx="224.4" cy="157.6" r="5" fill="`#e8590c`" />  
<g fill="currentColor" font-size="13" font-family="sans-serif">  
<text x="610" y="54" text-anchor="end">All deposits: 92</text>  
<text x="610" y="307" text-anchor="end">Cash: 10</text>  
<text x="236" y="153">Sliced-sale threshold: 58</text>  
<text x="420" y="160" font-size="15">INSOLVENT above curve</text>  
<text x="100" y="260" font-size="15">SURVIVES below curve</text>  
<text x="62" y="324" text-anchor="end">0</text>  
<text x="62" y="184" text-anchor="end">50</text>  
<text x="62" y="44" text-anchor="end">100</text>  
<text x="70" y="338" text-anchor="middle">0%</text>  
<text x="178" y="338" text-anchor="middle">10%</text>  
<text x="286" y="338" text-anchor="middle">20%</text>  
<text x="394" y="338" text-anchor="middle">30%</text>  
<text x="502" y="338" text-anchor="middle">40%</text>  
<text x="610" y="338" text-anchor="middle">50%</text>  
<text x="340" y="362" text-anchor="middle">Average fire-sale discount</text>  
<text x="20" y="180" text-anchor="middle" transform="rotate(-90 20 180)">Withdrawal</text>  
</g>  
</svg>

#### Step 5: Let the discount grow with the amount sold

Selling more usually means reaching buyers who will only pay less. This is price impact. Use a row rule, as in your earlier row-by-row tables. For each slice $n$ with size $B_n$ and discount $d_n$:

- Withdrawals paid so far: $R_n = R_{n-1} + B_n(1-d_n)$, starting at $R_0 = C$
- Equity left: $E_n = E_{n-1} - B_n d_n$, starting at $E_0 = E$

| Slice | Discount | Cash raised | Loss | Withdrawals paid | Equity left |
| --- | --- | --- | --- | --- | --- |
| Start (cash only) | none | none | none | 10 | 8 |
| First 20 | 5% | 19 | 1 | 29 | 7 |
| Second 20 | 15% | 17 | 3 | 46 | 4 |
| Third 20 | 25% | 15 | 5 | 61 | **−1** |

Equity runs out **inside** the third slice. Apply the formula from that point, using the withdrawals already paid and the equity still left:

$$
W^* = 46 + 4\times\frac{0.75}{0.25} = 58
$$

The first sale's price suggested $W^*=162$, so no possible run could hurt. The full schedule gives **58**, well within deposits of 92.

#### Why this is a feedback loop

```mermaid
flowchart TD
    A["Depositors withdraw more"] --> B["Cash runs out, bank sells assets"]
    B --> C["Bigger sales get a deeper discount"]
    C --> D["Losses shrink equity"]
    D --> E["Critical level is lower than first thought"]
    E --> F["Remaining depositors fear being last"]
    F --> A
```

This is the **liquidity–solvency feedback**. It uses the same price impact as the deleveraging spiral, but here withdrawals force the sales.

Two tempting beliefs now fail:

- **"Check liquidity and solvency separately."** In a panic, the amount you must sell sets the price you get, and that price decides whether you are solvent. "Is Harbor solvent?" needs the reply "up to what withdrawal?"
- **"Solvent at normal prices means solvent."** Harbor starts with positive equity of 8. A withdrawal of 60 removes all of it, with no borrower defaulting.

Because early leavers are paid in full, a depositor who expects others to push withdrawals past 58 has a reason to leave first. That expectation can produce the very withdrawals it fears.

---

### Faded Example

Cove Bank has cash 5, bonds 95 (market value), deposits 88 and equity 12. Bonds sell in slices of 25: the first at 8% below normal, the second at 20%, the third at 25%.

> [!question] Fill the gaps
>
| Slice | Discount | Cash raised | Loss | Withdrawals paid | Equity left |
| --- | --- | --- | --- | --- | --- |
| Start | none | none | none | 5 | 12 |
| First 25 | 8% | 23 | 2 | 28 | 10 |
| Second 25 | 20% | ___ | ___ | ___ | ___ |
| Third 25 | 25% | ___ | ___ | ___ | ___ |
>
> 1. Complete the two rows.
> 2. Find $W^*$.
> 3. Does a withdrawal of 66 break Cove?
> 4. What would you wrongly conclude if you applied 8% to every sale?

> [!check]- Answer & Why
>
| Slice | Discount | Cash raised | Loss | Withdrawals paid | Equity left |
| --- | --- | --- | --- | --- | --- |
| Second 25 | 20% | 20 | 5 | 48 | 5 |
| Third 25 | 25% | 18.75 | 6.25 | 66.75 | −1.25 |
>
> **2.** Equity runs out inside the third slice, so restart from the second row: $W^* = 48 + 5\times 0.75/0.25 = \mathbf{63}$. Using the starting equity of 12 here would count the 7 already lost a second time.
>
> **3.** Yes. Paying 66 needs 18 from the third slice, so Cove sells $18/0.75=24$ and loses 6. Equity is $12-2-5-6=-1$.
>
> **4.** $W^* = 5 + 12\times 0.92/0.08 = 143$, above all deposits of 88. You would call Cove run-proof when a withdrawal above 63 breaks it.

---

### Boundary Conditions & Failure Modes

**The run-proof case.** With one constant discount, the bank survives even total withdrawal if

$$
d \le \frac{E}{\text{non-cash assets}}
$$

Selling everything then loses no more than the equity. For Harbor this limit is $8/90 = 8.9\%$. More equity raises the limit.

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Withdrawal no larger than cash | No sale happens, so the discount is irrelevant | No fire-sale loss to compute |
| $d = 0$ | The formula divides by zero | There is no fire-sale threshold |
| Books show old values | $W^*$ is too high | Mark assets to market first |
| Equity at market value is already zero or negative | The bank is insolvent before any run | Do not compute $W^*$ |
| Unsold bonds are also marked at the fire-sale price | Losses hit the whole portfolio, not only what is sold | Charge the discount on all holdings |
| A hedge issues a margin call | Cash leaves that depositors cannot have | Count the call as an extra outflow |
| Discount schedule is a guess | One $W^*$ looks more precise than it is | Run several stress scenarios |

The mark-to-market row is severe. If Harbor's **entire** bond book of 90 is repriced 10% lower, the loss is 9 and equity of 8 is gone, however little was actually sold.

**Two false comforts**

- **"The bonds are AAA."** A high rating is an opinion that default loss is unlikely. It does not promise a good price in a rushed sale, or rule out a large rate loss or a rare severe outcome.
- **"We are hedged."** A hedge can offset a change in value and still demand cash before the matching gain arrives. If Harbor owes a margin call of 10, depositors can withdraw only $58-10=48$ before equity is gone.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: Ridge Bank  
> Cash 8, bonds 112 (market value), deposits 105, equity 15. Bonds sell in slices of 30 at discounts of 10%, 20%, 30% and then 50%.
>
> 1. If every sale were at 25%, what is $W^*$?
> 2. What is the largest constant discount at which Ridge survives total withdrawal?
> 3. Using the slice schedule, what is $W^*$?
> 4. What is Ridge's equity after a withdrawal of 80?

> [!check]- Answer & Why  
> **1.** $8 + 15\times 0.75/0.25 = \mathbf{53}$. Each 1 of equity covers 3 of forced-sale cash.
>
> **2.** $15/112 \approx \mathbf{13.4\%}$. Divide by the assets that must be sold (112), not by total assets.
>
> **3.** Slice 1 raises 27 and loses 3, giving 35 paid and equity 12. Slice 2 raises 24 and loses 6, giving 59 paid and equity 6. Slice 3 would lose 9, more than 6. So $W^* = 59 + 6\times 0.7/0.3 = \mathbf{73}$.
>
> **4.** Paying 80 takes all of slice 3, which raises 21 and loses 9. Equity is $15-3-6-9=\mathbf{-3}$. Ridge was solvent before the run and is insolvent after it.

> [!question] Transfer: a life insurer  
> A life insurer lets savers cash in their policies on demand. It has cash 6 and bonds 144 (market value). It owes 130 on these policies and 8 on an interest-rate swap, due in cash today. Equity is 12.
>
> The average discount is 12% if it sells up to 50 of bonds, and 20% on the whole sale if it sells more than 50. Savers request 70.
>
> A manager says: "Our bonds are all AAA and we are not a bank. At 12% we survive, so this is only a cash-timing problem." Assess the claim and find the largest amount of policy cash-ins the insurer can pay before equity reaches zero.

> [!check]- Answer & Why  
> **The claim is wrong.** Total cash demanded is $70+8=78$, so 72 must come from sales. That requires selling more than 50 of bonds, so **20%** is the discount that applies.
>
> The sale is $72/0.8=90$, the loss is 18, and equity is $12-18=\mathbf{-6}$.
>
> The total outflow threshold is $6+12\times 0.8/0.2 = 54$. After the swap payment, savers can receive at most $54-8=\mathbf{46}$. This sale would be 60 of bonds, which is consistent with using 20%.
>
> **Why the manager erred**
>
> - The 12% price does not exist for a sale this large.
> - The method depends on demandable money and forced sales, not on being called a bank.
> - The AAA rating does not set the rushed-sale price.
> - The swap payment uses cash that savers would otherwise receive, whatever value the hedge offsets elsewhere.

---

### Retention Anchors

**Decision cues**

- "Can leave on demand" plus "must sell to pay" means compute $W^*$.
- A price quoted for a small sale means asking what a large sale would fetch.
- A margin call during a run means adding it to the outflows.

**Invariants**

$$
W^* = C + E\times\frac{1-d}{d}
$$

- Paying from cash does not change equity.
- A deeper discount lowers $W^*$.
- With slices: **withdrawals already paid + equity left** $\times (1-d)/d$, using the discount of the slice where equity runs out.

**Error traps**

- Selling only $W-C$ of bonds. You must sell $(W-C)/(1-d)$.
- Confusing a rate loss already in the market price with the extra fire-sale discount.
- Applying the first slice's discount to every sale.
- Declaring "illiquid but solvent" without saying up to what withdrawal and at what sale prices.

## Triggers: Why This Run, Why Now

## Triggers: Why This Run, Why Now

### Advance Organizer

**Where this fits.** In *The Bank That Bought Safe Bonds*, bonds that would repay in full still left a bank exposed. This unit asks why depositors run on one particular day, and how fast.

- **Hidden losses refresher:** a bond carried on the books at its old cost can be worth much less if sold today.
- **Fire-sale threshold refresher:** past a critical level of withdrawals, selling assets cheaply to pay depositors destroys all the bank's equity.

**The problem it solves.** Given an unfamiliar bank, you should be able to say *which announcement* could start a run, and whether anyone would have time to stop it.

> [!question] Entry Prediction  
> Harbor Bank has large bond losses, published in a footnote three months ago. Nobody reacted. Most of its deposits are uninsured money from firms that know each other.
>
> 1. Which news is most likely to start a run?
>    - A. The same footnote appears again in the annual report.
>    - B. "We sold bonds at a loss and will sell new shares to fill the gap."
>    - C. "Quarterly profit fell 5%."
> 2. If a run starts, will management have weeks, days or hours?

> [!check]- Answer & Why  
> **B, with possibly only hours to a few days.** B may reveal little new loss, but it says the bank *needs cash and capital now*. It also gives everyone the same reason to look on the same day. A repeats a known fact without any sign of urgency. C is bad news, but by itself it gives little reason to doubt that deposits will be repaid.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: Silicon Valley Bank (SVB), March 2023

Interest rates rose sharply in 2022, so SVB's long-term bonds lost market value. Its customers were mostly young technology firms and the investors who fund them (**venture capital** firms).

| When | What was true or announced |
| --- | --- |
| End of 2022 | About $15 billion of unrealized loss on held-to-maturity bonds, against about $16 billion of equity. This was already public. |
| End of 2022 | About 94% of deposits were uninsured. |
| Wed 8 March | SVB announced it had sold about $21 billion of *other* bonds at an after-tax loss of about $1.8 billion, and planned to sell about $2.25 billion of new shares. |
| Thu 9 March | About $42 billion was withdrawn, roughly a quarter of all deposits. |
| Fri 10 March | Over $100 billion more was expected to leave. Regulators closed the bank. |

The bonds sold on 8 March were already carried at market value. The announcement's force came less from a new loss than from what it **signalled**: the bank needed cash and new capital.

A **run trigger signal** is public news (or a rumor) that leads many depositors to act at about the same time. It makes them doubt the bank can repay, expect others to leave, or both.

#### Worked example: Cedar Bank ($ millions)

|  | On the books | At today's market value |
| --- | --- | --- |
| Cash | 15 | 15 |
| Bonds | 85 | 79 |
| Uninsured deposits | 60 | 60 |
| Insured deposits | 30 | 30 |
| **Equity** | **10** | **4** |

Rates rose 2 percentage points and Cedar's bonds have a modified duration of about 3.5. The price fall is therefore about $3.5 \times 2\% = 7\%$, or roughly 6.

Assume a fire-sale discount $d = 10\%$: each bond worth 1.00 today raises only 0.90 in a rushed sale.

**Step 1: How much can leave before equity is gone?** *Why: this is the line that turns a cash problem into a solvency problem.*

To raise 0.90 of cash, Cedar gives up 1.00 of bonds and loses 0.10. So each dollar raised by sales costs $d/(1-d) = 1/9$ of a dollar of equity. Cash of 15 is free to use, and equity of 4 covers $4 \times 9 = 36$ of sales proceeds.

$$
\text{critical withdrawal level} = 15 + 36 = 51
$$

**Step 2: How much money is likely to run?** *Why: a threshold only matters if enough money can reach it.* Uninsured deposits are 60, which exceeds 51.

**Step 3: What does a full run do?** *Why: to see whether fear can make itself true.* Raising $60 - 15 = 45$ loses $45/9 = 5$. Equity goes from $+4$ to $-1$.

Cedar was solvent if everyone stayed, and insolvent if the uninsured left.

**Step 4: What belief starts it?** *Why: depositors act on what they think equity is.* To survive all 60 leaving, Cedar needs equity of

$$
(60 - 15) \times \tfrac{1}{9} = 5
$$

A signal is dangerous if it makes depositors think equity **could be below 5**.

#### The second ingredient: not knowing

Depositors cannot inspect every asset. **Uncertainty about asset quality** means they see a *range* of possible values, and the bad end of that range can be enough.

Take a firm with $10,000,000 uninsured. Suppose moving it costs $500, and staying carries a 5% chance of a 20% loss.

$$
\text{expected loss from staying} = 0.05 \times 0.20 \times 10{,}000{,}000 = 100{,}000
$$

Leaving costs $500, while staying has an expected cost of $100,000. The firm does not need to believe failure is likely. It only needs to be unable to rule it out. A fully insured depositor, expecting no loss, has far less reason to move.

#### The third ingredient: speed

**Run speed** is how much money leaves per unit of time. Suppose Cedar's managers need 48 hours to find new investors, and 8 leaves every hour.

| Hour | Total withdrawn | Equity left | State |
| --- | --- | --- | --- |
| 1 | 8 | 4.00 | Paying from cash |
| 2 | 16 | 3.89 | Cash gone, sales begin |
| 4 | 32 | 2.11 | Losses mounting |
| 6 | 48 | 0.33 | Almost no equity |
| 7 | 56 | −0.56 | **Insolvent** |

The 48-hour rescue plan is 41 hours too late.

#### Representational: the loop

```mermaid
flowchart TD
    S["Trigger signal"] --> B["Depositors lower the worst value they think possible"]
    S --> O["Depositors expect others to leave"]
    H["Hidden losses and unclear asset quality"] --> B
    B --> W["Uninsured money withdraws"]
    O --> W
    N["Connected depositors and fast transfers"] -->|raise run speed| W
    W --> F["Cash runs out and assets are sold cheaply"]
    F --> E["Equity falls"]
    E -->|confirms the fear| B
```

#### Abstract: the Doubt, Exit, Crowd rule

Let $R$ be the money likely to run, $C$ cash, and $d$ the fire-sale discount. The equity needed to survive all of $R$ leaving is

$$
E_{\text{needed}} = (R - C)\times\frac{d}{1-d}
$$

To predict a trigger, ask three questions:

1. **Doubt:** could this news make depositors believe equity might be below $E_{\text{needed}}$?
2. **Exit:** is there much money that stands to lose and can leave quickly?
3. **Crowd:** will its owners hear the news together and watch one another?

Three yes answers mean high run risk. This is a screening rule, not a guarantee of what people will do.

> [!question] Faded Example: Lakeside Bank  
> Cash 20. Bonds are on the books at 100 and worth 94 today. Deposits are 110, of which 44 are uninsured and connected. $d = 20\%$.
>
> **Given:** market-value equity is $20 + 94 - 110 = 4$.
>
> **You complete:** (a) find $E_{\text{needed}}$; (b) pick the most dangerous announcement:
>
> - A. "We are renovating our branches."
> - B. "We are selling bonds to meet withdrawals and looking for new investors."
> - C. "We reduced office supply costs."

> [!check]- Answer & Why  
> (a) $(44-20)\times 0.20/0.80 = 6$. Equity of 4 is below 6, so a run by all 44 would leave Lakeside insolvent.
>
> (b) **B.** It points to the losses (Doubt), tells depositors that others are already leaving (Crowd), and reaches a bank with 44 of runnable money (Exit). A and C change no belief about repayment.

---

### First-Principles Mechanism & Misconceptions

**Why can old information start a run?** Public is not the same as noticed. And even a depositor who noticed may wait while believing that others will wait. A vivid announcement changes what each person thinks *everyone else* is now looking at. Under first-come, first-served payout, that matters because being early is valuable.

**Boundary conditions.** Under the simple assumptions used here (known $R$ and $d$):

- If equity certainly exceeds $E_{\text{needed}}$, a run by $R$ cannot by itself make the bank insolvent.
- If equity is below zero before anyone leaves, the bank is already insolvent. The run only exposes it and changes who gets paid.
- In between, beliefs can decide the outcome.

In real panics, $d$ can worsen as sales grow (price impact), and more money may run than expected. Both make the safe zone smaller.

#### Misconception: "A run builds slowly, so we can respond once it starts."

> [!question] Predict  
> A bank plans to raise new capital "if withdrawals become serious." What assumption could break this plan?

> [!check]- Answer & Why  
> It assumes the time needed to raise capital is shorter than the time the run takes to cross the threshold. Cedar needed 48 hours but crossed it in 7.

**Refute.** Washington Mutual lost about $16.7 billion over roughly 10 days in 2008. SVB lost about $42 billion in **one day** in 2023. A Federal Reserve review of SVB pointed to its concentrated, connected depositors, social media and fast banking technology.

**Repair.** Defences must exist *before* the signal: more usable cash, less flighty money, smaller exposure to losses, and capital raised before it is urgently needed. Not every outflow is this fast. Scattered, insured, inactive depositors often leave slowly, if at all.

#### Misconception: "It was only illiquid, not insolvent."

Cedar could raise enough cash to pay all 60. Doing so left it with bonds worth 29 to cover 30 of remaining deposits. The method of getting liquidity destroyed solvency. During a panic, you cannot judge one without the other.

---

### Contrasting Cases

| Case | Doubt | Exit | Crowd | Prediction |
| --- | --- | --- | --- | --- |
| **A. SVB-like:** large rate losses, sale announced | High | Mostly uninsured | Tightly connected | Fast run |
| **B. Town bank:** similar losses relative to equity, small insured savers | Losses are real | Little money at risk | Weakly connected | Run unlikely; possible slow drain |
| **C. AAA holdings:** news that the underlying loans are failing | Value hard to judge | Large uninsured firms | Same industry | Run risk high |
| **D. Rate-hedged bank:** news that its main borrowers are in trouble | Credit losses uncertain | Large uninsured firms | Connected | Run risk high despite the hedge |
| **Non-example:** profit dips at a bank whose equity far exceeds $E_{\text{needed}}$ | Low | Some | Some | Bad news, not a likely trigger |

**Why C matters:** AAA does not mean "no severe loss." A top-rated slice of a loan pool relies on assumptions about how many borrowers fail together. If a common shock breaks those assumptions, losses can pass the slice's attachment point and then rise steeply.

**Why D matters:** an interest-rate swap can offset losses from rising rates. It does not repay a failed loan. The hedge also carries its own risks, such as the other party failing or a sudden need to post cash. Hedging changes risk; it does not remove all of it.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain how an announcement containing little new information can make a solvent bank insolvent. Use at least four causal links.

> [!check]- Answer & Why  
> The announcement draws attention to a loss or a need for cash. Each uninsured depositor doubts repayment and expects others to leave. Early withdrawal becomes the safer choice. Withdrawals use up cash and force cheap sales. Those sales create losses that consume equity, which confirms the fear.

> [!question] 2. Discrimination  
> Two banks announce the same loss. In each, deposits and equity are the same size. Bank P has thousands of insured households. Bank Q has 40 uninsured firms funded by the same investors. Which is more exposed to a fast run, and why is the loss size not enough to decide?

> [!check]- Answer & Why  
> **Bank Q.** It has money that stands to lose (Exit) and a small, connected group that can act together (Crowd). The loss helps create Doubt, but run risk also depends on who holds the deposits and how they learn what others are doing.

> [!question] 3. Novel transfer: Orchard Bank  
> At market value: cash 30, securities and loans 150, uninsured deposits 80 (mostly commercial property firms), insured deposits 91, equity 9. Assume $d = 10\%$. Part of the securities are AAA slices of office-building loan pools.
>
> (a) Are today's known values enough for a run by all 80 to cause insolvency?  
> (b) Name an announcement that could start a run, and justify it with numbers.

> [!check]- Answer & Why  
> (a) $E_{\text{needed}} = (80-30)\times\frac{1}{9} \approx 5.6$. Equity is 9, so **not on known values**.
>
> (b) For example: "Office buildings backing many loan pools have fallen sharply in value." Depositors only need to think an extra loss above about $9 - 5.6 = 3.4$ is possible. The AAA slices are hard to value and can suffer cliff losses. The depositors also share the property exposure, so they are likely to notice together.
>
> An announcement that clearly showed the possible loss was below 3.4 would weaken the case for running, if depositors believed it.

> [!question] 4. Spiral link  
> "SVB's bonds were safe because they would repay in full at maturity." What is right about this, what is missing, and how does the difference between sticky and flighty money settle it?

> [!check]- Answer & Why  
> It is right about **repayment value**, assuming no default. It misses **market value**, which matters if bonds must be sold or borrowed against before maturity. Sticky deposits can let a bank wait for repayment. Flighty deposits can demand cash first, turning an unrealized loss into a realized one.

---

### Retention Anchors

**Primitives**

- **Run trigger signal:** news that gets many depositors to act together.
- **Uncertainty about asset quality:** depositors cannot rule out the bad end of the value range.
- **Run speed:** money leaving per unit of time.

**Causal edges**

- Signal → doubt and expected withdrawals → uninsured money leaves.
- Withdrawals beyond cash → cheap sales → lower equity → more doubt.
- Connected depositors and fast transfers → higher run speed → less time to respond.

**The test:** Doubt, Exit, Crowd. Compare believable equity with $(R-C)\,d/(1-d)$.

**Refuted**

- "We can respond once it starts." The run may cross the threshold first.
- "Illiquid is separate from insolvent." In a panic, raising cash can destroy equity.
- "AAA means little tail risk." A top-rated slice can still suffer a cliff loss.
- "Hedged means safe." A hedge covers particular risks and can bring others.

## Runs Without Tellers: Repo and Money Funds

## Runs Without Tellers: Repo and Money Funds

### Advance Organizer

**Where you are.** You have seen why a healthy bank can be run: its lenders can leave faster than it can turn assets into cash at full value. This unit applies the same logic to two places with no counter and no queue.

**What you already have:**

- **Repo** is a short loan secured by an asset. The **haircut** is the share of the asset's value the lender will *not* lend against, so a 5% haircut on a $100 bond gets you $95.
- **The fire-sale threshold** is the point where withdrawals exceed what can be raised without selling assets at a discount, and the losses from selling start eating equity.

**Problem this solves.** Given a firm with no depositors, you should be able to say whether it can be run, how much cash the run demands, and whether it survives.

> [!question] Entry Prediction  
> A firm owns $100 of bonds, funded by a $95 overnight repo loan (5% haircut) and $5 of its own money. It has no spare cash. Tomorrow the lender is willing to keep lending, but at a 10% haircut.
>
> Has anything been "withdrawn"? Does the firm have to do anything? Commit to an answer before opening.

> [!check]- Answer & Why  
> Yes, $5 has been withdrawn. The firm must repay yesterday's $95 but can re-borrow only $90 against the same bonds. The missing $5 has the same effect as a depositor taking out $5, even though the lender never "left". The firm must find cash today, and here that means selling bonds.

### Concrete-to-Abstract Model

#### Two cases from 2008

**Bear Stearns, March 2008.** Bear was an investment bank (a firm that trades and underwrites securities) and did not live on ordinary household deposits. It relied heavily on short-term borrowing from institutions. Over about four days, lenders pulled back and clients withdrew balances, and its cash pool fell from roughly $18 billion to about $2 billion. It agreed to be sold within days.

**Reserve Primary Fund, September 2008.** A **money market fund** pools investors' cash and buys very short-term debt. Each share is meant to stay worth $1.00, so investors treat it much like a bank account, but it carried no deposit insurance.

This fund held about $785 million of short-term IOUs from Lehman Brothers, a little over 1\% of its assets. Lehman filed for bankruptcy on 15 September. Investors rushed to hand back shares, and on 16 September the fund said a share was worth $0.97. This is called **breaking the buck**. Investors then pulled roughly $300 billion from similar funds within about a week.

#### Three new names for one mechanism

- A **wholesale funding run** happens when large institutional lenders, holding short-term claims, stop renewing them or demand much tougher terms.
- A **haircut run** is a wholesale run through repo: lenders raise haircuts, so the same collateral raises less cash. Refusing to renew at all works like a 100% haircut.
- **Money market fund redemptions** are investors handing shares back for cash. In a run they arrive together, and the fund must use up cash, sell assets, or stop buying new debt.

|  | Bank deposit run | Repo haircut run | Money fund redemption run |
| --- | --- | --- | --- |
| Who provides the money | Depositors | Institutions lending against collateral | Fund shareholders |
| How they pull out | Withdraw | Raise the haircut or refuse to renew | Redeem shares |
| Why go early | Cash is paid first come, first served | Avoid being left to sell falling collateral | Get $1.00 before the price is cut |

A repo lender has collateral, so why run? If the borrower fails, the lender is left holding bonds it may have to sell into a falling market. Refusing tonight's renewal is cheaper than finding that out.

#### The loop

```mermaid
flowchart TD
    A["Doubt about what the collateral is worth"] --> B["Repo lenders raise haircuts or refuse to renew"]
    B --> C["Borrower has a cash gap"]
    C --> D["Forced sale of bonds"]
    D --> E["Price falls"]
    E --> F["Borrower equity shrinks"]
    E --> A
    F --> A
    M["Money fund investors redeem"] --> N["Fund stops renewing short-term IOUs it holds"]
    N --> G["Companies and banks that issued them have a cash gap"]
    G --> D
```

#### The invariant

> A run is possible when **funding can leave faster than assets can be turned into cash at full value**, and **leaving early pays**. Deposits are one example of such funding, not the definition.

With prices unchanged, the cash a haircut rise demands is

$$
\text{Cash demanded} = (h_{\text{new}} - h_{\text{old}}) \times V
$$

where $h$ is the haircut and $V$ is the collateral value. In the prediction: $(0.10 - 0.05) \times 100 = 5$.

### Worked → Faded Practice + Misconception Repair

#### Worked example: a haircut run on Harbor Securities

Harbor is a made-up firm. All amounts are in millions.

| Assets |  | Liabilities and equity |  |
| --- | --- | --- | --- |
| 100 bonds at $1.00 | $100 | Overnight repo (5% haircut) | $95 |
| Cash | $3 | Equity | $8 |
| **Total** | **$103** | **Total** | **$103** |

Assume every bond would repay in full if held to maturity.

**Step 1: find the cash gap.** The haircut rises to 10%.  
Harbor can now borrow $0.90 \times 100 = 90$, but owes 95. The gap is $5. Cash covers $3, leaving **$2**.

*Why:* the old loan is due in full, while the new loan depends on the new haircut.

**Step 2: find the sale needed if the price held at $1.00.**  
Selling $1 of bonds brings in $1 but removes $0.90 of borrowing power. The net gain is only $0.10, the haircut.

$$
\text{Bonds to sell} = \frac{2}{0.10} = 20
$$

*Why it matters:* a $2 hole forces a $20 sale. High leverage turns small gaps into large sales.

**Step 3: add the fire-sale price.** Selling pushes the price to $0.96, for sold and unsold bonds alike. Let $k$ be the number sold. Sale proceeds plus new borrowing, plus the $3 cash, must repay $95:

$$
0.96k + 0.90 \times 0.96 \times (100 - k) + 3 = 95
$$

Solving gives $k = 58\tfrac{1}{3}$.

*Why so much larger:* the lower price also shrinks what the *unsold* bonds can borrow.

**Step 4: check solvency.**

| After round 1 | Amount |
| --- | --- |
| Bonds: $41\tfrac{2}{3} \times 0.96$ | $40 |
| Repo: $0.90 \times 40$ | $36 |
| Cash | $0 |
| Equity | $4 |

Harbor is still solvent, but it has lost half its equity and all its cash.

#### Your turn: round 2

> [!question] Faded step  
> Lenders see falling prices and raise the haircut to **20%**. The bond price drops to **$0.84**. Harbor holds $41\tfrac{2}{3}$ bonds, owes $36 and has no cash.
>
> 1. How much can it borrow now, and what is the gap?
> 2. Can selling bonds close the gap?
> 3. Is Harbor illiquid, insolvent, or both?

> [!check]- Answer & Why
>
> 1. The bonds are worth $41\tfrac{2}{3} \times 0.84 = 35$. New borrowing is $0.80 \times 35 = 28$, so the gap is $36 - 28 = 8$.
> 2. No. Selling **every** bond raises only $35 against $36 owed.
> 3. Both. It cannot pay today (illiquid), and its assets are now worth less than its debt (equity is $-1$, insolvent).
>
> **Why:** at the start, patient holding would have produced $100 of bond repayments plus $3 of cash against $95 of debt. No bond defaulted. Forced selling at low prices turned a funding problem into a permanent loss. During a panic, you cannot judge solvency without asking what prices the run will force.

#### Why a money fund's early leavers hurt the rest

A toy fund has 100 shares. It holds $98.80 of good assets and $1.20 of IOUs that have just become worthless. A share is truly worth $0.988, but the fund has not yet cut the price from $1.00. Assume good assets can be turned into cash at full value.

If $X$ shares are redeemed at $1.00, each remaining share is worth:

$$
\frac{98.8 - X}{100 - X}
$$

| Shares redeemed | Value of each remaining share |
| --- | --- |
| 0 | $0.988 |
| 20 | $0.985 |
| 60 | $0.970 |

Each leaver takes $1.00 for something worth less, so the **whole $1.20 loss stays with fewer people**. That is why leaving early pays.

> [!question] Faded step  
> What is each remaining share worth after 80 redemptions? What changes if the fund must sell good assets below full value to pay them?

> [!check]- Answer & Why  
> $\frac{98.8 - 80}{100 - 80} = \frac{18.8}{20} = 0.94$, so $0.94.
>
> With discounted sales it is lower still, because stayers bear the sale losses on top of the $1.20. The reward for leaving first grows, which gives still more investors a reason to redeem.

#### Misconception repair

**"Only deposit-taking banks can suffer runs."** False. Bear faced a wholesale run, Harbor a haircut run, and the Reserve fund a redemption run. None needs a teller. Each has short-term money that can leave before the assets can safely become cash.

**"AAA collateral is safe to borrow against."** A AAA rating is an opinion that default loss is very unlikely. It does not promise a stable price or a stable haircut. Some AAA slices of securitized loan pools take their losses mainly in crises, exactly when lenders are most nervous. Economists Gorton and Metrick found that average haircuts on a set of securitized bonds in one part of the repo market rose from about zero in early 2007 to about 45% in late 2008.

Not every repo market behaved this way. Where a middle agent held the collateral, haircuts moved much less, and troubled firms such as Lehman tended to lose lenders outright. Look for **both** higher haircuts and refusal to renew.

**"A hedged firm is protected."** A swap can offset losses caused by interest-rate changes. It does not force a repo lender to renew, hold a haircut steady, or stop a credit spread from widening.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A colleague says: "Our lender has good collateral from us, so it has no reason to run, and we have no depositors anyway." Explain in three or four sentences why this is wrong.

> [!check]- Answer & Why  
> A strong answer links these steps:
>
> - Collateral protects the lender only to the extent it can be sold for enough.
> - When its value is uncertain, the lender is safer raising the haircut or not renewing.
> - Either action creates a cash gap for the borrower, just as a withdrawal would.
> - Filling the gap by selling can push prices down, giving lenders more reason to pull back.
>
> Deposits are not required. Short-term funding and a reward for leaving early are what matter.

> [!question] 2. Apply it to a new firm  
> Quarry Capital holds 200 AAA-rated bonds priced at $1.00, plus $6 cash. It owes $190 in overnight repo (5% haircut). Its interest-rate risk is fully hedged with a swap. The haircut rises to 10%.
>
> a. How many bonds must it sell if the price holds at $1.00?  
> b. How many if the price of all its bonds falls to $0.96 because of fire selling?  
> c. What is its equity after (b)? Does the rating or the hedge stop the run? Assume the price fall comes from selling pressure, not from a change in benchmark interest rates.

> [!check]- Answer & Why  
> **a.** New borrowing is $0.90 \times 200 = 180$, so the gap is 10. Cash covers 6, leaving 4. Sell $\frac{4}{0.10} = 40$ bonds. You divide by the haircut because each $1 sold adds only $0.10 net.
>
> **b.** Solve $0.96k + 0.90 \times 0.96 \times (200 - k) + 6 = 190$. This gives $k \approx 117$ bonds, more than half the portfolio.
>
> **c.** Starting equity is $206 - 190 = 16$. The 4% price fall costs $200 \times 0.04 = 8$, leaving **$8**. Neither the rating nor the hedge stops it. The rating does not control the haircut, and the swap covers benchmark-rate moves, not fire-sale discounts or lost funding. Quarry survives this round with half its equity gone.

> [!question] 3. Trace a new path  
> A lender to car buyers has no deposits and no repo. It funds five-year car loans by issuing 30-day IOUs, mostly bought by money funds. Those funds suddenly face heavy redemptions. Can the car lender be run even if every borrower is paying on time?

> [!check]- Answer & Why  
> Yes. The funds need cash, so they stop buying new IOUs when the old ones mature. The car lender must repay within 30 days, while its loans return cash over five years. It must use spare cash, find another lender, or sell loans, possibly at a discount.
>
> **Why:** on-time borrowers do not make cash arrive early. If forced sales lose more than its equity, illiquidity becomes insolvency.

### Retention Anchors

**Core primitives**

- **Wholesale funding run:** institutions stop renewing short-term money or toughen its terms.
- **Haircut run:** a higher haircut acts as a withdrawal.
- **Money market fund redemptions:** shareholders leave together, and the fund stops supplying money to others.

**Causal edges**

- Doubt → higher haircut → cash gap → forced sale → lower price → more doubt.
- Redeeming at $1.00 when a share is worth less → loss concentrates on stayers → more redemptions.
- Fund redemptions → less buying of short-term IOUs → issuers face their own cash gap.

**Boundary conditions**

- Funding locked in until the assets repay cannot run in this way.
- Assets that can quickly be sold at full value can meet withdrawals without fire-sale losses. This does not repair losses that already exist.
- A money fund share price that moves with asset values weakens the reward for leaving early. It does not remove it if paying leavers imposes sale costs on stayers.
- A haircut rise need not cause failure. Survival depends on spare cash, sale prices and equity.

**Next:** what can interrupt this loop, and where those interruptions fail.

## Circuit Breakers and Their Limits

## Circuit Breakers and Their Limits

### Advance Organizer

**Where you are.** This is Chapter 7, *When Illiquidity Becomes Insolvency*. You can already explain how a run starts and grows. Now you choose what could stop it.

- **Why this run, why now (ch07.it03):** a run starts when news gives people a reason to doubt, and a reason to move before others do.
- **Runs without tellers (ch07.it04):** repo lenders can run by raising haircuts or refusing to renew loans, and money fund investors can run by cashing in their shares.

**The problem.** In March 2023, depositors tried to pull about $42 billion from Silicon Valley Bank in a single day. Rising interest rates had already cut the market value of its long-term bonds, and much of its money was uninsured. Which tool could have helped, and what could that tool *not* do?

A **circuit breaker** here means any step that interrupts a run. There are four:

| Tool | Plain meaning |
| --- | --- |
| **Deposit insurance** | An insurer promises to repay deposits up to a limit |
| **Emergency lending against collateral** | A central bank (the bank that lends to banks) lends cash and holds the borrower's assets as security |
| **Redemption gate** | A rule that temporarily limits or stops withdrawals. A *redemption* is cashing in your share of a fund |
| **New equity** | Investors pay in cash for an ownership share, with no promise of repayment |

> [!question] Entry Prediction  
> All amounts are in $ millions. Two banks each owe 92. If nobody forces a sale, Bank A's assets are worth 100 and Bank B's are worth 90. A central bank lends each one enough to pay every depositor who wants to leave. Which bank is now repaired?

> [!check]- Answer & Why  
> **Neither bank's equity changed.** A loan adds cash and adds an equal debt. Bank A keeps its equity of $100 - 92 = 8$, so the loan lets it survive without destroying that value. Bank B still has equity of $90 - 92 = -2$. The loan changed *who* it owes, not *how much more* it owes than it owns.

### Concrete-to-Abstract Model

#### One bank, one run

Bank A holds cash of 10 and loans worth 90 if kept to maturity. It owes depositors 92, so equity is 8.

Half the deposits are insured **sticky money**, which tends to stay. The other 46 is uninsured **flighty money**, which tends to leave at bad news (ch04.it04). If loans must be sold in a hurry, they fetch only 80% of their held value.

Suppose all 46 of flighty money leaves:

1. Cash pays 10, leaving 36 to raise.
2. Raising 36 means selling loans worth $36 / 0.8 = 45$, a loss of 9.
3. Assets left are $90 - 45 = 45$. Deposits left are $92 - 46 = 46$.
4. Equity is $45 - 46 = -1$.

A bank that was solvent before the run is insolvent after it.

#### Where the line sits (ch07.it02)

Each 1 raised by fire sale destroys $1/0.8 - 1 = 0.25$ of equity. Equity of 8 can therefore survive raising $8 / 0.25 = 32$ by sales. Adding the 10 of cash, the **fire-sale threshold** is 42 of withdrawals. The run of 46 crosses it.

So you cannot judge solvency apart from liquidity during a panic. Whether Bank A is solvent depends on how many people leave, and how many leave depends partly on whether they think it is solvent.

#### The diagnosis map

```mermaid
flowchart TD
    A["Run, or threat of a run"] --> B{"Would assets held without forced sales cover all debts?"}
    B -->|"Yes"| C["Cash timing problem"]
    B -->|"No"| D["True value shortfall"]
    B -->|"Cannot tell yet"| E["Uncertain: buy time and inspect"]
    C --> F["Insurance: removes the reason to rush"]
    C --> G["Emergency loan: supplies cash without fire sales"]
    C --> H["Gate: slows exits, but may trigger them"]
    D --> I["New equity fills the hole"]
    D --> J["Otherwise someone must take the loss"]
    E --> G
    E --> I
```

#### The invariant

$$
\text{equity} = \text{true value of assets} - \text{debts}
$$

To repair a shortfall, something must raise assets without raising debts by as much, or must cut debts.

- **New equity** raises assets and adds no debt.
- **An emergency loan** raises both equally.
- **A gate** changes only the timing of payments.
- **Insurance** changes who bears a loss if the bank fails. The insurer may pay the depositor, but the bank is still short.

A loan or gate can *prevent* a shortfall that fire sales would have created. Neither can *fill* one that already exists.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: the same loan, two banks

The central bank applies a 10% haircut, so it lends 90 for every 100 of collateral. Ignore interest for now.

| Step | Bank A (loans worth 90) | Bank B (loans worth 80) | Why this step |
| --- | --- | --- | --- |
| Before the run: equity | $10+90-92=8$ | $10+80-92=-2$ | Diagnose before prescribing |
| Cash still needed | $46-10=36$ | $46-10=36$ | Cash is used first |
| Collateral to pledge | $36/0.9=40$ | $36/0.9=40$ | The haircut protects the lender |
| Debts after | $46+36=82$ | $46+36=82$ | The loan replaces departed deposits |
| Assets after | $90$ | $80$ | Nothing had to be sold |
| Equity after | $+8$ | $-2$ | The loan cannot move equity |

For Bank A, the loan is a real rescue, because it avoids the loss of 9.

For Bank B, look at who pays. If it closes after the loan, the central bank is repaid its 36 first, out of the collateral. That leaves $80 - 36 = 44$ for the 46 of depositors who stayed. The 46 who left were paid in full, and the whole shortfall of 2 now falls on those who remained.

**Refuted: "Emergency loans cure insolvency."** They cure a lack of cash. For an insolvent bank they can buy time, while letting early leavers escape the loss.

A classic guide, linked to the writer Walter Bagehot, is to lend freely to *solvent* firms, against good collateral, at a penalty (higher than normal) interest rate. The hard part is that in a panic, "solvent" is an estimate. If Bank A's loans were thought to be worth somewhere from 78 to 88, the range would straddle the 82 needed to cover its debts.

#### Faded practice

> [!question] Your turn  
> Bank C has cash of 15 and bonds worth 105 if held. It owes 111. Withdrawals of 45 arrive. A fire sale fetches 75%. The central bank's haircut is 20%.
>
> Step 1 (done for you): equity before the run is $15 + 105 - 111 = 9$.
>
> Step 2: With no help, what is equity after the run?
>
> Step 3: With an emergency loan, how much collateral is pledged, and what is equity?
>
> Step 4: Suppose the bonds are truly worth only 90. How much new equity is needed just to reach zero?

> [!check]- Answer & Why  
> **Step 2:** The bank raises $45 - 15 = 30$ by selling bonds worth $30/0.75 = 40$, a loss of 10. Equity is $9 - 10 = -1$. The run itself creates the insolvency.
>
> **Step 3:** It borrows 30 and pledges $30/0.8 = 37.5$. Equity stays at 9, because nothing is sold at a discount.
>
> **Step 4:** Equity is $15 + 90 - 111 = -6$, so it needs at least 6. Reaching zero leaves no cushion against the next loss, so a real rescue would need more.

#### Gates: a lock that can start a rush

Suppose a money fund says it *may* freeze withdrawals if its ready cash falls below 30% of the fund. Ready cash is now 32%.

You can leave today, or stay and earn 1 extra. If the gate shuts while you are still in, being locked out of your money costs you 4. With gate probability $p$, the expected value of staying is:

$$
(1-p)(1) - p(4) = 1 - 5p
$$

Staying is worse than leaving once $p > 0.2$. Each departure drains ready cash, which raises $p$, which gives the next investor more reason to go.

**Refuted: "A gate can only calm investors."** A gate that people can see coming rewards leaving before it shuts. In March 2020, studies found that outflows from some US money funds sped up as their ready assets neared the 30% level tied to gates. In 2023 the US regulator (the SEC) removed that gate provision.

A gate that has already shut does stop the cash leaving, and can prevent fire sales. It also traps people who need their money, and may make investors in similar funds leave early.

#### Protection changes behaviour: moral hazard

**Moral hazard** means that someone shielded from the downside of a risk has more reason to take it.

A bank's owners have equity of 2. A gamble wins 10 or loses 10, with equal chances. Owners cannot lose more than their 2, so an insurer covers the other 8 of any loss.

| Who | Expected value |
| --- | --- |
| Owners | $0.5(10) + 0.5(-2) = +4$ |
| Insurer | $0.5(0) + 0.5(-8) = -4$ |
| Both together | $0$ |

The gamble creates no value, yet the owners want it. Insured depositors have little reason to object, leave or demand higher interest.

Limits on coverage, penalty rates, haircuts, supervision and making owners lose first all reduce moral hazard. Some of those limits also leave more money able to run. That is the trade-off.

#### Two shortcuts that fail in a panic

- **"The collateral is rated AAA, so the tail risk is low."** A top rating does not fix the price or the haircut in a crisis. A AAA slice of a loan pool can suffer a cliff loss if many borrowers default together.
- **"The bank hedged, so it is safe."** A rate hedge can shrink losses from rising rates. It does not stop depositors leaving, and margin calls on the hedge can demand cash. Basis risk and counterparty risk also remain.

#### What real cases show

| Case | What happened | Limit it shows |
| --- | --- | --- |
| Northern Rock, UK, 2007 | Queues formed after emergency central bank support became public; a government guarantee followed | A loan can be read as a distress signal |
| Credit Suisse, 2023 | A central bank credit line of up to 50 billion Swiss francs was followed within days by a takeover by UBS | Cash alone may not restore confidence |

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In your own words, why can an emergency loan save one bank from insolvency and yet do nothing for another?

> [!check]- Answer & Why  
> A loan adds equal amounts of cash and debt, so it never changes equity by itself. If assets held without forced sales exceed debts, the loan avoids fire sales that would have destroyed that surplus. If assets are already worth less than debts, there is no surplus to protect. The gap remains, and someone must still pay for it.

> [!question] 2. New case  
> Bank D has cash of 5, government bonds worth 30 and business loans worth 65. It owes 94. Withdrawals of 40 arrive. The central bank accepts **only government bonds**, with a 5% haircut. Loans sold in a hurry fetch 70%.
>
> (a) Does it survive the run solvent?  
> (b) What if the loans fetch only 40%?  
> (c) In case (b), name a tool that repairs the damage, and one that only delays it.

> [!check]- Answer & Why  
> Equity starts at $5 + 30 + 65 - 94 = 6$. Borrowing is capped at $30 \times 0.95 = 28.5$. With cash, that gives 33.5, so 6.5 must still be raised by selling loans.
>
> **(a)** Selling $6.5/0.7 \approx 9.29$ of loans loses about 2.79. Equity is about $+3.21$, so it survives solvent. The loan helped, but the limit on acceptable collateral still forced a sale.
>
> **(b)** Selling $6.5/0.4 = 16.25$ loses 9.75. Equity is $6 - 9.75 = -3.75$.
>
> **(c)** New equity of more than 3.75 would restore positive equity, and raising enough before the sale could avoid the fire sale altogether. A gate only delays payment. Once the loss from the sale has happened, a gate cannot reverse it. Imposed *before* the sale, it could have prevented the loss, at the cost of trapping depositors.

### Retention Anchors

**Core primitives**

- **Emergency lending against collateral:** cash now, an equal debt, limited by the collateral and its haircut.
- **Redemption gate:** changes the timing of exits, not the value of assets.
- **Moral hazard:** protection from losses invites more risk.

**Causal edges**

- Run → fire sale → loss of equity → insolvency → more reason to run.
- Credible insurance → less reason to rush → fewer forced sales.
- Expected gate → leave before it shuts → gate becomes more likely.
- Loan to an insolvent bank → early leavers paid in full → those who remain carry the gap.

**Boundary conditions**

- Ask first: *would the assets cover the debts without forced sales?* Then ask how sure you are.
- A loan at an unusually cheap rate, or lending more than collateral is worth, can hand value to the borrower. That is a subsidy, with the lender bearing cost or risk.
- New equity fills a gap only if enough investors are willing to supply it, which is hardest when the gap is largest or unknown.
- Insurance calms only those it covers, and only if they believe the promise.

## Diagnose a Run Unaided

## Diagnose a Run Unaided

### Advance Organizer

Start with three failures, told in plain words.

| Wreck | What happened | What made it deadly |
| --- | --- | --- |
| **Silicon Valley Bank, 2023** | Rates rose, so its long-term bonds lost value. At the end of 2022, the unrecorded loss on bonds it planned to keep was about $15 billion, against about $16 billion of equity. | On 9 March 2023, depositors tried to withdraw $42 billion. It was closed the next day. |
| **The 2007–08 credit turn** | Easy lending reversed. Some mortgage investments with top ratings fell sharply in price. | Short-term lenders stopped renewing loans. |
| **UK pension hedges, 2022** | Government bond yields jumped, and hedges built with borrowed money demanded cash within days. | Funds sold bonds to raise cash, which pushed prices down further until the Bank of England stepped in. |

All three follow the skeleton from *One Skeleton, Three Wrecks*: a risk taken, borrowing that magnifies it, and a sudden need for cash.

**Goal.** Given an institution in the middle of a run, you will produce:

1. How long it can keep paying.
2. Whether its equity survives.
3. The cheapest offered rescue that actually works.

**Use this procedure when** someone can demand cash faster than the institution's assets naturally turn into cash. The demand may come from depositors, short-term lenders or a margin call (a demand for cash to cover a loss on a contract).

**Refresher.** From *Circuit Breakers and Their Limits*: emergency loans, redemption gates and deposit insurance can buy time or calm a rush, but they do not restore value already lost.

**Two new terms**

- **Liquidity survival horizon:** how long the institution can pay every cash demand on time, under a given stress, using only cash it can actually get by then.
- **Solvency-under-stress verdict:** a judgment on whether equity stays above zero at stressed prices, including the losses from any sales the run would force.

**Words you will need**

| Word | Plain meaning |
| --- | --- |
| Equity | Assets minus liabilities: the owners' cushion |
| Runnable funding | Money that can leave quickly |
| Fire-sale discount | The price cut you accept to sell in a hurry |
| Haircut | The share of collateral value a lender will *not* lend against |
| Capital injection | New money from owners or investors that is never owed back |

> [!question] Entry Prediction  
> A bank reports equity of 8 and holds 60 of bonds with modified duration 5 (their value falls about 5% for each 1 percentage point rise in yield). Yields have just risen 2 points.
>
> An adviser says: "First label it illiquid or insolvent. Reported equity is positive, so it is only illiquid. Study the cash and ignore the rest."
>
> Where will this go wrong?

> [!check]- Answer & Why  
> The bonds have lost about $5 \times 0.02 \times 60 = 6$, so equity is about 2, not 8.
>
> Raising cash also changes equity. At a 10% fire-sale discount, selling 20 of bonds loses another 2 and wipes out what is left.
>
> The label was chosen before the two problems were measured. During a run, **the way you get cash affects whether you are solvent**, so you must calculate both.

---

### Conceptual Why + Worked Example

#### Why the order matters

```mermaid
flowchart TD
    A["Shock hits and funders want cash"] --> B["1. Reprice assets and hedges: stressed equity"]
    B --> C["2. Time the cash: survival horizon"]
    C --> D["3. Price the sales the run requires: verdict"]
    D -->|"sale losses thin equity"| E["Funders grow more worried"]
    E -->|"faster withdrawals"| C
    D --> F["4. Test each rescue for cash AND equity"]
    F --> G["5. Choose the cheapest rescue that passes both"]
```

- **Reprice first**, because reported values may be stale.
- **Time the cash**, because a valuable asset is no help if it cannot become cash before the bill arrives.
- **Price the sales**, because meeting the run can destroy equity.
- **Test rescues on both counts**, because a fix for one problem can leave the other in place.

One rule keeps steps 2 and 3 apart: **the horizon times the sales, and the verdict prices them.** For the verdict, charge the loss on all the sales needed, even those that could not be completed in time.

#### Harbor Bank (amounts in $ millions)

| Assets | Amount | Liabilities and equity | Amount |
| --- | --- | --- | --- |
| Cash | 10 | Uninsured deposits (runnable) | 46 |
| Government bonds, modified duration 5, recorded at original cost | 60 | Insured deposits (stay put) | 46 |
| Floating-rate loans (cannot be sold in time) | 30 | Equity | 8 |
| **Total** | **100** | **Total** | **100** |

**Stress:** yields rise 200 basis points (2 percentage points). Uninsured depositors ask for 12, 14 and then 20 on three days. The bank can sell at most 10 of bonds (at stressed market value) per day, at a 10% fire-sale discount. Assume the loans keep their value and deposits are owed in full.

#### Step 1: Reprice

$$
\text{Bond loss} \approx 5 \times 0.02 \times 60 = 6
$$

The bonds are worth 54, and stressed equity is $8 - 6 = 2$.

*Why:* recording bonds at original cost changes what is reported, not what a buyer will pay. Leverage (assets ÷ equity) jumps from $100/8 = 12.5$ to $94/2 = 47$.

#### Step 2: Time the cash

Each day's maximum sale raises $10 \times 0.9 = 9$. Assume the bank sells the maximum from day 1 and saves what it does not need.

| Day | Cash at start | Raised by sales | Demand | Cash at end |
| --- | --- | --- | --- | --- |
| 1 | 10 | 9 | 12 | 7 |
| 2 | 7 | 9 | 14 | 2 |
| 3 | 2 | 9 | 20 | **short 9** |

**Survival horizon: 2 days.** It fails on day 3.

*Why day by day:* total sellable bonds could raise 48.6, more than the whole run of 46. The total hides the fact that the cash arrives too slowly.

#### Step 3: Give the verdict

The full run is 46 and cash is 10, so sales must raise 36.

$$
\text{Bonds sold} = \frac{36}{0.9} = 40, \qquad \text{sale loss} = 40 - 36 = 4
$$

$$
\text{Equity after the run} = 2 - 4 = -2
$$

| Before forced sales | After forced sales | Verdict |
| --- | --- | --- |
| Zero or below | Any | **Already insolvent** |
| Above zero | Zero or below | **Broken by the run** |
| Above zero | Above zero | **Survives** |

Harbor is **broken by the run**. As in *The Fire-Sale Threshold*, you can find the critical withdrawal level. Equity of 2 can pay for sales of $2/0.10 = 20$, which raise 18. Adding cash of 10 gives **28**. The run of 46 is well past it.

#### Steps 4 and 5: Test the rescues, then choose

A rescue must pass two tests:

- **Cash test:** every demand is paid on time.
- **Equity test:** equity stays above zero after the rescue's costs and any forced sales.

"Price" means the cost to current owners. Loan interest is paid by the bank, so it reduces equity. New investors in a panic buy in cheaply, and here that costs old owners 30% of the amount raised. It does not reduce the bank's total equity. Rescue cash is available from day 1.

| Offer | Cash test | Equity test | Price |
| --- | --- | --- | --- |
| Do nothing | Fails on day 3 | $-2$: fails | None, but the bank fails |
| **A:** emergency loan of 36 against bonds (10% haircut); interest 0.9 | Pass: $10 + 36 = 46$ | $2 - 0.9 = 1.1$: pass | **0.9** |
| **B:** new capital of 9 | Pass: $19 + 27 = 46$ by day 3 | Sell 30, lose 3: $2 + 9 - 3 = 8$: pass | $0.30 \times 9 = 2.7$ |

**Choose A.** The loan replaces the fire sale. The bond collateral supports up to $54 \times 0.9 = 48.6$, enough for the loan.

#### Same bank, one number changed

Now yields rise **300** basis points. The loss is 9, the bonds are worth 51, and stressed equity is $-1$. Daily sale proceeds are unchanged, so the horizon is **still 2 days**. The verdict is now **already insolvent**.

| Offer | Equity test | Price |
| --- | --- | --- |
| A: loan alone | $-1 - 0.9 = -1.9$: fails | 0.9 |
| B: capital of 9 | $-1 + 9 - 3 = 5$: pass | 2.7 |
| **D:** loan of 36 plus capital of 3 | $-1 - 0.9 + 3 = 1.1$: pass | $0.9 + 0.9 = 1.8$ |

D also passes the cash test ($10 + 36 + 3 = 49$), so **choose D**. The loan handles timing and the capital fills the hole. The same horizon can call for a different rescue.

---

### Faded Example

**Keel Vehicle** is a company that borrows short-term to hold one investment: a senior slice (tranche) of a pool of loans, **rated AAA**. Senior means other investors take the pool's losses first, up to a set level.

| Assets | Amount | Liabilities and equity | Amount |
| --- | --- | --- | --- |
| Cash | 5 | Short-term notes | 59 |
| AAA tranche | 100 | Long-term debt | 39 |
|  |  | Equity | 7 |

**Stress:**

- The credit spread (extra yield demanded for risk) widens by 150 basis points. Spread duration (price sensitivity to that extra yield) is 4.
- Noteholders refuse to renew: 20 falls due in week 1, 25 in week 2 and 14 in week 3.
- At most 20 of the tranche can be sold per week, at a 10% discount.

**Offers**

| Offer | Terms |
| --- | --- |
| A | Loan of 54 at a 20% haircut; total interest 1.5 |
| B | New capital of 9 (price is 30% of the amount) |
| C | Loan of 54 (interest 1.5) plus new capital of 2 |

> [!question] Fill in the blanks
>
> 1. Spread loss $= 4 \times \_\_\_ \times 100 = \_\_\_$, so stressed equity is ___.
> 2. Week 1 ends with cash of ___. The horizon is ___.
> 3. Sales must raise ___, so ___ of the tranche is sold. Equity after the run is ___. Verdict: ___.
> 4. Which offers pass both tests?
> 5. Which do you choose? The adviser says, "It is AAA, so the price risk is tiny." Reply in one sentence.

> [!check]- Answer & Why
>
> 1. $4 \times 0.015 \times 100 = 6$. The tranche is worth 94 and equity is **1**. A spread widening lowers price even if no loan has yet defaulted.
> 2. $5 + 18 - 20 = 3$. In week 2, only $3 + 18 = 21$ is available against 25. The horizon is **1 week**.
> 3. Sales must raise $59 - 5 = 54$, so 60 is sold at a loss of 6. Equity is $1 - 6 = -5$. The verdict is **broken by the run**.
> 4. **A fails equity:** it pays everyone, but $1 - 1.5 = -0.5$. **B passes:** it has enough cash each week, and $1 + 9 - 5 = 5$. **C passes:** cash is $5 + 2 + 54 = 61$, and equity is $1 + 2 - 1.5 = 1.5$. The loan is within the collateral limit of $94 \times 0.8 = 75.2$.
> 5. **Choose C**, with a price of $1.5 + 0.6 = 2.1$, against 2.7 for B. A rating is an opinion about credit loss, **not a cap on how far price can fall**. A senior tranche can look safe in ordinary times yet concentrate its risk in a common shock, when many loans go bad together and losses can break through the protection below it.

---

### Boundary Conditions & Failure Modes

The procedure gives each firm a fairly kind case: a fixed discount and a known run. **A fail is therefore a serious warning. A pass is provisional.**

| When this happens | What breaks | What to do |
| --- | --- | --- |
| Equity is close to zero after a large yield move | The duration shortcut may be too rough to settle the sign | Add the convexity correction. For Harbor at 300 points, with convexity 30, it adds 0.81, moving equity from $-1$ to $-0.19$. |
| Bonds can be repaid early by the borrower | Negative convexity can make losses worse than the shortcut suggests | Reprice with the changed cash flows, including extension risk |
| Your sales push prices down (price impact) | A fixed discount understates the loss spiral | Recalculate each round with a deeper discount |
| News of losses spreads | The run speeds up and the horizon shrinks | Rerun steps 2 and 3 with faster withdrawals |
| Assets are already pledged elsewhere | They cannot back a new loan | Count only unpledged collateral |
| A lender will lend only to solvent firms | A loan may be unavailable to an insolvent one | Arrange the capital first |
| A redemption gate is offered | It works only if the contract allows it; it changes timing, not value | Run both tests, and weigh the harm to investors who are locked in |

"Cheapest" also is not "safest." In Harbor's second case, D leaves equity of 1.1, while B leaves 5. A public rescuer may also weigh moral hazard (rescue encouraging future risk-taking) and contagion (trouble spreading to other firms).

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: Cedar Bank
>
| Assets | Amount | Liabilities and equity | Amount |
| --- | --- | --- | --- |
| Cash | 20 | Uninsured deposits | 29 |
| Corporate bonds (modified duration 6, spread duration 5) | 50 | Insured deposits | 64 |
| Floating-rate loans (unchanged in value, unsellable) | 30 | Equity | 7 |
>
> Yields on safe bonds rise 250 basis points and credit spreads widen 50. Uninsured withdrawals over four days are 8, 8, 8 and 5. At most 10 of bonds can be sold per day, at a 10% discount. Ignore convexity.
>
> Offers (capital price is 30% of the amount):
>
> - **A:** loan of 9 against bonds (10% haircut), interest 0.45.
> - **B:** new capital of 5.
> - **C:** loan of 9 (interest 0.45) plus new capital of 3.
>
> Give the survival horizon, the stressed equity, the verdict and your choice.

> [!check]- Answer & Why  
> **Reprice.** The rate loss is $6 \times 0.025 \times 50 = 7.5$. The spread loss is $5 \times 0.005 \times 50 = 1.25$. Bonds are worth 41.25 and equity is $7 - 8.75 = -1.75$.
>
> **Horizon.** Cash of 20 plus daily sales covers every demand, so the bank **outlasts the four-day run**.
>
> **Verdict.** It is **already insolvent**. Sales must raise 9, which means selling 10 and losing 1, leaving $-2.75$.
>
> **Offers.**
>
> - A fails equity: $-1.75 - 0.45 = -2.20$.
> - B passes: it sells about 4.44 and loses 0.44, leaving about 2.81. Price is 1.5.
> - C passes: cash is $20 + 9 + 3 = 32$, and equity is $-1.75 - 0.45 + 3 = 0.80$. Price is 1.35.
>
> **Choose C**, while noting that it leaves a much thinner cushion than B.
>
> **Why it matters:** a bank can pay everyone today and still be insolvent. A long horizon says nothing by itself about equity.

> [!question] Transfer: Mill Co., a metal producer  
> Mill Co. will sell 100,000 tonnes in six months. To lock in the price, it has sold futures on 100,000 tonnes. Futures settle gains and losses in cash as prices move.
>
> It has cash of 2.5, a plant worth 20, debt of 14.5 and equity of 8 ($ millions). The metal price rises $10 per tonne in each of months 1 to 5. The plant cannot be sold before month 6, and a forced sale would fetch half its value.
>
> The treasurer says, "We are fully hedged, so we have no risk."
>
> Offers:
>
> - **A:** credit line of 2.5 backed by the coming metal sale, total interest 0.1.
> - **B:** close the futures after paying month 2's call.
> - **C:** new capital of 3 (price 0.9).
>
> Diagnose it.

> [!check]- Answer & Why  
> **Reprice.** Each monthly call is $100{,}000 \times 10 = 1.0$ million. Over five months the futures lose 5, while the coming metal sale gains 5 in value. Stressed equity stays at **8**.
>
> **Horizon.** Cash of 2.5 covers months 1 and 2. Month 3 needs 1.0 with only 0.5 left. The horizon is **2 months**.
>
> **Verdict.** Raising the missing 2.5 would mean selling 5 of plant and losing 2.5. Equity would be $8 - 2.5 = 5.5$, so it **survives**. The plant cannot be sold in time, which is why the horizon remains short.
>
> **Offers.**
>
> - A passes both tests, with equity of 7.9 and a price of **0.1**.
> - B stops the calls but removes the protection. Equity is 8 at today's price, but falls to 6 if the price returns to where it started.
> - C passes both tests, at a price of 0.9.
>
> **Choose A.**
>
> **Why the treasurer is wrong:** the gain and loss offset in *value* but not in *timing*. The hedge reduced price risk and created a need for cash. Hedges can also carry basis risk (the two prices do not move together) and counterparty risk (the other side fails to pay).

---

### Retention Anchors

**Decision triggers**

| When you see | Ask |
| --- | --- |
| Positive reported equity | What is it at stressed prices? |
| "Plenty of sellable assets" | How much cash arrives *by each due date*? |
| "It is only liquidity" | What does raising the cash do to equity? |
| "It is AAA" | What happens to price and losses in a common shock? |
| "It is hedged" | Who must pay cash, and when does the offsetting gain arrive? |
| A proposed rescue | Does it pass **both** tests, and at what price? |

**Invariants**

- Always report both the horizon and the verdict.
- The horizon **times** the sales. The verdict **prices** them.
- A loan supplies cash but does not add equity. New capital supplies both.
- Among the offers, choose the cheapest one that passes both tests.

**The main error trap:** labelling the firm "illiquid" or "insolvent" first, then studying only that problem. In a panic, forced sales can turn a cash shortage into insolvency, and worries about solvency can speed the cash shortage.

**Next:** *Direct Dominoes* follows the damage to those who are owed money by a failed firm.

## Chapter 7 Synthesis: Runs: When Illiquidity Becomes Insolvency

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    MT["Maturity transformation:<br/>short money, long assets"] --> EXP["Exposure to early demands"]
    FCFS["First come, first served"] --> FIRST["Reason to leave first"]
    UNC["Uncertainty about asset quality"] --> DOUBT["Shared doubt"]
    SIG["Trigger signal"] --> DOUBT
    DOUBT --> FIRST
    EXP --> OUT
    FIRST --> OUT["Exit: withdrawals, non-renewal,<br/>higher haircuts, fund redemptions"]
    SPEED["Connected holders and fast transfers"] --> OUT
    OUT --> GAP{"Demands exceed<br/>available cash?"}
    GAP -->|No| PAY["Pay from cash:<br/>equity unchanged"]
    GAP -->|Yes| SALE["Forced sale at a discount"]
    SALE --> LOSS["Fire-sale loss reduces equity"]
    LOSS --> INS{"Losses exceed<br/>equity?"}
    INS -->|Yes| BROKE["Insolvency"]
    LOSS --> DOUBT
    BROKE --> DOUBT
    OUT -->|"money fund redemptions"| SPILL["Less lending to issuers:<br/>their cash gap"]

    LEND["Emergency lending:<br/>cash plus equal debt"] -.->|"reduces forced sales"| SALE
    INSUR["Credible insurance"] -.->|"reduces the rush"| FIRST
    CAP["New equity"] -.->|"adds cash and loss buffer"| LOSS
    GATE["Gate: delays exits"] -.->|"if expected, speeds the rush"| FIRST
```

Read the chart as a **loop**. A run can start with doubt, raise cash through sales, destroy equity, and so justify more doubt.

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | Failure if you mix them up |
| --- | --- | --- | --- |
| **A: Illiquidity / B: Insolvency** | Cash cannot arrive in time without giving up much value | Assets, at the prices you must actually accept, do not cover debts | You treat a cash shortage as harmless, or try to fill a capital hole with a loan |
| **A: Loss already in market price / B: Extra fire-sale discount** | Rates or credit news have already lowered the asset's value | Selling fast or in size lowers the price further | You count one loss twice or miss the second |
| **A: Cash needed, $W-C$ / B: Assets to sell, $(W-C)/(1-d)$** | Measuring the cash gap | Measuring the value you must give up to fill it | You sell too little and understate the loss |
| **A: Cash horizon / B: Solvency verdict** | Asking *when* cash is due and can arrive | Asking *what equity remains* at those sale prices | "Plenty of assets" hides a missed due date |
| **A: Deposit withdrawal / B: Haircut increase** | A lender takes money back | A lender stays but lends less against the same collateral | You miss a run because the loan was renewed |
| **A: Trigger / B: Vulnerability** | Explaining why people act *now* | Explaining why their leaving can break the firm | You blame the news and ignore the funding structure |
| **A: Emergency loan / B: New equity** | Assets would cover debts if forced sales were avoided | There is a loss that needs someone to absorb it | Early leavers are paid while the gap falls on those who stay |
| **A: Deposit insurance / B: Redemption gate** | The aim is to remove covered holders' reason to rush | The aim is to buy time by restricting exit | An expected gate can start the run sooner |

### Interleaved Practice Set

For each case, decide which tools you need before calculating. Discounts are measured from current market value.

> [!question] **Problem 1: The 10% quote**  
> A bank has cash of 10 and bonds worth 90. It owes depositors 88 and owes 4 on a hedge margin call due today. Equity is 8, with the hedge loss already recorded.
>
> The first 30 of bonds (market value) can be sold at a 10% discount. Further sales take a 25% discount. After bad news, 50 of uninsured deposits could leave today.
>
> 1. What is the largest withdrawal the bank can pay without negative equity?
> 2. What happens if 30 leaves? If all 50 leave?

> [!check]- Answer & Why  
> **Threshold.** Work through the price slices, counting all cash that goes out.
>
> - Cash plus the first sale provides $10 + 30(0.90) = 37$.
> - The first sale loses 3, leaving equity of 5.
> - Total outflows can reach $37 + 5\times\frac{0.75}{0.25} = 52$.
> - The margin call uses 4, so the withdrawal threshold is **48**.
>
> **If 30 leaves:** total outflow is 34. The bank raises 24 by selling about 26.67 of bonds, loses about 2.67 and keeps equity of about **5.33**.
>
> **If 50 leaves:** total outflow is 54. The loss is about 8.67, so equity is about **−0.67**. The bank is insolvent.
>
> **Why it matters:** applying 10% to every sale gives a threshold of 78 and wrongly says the bank survives. The margin call also takes 4 of the room for withdrawals.

> [!question] **Problem 2: Nobody withdrew**  
> A dealer borrows overnight against securities worth 200. The haircut is 2%, so it borrows 196. It also has cash of 6, separate unpledged bonds worth 50 that sell at a 10% discount, and equity of 5.
>
> The lender agrees to renew, but raises the haircut to 20%.
>
> 1. Is this a run? Does the dealer survive?
> 2. At what haircut does it break?

> [!check]- Answer & Why  
> **It is a haircut run.** Borrowing falls from 196 to 160, so the dealer must find 36 even though the lender stayed.
>
> Cash covers 6. To raise the other 30, it sells $30/0.90 = 33.33$ of unpledged bonds. It loses 3.33 and keeps equity of **1.67**, so it survives this round.
>
> **Break point.** The largest cash gap it can absorb is
>
> $$
> 6 + 5\times\frac{0.90}{0.10} = 51
> $$
>
> Set $200(h-0.02)=51$, giving $h = 27.5\%$. At that point all 50 of unpledged bonds are sold and equity is zero. A higher haircut breaks it.
>
> **Why it matters:** survival now does not mean safety. Its remaining buffer is much smaller if doubt raises the haircut again.

> [!question] **Problem 3: The calm-looking fund**  
> A money fund has 1,000 shares and assets worth 990, but redeems at 1.00 per share. All redemptions below can be paid from cash without sale losses.
>
> 1. What is each remaining share worth after 200 shares redeem, and after another 400 redeem?
> 2. Management announces that exits will be blocked if cash falls below a stated level. Does this solve the problem?
> 3. Why might a company that never invested in the fund still be hurt?

> [!check]- Answer & Why
>
> 1. After 200 redeem: $790/800 = 0.9875$. After another 400: $390/400 = 0.975$. The original shortfall of 10 is concentrated on fewer holders.
> 2. **No.** A gate changes when people can leave, not what the assets are worth. If holders expect it, they have another reason to leave before it shuts.
> 3. The company may rely on the fund to buy its short-term IOUs. If the fund keeps cash to meet redemptions and stops buying, the company faces its own funding gap.
>
> **Why it matters:** having enough cash to pay leavers does not make the payout fair to stayers.

> [!question] **Problem 4: Three offers**  
> A firm has cash of 5 and assets worth 95. It owes 30 today, 30 in 30 days and 34 much later. Equity is 6. Selling today takes a 20% discount, as does selling in 2 days. Selling in 30 days takes a 4% discount.
>
> Choose the cheapest offer that works:
>
> - **A:** Lend 25 today, repay in 30 days, fee 1.
> - **B:** Lend 25 today, repay in 2 days, fee 0.2.
> - **C:** Investors buy 5 of new equity today, at an estimated cost of 3 to current owners.
>
> Assume enough collateral for either loan.

> [!check]- Answer & Why  
> **Without help:** raising 25 today requires selling 31.25. The loss of 6.25 exceeds equity of 6.
>
| Offer | Cash today? | Later result | Verdict |
| --- | --- | --- | --- |
| A | Yes | On day 30, raises 56. Loss about 2.33 plus fee 1, equity about **2.67** | Passes |
| B | Yes | On day 2, raises 25.2 at 20% off. Loss 6.3 plus fee 0.2, equity **−0.5** | Fails |
| C | Yes | Sells 25 today and 31.25 on day 30. Equity **4.75** | Passes |
>
> **Choose A:** it costs 1, compared with 3 for C. B is cheaper but only moves the deadline to a date when prices are still bad.
>
> **Why it matters:** A works because its term lasts until assets can be sold at a smaller discount. The loan itself adds no equity.

### Novel Transfer Challenge

> [!question] **The one-dollar token**  
> An online token promises redemption for 1 dollar at any hour. There are 1,000 tokens. The issuer holds 150 of cash and 870 of government bonds at market value, for reported equity of 20. The bonds can be sold immediately at a 5% discount.
>
> News breaks that 50 of the cash is stuck at a failed bank. It is unavailable today, and eventual recovery could be anywhere from 0 to 50. Large holders own 600 tokens and can redeem within minutes.
>
> 1. Run the **Doubt, Exit, Crowd** test.
> 2. Find the run threshold if the 50 is fully recovered later, and the verdict if it is entirely lost.
> 3. Compare two remedies: a 500 loan against the bonds, or a sponsor adding 60 of new equity in cash.

> [!check]- Answer & Why  
> **1. Doubt, Exit, Crowd**
>
> - **Doubt:** believable equity ranges from −30 to 20.
> - **Exit:** tokens can be redeemed at any hour.
> - **Crowd:** 600 tokens sit with holders able to move quickly.
>
> Only 100 of cash is available. If all 600 leave, the fire-sale loss is
>
> $$
> (600-100)\times\frac{0.05}{0.95}\approx 26.32
> $$
>
> This exceeds even the best-case equity of 20.
>
> **2. Two cases**
>
> - **Full recovery:** $W^* = 100 + 20\times\frac{0.95}{0.05} = 480$. The frozen 50 counts toward equity but not toward cash today.
> - **Total loss:** equity is already $20-50=-30$. It is insolvent before anyone redeems.
>
> **3. Remedies**
>
> - **Loan:** if the 50 is recovered, a loan at a fair price can prevent the fire sale. If it is lost, early redeemers are paid in full while later holders and creditors carry the gap.
> - **New equity:** even with total loss, equity becomes $-30+60=30$ and cash becomes 160. If all 600 leave, the sale loss is about 23.16, leaving equity of about **6.84**. It passes both tests.
>
> Under the uncertainty given, **new equity is the remedy that works across the whole range**. A sponsor's promise helps only if holders believe it and the cash arrives in time.
>
> **Transfer lesson:** this has no teller or branch, and safe-looking government bonds back much of it. The same loop still applies: an on-demand claim, doubt, limited cash, discounted sales and a thin equity buffer.


# Contagion Paths and Unaided Diagnosis

## Direct Dominoes: Counterparty Chains

## Direct Dominoes: Counterparty Chains

### Advance Organizer

**Goal.** Given a small web of firms that owe each other money, you will write round-by-round rules, predict how far one failure travels, and explain why it stops.

**When to use this.** Use it when one firm fails and others are owed money by it through a loan, a deposit or a hedge. A **counterparty** is the firm on the other side of such a contract.

**What you need first**

- **Leverage:** when equity is thin compared with assets, a small asset loss can wipe it out.
- **What hedges leave behind:** a hedge can create a claim on a counterparty who may not pay.
- **Row rules:** you can write your own formula and apply it one row (or round) at a time.
- **Loss given default:** if you recover 40% of a claim, you lose the other 60%.

**Your learning arc:** one firm's loss → one firm's survival test → repeated rounds → the shape of the whole web.

All firms and numbers here are invented for practice. Amounts are in millions of dollars.

### Entry Prediction

Bank H holds 100 of long-term bonds. It owes 60 to depositors, 20 to Bank C and 10 to Bank D. Its equity is 10.

Interest rates jump by 2 percentage points. The bonds have a modified duration of 8, so they lose roughly $8 \times 2\% = 16\%$, or 16. That exceeds H's equity, so H is insolvent. (The convexity correction trims the estimate, but the loss stays above 10.)

> [!question] Entry Prediction  
> Bank D lent only 10 to H, and D has equity of 12. Even if D got nothing back, it would survive H's failure. **Is D therefore safe?** Decide, and say why.

> [!check]- Answer & Why  
> **Not necessarily.** D may also be owed money by another firm that H's failure knocks over. In the example below, D survives the first hit and fails on the second. Checking only your direct claim on the first failed firm is the naive step that breaks.

### Conceptual Why + Worked Example

#### Step 1: One lender, one loss

We need the single-firm loss first, because every later round just repeats it.

H is wound up in a hurry. Its bonds, worth 84 after the rate shock, fetch only 72 in a quick sale. In this example depositors are paid first (60). That leaves 12 for C and D, who are owed 30. They recover $12/30 = 40\%$.

So C loses $20 \times 0.6 = 12$. C's claim was an **asset**. Its own debts have not changed, so the balance-sheet identity forces the whole 12 out of C's **equity**.

C has equity of only 8. It fails.

The test you just applied is **buffer absorption**: a firm's equity (its buffer) soaks up losses. If the buffer is bigger than the total loss, the firm survives and passes no default loss to its lenders. If the loss reaches or exceeds the buffer, the firm fails.

#### Step 2: Draw who can hurt whom

C also owes money to others, so we need a map. An **exposure network** is a diagram of firms and the amounts they stand to lose on each other.

Here each arrow points **the way a loss travels**, from borrower to lender. So `H → C (20)` means C is owed 20 by H.

```mermaid
flowchart LR
    H["H: fails from rate shock"] -->|20| C["C: equity 8"]
    H -->|10| D["D: equity 12"]
    C -->|15| D
    D -->|10| E["E: equity 9"]
```

#### Step 3: Write the rules

Rules of this model:

1. **Round 0:** name the firm or firms that fail first.
2. **Each new round:** for every survivor, add up its losses on **all** firms that have failed so far.

$$
\text{total loss} = \text{sum of claims on failed firms} \times (1 - \text{recovery fraction})
$$

3. **Failure test:** a firm fails if $\text{total loss} \ge \text{equity}$.
4. **Stop** when a round produces no new failure.

To keep things simple, every failed firm has 40% recovery, losses register at once, and nobody raises new equity.

#### Step 4: Run the rounds

| Firm | Equity | Round 1 (H has failed) | Round 2 (H, C have failed) | Round 3 (H, C, D have failed) |
| --- | --- | --- | --- | --- |
| C | 8 | $20 \times 0.6 = 12$, **fails** | already failed | already failed |
| D | 12 | $10 \times 0.6 = 6$, survives with 6 | $6 + 15 \times 0.6 = 15$, **fails** | already failed |
| E | 9 | 0 | 0 | $10 \times 0.6 = 6$, survives with 3 |

Round 4 adds no failure, so we stop. H, C and D fail. E absorbs its hit and the chain ends there.

This round-by-round spread of failures is a **default cascade**. It travels only while each new loss is large enough to break another buffer.

> [!question] Checkpoint 1  
> Change one number: D's equity is 16 instead of 12. Who fails, and how much buffer do D and E have left?

> [!check]- Answer & Why  
> H and C fail. D's total loss is still 15, which is below 16, so **D survives with 1**. E's claim is on D, which has not failed, so **E keeps all 9**. One stronger buffer protects every firm that could only be reached through it.

#### Step 5: Does spreading exposure make the system safer?

We can now compare whole network shapes. Four banks each have equity of 8 and each lend 30 in total. Recovery is 40%. Assume a bank cannot cancel what it owes a failed bank against what that bank owes it.

- **Pairs:** A and B lend 30 to each other; C and D do the same.
- **Spread:** every bank lends 10 to each of the other three.

```mermaid
flowchart TB
    subgraph P["Pairs: one partner each"]
        A1["A"] <-->|30| B1["B"]
        C1["C"] <-->|30| D1["D"]
    end
    subgraph S["Spread: three partners each"]
        A2["A"] <-->|10| B2["B"]
        A2 <-->|10| C2["C"]
        A2 <-->|10| D2["D"]
        B2 <-->|10| C2
        B2 <-->|10| D2
        C2 <-->|10| D2
    end
```

**Small shock: only A fails at the start.**

- Pairs: B loses $30 \times 0.6 = 18 \ge 8$ and fails. C and D have no claim on A or B. **Total failures: 2.**
- Spread: B, C and D each lose $10 \times 0.6 = 6 < 8$. All three survive. **Total failures: 1.**

**Large shock: A and B both fail at the start.**

- Pairs: C and D still have no claim on either. **Total failures: 2.**
- Spread: C and D each lose $6 + 6 = 12 \ge 8$. Both fail. **Total failures: 4.**

The ranking has flipped. Spreading makes each slice **smaller** but puts slices in **more places**. Small slices get absorbed. Slices that add up past the buffers carry failure everywhere.

> [!question] Checkpoint 2  
> Only A fails, but recovery is 10% instead of 40%. Count the failures in each shape.

> [!check]- Answer & Why  
> **Pairs: 2.** B loses 27 and fails, while C and D are untouched.  
> **Spread: 4.** B, C and D each lose $10 \times 0.9 = 9 \ge 8$. A single initial failure now breaks every buffer. So the size of the shock includes how little you recover, as well as how many firms fail first.

### Faded Example

Recovery is **25%**. Bank K fails.

- L lent K 20. L's equity is 10.
- M lent K 5 and lent L 10. M's equity is 9.
- N lent M 16. N's equity is 14.

> [!question] Fill the blanks
>
> 1. Loss fraction = ____
> 2. Round 1: L loses ____, so it (survives / fails). M loses ____, so it (survives / fails).
> 3. Round 2: M's total loss = ____ + ____ = ____, so it ____.
> 4. Round 3: N loses ____, so it ____.
> 5. The cascade stops because ____.

> [!check]- Answer & Why
>
> 1. $1 - 0.25 = 0.75$. You lose what you do **not** recover.
> 2. L loses $20 \times 0.75 = 15 \ge 10$ and **fails**. M loses $5 \times 0.75 = 3.75 < 9$ and **survives**.
> 3. $3.75 + 7.5 = 11.25 \ge 9$, so M **fails**. Losses accumulate because the first one has already used part of the buffer.
> 4. $16 \times 0.75 = 12 < 14$, so N **survives** with 2.
> 5. N absorbs its loss, so there is no new failure to feed another round.

### Boundary Conditions & Failure Modes

#### When cash runs short before equity does

Return to Checkpoint 1, where D survives with a buffer of 1. Suppose D's claims on H and C are tied up while those firms are wound up. D must pay 8 next week but has only 3 in cash.

To raise the missing 5 at a 20% fire-sale discount, D sells assets carried at 6.25. It loses 1.25. Its buffer goes from 1 to $-0.25$, and **D fails**.

E then loses 6, leaving 3. In a panic, a cash shortage can **create** insolvency, so check the liquid buffer as well as equity.

#### Where the simple rules mislead

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Collateral is held | Using the full claim overstates exposure | Subtract collateral you can actually use, then apply the loss fraction |
| Debts can legally be offset | Treating them separately overstates exposure | Use the net amount |
| Recovery differs between firms | One fraction can understate or overstate a loss | Give each claim its own fraction and rerun |
| Borrower is rated AAA | The rating is read as "my loss will be small" | A rating judges the chance of default; your hit still depends on exposure, recovery and buffer |
| The failed firm was also a **lender** | Its borrowers may be unable to renew their loans | Add a rollover check; the default-loss rule does not capture this |
| Harm arrives with no contract | A firm can suffer without any claim on the failed firm | The network misses it; the next unit takes this up |

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Recovery is 50%. Firm P fails.
>
| Lender | Claims | Equity |
| --- | --- | --- |
| Q | 24 on P | 9 |
| R | 10 on P, 16 on Q | 12 |
| S | 12 on R, 6 on Q | 10 |
| T | 20 on S | 12 |
>
> (a) Run the rounds. Who fails, and where does it stop?  
> (b) How does the result change if S has equity of 8?

> [!check]- Answer & Why  
> **(a)**
>
> - Round 1: Q loses 12 and **fails**. R loses 5 and survives.
> - Round 2: R loses $5 + 8 = 13$ and **fails**. S loses 3 and survives.
> - Round 3: S loses $3 + 6 = 9 < 10$ and **survives with 1**.
>
> P, Q and R fail. The cascade stops at S, so T loses nothing.
>
> **(b)** S's loss of 9 now exceeds 8, so S **fails**. In the next round T loses $20 \times 0.5 = 10 < 12$ and survives with 2. The chain reaches one firm further and then stops.

> [!question] Transfer: a hedge as a link in the chain  
> Mill Co has a floating-rate loan of 30 from Bank K. It hedged with a swap. Rates rose, and the swap dealer now owes Mill 14, against which Mill holds 4 of cash collateral. Mill's equity of 5 already counts the swap as an asset. K's equity is 20.
>
> The dealer fails. Recovery is 40% on every unsecured claim.
>
> (a) Do Mill and K survive?  
> (b) How much collateral would Mill have needed to survive?  
> (c) What does this say about "Mill was hedged, so it was safe"?

> [!check]- Answer & Why  
> **(a)** Mill's unprotected claim is $14 - 4 = 10$. It loses $10 \times 0.6 = 6 \ge 5$ and **fails**. K then loses $30 \times 0.6 = 18 < 20$ and **survives with 2**.
>
> **(b)** Let $c$ be the collateral. Survival needs $(14 - c) \times 0.6 < 5$, so $c > 5.67$ (rounded). Collateral works by shrinking the arrow in the network before any failure happens.
>
> **(c)** The swap offset Mill's rate exposure only while the dealer could pay. It added a counterparty exposure. A hedge is an arrow in the network too.

### Retention Anchors

**Decision triggers**

- "A firm just failed": list everyone with a claim on it, then everyone with a claim on **them**.
- "We only have a small exposure to it": check the indirect claims and add all the hits.
- "We are hedged": ask who has to pay, and how much is collateralised.
- "We are diversified across partners": test both a small shock and a large one.

**Invariants**

- Loss = unprotected claim × (1 − recovery fraction).
- Losses accumulate across rounds, with each claim counted once.
- A default loss moves from borrower to lender.
- In this model, the cascade ends when a round creates no new failure. With a finite number of firms, it must end.

**Common error traps**

- Testing each hit separately against equity instead of testing the total.
- Stopping after the first round.
- Passing a failed firm's default loss to its borrowers, who still owe the money.
- Treating "more partners" as automatically safer.
- Treating a positive equity buffer as proof that the firm can pay its bills this week.

## Shared Assets: Contagion Without a Contract

## Shared Assets: Contagion Without a Contract

### Advance Organizer

In the direct chain (ch08.it01), loss travelled along a claim: A owes B, A fails, B loses. In the deleveraging spiral (ch04.it06), a firm sells, the price falls, and the lower price forces it to sell again.

This unit joins the two ideas. A loss can jump from one firm to another **through the price of something both own**, with no claim between them.

| Where you met it | Damage travels through | Question to ask |
| --- | --- | --- |
| Deleveraging spiral | A firm's own selling | Will my sale push my own price down? |
| Counterparty chain | A claim | Who owes me? |
| **This unit** | A shared market price | Who else holds what I hold? |

> [!question] Entry Prediction  
> Birch and Alder are two investment firms. They have never lent to each other, traded with each other or signed anything together. Both hold Bond X.
>
> Birch owns $6,000 of Bond X, paid for with $5,400 of borrowing and $600 of its own equity. Alder suddenly has to sell a large block of Bond X. Birch does nothing, and the bond's promised payments do not change.
>
> What happens to Birch's equity, and why?

> [!check]- Answer & Why  
> It can fall sharply. Alder's hurried selling lowers the market price. Birch's bonds are valued at that same price, while its $5,400 debt stays the same size. Equity is what is left over, so it takes the whole loss. The worked example below shows how large the loss can be.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one bond, several firms

Each unit of Bond X trades at $100. Alder has received a margin call and must sell 80 units today.

| Firm | Holds | Assets | Borrowed | Equity | Leverage (assets ÷ equity) |
| --- | --- | --- | --- | --- | --- |
| Birch | 60 units of X | $6,000 | $5,400 | $600 | 10 |
| Cedar | 60 units of X | $6,000 | $3,000 | $3,000 | 2 |
| Dune | 60 units of Bond Y | $6,000 | $5,400 | $600 | 10 |

**Assumed market rule for this example:** every 10 units force-sold push Bond X's price down by $1. Buyers are limited today, so they take more only at a lower price. Real price impact is not this tidy.

**Worked example, round 1**

1. **Price drop:** $80 \times 0.10 = 8$, so the price goes from $100 to $92. This is Alder's price impact.
2. **Birch's loss:** $60 \times 8 = 480$. Every unit is marked to the new price, including units Birch never tried to sell.
3. **Birch's equity:** $600 - 480 = 120$. The debt is a fixed promise, so equity absorbs the loss.
4. **Cedar's equity:** $3{,}000 - 480 = 2{,}520$. It takes the same dollar loss from a thicker cushion.
5. **Dune's equity:** still $600, assuming Bond Y's price is unaffected.

An 8% price drop removed **80%** of Birch's equity and **16%** of Cedar's. Shared holdings decide *who is hit*. Leverage decides *how badly*.

#### Representational: follow the arrows

```mermaid
flowchart TD
    A["Alder is forced to sell Bond X"] --> P["Bond X price falls"]
    P --> B["Birch's bonds are worth less"]
    P --> C["Cedar's bonds are worth less"]
    B --> BE["Birch equity shrinks"]
    C --> CE["Cedar equity shrinks"]
    BE -->|"if a limit is breached"| S["Birch is forced to sell"]
    S --> P
    D["Dune holds only Bond Y"]
```

No arrow runs from Alder straight to Birch or Cedar. Everything passes through the price.

<!-- tapestry-visual:start id=ch08.it02.v1 -->
![Three unconnected buildings on one frozen lake. A worker cuts ice beside one, and cracks spread under the other two. A fourth building on rocky shore is unaffected.](Attachments/ch08_it02_v1.jpg)
*No bridge joins these firms, only the ice: one hurried cut weakens the footing of everyone standing on it.*
<!-- tapestry-visual:end id=ch08.it02.v1 -->

**How to read the picture:** the ice is Bond X, the hurried cut is Alder's forced sale, the cracks are the falling price, and the building on the shore is Dune.

**Where the analogy breaks:**

- Cracks weaken with distance, but a price drop applies equally to every unit, wherever its owner is.
- Cut ice leaves the lake, but sold bonds only change owners. What shrinks is their price.
- A price can recover once forced selling stops, if the promised payments are still sound.

#### Abstract: name it and write the rule

- **Common asset exposure:** two or more firms hold the same asset, so their equity depends on the same price.
- **Price-mediated contagion:** one firm's selling lowers that price and so passes losses to other holders. Research on fire sales distinguishes this from contagion through direct links between balance sheets ([Cont and Schaanning](https://www.fmg.ac.uk/sites/default/files/images/1.Eric%20Shaanning%20paper.pdf)). [fmg](https://www.fmg.ac.uk/sites/default/files/images/1.Eric%20Shaanning%20paper.pdf)
- **Crowded trade:** many players hold the same position, and together it is large compared with the buyers available if they need to get out at once.

For holder $i$:

$$
\text{loss}_i = h_i \times k \times S
$$

$$
\text{equity after}_i = E_i - h_i \times k \times S
$$

| Symbol | Meaning |
| --- | --- |
| $h_i$ | Units the holder owns |
| $k$ | Price drop per unit force-sold |
| $S$ | Units force-sold by others |
| $E_i$ | Holder's equity before the sale |

**The invariant:** no term asks whether holder $i$ has ever dealt with the seller. In this simple model, the holder is insolvent if $h_i \times k \times S > E_i$.

> [!question] Your turn: finish the example  
> Fir holds 40 units of Bond Z at $100, with $3,700 borrowed and $300 of equity. A stranger force-sells 120 units. Each 20 units sold lowers the price by $1.
>
> - Step 1, done for you: the price drop is $120 \times 0.05 = 6$.
> - Step 2: what is Fir's loss?
> - Step 3: what are its new equity and leverage?
> - Step 4: how large a forced sale would wipe out its equity exactly?

> [!check]- Answer & Why
>
> - **Loss:** $40 \times 6 = 240$, because all 40 units are marked down.
> - **Equity:** $300 - 240 = 60$. Assets are $40 \times 94 = 3{,}760$, so leverage is $3{,}760 \div 60 \approx 62.7$. It started near 13.3.
> - **Wipe-out sale:** $40 \times 0.05 \times S = 300$, so $S = 150$ units. A sale only 30 units larger than this one would take all of Fir's equity.

### First-Principles Mechanism & Misconceptions

#### Why a stranger's sale changes your wealth

A market price reflects what the next buyer will pay. A forced seller cannot wait for a better buyer, so it accepts lower offers. Those trades then become the price used to value everyone else's identical units.

| Condition | What changes the outcome |
| --- | --- |
| **Overlap** | A firm with none of the asset takes no direct price loss from this sale. |
| **Price impact** | A deep market with many buyers absorbs the sale with a smaller drop. |
| **Accounting** | At amortized cost, the books may show nothing, but market value is still lower (ch04.it03). |
| **Ability to wait** | A holder that need not sell may recover if the price rebounds. A forced seller locks in the loss. |

#### Round 2: the spiral jumps firms

Suppose Birch's lender requires assets to be no more than 23 times equity. After round 1, Birch is at $5{,}520 \div 120 = 46$.

1. To meet the limit at $92, it may hold $23 \times 120 = 2{,}760$ of bonds, or 30 units. It must sell 30.
2. Those sales push the price down another $30 \times 0.10 = 3$, to $89. Assume the units sold in this round fetch $89.
3. Birch raises $2,670 and repays it, leaving $2,730 of debt. Its remaining 30 units are worth $2,670. **Equity is −$60: insolvent.**
4. Cedar's equity falls again, to $60 \times 89 - 3{,}000 = 2{,}340$.

Birch planned a sale that would satisfy its lender, but its own price impact defeated the plan. Cedar has now lost $660 without selling anything.

#### Misconception: "No claim on them, so we're safe"

> [!question] Predict  
> Before round 1, Birch's risk officer checks who owes Birch money, finds nothing from Alder, and writes "Alder risk: none." Would you sign that report?

> [!check]- Answer & Why  
> **No.** The report is right that Alder owes Birch nothing, and wrong that Alder cannot hurt Birch.
>
> **Refute:** Alder's sale alone removed $480 of Birch's $600 equity.
>
> **Repair:** ask two separate questions: "Who owes me?" and "Who holds what I hold, and could be forced to sell it?"

Notice also what happened between cash and solvency. Alder needed **cash**. Its sale cut Birch's **equity**, which forced Birch to raise cash, which finished off its equity. During forced selling, you cannot judge illiquidity and insolvency separately.

### Contrasting Cases

| Case | Claim on the seller? | Holds what is sold? | Result |
| --- | --- | --- | --- |
| Birch | No | Yes, highly leveraged | Price loss, then failure |
| Cedar | No | Yes, lightly leveraged | Price loss, survives |
| Dune (non-example) | No | No | No loss in this model |
| A lender Alder fails to repay (non-example) | Yes | Not needed | Counterparty loss, not price-mediated |

**Thin versus deep market.** If $k$ were 0.01 instead of 0.10, Alder's 80 units would move the price by only $0.80. Birch would lose $48 instead of $480. Many holders alone do not make a trade dangerously crowded. The size of the exit matters too.

#### A rate shock and a hedge: UK government bonds, 2022

UK government bonds are called *gilts*. Liability-driven investment (LDI) funds were used by pension schemes to match their assets to their long-term promises. They were a form of hedge, but they used borrowed money. When interest rates on gilts jumped, gilt prices fell and the funds needed cash quickly. [bankofengland](https://www.bankofengland.co.uk/-/media/boe/files/working-paper/2024/fire-sales-of-safe-assets)

- Bank of England staff research estimates that LDI forced sales produced price discounts of around 10%, about half of the whole fall ([working paper](https://www.bankofengland.co.uk/-/media/boe/files/working-paper/2024/fire-sales-of-safe-assets)). [bankofengland](https://www.bankofengland.co.uk/-/media/boe/files/working-paper/2024/fire-sales-of-safe-assets)
- A second staff study found that three firms made over 70% of the sector's gilt sales to the main dealers, the firms that trade directly in that market ([working paper](https://www.bankofengland.co.uk/-/media/boe/files/working-paper/2023/an-anatomy-of-the-2022-gilt-market-crisis)). [bankofengland](https://www.bankofengland.co.uk/-/media/boe/files/working-paper/2023/an-anatomy-of-the-2022-gilt-market-crisis)

[Inference] In this unit's terms, a few sellers moved a price that applied to every gilt holder. The hedge matched one risk but left the funds needing cash at the wrong time.

#### A crowded trade: share funds, August 2007

Several hedge funds that chose shares using computer rules suffered sudden, very large losses. Khandani and Lo **hypothesize** that the losses began when one or more large portfolios were rapidly sold off. In their account, funds whose holdings overlapped most with the first seller's lost the most ([study](https://w4.stern.nyu.edu/finance/docs/pdfs/Seminars/083w-lo.pdf)). This is a reconstruction from market data, not a direct record of who sold what. [mit](https://www.mit.edu/~alo/Papers/august07.html)[stern.nyu.edu](https://w4.stern.nyu.edu/finance/docs/pdfs/Seminars/083w-lo.pdf)

#### A top rating

Suppose Bond X is rated AAA. The arithmetic above does not change. A rating addresses credit quality and is not a measure of what the asset is worth ([S&P guide](https://spglobal.com/_assets/documents/guide-to-credit-rating-essentials_2024.pdf)). A low chance of default does not rule out a large price drop when holders are forced to sell. [spglobal](https://spglobal.com/_assets/documents/guide-to-credit-rating-essentials_2024.pdf)

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, write the causal chain from "Alder needs cash" to "Birch's equity falls."

> [!check]- Answer & Why  
> Alder needs cash → it sells Bond X in a hurry → limited buyers require a lower price → Birch's identical bonds are marked down → Birch's debt is unchanged → its equity falls. The price is the link, so no contract between the two is needed.

> [!question] 2. Discrimination  
> A fund is collapsing. Which of these firms face price-mediated contagion?
>
> - (a) A bank that lent to the fund and holds none of its assets
> - (b) An insurer that never dealt with the fund but owns the bonds it is dumping
> - (c) A firm with no claim on the fund that owns assets in an unaffected market

> [!check]- Answer & Why  
> Only **(b)**. It has common asset exposure. Firm (a) is exposed through a claim, which is a counterparty chain. Firm (c) has neither link in this description. That does not prove it is safe from every other source of loss.

> [!question] 3. Novel transfer  
> Gale holds 200 units of a AAA-rated company bond at $100, with $18,500 borrowed and $1,500 of equity. It records the bonds at amortized cost and has no spare cash.
>
> An unrelated fund, facing withdrawals, force-sells 300 units. Each 10 units sold lowers the price by $0.20.
>
> What do Gale's books show, what is its equity at market value, and what could turn the gap into a realized loss?

> [!check]- Answer & Why
>
> - **Price:** $300 \times 0.02 = 6$, so it falls to $94.
> - **Books:** equity still shows $1,500, because amortized cost does not follow the market price.
> - **Market value:** Gale loses $200 \times 6 = 1{,}200$, leaving **$300**.
> - **Trigger:** if lenders want repayment, Gale has no spare cash and must sell. That realizes the loss, and its own selling may lower the price further.
>
> Neither the AAA rating nor the absence of a claim on the fund prevents the loss in market value.

> [!question] 4. Spiral link  
> How does round 2 extend the deleveraging spiral of ch04.it06?

> [!check]- Answer & Why  
> The loop is the same: lower price → breached limit → forced sale → lower price. What is new is that one firm's selling can **start the loop in another firm**, and that firm's selling then hurts every remaining holder. Cedar never breached a limit, yet lost equity in both rounds.

### Retention Anchors

**Primitives**

- **Common asset exposure:** we own the same thing.
- **Price-mediated contagion:** your forced sale lowers the value of my holding.
- **Crowded trade:** too many holders for the available exit.

**Causal edges**

- Forced sale + limited buyers → lower price
- Lower price × units held → equity loss
- Higher leverage → a larger share of equity lost
- Equity loss + a binding limit → more forced selling

**Refuted beliefs**

- "No claim means no risk." A shared price can carry the loss.
- "AAA means the price is safe." A rating is not a price guarantee.
- "Hedged means safe." A leveraged hedge can still demand cash at the worst time.
- "It's only a liquidity problem." Forced selling can turn it into a solvency problem.

## Funding and Information Contagion

## Funding and Information Contagion

> **[Inference] This label covers the whole unit.** It mixes cited history, made-up teaching numbers (marked "made up"), and explanations and ranking rules that I built as teaching models. The rules are not tested forecasting tools.

### Advance Organizer

You already have two ways for one failure to hurt another firm:

| Path | What links A to B | Question to ask |
| --- | --- | --- |
| Exposure network | A owes B money | How much does B lose if A does not pay? |
| Shared assets | Both hold the same things | Do A's forced sales cut B's asset prices? |
| **This unit** | **B looks like A** | **Will B's funders leave anyway?** |

**The problem it solves:** one institution has just failed, and you must say who is likely to lose funding next.

We need three earlier ideas first, because today's idea is built from them:

- **Triggers (ch07.it03):** a run starts when a signal makes funders expect others to leave.
- **Repo and money funds (ch07.it04):** a short-term lender can "run" by not renewing a loan, or by demanding a bigger **haircut** (the slice of the collateral's value it will not lend against).
- **Shared assets (ch08.it02):** firms with no contract can still damage each other through the prices of assets both hold.

### Entry Prediction

> [!question] Who loses funding first? (made up)  
> Bank A fails on Friday. Rising rates had cut the value of its long-term bonds. Most of its deposits were **uninsured** (above the government guarantee limit) and came from technology firms.
>
| Bank | Loss in bond value not yet booked | Uninsured share | Other facts | Lent to A? |
| --- | --- | --- | --- | --- |
| B | Large | 80% | Technology clients | No |
| C | Large | 15% | Household clients | No |
| D | Small | 75% | Same city as A | No |
| E | Small | 20% | Household clients | Yes, 1% of E's assets |
>
> Rank B, C, D and E from most to least likely to lose funding. Write down your reason before opening the answer.

> [!check]- Answer & Why  
> **B, then D, then C, then E.**
>
> - B resembles A in the loss, the funding and the clients.
> - D has little bond loss, but its depositors can leave fast and it shares visible features with A.
> - C has the loss, but most of its deposits are guaranteed, so depositors have less reason to hurry.
> - E is the only one with a direct loss from A, yet it ranks last. A 1% loan is small and its funding is steady.
>
> If you put E first, you followed the contracts. Funders also follow resemblance.

### Intuition to Formalism

#### Concrete: US regional banks, 2023

Start with a rate shock. The Federal Reserve began raising rates quickly in March 2022. Higher rates lower the market value of long-term, fixed-rate bonds and loans. [libertystreeteconomics.newyorkfed.org](https://libertystreeteconomics.newyorkfed.org/?p=28971)

- On March 8, 2023, Silicon Valley Bank (SVB) disclosed a $1.8 billion loss on securities it sold to raise cash, and a plan to raise capital. [federalreserve](https://www.federalreserve.gov/newsevents/testimony/barr20230328a.htm)
- More than $40 billion of deposits left on March 9, and authorities closed the bank on March 10. [federalreserve](https://www.federalreserve.gov/publications/2023-april-svb-key-takeaways.htm)
- Signature Bank was closed on March 12. [fdic](https://www.fdic.gov/news/speeches/2023/spmar2923.html)

Then attention turned to **First Republic**:

- Like SVB, it had many uninsured deposits and a large gap between what its loans were worth in the market and their value on the books. [ernst.senate.gov](https://www.ernst.senate.gov/download/first-republic-bank?download=1)
- Depositors withdrew more than $100 billion in the first quarter. [Al Jazeera](https://www.aljazeera.com/economy/2023/4/26/first-republic-shares-hit-record-low-after-depositors-pull-100bn)
- It was closed on May 1. The FDIC, the US deposit insurer, traced the failure to lost market and depositor confidence after SVB and Signature failed. [fdicoig](https://fdicoig.gov/news/summary-announcements/material-loss-review-first-republic-bank)[fdic](https://www.fdic.gov/news/press-releases/2023/pr23073.html)

At the end of 2022, the uninsured shares were 94% at SVB, nearly 90% at Signature and about 68% at First Republic. [banking.senate.gov](https://www.banking.senate.gov/download/podsiadly-testimony-9-10-25&download=1)

Three new names describe what happened:

| Term | Plain meaning | Everyday picture |
| --- | --- | --- |
| **Guilt by similarity** | Funders suspect a firm because it shares visible features with a failed one, before knowing whether it shares the loss | One stall causes food poisoning, and people avoid every stall selling that dish |
| **Funding freeze** | Funders stop renewing or supplying money to the suspect group, or only do so on far harsher terms | Nobody buys from those stalls today |
| **Flight to safety** | The money moves to places seen as safer | Everyone queues at a well-known chain |

The food picture breaks in one place. Avoiding a stall does not make its food worse, but withdrawing from a bank **can make the bank worse**, as the worked example shows.

#### Representational: the causal picture

```mermaid
flowchart TD
    F["Firm A fails"] --> S["Funders notice A's visible features"]
    S --> L["Guilt by similarity: who else has them?"]
    L --> Z["Funding freeze on look-alikes"]
    Z --> H["Flight to safety: money moves elsewhere"]
    Z --> C["Look-alike uses up cash"]
    C --> FS["Sells assets below book value"]
    FS --> E["Equity shrinks"]
    E -->|"suspicion now looks justified"| Z
```

#### Abstract: the three-question screen

**[Inference]** To rank firms after a failure, ask these in order:

1. **Resemblance:** how many of the failure's "headline features" (the ones people are talking about) does this firm visibly share?
2. **Runnability:** what share of its funding can leave quickly?
3. **Cover:** can its cash and easily sold assets meet what leaves, and does equity survive the sales?

Questions 1 and 2 estimate the **pressure**. Question 3 estimates **survival**. As a rough row rule:

$$
\text{look-alike pressure} = \text{shared features} \times \text{runnable share}
$$

In the entry prediction, count three features for B (loss, uninsured funding, clients), two for D (uninsured funding, city), one for C (loss) and none for E. Using the uninsured share as the runnable share gives B $= 2.40$, D $= 1.50$, C $= 0.15$ and E $= 0$. Check E's direct loan separately, as ordinary exposure.

#### Worked example: Bank B (made up)

| Assets |  | Funding |  |
| --- | --- | --- | --- |
| Cash | 10 | Insured deposits | 32 |
| Bonds (book 30, market 24) | 30 | Uninsured deposits | 60 |
| Loans | 60 | Equity | 8 |
| **Total** | **100** | **Total** | **100** |

B has lent nothing to A. Assume B uses cash first, then sells bonds at $24/30 = 0.8$ of book value, then sells loans at 0.8 of book value. Each sale turns a price gap into a booked loss.

**Step 1: check B before the panic.** Reported equity is 8. Subtracting the unbooked bond loss of 6 leaves 2. *Why:* B is solvent, but thinly so once you use market prices.

**Step 2: 20 leaves.** Cash covers 10. Raising the other 10 means selling $10/0.8 = 12.5$ of bonds, a loss of 2.5. Equity is 5.5. *Why:* the loss becomes real only for what B sells.

**Step 3: 34 leaves.** Cash gives 10 and all the bonds give 24. The loss is 6 and equity is 2.

**Step 4: find the breaking point.** Equity has 2 left. Selling loans to raise $x$ means selling $x/0.8$ of book value, so the loss is $x/0.8 - x = 0.25x$.

$$
0.25x = 2 \quad\Rightarrow\quad x = 8
$$

The **critical withdrawal level** is $10 + 24 + 8 = 42$. Beyond it, B is insolvent (liabilities exceed assets).

B lost nothing from A. Its own funders' exit turned a cash problem into a solvency problem.

#### Faded example: Bank D (made up)

> [!question] Finish the calculation  
> D has cash 25, bonds with book value 20 and market value 18, and loans 55. It has insured deposits 20, uninsured deposits 72 and equity 8. Suppose 43 leaves.
>
> 1. Cash used = ?
> 2. Book value of bonds sold = ?
> 3. Booked loss = ?
> 4. Equity left = ? Would B survive the same 43?

> [!check]- Answer & Why
>
> 1. Cash used is **25**, leaving 18 to raise.
> 2. Bonds sell at $18/20 = 0.9$, so D sells $18/0.9 =$ **20**, which is all of them.
> 3. The loss is $20 - 18 =$ **2**.
> 4. Equity is $8 - 2 =$ **6**, so D survives.
>
> B does not. Beyond cash and bonds (34), it must raise 9 from loans, losing $0.25 \times 9 = 2.25$. Equity becomes $2 - 2.25 = -0.25$.
>
> **Why:** resemblance can put both banks under attack. Cash and asset losses decide which one survives it.

### First-Principles Mechanism & Misconceptions

#### Why would a sensible funder leave a firm that may be fine?

**Funders cannot inspect every balance sheet overnight.** Visible features stand in for facts they do not have.

**Leaving is cheap and staying can be expensive (made up).** You hold an uninsured deposit of 100. If the bank fails, you lose 30. Moving costs you 0.1. With $p$ as the probability of failure, leaving is worthwhile when:

$$
p \times 30 > 0.1 \quad\Rightarrow\quad p > 0.33\%
$$

So even a small doubt can justify moving. This simple model ignores the hassle of changing payroll, loans and other services.

**Others' exits change your odds.** Once you expect others to leave, $p$ rises. First-come, first-served payout then rewards moving early. This is the self-fulfilling run you already know.

#### Where does the money go?

In 2023, one visible destination was large banks. A study by Federal Reserve-linked economists found that, in the period ending March 15, large-bank deposit growth beat regional-bank growth by a record margin. [law.nyu.edu](https://www.law.nyu.edu/sites/default/files/CDR%20deposits.pdf)

Safe assets moved too: the two-year US Treasury yield fell by more than half a percentage point in a sharp move reported on March 14. Falling yields mean rising prices. [Axios](https://www.axios.com/2023/03/14/short-term-treasury-yields-crash-after-silicon-valley-bank-failure)

**[Inference]** Do not read every such move as flight to safety. Changed expectations about Federal Reserve policy can also move Treasury yields. Some banks also said their outflows may partly reflect customers seeking higher interest rates. [NBC News](https://www.nbcnews.com/business/business-news/first-republic-banks-stock-falls-nearly-50-reporting-exodus-deposits-rcna81322)

#### When does resemblance matter less?

**[Inference]** The pressure should be weaker when:

- deposits are insured, or funding cannot be withdrawn for years;
- a large cash buffer is visible to funders;
- a credible guarantee or emergency loan against collateral is available.

In 2023, authorities guaranteed all deposits at SVB and Signature, and the Federal Reserve created an emergency lending program for banks on March 12. First Republic still failed, so these steps did not protect every look-alike. Such rescues also carry **moral hazard**: people may take less care if they expect to be saved. [banking.senate.gov](https://www.banking.senate.gov/download/03/27/2023/barr-testimony-3-28-23&download=1)[gao](https://gao.gov/products/gao-23-106736)

#### Misconception 1: "Markets only leave firms that share the failed firm's losses"

> [!question] Predict  
> B has no claim on A, and none of A's sales have moved B's asset prices. Can A's failure still sink B?

> [!check]- Answer & Why  
> **Refute:** yes. In the worked example, B fails once more than 42 leaves, with no loss from A.
>
> **Repair:** funders act on what they *fear* a firm has, based on what they can *see*. Real shared weaknesses make this worse, but proof of a shared loss is not needed to start a withdrawal.

#### Misconception 2: "Illiquidity and insolvency are separate problems"

In calm markets, you can describe them separately: not enough cash now, versus assets worth less than debts. In a panic, raising cash forces sales, sales create losses, and losses justify more withdrawals. B was solvent at 34 withdrawn and insolvent past 42.

#### Misconception 3: "AAA means low tail risk, so funding is safe"

AAA is a rating agency's opinion about credit risk. It does not promise that lenders will keep lending, and securitized AAA slices can still face **cliff losses** when many loans default together.

**Made up:** a fund holds 100 of AAA bonds using 98 of repo borrowing and 2 of its own money (a 2% haircut). A look-alike holder fails and lenders raise the haircut to 20%. The fund can now borrow only 80 against those bonds, so it must find **18 in cash**. If it has none, its 2 of own money supports only $2/0.2 = 10$ of bonds.

#### Misconception 4: "A hedged firm is safe"

Suppose an earlier rate hedge had halved B's bond loss from 6 to 3, counting the hedge gain. The bonds plus hedge now raise 27, and equity can absorb 5 of loan-sale losses. The critical level rises from 42 to $10 + 27 + 20 = 57$. That helps a lot, but B still fails if all 60 of uninsured deposits leave.

A rate hedge targets rate losses. It does not make depositors stay, and it can itself need cash for margin calls.

### Contrasting Cases

| Case | What happens | Guilt by similarity? | Why |
| --- | --- | --- | --- |
| 1. First Republic, 2023 | Funding leaves a bank with features like SVB's | **Yes** | Resemblance drew funders' attention; its own weaknesses mattered too |
| 2. Repo haircuts jump on one family of AAA bonds (made up) | Every holder must find cash | **Yes** | Suspicion attaches to the collateral's type |
| 3. A lender loses because a failed bank does not repay it | Its equity falls | **No** | This is direct exposure |
| 4. A fire sale lowers the price of bonds another firm holds | Its asset values fall | **No** | This is shared-asset contagion |
| 5. Deposits drift away because money funds pay more (made up, with no failure or doubt) | Funding slowly shrinks | **No** | This is price shopping |

**[Inference] Discrimination test:** imagine removing every contract and shared price effect between A and B. If B would *still* lose funding because of what A's failure made people suspect, similarity is at work. Real cases can involve several paths at once.

### Exit Check (Unassisted Production)

Answer each one before opening it.

> [!question] 1. Mechanism recall  
> Explain in three or four sentences how a failure can sink a firm that had no loss from it.

> [!check]- Answer & Why  
> Funders see features shared with the failed firm and cannot quickly verify the difference. Leaving early is cheap compared with being trapped, so they withdraw or stop renewing. The firm uses cash, then sells assets below book value. Those losses can push it into insolvency and seem to confirm the suspicion.

> [!question] 2. Discrimination  
> After a property lender fails, which path is each of these?
>
> - (a) An insurer had lent it money.
> - (b) A second lender holds no claim and no similar traded assets, but its short-term lenders refuse to renew because it also finances offices.
> - (c) A pension fund's bonds fall in price because the failed lender dumped the same bonds.

> [!check]- Answer & Why
>
> - (a) **Direct exposure:** the loss travels through a contract.
> - (b) **Guilt by similarity**, producing a funding freeze: only resemblance links them.
> - (c) **Shared assets:** the loss travels through a price.

> [!question] 3. Novel transfer: rank and calculate (made up)  
> Lender F, which financed office buildings with 30-day borrowing, fails.
>
| Firm | Lends on | 30-day borrowing per 100 of assets |
| --- | --- | --- |
| G | Offices | 50 |
| H | Offices | 5 (the rest of its debt lasts 7 years) |
| I | Farm equipment | 50, with cash equal to 60% of it |
>
> (a) Rank the pressure. (b) G has cash 5, loans 95, 30-day debt 50, long-term debt 40 and equity 10. Its loans sell at 0.75 of book value. How much non-renewal can G survive?

> [!check]- Answer & Why  
> **(a) G, I, H.** The screen gives G $= 2 \times 0.50 = 1.0$, I $= 1 \times 0.50 = 0.5$ and H $= 1 \times 0.05 = 0.05$. I also has a large cash buffer. H could still struggle later, when its long debt needs refinancing.
>
> **(b) 35.** Cash covers 5. Raising $x$ from loans means selling $x/0.75$, a loss of $x/3$. Setting $x/3 = 10$ gives $x = 30$. The total is $5 + 30 = 35$, short of the 50 that could leave.

> [!question] 4. Novel transfer: bond portfolio (made up)  
> A portfolio is 60% Treasuries and 40% bonds of a look-alike lender. Both have modified duration 4, and the lender bonds have spread duration 4. In a flight to safety, Treasury yields fall 0.40 percentage points and the lender's **spread** (extra yield over Treasuries) widens 1.50 points. Estimate the portfolio's price change.

> [!check]- Answer & Why
>
> - Treasuries: $-4 \times (-0.40\%) = +1.6\%$.
> - Lender bonds: their yield changes by $-0.40 + 1.50 = +1.10$ points, giving $-4.4\%$.
> - Portfolio: $0.6(1.6\%) + 0.4(-4.4\%) = -0.8\%$.
>
> **Why:** falling safe yields help both holdings, but the spread loss on the suspect name more than cancels the gain. This is a first-order estimate that ignores convexity.

> [!question] 5. Spiral link: triggers and repo  
> A dealer borrows against 200 of bonds. After a similar dealer fails, the haircut rises from 3% to 15%. How much cash is needed? What is the "why now" signal?

> [!check]- Answer & Why  
> Borrowing falls from $200 \times 0.97 = 194$ to $200 \times 0.85 = 170$, so the dealer needs **24**. The signal is the look-alike's failure. No depositor queue is needed, because the lender runs by changing its terms.

**Ready to move on?** You should be able to rank unfamiliar firms, give a reason for each rank, and separate *pressure* from *survival*. If the ranking was hard, revisit the three-question screen. If the arithmetic was hard, redo Bank B from step 2.

### Retention Anchors

**Primitives**

- **Guilt by similarity:** suspicion based on visible resemblance.
- **Funding freeze:** money stops arriving or renewing for the suspect group.
- **Flight to safety:** money moves toward what seems safer.

**Causal edges**

- Failure → visible features become warning signs → look-alikes lose funding.
- Funding loss → forced sales → booked losses → weaker solvency → more funding loss.
- **[Inference]** Resemblance and runnability shape the pressure; cash and loss-absorbing equity shape survival.

**Refuted**

- "No shared loss means no danger."
- "Illiquid and insolvent stay separate in a panic."
- "AAA means safe to fund."
- "Hedged means risk-free."

## The Collateral Channel: AIG 2008

## The Collateral Channel: AIG 2008

### Advance Organizer

**Where you are.** This is Chapter 8, on contagion paths. You have seen losses travel when one firm fails to pay another. Here the trouble travels **before** the protected debt fails to pay.

**What you bring:**

- **Why AAA Can Hide a Cliff:** a senior slice (*tranche*) of a loan pool is safe until pool losses reach its starting point, then loses value quickly, especially when many loans fail together.
- **Credit Default Swaps:** the *buyer* pays a regular premium, and the *seller* pays if a named debt suffers a defined credit event.
- **Direct Dominoes:** if one firm cannot pay, the firm owed the money takes the hit, and may then fail to pay others.
- **What Every Hedge Leaves Behind:** a hedge removes some risk and leaves or creates others.

**The problem this solves.** A bank says, "We are covered, because a huge, highly rated insurer protects us." You will learn to test that claim.

Three terms used throughout:

| Term | Plain meaning |
| --- | --- |
| **Notional** | The amount of debt the protection covers |
| **Markdown** | A fall in the recorded market value of an asset |
| **Collateral threshold** | How much markdown the contract tolerates before the seller must hand over cash |

> [!question] Entry Prediction  
> A bank buys protection on a top-rated senior tranche from a large insurer. House prices fall. The tranche has **not yet missed any payment**, but its market price drops 10%.
>
> Who can run into trouble now: (a) nobody, because nothing has defaulted, (b) only the bank, or (c) the insurer, and then the bank? Name the mechanism before opening the answer.

> [!check]- Answer & Why  
> **(c) can happen.** If the contract requires the insurer to post collateral when the tranche's value falls, a price drop creates a cash bill today. An insurer without enough cash can fail while the tranche is still paying. The bank then loses its protection just when it needs it.
>
> Answer (a) confuses **default** (a payment is missed) with **a contractual demand for cash** (which can come much earlier).

---

### Concrete-to-Abstract Model

#### The concrete case

AIG was one of the world's largest insurance groups, and it held the top rating, AAA, until 2005. A unit called AIG Financial Products sold credit default swaps on **super-senior** tranches, the slices ranked to take losses last.

- At the end of 2007 this book covered roughly $527 billion of notional. About $78 billion of it referred to pools with exposure to home loans, including subprime loans (loans to weaker borrowers).
- Many contracts required AIG to post collateral if the protected assets lost value, with tougher terms if AIG's own rating fell.
- Buyers began demanding cash in 2007. Goldman Sachs's first call, in July 2007, was for $1.8 billion.
- On 15 September 2008 the major rating agencies downgraded AIG, sharply increasing what it had to post.
- On 16 September the Federal Reserve authorized a loan of up to $85 billion. Total government support committed later reached about $182 billion.

Collateral calls on these swaps were not AIG's only cash drain. Its securities-lending business, which lent out securities in return for cash, also had to hand large amounts of cash back.

#### The structure

```mermaid
flowchart TD
    A["Home-loan losses feared"] --> B["Protected senior tranches marked down"]
    B --> C["Contract requires seller to post cash"]
    C --> D["Seller's liquid cash shrinks"]
    D --> E["Seller is downgraded"]
    E -->|"tougher terms, bigger call"| C
    D -->|"cash runs short"| F["Seller cannot meet calls"]
    F --> G["Buyers lose protection"]
    G --> H["Buyers bear further losses"]
    H -->|"forced sales push prices down"| B
```

Read the two loops. A downgrade sends you back to a **bigger call**. Forced sales send you back to a **lower price**.

#### Three ideas to name

**1. Concentrated protection selling.** One seller promises a very large amount of protection, mostly in the same direction, on assets that fall together. One common shock then makes many buyers ask for cash at once. Selling to many different banks does not spread the risk if all the contracts depend on the same thing.

**2. Collateral-call transmission.** The contract turns a markdown into an immediate cash payment, before any default. If the seller cannot pay, the damage passes back to the buyers.

**3. Wrong-way risk.** The amount your counterparty owes you rises in the same conditions that make it less able to pay.

#### The invariant

In this simplified contract:

$$
\text{Required collateral} = (\text{markdown \%} - \text{threshold \%}) \times \text{notional}
$$

If the bracket is negative, the requirement is zero. Then:

$$
\text{New call} = \text{required now} - \text{already posted}
$$

$$
\text{Shortfall} = \text{new call} - \text{cash available (if positive)}
$$

Real contracts differed in their triggers and were often disputed. The rule to keep is that **the seller survives only if it can pay each call when it arrives**.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: Shield Co

Shield is an invented seller. All amounts are in billions.

- It has sold protection on senior tranches: $40 to Bank A, $30 to Bank B, $30 to Bank C, for $100 in total.
- It has $8 of liquid cash.
- The threshold is 4% while Shield is rated AA, and 0% if it falls to A.

| Stage | Markdown | Rating | Total required | New call | Cash after |
| --- | --- | --- | --- | --- | --- |
| 1 | 2% | AA | $0 | $0 | $8 |
| 2 | 8% | AA | $4 | $4 | $4 |
| 3 | 10% | AA | $6 | $2 | $2 |
| 4 | 10% | **A** | $10 | $4 | **short $2** |

**Step 1: small markdown.** 2% is below the 4% threshold. *Why it matters:* the contracts look harmless in calm conditions.

**Step 2: larger markdown.** $(8\% - 4\%) \times 100 = 4$. *Why:* all three contracts cross the threshold together, because their assets share one shock.

**Step 3: a bit worse.** $(10\% - 4\%) \times 100 = 6$. Shield already posted 4, so the new call is 2.

**Step 4: downgrade.** $(10\% - 0\%) \times 100 = 10$, so the new call is 4. Shield has 2. *Why this is the key step:* the assets did not move at all. Shield's own weakness created the bill.

Throughout all four stages, **no default payout was ever due**.

#### Follow the damage to Bank B

Assume Shield splits its last $2 in proportion to the calls, so each bank gets half of what it asked for. (Real failures need not split cash this neatly.)

| Bank B's position | Amount |
| --- | --- |
| Markdown on its $30 tranche at 10\% | $3.0 |
| Collateral received by stage 3 | $1.8 |
| Stage 4: owed $1.2, receives half | $0.6 |
| **Still uncovered** | **$0.6** |

Now suppose Shield fails, so B's protection ends, and the markdown reaches 20%. B's loss is $6. It holds $2.4 of collateral, leaving $3.6 unprotected. If B's equity is $3, **B is insolvent**, even though it was "hedged".

#### Why this is wrong-way risk

Picture 1,000 possible years. In 100 of them there is a housing crisis. The seller fails in only 10 of the 1,000, so it looks very safe. Suppose you are owed an uncovered $3 billion in a crisis year and nothing in a calm year.

| Case | Failures that land in crisis years | Expected loss |
| --- | --- | --- |
| Failure unrelated to crisis | 1 of the 10 | $\frac{1}{1000} \times 3$ billion = $3 million |
| Failure tied to crisis | all 10 | $\frac{10}{1000} \times 3$ billion = $30 million |

The seller has the **same 1% failure frequency** in both cases, yet your expected loss is ten times larger in the second. A rating tells you something about *how often* a firm may fail. You also need to know **when**.

> [!question] Faded Practice  
> A seller has sold $200 billion of protection and has $9 billion of cash. Its threshold is 5% at AA and 2% at A. Bank D bought $50 billion of the total.
>
> **Step 1 (done for you).** At a 7% markdown, rated AA: $(7\% - 5\%) \times 200 = 4$. The seller posts $4, leaving $5.
>
> **Step 2.** The markdown becomes 8% and the seller is downgraded to A. Find the new call and the shortfall.
>
> **Step 3.** The seller pays all its remaining cash, split in proportion. How much collateral does Bank D now hold in total?
>
> **Step 4.** How much of Bank D's markdown is uncovered?

> [!check]- Answer & Why  
> **Step 2.** Required: $(8\% - 2\%) \times 200 = 12$. New call: $12 - 4 = 8$. Shortfall: $8 - 5 = 3$ billion. Without the downgrade, the requirement would have been only $(8\% - 5\%) \times 200 = 6$, so the lower threshold doubled it.
>
> **Step 3.** Bank D is one quarter of the book. It already held $\frac{1}{4} \times 4 = 1$. Its new call is $\frac{1}{4} \times 8 = 2$, and it receives $\frac{5}{8}$ of that, or 1.25. Total: **$2.25 billion**.
>
> **Step 4.** Markdown: $8\% \times 50 = 4$. Uncovered: $4 - 2.25 = 1.75$ billion. Part of this is the 2% threshold, which was never owed as collateral, and part is the unpaid call.

#### Misconception repair

**"Buying from a large, highly rated firm removes the default risk."**  
It replaces part of one risk with another. You now depend on the seller paying, and on it paying *in the very conditions that hurt your asset*. Size can make matters worse if the firm is large because it sold the same promise to many buyers.

**"A AAA or senior label means the extreme-loss risk is tiny."**  
A high rating mainly speaks to how unlikely loss is judged to be. It does not promise a stable market price or a small loss in a crisis. Super-senior tranches could be marked down heavily while still paying, and those markdowns triggered cash calls.

**"We hedged, so the risk is gone."**  
Bank B still carried counterparty risk and a gap between its loss and the collateral held. The seller carried collateral-cash risk.

**"It was only a cash problem, not a solvency problem."**  
In a panic the two feed each other. Cash shortages force sales, sales lower prices, and lower prices reduce equity and raise further calls. Some assets taken off AIG's hands later recovered enough to earn the Federal Reserve a gain. That does not show AIG could have survived September 2008 unaided. How solvent AIG was at that moment is still debated.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In three to five sentences, explain how a protection seller can fail before the protected debt defaults, and why this can endanger the buyer.

> [!check]- Answer & Why  
> A strong answer links these steps: the protected asset is marked down; the contract therefore requires cash collateral; a downgrade can tighten the terms and raise the call; if calls exceed available cash, the seller cannot pay. The buyer then has an uncovered claim and may lose its protection while losses are still growing.
>
> The essential link is that **a change in value becomes a cash demand**. "The CDOs defaulted and AIG had to pay out" misses the mechanism.

> [!question] 2. New case  
> A bank holds a $5 billion senior slice of office-building loans and buys protection on all of it from Harbor Re. Harbor has sold $60 billion of protection, nearly all on similar office-loan slices, and has $3 billion of cash. The threshold is 5% at AA and 1% at A.
>
> So far the markdown has been 4% and nothing has been posted. It now reaches 9% and Harbor is downgraded to A. Assume cash is split in proportion.
>
> Find Harbor's shortfall and the bank's uncovered markdown. Then name the two weaknesses in the hedge.

> [!check]- Answer & Why  
> **Shortfall:** $(9\% - 1\%) \times 60 = 4.8$ billion is due, against $3 billion of cash, so Harbor is short **$1.8 billion**.
>
> **Bank:** it is owed $8\% \times 5 = 0.4$ billion. Harbor can pay $\frac{3}{4.8} = 62.5\%$, so the bank receives $0.25 billion. Its markdown is $9\% \times 5 = 0.45$ billion, so **$0.2 billion is uncovered**.
>
> **Weaknesses:** Harbor's selling is *concentrated*, so one office-market shock triggers all its calls together. The bank also faces *wrong-way risk*, because Harbor weakens exactly when the bank's claim on it grows.

> [!question] 3. Test a proposed fix  
> The bank suggests moving half its protection to Anchor Co, which is also AA and has also mostly sold office-loan protection. Does this solve the problem? What would help more?

> [!check]- Answer & Why  
> It helps only a little. It reduces dependence on one firm's own mistakes, but both sellers are likely to weaken in the same office-market crisis. **Two names are not two independent sources of payment.**
>
> Better options include sellers whose finances depend much less on office property, lower thresholds with frequent collateral posting, limits on exposure to any one seller or shared shock, and more equity at the bank for the risk that remains.
>
> Lower thresholds have a cost. They protect the buyer sooner but make the seller need cash sooner, so check that the seller holds enough.

---

### Retention Anchors

**Core primitives**

- **Concentrated protection selling:** one seller, many large promises tied to the same shock.
- **Collateral-call transmission:** markdown → cash demand → shortfall → buyer exposed.
- **Wrong-way risk:** what you are owed rises as the payer weakens.

**Causal edges**

- Value falls → collateral is due, possibly long before default.
- Seller is downgraded → terms tighten → call grows, even if asset prices stay still.
- Seller cannot pay → buyer's hedge fails → buyer's equity takes further losses.
- Forced sales → lower prices → larger calls.

**Boundary conditions**

- With no interim collateral clause, markdowns create no calls under that contract, but the buyer's claim on the seller can build up unsecured.
- A seller with ample cash and modest, varied exposures may meet its calls, and the chain stops there.
- Collateral already received protects the buyer only up to its amount. Later losses can exceed it.
- A seller whose health is unrelated to the protected asset has much less wrong-way risk, but still some counterparty risk.

**One question to carry forward:** *In the world where this hedge pays the most, will the seller still have the cash?*

## Draw the Contagion Map

## Draw the Contagion Map

### Advance Organizer

Start with four wrecks, told without technical vocabulary.

- **A bank and rising rates.** In March 2023, Silicon Valley Bank announced a loss on selling bonds that had fallen in price as interest rates rose, plus a plan to raise new capital. The next day depositors tried to withdraw about $42 billion. Regulators closed the bank the following day.
- **A hedge that demanded cash.** In September 2022, many UK pension funds held borrowed-money positions meant to protect them against falling rates. Rates jumped instead. The funds had to find cash quickly, sold government bonds, and pushed rates up further until the Bank of England stepped in.
- **Insurance on "safe" things.** In 2008, the insurer AIG had promised to cover losses on very highly rated securities. As their prices fell and AIG's own rating was cut, the contracts required it to hand over cash it could not raise, and the government rescued it.
- **The slow squeeze.** Short-term rates rise above long-term rates, lenders turn cautious, and firms with debt falling due cannot replace it.

In *One Skeleton, Three Wrecks* you saw that unlike disasters can share one shape: **exposure → thin cushion → urgent need for cash → forced action**. This unit follows that shape from one institution to the next.

**Goal.** From a raw description of a system you have never seen, draw who hits whom, through which channel, in what order, and where to cut the path.

**What you already have.** Harm can travel through assets two parties both own (no contract needed), through lenders pulling back from anyone who looks similar, and through contracts that demand cash when prices or ratings move, as at AIG.

**When to use this procedure.** Use it whenever a loss might force someone to act: a bond portfolio, a jump in credit spreads (the extra yield paid for default and related risks), a corporate hedge, or a bank run.

> [!question] Entry Prediction  
> Harbor Bank has equity (assets minus debts, the cushion that absorbs losses) of $60m. Rising rates cut the value of its bonds by $36m. Lakeside Bank has never lent to Harbor or borrowed from it.
>
> 1. Can Harbor's trouble reach Lakeside? By how many routes?
> 2. Harbor still has $24m of equity. Is it therefore safe?

> [!check]- Answer & Why
>
> 1. **Yes, by at least two routes at once.** If Harbor sells bonds that Lakeside also owns, the lower price hurts Lakeside. If Lakeside's depositors think it looks like Harbor, they may withdraw. Neither route needs a contract between the banks.
> 2. **No.** Positive equity means Harbor is solvent on paper today. If it must sell assets in a hurry at low prices to pay depositors, the sales themselves shrink the equity. A cash problem can turn into a solvency problem.

---

### Conceptual Why + Worked Example

#### Idea 1: The channel-labeled path map

A **channel-labeled path map** is a diagram of boxes (institutions or markets) joined by arrows. Each arrow says who hits whom and carries a label naming *how*.

| Label | How the hit travels | Question to ask |
| --- | --- | --- |
| **CONTRACT** | A fails to pay what it owes B, or B must deliver on a promise to A | Who is owed money, or owes it? |
| **PRICE** | A's forced trading moves the price of something B also holds or needs | Who owns, or must trade, the same thing? |
| **FUNDING** | Lenders, depositors or investors *choose* to pull back or demand tougher terms | Whose money can leave, and who looks like the victim? |
| **COLLATERAL** | An existing contract term *automatically* demands cash or assets when a price or rating moves | Who must hand over cash if this moves? |

The label matters because a remedy that works on one channel may do nothing on another.

**A crisis does not take turns.** It is tempting to picture a price problem, followed later by a funding problem. In fact one institution can be hit through several channels at the same moment. So at every box, ask all four questions.

#### Idea 2: Transmission order

**Transmission order** is the sequence in which the arrows can fire. Give the original shock the number 0. Each later arrow gets a number one higher than the event that triggers it. Arrows with the same number can fire together.

A shock that hits many holders directly is a **common shock**, not contagion. Contagion begins when one party's trouble or reaction harms another.

#### Idea 3: Amplifiers vs circuit breakers

An **amplifier** makes the next hit bigger or faster. A **circuit breaker** stops or shrinks a particular arrow. You met breakers, and their limits, in *Circuit Breakers and Their Limits*.

| Amplifiers | Circuit breakers | What the breaker cannot do |
| --- | --- | --- |
| High leverage (assets large relative to equity) | Equity that absorbs the loss | Absorb more than its size |
| Deposits above the insurance limit | Deposit insurance | Protect amounts above the limit |
| Overnight funding, rising haircuts | Long-term funding | Restore lost asset value |
| Daily cash calls, rating triggers | Spare cash, standby credit | Last forever |
| Many holders of the same asset | Emergency lending against collateral | Fill a hole in equity |
| Investors racing to exit a fund | Redemption gates (temporary limits on withdrawals) | Stop people running early from similar funds |

(A *haircut* is the part of a pledged asset's value that a lender will not lend against.)

#### The procedure

1. **Shock:** name it and estimate each first loss.
2. **Two tests per box:** *Solvent?* (equity left) and *Liquid?* (cash that can be raised against cash demanded now).
3. **Four channels:** draw every arrow from anyone forced to act.
4. **Number and loop:** order the arrows, then retest every box that was hit.
5. **Mark** amplifiers and breakers.
6. **Cut:** choose an early arrow with much downstream, match a breaker to its channel, and say what remains unfixed.

#### Worked example: the raw description

> All government bonds below are the same bond, with modified duration 6 (price falls about 6% for each 1 percentage point rise in yield). Yields jump 2 points. All loans are floating-rate, so this shock leaves their value unchanged.
>
> - **Harbor Bank:** cash 50, bonds 300, loans 650. Deposits 900 (500 uninsured), term debt 40, equity 60.
> - **Lakeside Bank:** cash 40, bonds 200, loans 260. Deposits 465 (200 uninsured), equity 35.
> - **Meadow Pension:** hedges its long-term pension promises with an interest-rate swap (an exchange of fixed for floating interest payments) that loses $0.05m for each basis point (0.01 point) rise. Cash 4, plus government bonds. It must pay swap losses in cash daily.
> - **Coastal Insurer:** holds 30 of Harbor's term debt. Equity 25. If Harbor fails, this debt recovers 40%.
>
> After the loss becomes known, Harbor's uninsured depositors ask for 145. Harbor sells bonds at 5% below the quoted price. Forced sales by Harbor and Meadow then push the quoted price down a further 2.5%. Seeing Harbor, Lakeside's uninsured depositors ask for 78. All amounts are in $ millions.

#### Steps 1 and 2: first losses and the two tests

| Box | First hit, with reason | Solvent? | Liquid? |
| --- | --- | --- | --- |
| Harbor | $300 \times 6 \times 0.02 = 36$ | Yes: $60-36=24$ | No: cash 50, demand 145 |
| Lakeside | $200 \times 6 \times 0.02 = 24$ | Yes: $35-24=11$ | Yes, until depositors react |
| Meadow | $200 \text{ bp} \times 0.05 = 10$ cash call | The hedge's loss is offset by cheaper promises | No: cash 4, demand 10 |

Harbor's leverage jumps from $1000/60 \approx 16.7$ to $964/24 \approx 40.2$. The same further loss now does far more damage relative to its cushion.

Meadow shows that **a hedge does not remove all risk**. Higher rates reduce the present value of its promises, which offsets the swap loss. That relief is not cash, while the swap loss must be paid today.

#### Steps 3 and 4: draw and number

```mermaid
flowchart TD
    S["Shock: yields up 2 points"]
    W["Swap clearing house"]
    D["Harbor uninsured depositors"]
    H["Harbor Bank"]
    M["Meadow Pension"]
    B["Government bond market"]
    L["Lakeside Bank"]
    C["Coastal Insurer"]
    S ==>|"0 shock: minus 36"| H
    S ==>|"0 shock: minus 24"| L
    S ==>|"0 shock: swap loses 10"| M
    W -->|"1 COLLATERAL: call 10"| M
    D -->|"1 FUNDING: 145 leaves"| H
    H -->|"2 PRICE: forced sale"| B
    M -->|"2 PRICE: forced sale of 6"| B
    B -->|"3 PRICE: minus 2.5 percent"| L
    B -->|"3 PRICE: loops back"| H
    H -->|"2 FUNDING: look-alike run of 78"| L
    L -->|"3 PRICE: more selling"| B
    H -.->|"3 CONTRACT: only if Harbor fails"| C
```

Now retest each box that was hit.

**Harbor.** It pays 145 using 50 of cash and 95 from selling bonds. Because of the 5% discount, it gives up bonds worth 100 to get 95, losing 5. Its equity falls to 19. The market drop then cuts its remaining 164 of bonds by $164 \times 0.025 = 4.1$, leaving **equity 14.9**. No new rate shock occurred: the need for cash destroyed solvency. It still has 355 of uninsured deposits against only 159.9 of bonds it could sell.

**Lakeside** is hit through two channels:

- PRICE: $176 \times 0.025 = 4.4$, so equity goes from 11 to 6.6.
- FUNDING: it pays 78 using 40 of cash and 38 from selling bonds worth 40, so equity falls to **4.6**.

Lakeside now has 122 of uninsured deposits and 131.6 of bonds. To pay all 122 at a 5% discount, it would sell $122/0.95 \approx 128.4$ of bonds and lose about 6.4. That exceeds its equity of 4.6. It could raise the cash and be insolvent for having done so. **In a panic, you cannot judge illiquidity and insolvency separately.**

**Coastal.** If Harbor fails, the loss is $30 \times (1-0.40) = 18$. Equity goes from 25 to 7. Coastal survives, so its buffer ends this branch.

#### Steps 5 and 6: mark and cut

- **Amplifiers:** Harbor's and Lakeside's leverage, uninsured deposits, shared bond holdings, and Meadow's daily cash calls.
- **Cut:** lend Harbor cash against its bonds. At a 5% haircut, bonds worth 264 support $264 \times 0.95 = 250.8$, more than the 95 needed. This cuts Harbor's forced sale. It can also calm the look-alike run, though that is not guaranteed.
- **Still unfixed:** the original losses of 36 and 24 remain, and Meadow needs its own source of cash or its sales continue.

---

### Faded Example

Now the loss starts with credit rather than rates. Amounts are in $ millions.

> - **Summit Insurer** sold Tideway Bank *protection* (a promise to pay if borrowers fail) on 400 of the AAA-rated top slice of a pool of business loans. Summit must post cash equal to any fall in the slice's market value. It has equity 50, cash 10 and a portfolio of corporate bonds.
> - A recession scare cuts the slice's price by 6%. No loan loss has reached the slice.
> - Summit sells corporate bonds to cover any cash shortfall. This widens spreads on those bonds by 0.40 points.
> - **Orchard Fund** holds 200 of those bonds, with spread duration 5 (price falls about 5% per 1 point of extra spread), and cash 6. Its investors then ask for 20 back.

Steps 1 and 2 are done for you: Summit's loss is $400 \times 0.06 = 24$, so equity falls to 26. Its protection is 8 times its starting equity.

> [!question] Complete the path map
>
| Order | From → To | Channel | Size |
| --- | --- | --- | --- |
| 0 | Scare → loan slice | shock | price down 6% |
| 1 | Tideway → Summit | (a) ___ | cash shortfall (b) ___ |
| 2 | Summit → Orchard | (c) ___ | loss (d) ___ |
| 3 | Investors → Orchard | (e) ___ | forced sales (f) ___ |
| If Summit fails | Summit → Tideway | (g) ___ | what disappears? |
>
> (h) Name one breaker, the arrow it cuts, and what it leaves unfixed.

> [!check]- Answer & Why
>
> - (a) **COLLATERAL.** The contract demands cash automatically when the price falls.
> - (b) **14.** The call is 24 and Summit has 10.
> - (c) **PRICE.** Summit and Orchard have no contract with each other. They share a kind of asset.
> - (d) **4**, from $200 \times 5 \times 0.004$.
> - (e) **FUNDING.** Investors choose to withdraw.
> - (f) **14**, because 20 is requested and 6 is in cash.
> - (g) **CONTRACT.** Tideway loses its protection, probably when it wants it most. A protection seller that weakens as the insured risk worsens is *wrong-way risk*. Tideway's hedge had not removed its risk.
> - (h) One good choice: emergency lending to Summit against its bonds. It cuts the forced sale, so arrow 2 and probably arrow 3 shrink. It does not reverse the loss of 24 or stop further calls if the slice keeps falling.
>
> **AAA did not mean low tail risk.** (*Tail risk* is the chance of rare, severe outcomes.) A rating is an opinion about credit loss. It does not promise a stable price. A top slice can be protected in ordinary times yet lose value in exactly the crisis that hits many borrowers together.

---

### Boundary Conditions & Failure Modes

| Where the map can mislead | What to do |
| --- | --- |
| An arrow is read as a certainty | An arrow is a possible route. Compare the hit with the buffer to see whether it travels further. |
| Only contracts are drawn | Read every holdings and funding line. PRICE and look-alike runs need no contract between the victims. |
| Book equity looks healthy | Bonds carried at original cost can hide a market loss that becomes real when they are sold. |
| Duration is used for a large shock | It is a first estimate. Add the convexity correction, and watch for prepayment or call features that change behavior. |
| "It is hedged," so the arrow is deleted | Check margin calls, the other side's strength, mismatched assets or dates, and hedge size. |
| A breaker is assumed to fix everything | Check which arrow it cuts, how much it covers, and how quickly it arrives. |

**When there is little to map.** A loss is not automatically contagion. An investor with no debt, no one able to withdraw and no reason to sell can lose money without passing harm along by these forced routes.

---

### Exit Check (Unassisted Problem & Transfer)

Work both without looking back. Sketch your map before opening an answer.

> [!question] Part A: Unseen bond portfolio ($ millions)
>
> - **Ridgeway Fund** holds 200 of corporate bonds with spread duration 7. It is funded by 190 of overnight repo (a loan secured on the bonds) and 10 of equity. The haircut is 5%.
> - **Beacon Bank** is the repo lender. Its equity is 15.
> - **Cedar Life** holds 300 of the same bonds. Its equity is 25. Its policyholders cannot withdraw quickly.
> - Spreads widen 0.50 points. Beacon then raises the haircut to 8%.
>
> 1. Find Ridgeway's equity and leverage before and after the spread move.
> 2. If Ridgeway could sell at current prices, how much must it sell to meet the new haircut?
> 3. Instead, Ridgeway fails to pay. Beacon seizes all the bonds and sells them. The market price drops 4%, and Beacon receives that lower price. Find Beacon's and Cedar's equity.
> 4. Draw the map with numbered channels, then choose a cut.

> [!check]- Answer & Why  
> **1.** Loss $=200 \times 7 \times 0.005 = 7$. Equity falls from 10 to 3. Leverage rises from 20 to $193/3 \approx 64$.
>
> **2.** Selling $x$ repays $x$ of the loan. The loan must be no more than 92% of the remaining bonds:
>
> $$
> 190 - x \le 0.92(193 - x) \;\Rightarrow\; x \ge 155.5
> $$
>
> The immediate gap is only 12.44, but selling bonds also removes collateral. Closing the gap by sales alone takes 155.5.
>
> **3.** Sale proceeds are $193 \times 0.96 = 185.28$. Beacon is owed 190, so it loses 4.72 and has **10.28**. Ridgeway's equity is gone.
>
> Cedar first loses $300 \times 7 \times 0.005 = 10.5$, then $289.5 \times 0.04 = 11.58$. It has **2.92** left.
>
> **4.** The map:
>
| Order | Arrow | Channel |
| --- | --- | --- |
| 0 | Spread shock → Ridgeway and Cedar | common shock |
| 1 | Beacon → Ridgeway (higher haircut) | FUNDING |
| 2 | Ridgeway → Beacon (unpaid loan) | CONTRACT |
| 2 | Beacon's sale → Cedar | PRICE |
>
> - **Amplifiers:** high leverage, overnight funding, no spare cash.
> - **Breakers:** Beacon's equity absorbs its loss. Cedar's locked-in funding avoids a run and a further forced sale.
> - **Cut:** arrow 1. Fresh equity of 12.44, or funding arranged earlier whose amount and terms cannot change during the stress, would prevent the seizure.
> - **A limit to notice:** an emergency lender using a 5% haircut would lend only $193 \times 0.95 = 183.35$, still short of 190.
> - Cedar is solvent but fragile. Surviving without a run is not the same as being unharmed.

> [!question] Part B: Transfer to a new setting  
> **Northwind Power** will produce 2 million units of electricity next year. It locks in $50 a unit by selling futures (exchange contracts whose gains and losses are settled in cash daily). The price jumps to $90.
>
> It has equity $150m, cash $20m and an unused $30m credit line from Granite Bank. Other power firms have similar hedges and borrow from Granite.
>
> 1. Is Northwind solvent? Is it liquid?
> 2. Draw the path. What could make the next round?
> 3. Its positions are closed at $90 because it cannot pay. Power then returns to $50. What happens to equity?
> 4. Was hedging the mistake? Where would you cut?

> [!check]- Answer & Why  
> **1.** The futures loss is $2 \times (90-50) = 80$ million dollars. If the price stays at $90, the future power is worth $80m more, so economic equity is about unchanged at $150m. It is **solvent but illiquid**: it can raise only $50m and is $30m short.
>
> **2.** The path:
>
> - (1) COLLATERAL: the exchange's cash call hits Northwind.
> - (2) CONTRACT: Northwind draws its credit line, taking cash from Granite and increasing Granite's exposure.
> - (3) PRICE: closing Northwind's sold futures means *buying* them back, which can push the price higher.
> - (4) COLLATERAL: other power firms face larger calls, draw on Granite, and the loop repeats.
>
> Granite may also tighten lending (FUNDING), and a Northwind failure would hit it through CONTRACT. Forced *buying* can spread harm just as forced selling can.
>
> **3.** The $80m futures loss is now locked in, and the matching gain on power disappears. Equity falls to about $70m. A cash shortage became a lasting loss of equity.
>
> **4.** The hedge did its price job. The missing piece was cash for the journey. Cut before close-out with standby or emergency credit large enough for the calls, backed by the future power sales. This does not remove the risk of even larger calls, lower output than planned, or a hedge bigger than output.

---

### Retention Anchors

**Decision triggers**

| When you see | Do this |
| --- | --- |
| Bonds and a rate or spread move | Estimate the loss with duration, then compare it with equity |
| Money that can leave soon | Compare it with cash and sellable assets |
| "Hedged" or "insured" | Ask who must post cash, and whether the other side can pay |
| Two holders of one asset | Draw a PRICE arrow if either may be forced to trade |
| Similar-looking institutions | Check for a look-alike FUNDING arrow |
| A proposed rescue | Name the arrow it cuts and what remains |

**Invariants**

- A map states **who, to whom, how and when**.
- Every box gets two tests (solvent and liquid) and every new hit triggers a retest.
- Channels can strike together and feed one another.

**Error traps**

- Treating one channel as the whole crisis.
- Calling a firm safe because it is solvent before the forced trades.
- Reading AAA as "cannot cause or suffer a severe crisis loss".
- Reading "hedged" as "needs no cash".
- Counting a shared shock as contagion.

## Capstone A: Unseen Portfolio and Hedge

## Capstone A: Unseen Portfolio and Hedge

### Advance Organizer

Three episodes show what this procedure is meant to catch.

- **Rate shock, then run.** Silicon Valley Bank held large amounts of long-term bonds bought when rates were low. Rates rose and the bonds lost market value. In March 2023 the bank announced a loss of about $1.8 billion on a bond sale, depositors rushed to withdraw, and it was closed within days.
- **A hedge that needed cash.** In September 2022, UK pension funds using borrowed money to hedge their long-term promises faced sudden collateral calls when government bond yields jumped. Forced bond sales pushed yields higher still, and the Bank of England stepped in.
- **A safe label with a cliff.** In 2007–08, many mortgage securities rated AAA (the top rating) were sharply downgraded when losses arrived across many mortgages at once.

**Goal.** Given a new portfolio, find its exposures, what the hedge leaves behind, and the shock that breaks it.

**Use this when** a portfolio combines borrowed money, interest-rate or credit risk, and possibly a hedge.

**Two new tools**

- An **integrated rate-and-spread stress report** is one account showing how rate shocks and spread shocks together affect equity *and* cash. A **spread** is the extra yield a risky borrower pays above the government rate.
- A **reverse stress test** starts from the failure ("equity is zero" or "cash is zero") and solves for the shock that causes it.

**Refreshers**

- **Prepayment and extension:** callable or prepayable cash flows can arrive sooner when rates fall and later when rates rise.
- **Twists and buckets:** different maturities can move by different amounts, so sensitivity is tracked by maturity group.
- **Balance-sheet stress test:** reprice assets and liabilities, then recompute equity as the residual.
- **Spread blowouts:** prices can fall heavily when spreads widen, even with no default.
- **Hedge or hidden bet:** compare the hedge's size, driver and timing with the exposure it claims to offset.

> [!question] Entry Prediction  
> A fund has 100 of equity supporting 1,000 of assets. A hedge cancels most of its interest-rate risk. Its "most likely" scenario loses only 3.8. **Is that enough to call it safe? What might break first?**

> [!check]- Answer & Why  
> No. One scenario shows one point, not where the edges are. In the worked example below, this fund runs short of **cash** while it still has 76 of equity. A naive check looks only at the likely case and only at solvency (whether assets exceed debts).

### Conceptual Why + Worked Example

#### Why the method works

| Idea | Why it matters |
| --- | --- |
| Measure in money per basis point | Money exposures can be added and subtracted; durations of different-sized positions cannot |
| Keep rates and spreads separate | A government-rate hedge does nothing for a wider company spread |
| Track cash beside equity | Lenders and hedge partners demand cash, not accounting equity |
| Run several scenarios | A hedge can help in one and hurt in another |
| Solve backward | It finds the breaking point without first guessing which shock will happen |

**DV01** is the money gained or lost when rates move by 1 basis point (0.01 percentage points):

$$
\text{DV01} = \text{value} \times \text{modified duration} \times 0.0001
$$

**Spread DV01** is the same calculation using spread duration.

#### Harbor Fund (all amounts in $ millions)

| Item | Value | Modified duration | Spread duration |
| --- | --- | --- | --- |
| Government bonds | 500 | 6 | 0 |
| Company bonds | 450 | 4 | 4 |
| Cash | 50 | 0 | 0 |
| Repo debt | 900 | about 0 | none |
| Equity | 100 |  |  |

A **repo** is short-term borrowing with bonds pledged as collateral. A **haircut** is the share of the bond's value the lender will *not* lend against: now 2% on government bonds and 8% on company bonds.

Harbor also has a **pay-fixed swap**: it pays a fixed rate and receives a floating one, so it gains when rates rise. Its DV01 is 0.40. Gains and losses are settled daily in cash (**variation margin**).

#### Step 1: Find leverage

$$
\text{Leverage} = 1000 / 100 = 10
$$

*Why:* at 10 times leverage, a 1% asset loss removes 10% of equity.

#### Step 2: Find exposures and net the hedge

- Government rate DV01: $500 \times 6 \times 0.0001 = 0.30$
- Company rate DV01: $450 \times 4 \times 0.0001 = 0.18$
- Net rate DV01: $0.30 + 0.18 - 0.40 = 0.08$
- Spread DV01: $450 \times 4 \times 0.0001 = 0.18$

*Why:* the swap offsets 0.40 of 0.48 rate exposure and **none** of the spread exposure.

#### Step 3: Write the loss rule

With $\Delta r$ and $\Delta s$ as rate and spread changes in basis points:

$$
\Delta E \approx -0.08\,\Delta r - 0.18\,\Delta s
$$

*Why:* each net exposure is multiplied by its own shock. This assumes all maturities move equally and uses the small-change approximation.

#### Step 4: Run several scenarios, including cash

Cash left is starting cash, plus or minus swap margin, minus any repo amount lenders will no longer finance. In stressed cases B to D, the company-bond haircut rises to 15%.

| Scenario | $\Delta r$ | $\Delta s$ | Equity left | Cash left after repo demand |
| --- | --- | --- | --- | --- |
| A: most likely | +25 | +10 | 96.2 | +50.9 |
| B: rates jump | +200 | 0 | 84 | +13.1 |
| C: flight to safety | −100 | +200 | 72 | **−3.4** |
| D: rates and spreads rise | +200 | +300 | 30 | **−32.8** |

**Scenario C in detail**

1. Government bonds rise to $500 + 30 = 530$.
2. Company bonds become $450 + 18 - 36 = 432$.
3. The swap loses $0.40 \times 100 = 40$, leaving 10 cash.
4. Lenders now provide $530 \times 0.98 + 432 \times 0.85 = 886.6$.
5. Harbor owes 900, so it must find 13.4 with only 10 available.

*Why it matters:* Harbor still has 72 of equity but cannot meet the demand.

#### Step 5: Follow the transmission path

```mermaid
flowchart TD
    A[Flight to safety] -->|rate channel| B[Swap loses value]
    A -->|spread channel| C[Company bonds lose value]
    A -->|funding channel| D[Haircut rises]
    B -->|margin call| E[Cash falls]
    C -->|less collateral| F[Borrowing capacity falls]
    D -->|less lent per bond| F
    E --> G[Cash shortfall]
    F --> G
    G --> H[Forced bond sales]
    H -->|price impact| C
    H -->|fire-sale losses| I[Equity falls]
```

Selling is less helpful than it looks. Suppose Harbor sells company bonds at a 5% fire-sale discount. Each 1 of market value raises 0.95 cash but removes 0.85 of borrowing capacity, a net gain of only 0.10. Covering 3.4 therefore takes **34 of bonds**, at a loss of 1.7.

#### Step 6: Reverse stress test

For equity, set the loss equal to 100:

$$
0.08\,\Delta r + 0.18\,\Delta s = 100
$$

For cash, set "cash left" equal to zero, using the 15% stressed haircut. In scenario C's rate path:

$$
\text{Cash left} = 10 - \left[900 - 519.4 - 0.85(468 - 0.18\,\Delta s)\right] = 27.2 - 0.153\,\Delta s
$$

So cash reaches zero at $\Delta s \approx 178$.

| Rate change held at | Spread widening that exhausts cash | Spread widening that exhausts equity |
| --- | --- | --- |
| +200 | about 86 | about 467 |
| 0 | about 147 | about 556 |
| −100 | about 178 | 600 |

**Two breaking points per rate path (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 230" width="100%" role="img">  
 <title>Two breaking points per rate path (svg_diagram)</title>  
 <g font-size="13" fill="currentColor">  
 <text x="10" y="55">Rates +200</text>  
 <text x="10" y="115">Rates flat</text>  
 <text x="10" y="175">Rates −100</text>  
 <text x="110" y="215">0 bp spread widening</text>  
 <text x="520" y="215">600 bp</text>  
 </g>  
 <g stroke-width="10" fill="none">  
 <path d="M110 50 H179 M110 110 H228 M110 170 H252" stroke="`#2a9d8f`" />  
 <path d="M179 50 H484 M228 110 H555 M252 170 H590" stroke="`#e9a23b`" />  
 </g>  
 <g stroke="currentColor" stroke-width="2">  
 <path d="M179 38 V62 M228 98 V122 M252 158 V182 M484 38 V62 M555 98 V122 M590 158 V182" />  
 </g>  
 <g font-size="12" fill="currentColor" text-anchor="middle">  
 <text x="179" y="32">cash out 86</text>  
 <text x="228" y="92">cash out 147</text>  
 <text x="252" y="152">cash out 178</text>  
 <text x="484" y="32">equity zero 467</text>  
 <text x="555" y="92">equity zero 556</text>  
 <text x="580" y="152">equity zero 600</text>  
 </g>  
</svg>

The amber stretch is the danger zone: equity is positive on paper, but forced selling has begun. Illiquidity (no cash now) and insolvency (assets below debts) interact, because forced sales turn the first into losses that move you toward the second.

#### Step 7: Give the verdict

**Harbor is fragile.** The hedge greatly reduces losses from rising rates: without it, a rise of about 208 basis points would erase equity, compared with about 1,250 with it. It does not cover spreads or haircuts, and it creates margin calls when rates fall. The nearest tested breaking point is cash, under rising rates plus spread widening of about 86.

### Faded Example

**Pier Bank** ($ millions). Assume market value equals book value before the shock.

| Item | Value | Modified duration |
| --- | --- | --- |
| Cash | 60 | 0 |
| Securities, held at amortized cost | 540 | 5 |
| Loans | 400 | 2 |
| Deposits | 920 | 1 (behavioral) |
| Equity | 80 |  |

It has a daily-margined pay-fixed swap with DV01 of 0.05. Rates rise **300** basis points; spreads are unchanged. Then **550** of uninsured deposits leave. A lender advances 95% of the securities' new market value. Loans can be sold at **30% below** their new market value.

**Already done:** securities DV01 is 0.27, loans 0.08 and deposits 0.092.

> [!question] Faded Step 1  
> Find the net rate DV01, the economic value of equity (EVE) after the shock but before the run, and the rate rise that would take EVE to zero.

> [!check]- Answer & Why  
> Net DV01 = $0.27 + 0.08 - 0.092 - 0.05 = 0.208$.
>
> EVE = $80 - 0.208 \times 300 = 17.6$.
>
> Reverse stress: $80 / 0.208 \approx 385$ basis points.
>
> **Why:** deposits and the swap both offset asset losses. Reported equity can still show 80 because amortized-cost accounting does not mark the securities down.

> [!question] Faded Step 2  
> How much cash can Pier raise before selling loans? What gap remains?

> [!check]- Answer & Why  
> Securities are worth $540 - 81 = 459$, so borrowing raises $459 \times 0.95 = 436.05$.
>
> Add 60 of cash and 15 of swap margin: **511.05**.
>
> Gap = $550 - 511.05 = 38.95$.
>
> **Why:** the securities support only what the lender will advance, not their old book value.

> [!question] Faded Step 3  
> Find final economic equity. Remember that departing depositors are paid in full.

> [!check]- Answer & Why  
> **Lost deposit offset:** $550 \times 1 \times 0.0001 \times 300 = 16.5$. Departed deposits no longer behave like longer-term funding.
>
> **Loans to sell:** $38.95 / 0.70 \approx 55.64$ of market value.
>
> **Fire-sale loss:** $55.64 - 38.95 \approx 16.69$.
>
> **Final equity:** $17.6 - 16.5 - 16.69 \approx -15.6$.
>
> **Why:** Pier was solvent before the run on a going-concern basis (deposits staying). The run removed that support and forced a sale, leaving it insolvent. The first rate-only reverse stress of 385 basis points was therefore too generous.

### Boundary Conditions & Failure Modes

| Where the shortcut breaks | What happens | What to do |
| --- | --- | --- |
| Large shocks | Straight-line DV01 ignores price curvature | Add a convexity correction or reprice in full |
| Prepayment or call rights | Negative convexity and extension can shrink gains or enlarge losses | Recompute cash flows under each rate path |
| Curve twists | A small net DV01 can hide large opposite maturity buckets | Stress each bucket |
| AAA securitized slices | Little happens until losses cross a threshold, then value falls quickly | Stress default losses through the waterfall |
| Imperfect hedge | The hedge moves differently from the asset (basis risk) | Shock the two separately |
| Hedge partner weakens | Protection may fail when needed; wrong-way risk makes this worse | Remove or reduce the hedge benefit |
| Forced selling | Your sales move prices and can spread losses to other holders | Add price impact round by round |

**A twist example.** Suppose Harbor's asset DV01 of 0.48 sits in the 10-year bucket and its swap's 0.40 sits in the 2-year bucket. If only the 10-year rate rises 50, the loss is $0.48 \times 50 = 24$. The single net DV01 would have suggested $0.08 \times 50 = 4$.

**What a reverse stress does not tell you.** It gives the size of a breaking shock, not its probability. With two or more drivers, many different combinations can break the same portfolio.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem: Lantern Credit Fund  
> All amounts are in $ millions.
>
| Item | Value | Rate duration | Spread duration | Haircut now / stressed |
| --- | --- | --- | --- | --- |
| Government bonds | 400 | 7.5 | 0 | 2% / 2% |
| AAA floating-rate securitized slice | 550 | 0 | 4 | 5% / 15% |
| Cash | 50 | 0 | 0 | none |
>
> Repo debt is 900 and equity is 100. A daily-margined pay-fixed swap has DV01 0.30. The AAA slice absorbs pool losses from **12% to 100%**.
>
> The manager says: "We are rate-hedged and AAA, so we are safe."
>
> 1. Find leverage, net rate DV01 and spread DV01.
> 2. Stress rates −150 and spreads +100, using stressed haircuts. Find equity and cash left.
> 3. On that rate path, find the spread widening that exhausts cash. Also find the widening that exhausts equity.
> 4. Separately, find the realized pool loss that wipes out equity.
> 5. State the residual risks and your verdict.

> [!check]- Answer & Why  
> **1. Exposures.** Leverage is $1000/100 = 10$. Government DV01 is 0.30, so net rate DV01 is $0.30 - 0.30 = 0$. Spread DV01 is $550 \times 4 \times 0.0001 = 0.22$.
>
> **2. Stress.**
>
> - Equity: $100 - 0.22 \times 100 = 78$.
> - Cash after margin: $50 - 0.30 \times 150 = 5$.
> - Government bonds: $400 + 45 = 445$. AAA slice: $550 - 22 = 528$.
> - Borrowing capacity: $445 \times 0.98 + 528 \times 0.85 = 884.9$.
> - Cash left: $5 - (900 - 884.9) = -10.1$.
>
> **3. Reverse stress.** Cash left is $8.6 - 0.187\,\Delta s$, so cash runs out at about **46** basis points. Equity reaches zero at $100/0.22 \approx$ **455**.
>
> **4. Cliff.** The slice is 88 percentage points wide:
>
> $$
> 550 \times \frac{L - 12}{88} = 100 \Rightarrow L = 28
> $$
>
> A **28%** pool loss wipes out equity. For example, 40% of loans defaulting with 70% lost on each gives 28%.
>
> **5. Verdict.** Highly fragile. The risks left are spread widening, margin calls, higher haircuts, failure to renew the repo, correlated defaults, the hedge partner failing, and curve or convexity effects.
>
> **Why the manager is wrong:** zero net rate DV01 removes only the first-order effect of a parallel rate move on equity. The swap still needs cash when rates fall. AAA describes a rating, not the size of loss if the unlikely common shock arrives.

> [!question] Transfer: The Developer's "Safe" Loan  
> A developer has a 200 floating-rate loan due in one year. It enters a **5-year** pay-fixed swap on **300**, with modified duration 4.5 for this exposure. It has 12 of cash, and the swap is margined daily.
>
> Rates fall 100 basis points across all maturities. Find the approximate margin call, the yearly interest saving on the loan, and the rate fall that exhausts cash. What is wrong with the hedge?

> [!check]- Answer & Why  
> Swap DV01 = $300 \times 4.5 \times 0.0001 = 0.135$.
>
> A 100 fall causes a margin call of about **13.5**, more than the 12 available.
>
> The loan's yearly interest falls by about $200 \times 1\% = 2$, but that saving arrives over time. The margin is due now.
>
> Reverse stress: $12/0.135 \approx$ **89 basis points**.
>
> **Why it fails:** the swap is over-hedged by 100 and lasts four years longer than the loan. It also creates a gain–loss timing mismatch. The extra size and time are effectively new bets. Lower rates sound helpful to a borrower, yet they cause the cash failure.

### Retention Anchors

**Decision sequence:** Balance sheet → money exposures → net hedge → several scenarios → cash path → cliffs and feedback → reverse stress → verdict.

| Trigger | Do this |
| --- | --- |
| "We're hedged" | Ask: against which shock, in what size, for how long and with what cash demand? |
| "It's AAA" | Find the loss threshold and test many defaults arriving together |
| "It's only a liquidity problem" | Price the forced sale and recompute equity |
| "The likely case is fine" | Test other paths and solve for the breaking points |
| "Net DV01 is tiny" | Check spreads, maturity buckets and cash |

**Invariants**

- Equity equals assets minus liabilities, using one consistent valuation basis.
- A hedge offsets only the exposure that moves with it.
- At high leverage, a small percentage loss on assets is a large percentage loss of equity.
- A portfolio has more than one breaking point. Report the nearest one, and say which rate path it depends on.

**Next:** Capstone B applies contagion and diagnosis skills to an unseen panic.

## Capstone B: Unseen Panic

## Capstone B: Unseen Panic

### Advance Organizer

**Where you are.** This is Unit 56 of 56. You receive a brief you have not seen, with gaps in it, and return three verdicts without help:

- **Exposure:** what the firm loses when prices move.
- **Fragility:** whether it can absorb that loss and pay whoever wants cash now.
- **Contagion:** who else gets hurt, and through which link.

**What you bring.**

- **Diagnose a Run Unaided:** compare the cash that can leave quickly with the cash you can raise quickly, then test whether raising it destroys equity.
- **Draw the Contagion Map:** draw firms as points and label each link with the channel that carries damage.
- **Capstone A:** test a hedge by asking what it leaves uncovered under stress.

**What is new.** Real briefs have holes. You will learn **diagnosis with missing data**, and how to attach **stated assumptions and a confidence level** to each verdict.

All firms in the practice cases are invented. Amounts are in $ millions unless stated otherwise.

> [!question] Entry Prediction  
> Kestrel Bank reports equity of $70 and holds $80 in cash. It owns AAA-rated paper (the top credit grade) and has a hedge (a contract that gains when its bonds lose). Rates and credit spreads have just jumped, and you do not know how many depositors will leave.
>
> Commit to two answers. (1) Does Kestrel belong on a map of firms that could spread trouble? (2) Can you give any verdict yet?

> [!check]- Answer & Why  
> (1) **Yes.** A top rating and a hedge do not remove price losses, short-term borrowing or links to other firms.
>
> (2) **Yes, some.** A verdict that comes out the same across every plausible value of the missing number can be given now. One that changes must be stated with the value at which it changes.

### Concrete-to-Abstract Model

#### Three real wrecks

**A rate shock.** In March 2023, Silicon Valley Bank held many long-term bonds, which had fallen in value as interest rates rose. Most of its deposits were uninsured, meaning above the government guarantee limit. It announced a loss on a bond sale, depositors tried to withdraw about $42 billion in one day, and it was closed the next morning. The US yield curve had inverted in 2022: short-term rates rose above long-term rates, a pattern that has often come before tighter lending.

**A hedging blowup.** In 2022, many UK pension funds used borrowed money in hedges against falling rates. Rates on government bonds instead shot up. The hedges demanded cash at once, funds sold government bonds to raise it, and those sales pushed rates higher still. The Bank of England stepped in to buy bonds.

**A top rating with a cliff.** In 2007–08, many AAA-rated slices of mortgage pools fell sharply in price and were downgraded. A slice could look safe while losses stayed small, then suffer badly when many loans failed together.

#### The shared skeleton

```mermaid
flowchart TD
    S["Shock: rates or spreads jump"] --> L["Loss in asset value"]
    L --> E["Thinner equity"]
    E --> R["Lenders and depositors ask for cash"]
    R --> B{"Enough ready cash?"}
    B -- "Yes" --> H["Holds for now"]
    B -- "No" --> F["Forced sale at a discount"]
    F --> E
    F --> P["Market price falls"]
    P --> O["Other holders lose"]
    R --> C["Linked firms and look-alikes come under pressure"]
```

Look at the loop from **forced sale** back to **thinner equity**. A cash problem (**illiquidity**) creates a loss, and enough loss creates **insolvency** (assets worth less than debts). During a panic you must test the two together.

#### The invariant: what a complete verdict contains

> **Claim + assumptions + confidence + the evidence that would change it.**

For missing data, work in four moves:

1. **Sort** every item into *given*, *calculated* or *missing*.
2. **Assume** a plausible low and high value for each missing item that matters.
3. **Calculate** both ends.
4. **Find the flip point**, the value at which the verdict changes.

This course uses a simple confidence rule:

| Confidence | Meaning |
| --- | --- |
| High | The verdict holds across the whole plausible range |
| Medium | It holds in your main case and flips only near an edge |
| Low | It flips well inside the plausible range |

Confidence describes **how firmly the verdict survives your unknowns**. It does not describe how bad the outcome is.

### Worked → Faded Practice + Misconception Repair

#### Worked example: Kestrel Bank

| Assets | Amount | Funding | Amount |
| --- | --- | --- | --- |
| Cash | 80 | Insured deposits | 250 |
| Government bonds | 400 | Uninsured deposits | 500 |
| AAA slice of a loan pool | 200 | Overnight loan from Finch Fund | 180 |
| Loans | 320 | Equity | 70 |
| **Total** | **1,000** | **Total** | **1,000** |

**The brief also says:**

- Government bonds have modified duration 6 (each 1 percentage point rise in rates cuts value by about 6%). They are carried at original cost, which was their market value before the shock.
- Rates rose 200 basis points (one basis point is 0.01 percentage point).
- The AAA slice pays a floating rate. Its spread duration is 4, and its spread (extra yield demanded for risk) widened 200 basis points.
- An interest-rate swap with Orchard Insurance gains $0.10 per basis point rise.
- Finch Fund is a money market fund, a pooled fund that lends short-term.
- Orchard has equity of $60, holds $300 of the same AAA slice, and owes Kestrel the swap gain.

**Step 0. Sort what is missing.** *Why first: it stops a guess from slipping in as a fact.*

The brief does not say how much money will leave, whether a lender will accept the AAA slice, what discount a loan sale needs, or whether Orchard has posted collateral (assets set aside to cover what it owes).

**Step 1. Exposure.** *Why: you need the loss before you can judge whether equity absorbs it.*

The bonds' DV01 (dollar change per basis point) is:

$$
400 \times 6 \times 0.0001 = 0.24
$$

| Item | Calculation | Effect |
| --- | --- | --- |
| Bonds | $0.24 \times 200$ | −48 |
| Swap | $0.10 \times 200$ | +20 |
| AAA slice | $200 \times 4 \times 0.02$ | −16 |
| **Net** |  | **−44** |

This is the first-order (straight-line) estimate. Curvature would make the bond loss somewhat smaller.

**Step 2. Solvency before any run.** *Why: the accounts may not show what the assets would fetch today.*

Economic equity is $70 - 44 = 26$. Assets are now worth $1000 - 48 + 20 - 16 = 956$. Leverage (assets divided by equity) is:

$$
956 / 26 \approx 36.8
$$

A further fall of under 3% in asset value would erase equity.

**Step 3. Liquidity.** *Why: positive equity cannot pay a withdrawal unless it can become cash in time.*

Runnable funding is uninsured deposits plus the Finch loan: $500 + 180 = 680$.

To borrow cash, Kestrel pledges assets. The lender applies a **haircut**, lending less than market value. **Assume** 5% on government bonds and 20% on the AAA slice, with cash available the same day.

| Ready cash | Calculation | Amount |
| --- | --- | --- |
| Cash |  | 80.0 |
| Against government bonds | $352 \times 0.95$ | 334.4 |
| Against AAA slice | $184 \times 0.80$ | 147.2 |
| **Total** |  | **561.6** |

Ready cash covers $561.6 / 680 \approx 83\%$ of runnable funding. If the lender refuses the slice, the total is 414.4, or about 61%.

**Step 4. Does the cash problem become a solvency problem?** *Why: this is the fire-sale threshold from earlier in the course.*

Suppose all 680 leaves and the slice is accepted. Kestrel is short $680 - 561.6 = 118.4$, so it must sell loans. **Assume** a 20% discount. Raising 118.4 means selling loans carried at 148:

$$
\text{sale loss} = 148 - 118.4 = 29.6 > 26
$$

Kestrel becomes insolvent. The discount at which the loss exactly equals equity is about **18%**. At a smaller discount it survives this step, barely.

Now take a middle case where 75% leaves, or 510:

| Condition | Shortfall | Loan sale loss at 20% | Equity left |
| --- | --- | --- | --- |
| Slice accepted | 0 | 0 | 26 |
| Slice refused | 95.6 | 23.9 | 2.1 |
| Slice refused and Orchard pays none of the 20 | 95.6 | 23.9 | −17.9 |

One unknown can look survivable alone and be fatal in combination.

**Step 5. Contagion.** *Why: a verdict on one firm misses where its damage goes next.*

```mermaid
flowchart LR
    F["Finch Fund"] -- "Funding: can refuse to renew 180" --> K["Kestrel Bank"]
    K -- "Credit loss: may not repay 180" --> F
    O["Orchard Insurance"] -- "Counterparty: may not pay 20" --> K
    K -- "Common asset: slice sale lowers price" --> O
    K -- "Similarity: fear spreads" --> B["Look-alike banks"]
```

Orchard loses $300 \times 4 \times 0.02 = 24$ on the slice and owes 20 on the swap. **Assuming** nothing offsets these, its equity falls from 60 to 16. Every further basis point of spread widening costs it 0.12, so about 133 more would erase the rest.

This is **wrong-way risk**: the rate rise makes Orchard owe Kestrel more just as Orchard is getting weaker.

**Step 6. Write the verdicts.**

| Verdict | Key assumptions | Confidence | What would change it |
| --- | --- | --- | --- |
| **Exposure:** loses about 44, or 64 if the swap is unpaid | No credit losses reach the slice | Medium | Pool losses data, or the slice's attachment point (pool loss at which it starts losing) |
| **Fragility:** severe | Uninsured deposits and Finch can leave quickly | High | A large capital injection or locked-in long-term funding |
| **Failure in this panic:** possible, not settled | Haircuts and discount as above | Low | Actual withdrawals, lender's terms, loan bids, Orchard's collateral |
| **Contagion:** Finch, Orchard and look-alikes are at risk | Orchard has no offset; Finch's loan is unsecured | Medium | Orchard's full balance sheet, or collateral held by Finch |

Notice that "fragile" and "will fail" are different claims with different confidence.

#### Faded practice: Dunlin Bank

Dunlin has cash 40, government bonds 200 (modified duration 5) and loans 260. It has uninsured deposits 200, insured deposits 265 and equity 35. Rates rose 150 basis points. A swap gains 0.04 per basis point. A lender will take the bonds at a 5% haircut. The share of depositors leaving is unknown.

**Done for you.** Bond DV01 is 0.10, so the bonds lose 15. The swap gains 6. Net loss is 9 and economic equity is 26.

> [!question] Your turn  
> (a) Can Dunlin pay if every uninsured depositor leaves?  
> (b) What share of *insured* deposits would also have to leave to exhaust ready cash?  
> (c) Give a liquidity verdict with assumption, confidence and flip evidence.

> [!check]- Answer & Why  
> (a) Bonds are now worth 185. Ready cash is $40 + 185 \times 0.95 = 215.75$, which exceeds 200. **Yes.**
>
> (b) The spare amount is 15.75, and $15.75 / 265 \approx 6\%$.
>
> (c) **Claim:** Dunlin can meet a full uninsured run without selling loans. **Assumption:** the lender delivers cash in time and insured depositors stay. **Confidence:** high for the uninsured run, given the lender's commitment, because no uninsured outflow share can exceed 100%. It is medium for the wider panic. **Flip evidence:** insured withdrawals above about 6%, a larger haircut, or a delay in the lender's cash.
>
> **Why it matters:** the unknown you started with did not block a verdict. Running out of ready cash would also not prove insolvency; you would next test the loan sale loss. The brief lists no links to other firms, which is a gap to report, not proof that there are none.

#### Misconception repair

**"It holds AAA paper and is hedged, so leave it off the map."**  
Kestrel has both. A rating is an opinion about credit risk. It does not promise a stable price, a buyer in a panic or a low chance of a cliff loss. The hedge covered only 20 of the 48 rate loss, did nothing for the spread loss, and added dependence on Orchard. **Hedges change which risks remain. Map what remains.**

**"No verdict is possible until every number is known."**  
Kestrel is fragile even under the kinder assumptions. Dunlin can meet any size of uninsured run, given its lender. Where an unknown does decide the result, report the flip point. "Fails if the discount exceeds 18% under a full run" is a useful finding.

**"It is only a liquidity problem."**  
Kestrel starts with positive equity. The act of raising cash can destroy it. Ask whether it is solvent **after** the sales needed to stay liquid.

### Exit Check (Production & Transfer)

Answer on paper before opening.

> [!question] Unseen brief: Alder Estates  
> Alder is a property firm with **15 in cash**. It owes Brook Bank a floating-rate loan of **300**, due in six months. It has a four-year swap, paying fixed and receiving floating, that loses **0.12 per basis point fall** in rates. Losses must be paid in cash daily.
>
> Rates fall **150 basis points**. At the same time, the spread lenders demand from Alder widens from **200 to 700 basis points**.
>
> Brook has **equity of 25** and funds itself partly with overnight borrowing. The brief does not say whether Alder has a spare credit line, what its property would sell for, or who else Brook lends to.
>
> 1. Explain causally how a hedge can put Alder in danger.
> 2. Give exposure, fragility and contagion verdicts, each with an assumption, a confidence level and flip evidence.
> 3. Which missing fact would you ask for first, and why?

> [!check]- Answer & Why  
> **1. Cause.** Falling rates lower Alder's future floating interest, but that benefit arrives over time. The swap loss must be paid in cash now. The swap also lasts four years while the loan lasts six months, so the hedge depends on Alder getting new floating-rate debt. This is both a gain–loss timing mismatch and a tenor mismatch.
>
> **2. Verdicts.**
>
| Verdict | Assumption | Confidence | What would change it |
| --- | --- | --- | --- |
| **Exposure:** margin call of about $150 \times 0.12 = 18$. New borrowing at the wider spread costs about $300 \times 0.05 = 15$ more per year, holding the base rate fixed | Straight-line estimate; new loan is priced at the new spread | High on direction, medium on size | Exact swap terms or a negotiated loan price |
| **Fragility:** short at least 3 in cash today and faces refinancing in six months | No spare credit line or other cash coming in | Medium | A committed credit line of at least 3, which fixes today's call but not the refinancing |
| **Contagion:** Alder can damage Brook, whose overnight lenders may then leave, cutting credit to Brook's other borrowers | Loan is not fully covered by collateral | Medium | Property value and collateral terms |
>
> **The flip point for Brook:** $25 / 300 \approx 8.3\%$. If Brook loses more than that share of the loan after selling collateral, the loss exceeds its equity. The loan is 12 times Brook's equity, so "Brook lends to a hedged borrower" offers no comfort.
>
> The swap counterparty is also linked. If Alder misses a margin call, the counterparty may be left with an unpaid amount or an open position to replace.
>
> **3. Ask first** about the spare credit line and any other cash due, because that decides whether Alder misses today's call. Ask next for the property value, because that decides whether Alder's trouble sinks Brook. Another answer can be right if you justify it by urgency and by which verdict it would flip.

### Retention Anchors

**Core primitives**

- **Exposure:** what changes in value or demands cash when the shock hits.
- **Fragility:** thin equity, plus cash that can be demanded faster than it can be raised.
- **Contagion:** a named channel from one firm to another, such as credit, funding, counterparty, common asset or similarity.
- **Verdict:** claim, assumptions, confidence and flip evidence.

**Causal edges**

- Shock → loss → thinner equity → run or margin call → forced sale → further loss.
- Forced sale → lower market price → losses at other holders.
- Hedge gain → a claim on someone who must be able to pay.
- Hedge loss → a cash demand that may arrive before the benefit it offsets.

**Boundary conditions**

- AAA does not mean low tail risk (risk of rare, severe loss).
- A hedge is only as good as its size, match, duration, counterparty and cash terms.
- Positive equity today does not establish survival after a fire sale.
- Missing data lowers confidence only when it can change the verdict.
- A link absent from the brief is unknown, not proven absent.

The last habit of this course is one sentence to complete for any new wreck: **"I conclude ___, assuming ___, with ___ confidence, and I would change my mind if ___."**

## Chapter 8 Synthesis: Contagion Paths and Unaided Diagnosis

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    S["Shock: rate, spread, price or default"] --> V["Asset values change"]
    S --> F["A firm fails"]

    F -->|"CREDIT: unpaid claim"| L["Equity loss at an exposed firm"]
    V -->|"DIRECT: own holding reprices"| L
    F -->|"SIMILARITY: look-alikes suspected"| R["Funding not renewed"]
    V -->|"COLLATERAL: markdown triggers call"| N["Cash demanded"]
    R -->|"FUNDING: money must be repaid"| N

    L --> E{"Solvent and within limits?"}
    N --> Q{"Enough cash?"}

    Q -->|"No, assets can be sold"| FS["Forced sale"]
    Q -->|"No, cash cannot be raised"| F
    E -->|"Limit breached"| FS
    E -->|"Insolvent"| F

    FS -->|"Sale below carrying value"| L
    FS -->|"PRICE: limited buyers"| V

    F -->|"COUNTERPARTY: hedge seller cannot pay"| L
    L -->|"Weaker firm loses lender confidence"| R

    E -->|"Yes"| D["Verdict: claim, assumptions, confidence, flip evidence"]
    Q -->|"Yes"| D
```

Run the solvency test and the cash test on **every** firm, and rerun both after every new hit.

### Side-by-Side Discrimination Table

| Confusable pair | A applies when | B applies when | Failure mode if swapped |
| --- | --- | --- | --- |
| **A:** Counterparty chain / **B:** Common asset exposure | Someone owes you and cannot pay | You hold what someone else is forced to sell | "No claim" is read as "no risk" |
| **A:** Price contagion / **B:** Similarity contagion | A forced sale lowers your asset's price | Visible resemblance makes your funders withdraw | Asset overlap is checked while funding goes untested |
| **A:** Shared shock / **B:** Contagion | One event hits several firms directly | One firm's distress transmits a further hit to another | Initial losses are counted as spillovers |
| **A:** Illiquidity / **B:** Insolvency | Cash due exceeds cash that can be raised in time | Assets are worth less than liabilities | Positive equity is read as survival, or one missed payment as proof of negative equity |
| **A:** Collateral call / **B:** Default loss | Cash or assets must be posted under contract terms | A claim is not paid in full | Waiting for default misses the earlier cash drain |
| **A:** Counterparty risk / **B:** Wrong-way risk | The hedge provider may fail to pay | Its chance of failing rises as it owes you more | The hedge is credited at full value in the stress that breaks it |
| **A:** Scenario test / **B:** Reverse stress | You specify the shock and compute the damage | You specify failure and solve for the shock | A surviving "likely case" hides a nearby breaking point |

### Interleaved Practice Set

All figures are illustrative. A firm is insolvent when losses exceed its equity.

> [!question] 1. Two small hits and a bond  
> Firm A fails, and its creditors recover 25%. B lent A 40 and has equity 25. C lent A 8, lent B 30 and has equity 20. B's creditors recover 50%.
>
> D lent C 10 and has equity 9. C's creditors recover 40%. E **borrowed** 20 from B and has equity 6.
>
> D also holds 100 units of a bond that B and C hold. Liquidating B and C moves its price from 1.00 to 0.96. D marks to market.
>
> Who becomes insolvent, and through which channels?

> [!check]- Answer & Why
>
| Firm | Loss | Equity | Result |
| --- | --- | --- | --- |
| B | $40 \times 0.75 = 30$ | 25 | Fails |
| C | $8 \times 0.75 + 30 \times 0.50 = 6 + 15 = 21$ | 20 | Fails |
| D, credit | $10 \times 0.60 = 6$ | 9 | 3 remains |
| D, price | $100 \times 0.04 = 4$ | 3 | Fails, short by 1 |
| E | No default loss | 6 | No credit hit |
>
> - C survives either hit alone but not their sum.
> - D survives the credit chain but fails once the **PRICE** arrow is added.
> - E still owes the money. Its funding position is unknown from these facts.

> [!question] 2. The look-alike  
> Firm N has cash 8, marketable securities 52 and term loans 40 that cannot be sold in time. It owes 40 overnight and 55 long-term, so equity is 5.
>
> Firm M, which looks like N, fails. N has no claim on M. N's lenders refuse to renew all 40 overnight.
>
> Securities sell at fraction $p$ of carrying value. All 52, sold or unsold, are marked at $p$. Below what $p$ is N insolvent? Is N safe at $p = 0.92$?

> [!check]- Answer & Why  
> **Cash need:** $40 - 8 = 32$.
>
> **Equity:** $5 - 52(1-p)$.
>
> **Breaking point:** $p = 1 - 5/52 \approx 0.904$. A fall of more than about **9.6%** makes N insolvent.
>
> **At $p = 0.92$:**
>
> - N sells $32/0.92 \approx 34.8$ of carrying value and meets the run.
> - The mark-down is $52 \times 0.08 = 4.16$, leaving equity **0.84**.
> - N survives this round but is very fragile. Any further hit above 0.84 makes it insolvent.
>
> **Channel:** similarity → funding freeze → forced sale → solvency loss. No claim on M is needed.
>
> **Valuation trap:** booking the discount only on securities sold gives a threshold of $32/37 \approx 0.865$. That mixes two prices for the same asset and overstates survival.

> [!question] 3. The perfect hedge  
> H holds 100 of AAA securities, has equity 8 and has bought protection on all 100 from seller S. S has sold protection on 500 of similar securities and has cash 6.
>
> The contract requires collateral equal to the fall in value. S pays its cash pro rata, and buyers recover nothing on the unpaid balance. H reports "net exposure: zero".
>
> Test falls of 5% and 10%.

> [!check]- Answer & Why  
> H holds $100/500 = 20\%$ of the protection, so it receives $0.2 \times 6 = 1.2$.
>
| Fall | S must post | Due to H | H receives | H's equity |
| --- | --- | --- | --- | --- |
| 5% | 25 | 5 | 1.2 | $8 - 5 + 1.2 = 4.2$ |
| 10% | 50 | 10 | 1.2 | $8 - 10 + 1.2 = -0.8$ |
>
> - **Breaking point:** a 9.2% fall.
> - **Channels:** collateral call, then counterparty failure.
> - **Wrong-way risk:** the amount S owes rises as its ability to pay disappears.
> - "Net zero" holds only if S pays. AAA sets no floor on the price.

> [!question] 4. Tiny net DV01  
> A dealer holds a corporate bond worth ₱100 million with duration 7. It shorts government bonds with matched DV01 of ₱0.07 million per basis point (bp). Equity is ₱8 million and cash is ₱3 million. Hedge losses must be paid in cash at once.
>
> Test:
>
> - **A:** government yield unchanged, corporate spread +150 bp.
> - **B:** government yield −100 bp, spread unchanged.
> - **C:** government yield −100 bp, spread +150 bp.

> [!check]- Answer & Why  
> Corporate yield change = government yield change + spread change. Figures are in ₱ million and use the linear duration estimate.
>
| Scenario | Bond | Hedge | Net equity | Cash demand | Diagnosis |
| --- | --- | --- | --- | --- | --- |
| A | −10.5 | 0 | −2.5 | 0 | Insolvent |
| B | +7 | −7 | 8 | 7 | Solvent, short 4 unless it can borrow or sell |
| C | −3.5 | −7 | −2.5 | 7 | Insolvent and short of cash |
>
> - Matched DV01 covers the government-yield move, not the **spread**.
> - The bond's gain in B is not cash.
> - **Solvency break:** spread widening above about $8/0.07 \approx 114$ bp.
> - **Cash break:** government yield fall above about $3/0.07 \approx 43$ bp, before any borrowing or sale.

### Novel Transfer Challenge

> [!question] The rice stockist  
> Trader A holds rice worth ₱500 million and cash of ₱20 million. It owes a bank ₱420 million and other creditors ₱40 million, so equity is ₱60 million.
>
> - The bank requires its loan to be at most 85% of the current rice value. Any excess is due at once.
> - A has a cash-settled forward with miller M covering 60% of the stock. If prices fall, M pays the difference at harvest, three months away. M posts no collateral.
> - M signed the same size contract with two other traders. M has equity ₱50 million and no offsetting position.
> - The other traders borrow from the same bank on similar terms.
>
> Rice falls 12%.
>
> 1. What is A's equity if M pays in full?
> 2. How much rice must A sell to meet the bank's limit with no sale discount?
> 3. Repeat with sales at 5% below the new value, leaving unsold stock at the new value. What fraction of the forward must A recover to stay solvent?
> 4. Map the other channels.
> 5. The bank offers a three-month waiver of the limit. Which arrow does it cut?
> 6. Give a verdict.

> [!check]- Answer & Why  
> All figures are in ₱ million.
>
> **1. Paper equity**  
> Rice loses 60 and the forward gains $0.60 \times 60 = 36$. Equity is $60 - 60 + 36 = 36$.
>
> **2. Sale with no discount**  
> The loan limit is $0.85 \times 440 = 374$, so 46 is due. Cash covers 20, leaving 26. For sale value $s$:
>
> $$
> 400 - s \le 0.85(440 - s) \Rightarrow s \ge 173.3
> $$
>
> Selling rice repays the loan but also removes collateral. Each ₱1 sold closes only ₱0.15 of the gap.
>
> **3. Sale at a 5% discount**
>
> $$
> 400 - 0.95s \le 0.85(440 - s) \Rightarrow s \ge 260
> $$
>
> The extra loss is $0.05 \times 260 = 13$. With recovery fraction $R$ on the forward:
>
> $$
> \text{Equity} = 60 - 60 - 13 + 36R = 36R - 13
> $$
>
> A needs $R > 13/36 \approx 36\%$ to remain solvent.
>
> After the sale, A holds 180 of the original 440 (at new prices), about 41%, against a 60% forward. It is now **over-hedged** and would lose on that excess if prices recovered.
>
> **4. Channels**
>
| From → to | How | When |
| --- | --- | --- |
| Price shock → A, other traders, M | Direct repricing and forward losses (shared shock, not contagion) | At once |
| Bank limit → A | Collateral call | At once |
| Traders' sales → one another | **PRICE** | If buyers are limited |
| M → all three traders | **CREDIT / counterparty**, wrong-way | Harvest, or earlier if doubts emerge |
| One trader's failure → other traders | Possible **FUNDING** look-alike effect | At loan renewal |
>
> M owes $3 \times 36 = 108$ against equity of 50. On the facts given, the loss exceeds its equity, so it cannot be relied on to pay in full.
>
> **5. Waiver**  
> It cuts the collateral call → forced sale link, and with it A's contribution to price pressure. It does not restore the rice price or M's ability to pay. A's equity becomes $36R$, and the waiver expires as the forward falls due.
>
> **6. Verdict**  
> "I conclude A's hedge does not make it safe: the loan limit forces large sales now, and M is unlikely to pay in full later. This assumes the stated contracts, no new capital and no other assets at M. Confidence is **high** that A faces an immediate cash shortfall and **lower** on final insolvency, which depends on $R$ and the sale price. I would change my mind on the shortfall if A had a committed credit line or a waiver, and on M if it had an undisclosed offsetting contract or a financial backer."
>
> **Missing data that can change the verdict:** M's recovery rate, market depth for rice and the due date of the ₱40 million owed to other creditors.

