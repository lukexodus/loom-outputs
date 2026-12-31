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
