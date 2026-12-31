## The Cash Waterfall

### Advance Organizer

**Goal.** Build the yearly cash rules of a project from a blank spreadsheet, and say who receives nothing when a year goes badly.

**What you already have:**

- **A wall around one project:** a separate project company borrows, and its lenders can look only to that project's cash and assets (non-recourse).
- **Formulas from a blank grid:** typed inputs stay apart from calculations, and `MIN`, `IF` and `$` references do the work.
- **Profit to cash:** depreciation is subtracted in profit but uses no cash, while some cash payments never appear as expenses.

**Three new ideas:** priority of payments, the debt service reserve account, and distribution lock-up.

**When this applies:** whenever a contract says who is paid first out of a limited pot of cash.

All projects here are invented. Amounts are in millions of dollars, and each period is one year.

#### A precise model that is wrong

A sponsor (an owner of the project company) shows this model for a wind farm. It assumes that owners receive the reported profit.

| Year | Revenue | Reported profit | Model says owners receive |
| --- | --- | --- | --- |
| 1 | 102 | 28 | 28 |
| 2 (weak wind) | 70 | 4 | 4 |
| 3 | 98 | 28 | 28 |
| 4 | 96 | 28 | 28 |

Discounting the last column at the owners' required return of 12% gives **65.913**. Three decimal places look careful, but they say nothing about whether the cash ever reaches the owners.

The loan contract adds these facts:

- Debt service (interest plus loan repayment due) is **50** each year.
- A reserve of **25** is held for the lenders. It starts full and must be refilled before owners are paid.
- Owners get nothing in a year that follows a year in which the reserve was used.

> [!question] Entry Prediction  
> Year 2 shows a profit of 4 and Year 3 a profit of 28. How much cash do the owners actually receive in each of those years?

> [!check]- Answer & Why  
> **Nothing in both years.**
>
> - **Year 2:** the cash left after operating costs and tax is less than the 50 owed to lenders. The reserve has to fill the gap, so there is nothing for owners.
> - **Year 3:** the cash is strong again, but it first refills the reserve. The rest is held back because the reserve was used the year before.
>
> Profit measures how the year's business performed. The contract decides where the year's cash goes.

---

### Conceptual Why + Worked Example

#### Why there is an order at all

Recall the two kinds of claim. Lenders hold a **fixed promised claim**: in a great year they still get only what is due. Owners hold the **residual claim**: they get what remains, which may be nothing.

Non-recourse lenders cannot send the bill to the sponsor's other businesses. So they insist that the contract controls the project's cash in a fixed order, called the **priority of payments**, or the **cash waterfall**.

| Order | Paid | Why it sits here |
| --- | --- | --- |
| 1 | Operating costs and tax | If the operator is unpaid, the plant stops and nobody gets cash. Tax is a legal obligation. |
| 2 | Senior lenders (first in line among lenders) | Their payment is promised and due now. |
| 3 | Reserve refill | The safety buffer is rebuilt before money leaves the company. |
| 4 | Owners | Residual claim. Money paid out generally cannot be called back. |

Two protections attach to this order:

- A **debt service reserve account (DSRA)** is cash kept in a separate bank account to cover debt service when a year's cash falls short. Its target is often about six months of debt payments.
- A **distribution lock-up** is a rule that blocks payments to owners ("distributions") unless stated conditions are met. The blocked cash stays inside the project company.

Picture stacked basins. Cash pours into the top one, and each basin takes what it needs before water reaches the next.

<!-- tapestry-visual:start id=ch07.it03.v1 -->
![Four stepped water basins. The costs and tax basin is full, the senior debt basin is filled with help from the reserve basin below it, the reserve basin is partly drained, and the owners' basin is empty behind a closed gate.](Attachments/ch07_it03_v1.jpg)
*A weak year: higher basins are served first, the reserve tops up the debt basin, and the owners' basin stays dry.*
<!-- tapestry-visual:end id=ch07.it03.v1 -->

**How the picture maps:** basin size is the amount due, height is priority, and a dry basin is a party paid nothing.

**Where it breaks:** real cash moves on set dates under contract instructions, not continuously. The reserve also carries its balance from one year to the next, and it feeds only the payments the contract names.

#### The logic of one year

```mermaid
flowchart TD
    A["Cash collected this year"] --> B["1. Pay operating costs and tax"]
    B --> C{"2. Enough left for the senior debt payment?"}
    C -- "No" --> D["Draw on the reserve"]
    D --> E{"Still short?"}
    E -- "Yes" --> F["Default: lenders underpaid, owners get nothing"]
    E -- "No" --> G["Lenders paid, reserve used, owners get nothing"]
    C -- "Yes" --> H["3. Refill the reserve toward its target"]
    H --> I{"4. Lock-up conditions met?"}
    I -- "No" --> J["Hold leftover cash in the project company"]
    I -- "Yes" --> K["Pay owners the leftover plus any held cash"]
```

A **default** means the project company has broken its promise to pay.

In symbols, let $C$ be cash after operating costs and tax, $D$ the debt service due, $R$ the reserve at the start of the year, and $T$ the reserve target:

$$
\text{Debt paid from the year's cash} = \min(C, D)
$$

$$
\text{Reserve draw} = \min(D - \text{debt paid},\ R)
$$

$$
\text{Top-up} = \min(C - \text{debt paid},\ T - (R - \text{draw}))
$$

Each `MIN` says the same thing: **pay what is needed or what you have, whichever is smaller.**

#### Worked example: the blank sheet

**Step 1. Type the inputs.** Keeping them together lets you change a weak year without touching any formula.

| Row | A: Input | B: Yr 1 | C: Yr 2 | D: Yr 3 | E: Yr 4 |
| --- | --- | --- | --- | --- | --- |
| 2 | Revenue collected | 102 | 70 | 98 | 96 |
| 3 | Operating costs paid | 25 | 25 | 25 | 25 |
| 4 | Tax paid | 7 | 1 | 7 | 7 |
| 5 | Debt service due | 50 | 50 | 50 | 50 |
| 6 | Reserve target | 25 |  |  |  |
| 7 | Reserve entering Year 1 | 25 |  |  |  |
| 8 | Reserve draw before Year 1 | 0 |  |  |  |
| 9 | Held cash entering Year 1 | 0 |  |  |  |

**Step 2. Write the formulas in payment order.** Enter column B, then copy across. Where a column C formula is shown, copy that one from C onward.

| Row | Line | Column B | Column C | Why |
| --- | --- | --- | --- | --- |
| 10 | Cash after costs and tax | `=B2-B3-B4` | copy | Level 1 is paid first |
| 11 | Reserve at start | `=$B$7` | `=B16` | The balance carries forward |
| 12 | Debt paid from year's cash | `=MIN(B10,B5)` | copy | Never more than is due |
| 13 | Reserve draw | `=MIN(B5-B12,B11)` | copy | Only the gap, only what is there |
| 14 | Debt unpaid | `=B5-B12-B13` | copy | Above zero means default |
| 15 | Reserve top-up | `=MIN(B10-B12,$B$6-(B11-B13))` | copy | Refill, never overfill |
| 16 | Reserve at end | `=B11-B13+B15` | copy | Opening, less draw, plus refill |
| 17 | Leftover | `=B10-B12-B15` | copy | What passed levels 2 and 3 |
| 18 | Draw last year | `=$B$8` | `=B13` | The lock-up needs memory |

**Step 3. Add the gate, then pay the owners.**

| Row | Line | Column B | Column C |
| --- | --- | --- | --- |
| 19 | Owners allowed? (1 = yes) | `=IF(B14>0,0,IF(B16<$B$6,0,IF(B13+B18>0,0,1)))` | copy |
| 20 | Held cash at start | `=$B$9` | `=B22` |
| 21 | Paid to owners | `=IF(B19=1,B17+B20,0)` | copy |
| 22 | Held cash at end | `=B20+B17-B21` | copy |
| 23 | Check (must be 0) | `=B10+B11+B20-B12-B13-B16-B21-B22` | copy |

The nested `IF` asks three questions in turn: is any debt unpaid, is the reserve below target, and was it used this year or last? Any "yes" shuts the gate. Row 23 confirms that no cash was created or lost.

In this teaching contract, held cash waits untouched until the gate opens.

#### Step 4: Read the results

| Line | Yr 1 | Yr 2 | Yr 3 | Yr 4 |
| --- | --- | --- | --- | --- |
| Cash after costs and tax | 70 | 44 | 66 | 64 |
| Debt paid from year's cash | 50 | 44 | 50 | 50 |
| Reserve draw | 0 | 6 | 0 | 0 |
| Reserve top-up | 0 | 0 | 6 | 0 |
| Reserve at end | 25 | 19 | 25 | 25 |
| **Paid to owners** | **20** | **0** | **0** | **24** |
| Held cash at end | 0 | 0 | 10 | 0 |

- **Year 1:** lenders are paid, the reserve is already full, and owners take 20.
- **Year 2:** the year is 6 short. The reserve covers it, so lenders are paid in full while owners get nothing.
- **Year 3:** of the 16 left after debt, 6 refills the reserve. The other 10 is locked up.
- **Year 4:** the gate opens, and owners get this year's 14 plus the held 10.

#### Why profit misled

Start with profit, add back depreciation (20 each year, no cash paid), and subtract loan repayment (cash paid, but not an expense).

| Year | Profit | + Depreciation | − Loan repaid | = Cash after debt service |
| --- | --- | --- | --- | --- |
| 1 | 28 | 20 | 28 | 20 |
| 2 | 4 | 20 | 30 | **−6** |
| 3 | 28 | 20 | 32 | 16 |
| 4 | 28 | 20 | 34 | 14 |

Over four years the sponsor's model gave owners 88. The waterfall gives them **44**. At 12%, the value of these four years' payments falls from 65.9 to about **33.1**. This covers four years only, not the whole project.

---

### Faded Example

A solar plant owes **40** a year. Its reserve target is **20** and starts full. Nothing was drawn or held before Year 1, and the lock-up rule is the same as above.

| Line | Yr 1 | Yr 2 | Yr 3 |
| --- | --- | --- | --- |
| Reported profit | 3 | 22 | 20 |
| Cash after costs and tax | 28 | 55 | 52 |
| Debt paid from year's cash | 28 | 40 | ? |
| Reserve draw | 12 | 0 | ? |
| Reserve top-up | 0 | ? | ? |
| Reserve at end | 8 | ? | ? |
| Paid to owners | 0 | ? | ? |
| Held cash at end | 0 | ? | ? |

> [!question] Fill the missing steps  
> Complete Years 2 and 3. For each zero paid to owners, name the rule that caused it.

> [!check]- Answer & Why
>
| Line | Yr 2 | Yr 3 |
| --- | --- | --- |
| Debt paid from year's cash | 40 | 40 |
| Reserve draw | 0 | 0 |
| Reserve top-up | MIN(15, 12) = **12** | 0 |
| Reserve at end | **20** | 20 |
| Paid to owners | **0** | 12 + 3 = **15** |
| Held cash at end | **3** | 0 |
>
> - **Year 1:** the reserve was drawn, so owners get nothing despite a profit of 3.
> - **Year 2:** the refill takes 12 of the 15 left after debt. The last 3 is locked up because of the Year 1 draw, despite a profit of 22.
> - **Year 3:** the gate opens and releases the held 3 with this year's 12.
>
> **Check:** cash of 135 less debt service of 120 is 15, which is what the owners received. The reserve starts and ends at 20.

---

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Contract has more layers, such as fees, a repair reserve or a second, lower-ranked lender | Your four levels misplace cash | Read the payment order in the contract and give each level its own row |
| Payments fall every three or six months | An annual total hides a mid-year shortfall | Model the same periods as the contract |
| Cash after operating costs is negative | The `MIN` formulas return nonsense | Show unpaid costs separately, and floor the pot at zero with `MAX(0, ...)` |
| Two weak years in a row | The reserve may run out | Test consecutive weak years, not just one |
| Lock-up terms differ | Held cash may be usable for debt, or used to repay the loan early | Model the written rule, not this teaching rule |
| Debt is unpaid | Later years no longer follow the normal rules | Flag the default and do not rely on the columns after it |

**Profit can still matter legally.** In many places a dividend also requires enough accumulated accounting profit. Profit may therefore be a condition for payment, but it never supplies the cash by itself.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: from a blank sheet  
> A toll bridge concession owes **60** a year. Its reserve target is **30** and starts full. Nothing was drawn or held before Year 1, and the lock-up rule is unchanged. Traffic is below forecast, and cash after costs and tax is **75, 35 and 40** in Years 1 to 3.
>
> 1. Write formulas for debt paid, reserve draw, debt unpaid, reserve top-up and payment to owners, including any rows they depend on.
> 2. For each year, state who receives nothing or is paid short.

> [!check]- Answer & Why  
> **One valid layout.** Inputs: row 2 cash, row 3 debt due, `B4` target, `B5` opening reserve, `B6` earlier draw (0), `B7` opening held cash (0).
>
| Row | Line | Column B | Column C onward |
| --- | --- | --- | --- |
| 8 | Reserve at start | `=$B$5` | `=B13` |
| 9 | Debt paid | `=MIN(B2,B3)` | copy |
| 10 | Reserve draw | `=MIN(B3-B9,B8)` | copy |
| 11 | Debt unpaid | `=B3-B9-B10` | copy |
| 12 | Top-up | `=MIN(B2-B9,$B$4-(B8-B10))` | copy |
| 13 | Reserve at end | `=B8-B10+B12` | copy |
| 14 | Leftover | `=B2-B9-B12` | copy |
| 15 | Draw last year | `=$B$6` | `=B10` |
| 16 | Owners allowed? | `=IF(B11>0,0,IF(B13<$B$4,0,IF(B10+B15>0,0,1)))` | copy |
| 17 | Held at start | `=$B$7` | `=B19` |
| 18 | Paid to owners | `=IF(B16=1,B14+B17,0)` | copy |
| 19 | Held at end | `=B17+B14-B18` | copy |
>
| Year | Debt from cash | Draw | Unpaid | Reserve at end | Owners |
| --- | --- | --- | --- | --- | --- |
| 1 | 60 | 0 | 0 | 30 | 15 |
| 2 | 35 | 25 | 0 | 5 | 0 |
| 3 | 40 | 5 | **15** | 0 | 0 |
>
> - **Year 1:** nobody is short.
> - **Year 2:** owners and the reserve refill receive nothing. Lenders are still paid in full.
> - **Year 3:** owners and the refill receive nothing, and lenders are **15 short**. This is a default. A reserve buys time but cannot repair a lasting shortfall.

> [!question] Problem 2: a new case  
> A water treatment company bills a city utility **80** a year. In Year 1 the utility pays only **66**. In Year 2 it pays **94**, including the late 14. Each year, operating costs are 30, tax paid is 4, debt service is 40 and reported profit is 16. The reserve target is 20 and starts full. Nothing was drawn or held before, and the lock-up rule is unchanged.
>
> The sponsor claims: "We will receive 16 a year, and the reserve protects our dividend."
>
> What do the owners actually receive? What is wrong with the claim? Must the sponsor pay in money if the reserve runs out?

> [!check]- Answer & Why
>
| Year | Cash after costs and tax | Debt paid | Reserve draw / refill | Reserve at end | Owners | Held |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 66 − 30 − 4 = 32 | 32 from cash, 8 from reserve | Draw 8 | 12 | 0 | 0 |
| 2 | 94 − 30 − 4 = 60 | 40 | Refill 8 | 20 | 0 | 12 |
>
> **Owners receive nothing, against a claimed 32.**
>
> - **Profit is not cash:** Year 1 profit counts the 14 billed but not yet collected.
> - **Profit ignores the order of payment:** debt service and the reserve refill come before owners.
> - **The reserve protects the lenders' payment, not the dividend.** Using it shuts the lock-up gate.
> - **The sponsor's obligation:** under purely non-recourse debt, the sponsor need not add money beyond what it committed. A limited-recourse contract could require specified extra support, so check.
>
> The held 12 has not vanished. It can reach owners when the conditions are met, but cash received later is worth less today.

---

### Retention Anchors

**Decision triggers**

- A model sets dividends equal to profit: rebuild it as a waterfall.
- A case shows one average year: test a weak year, two weak years in a row, and the recovery year.
- A reserve appears: ask its target, what may draw on it and when it must be refilled.
- A lock-up appears: list every condition and what happens to held cash.

**Invariants**

- Costs and tax, then senior debt, then reserve, then owners, unless the contract says otherwise.
- The reserve stays between zero and its target.
- Owners receive nothing while a debt payment is unpaid.
- Opening balances plus new cash equal payments plus closing balances.

**Error traps**

- "There is a profit, so owners are paid."
- "Cash has recovered, so owners are paid again." The refill and lock-up may still block them.
- "The reserve makes the debt safe." It is a limited pot.
- "The model shows three decimals, so it is accurate."
