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
