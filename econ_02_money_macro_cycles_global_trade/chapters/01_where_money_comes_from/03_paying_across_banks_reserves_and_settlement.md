## Paying Across Banks: Reserves and Settlement

### Advance Organizer

In September 2007, customers of the British bank Northern Rock queued to take their money out. In the first unit you saw that the number in an account is the bank's **promise to pay**. To move that money to a rival, Northern Rock had to hand the rival something it would accept, and another Northern Rock promise would not do.

**Refresher:** when a bank lends, it creates a new deposit, so the loan (the bank's asset) and the deposit (the bank's liability) appear together.

**Goal:** trace a payment from one bank to another, find any funding gap, and show how it closes.

**When to use this procedure:** whenever money moves by bank transfer or card from a customer of one bank to a customer of another. This unit assumes one currency, one central bank, no fees and no banknotes unless stated.

| New term | Plain meaning |
| --- | --- |
| **Central bank** | The bank where ordinary ("commercial") banks hold their own accounts |
| **Central-bank reserves** | The money a commercial bank holds in its account at the central bank (banknotes in its vaults are usually counted too) |
| **Interbank settlement** | The final transfer, normally in reserves, that completes what one bank owes another |
| **Interbank borrowing** | One bank borrowing reserves from another, often **overnight** (repaid the next working day) |

A **balance sheet** lists a bank's assets on one side and its liabilities plus net worth on the other. The two sides are always equal.

> [!question] Entry Prediction  
> Harbour Bank lends Maya £20,000 by creating a deposit. Harbour has only £5,000 of reserves. Maya pays all £20,000 to a builder who banks at Hill Bank.
>
> Can Harbour simply delete Maya's deposit and ask Hill to add £20,000 to the builder's account? Why or why not?

> [!check]- Answer & Why  
> No. Hill would be taking on a new £20,000 promise to the builder, and it needs an asset of equal value in return. That asset is £20,000 of reserves. Harbour has £5,000, so it must obtain at least £15,000 more before the payment can settle.
>
> The tempting wrong step is "Harbour created the money, so it can just send it." Harbour created a promise **of its own**. Hill wants to be paid in something it can use to pay others.

### Conceptual Why + Worked Example

#### Why there are two layers of money

Households and firms hold **deposits** at commercial banks. Commercial banks hold **reserves** at the central bank. A reserve balance is an asset for the commercial bank and a liability of the central bank: the same matching-entries logic, one level up.

<!-- tapestry-visual:start id=ch01.it03.v1 -->
![Two-floor diagram: customers use deposit accounts at Alder and Birch on the ground floor, while the two banks transfer reserves between their central bank accounts on the floor above.](Attachments/ch01_it03_v1.jpg)
*Customers move deposits downstairs; banks settle with reserves upstairs.*
<!-- tapestry-visual:end id=ch01.it03.v1 -->

In the picture, a payment from an **Alder deposit** to a **Birch deposit** on the ground floor needs a matching move from **Alder reserves** to **Birch reserves** upstairs at the **central bank**. The analogy breaks in two places: reserves are entries in a ledger, not tokens in drawers, and they can come "downstairs" as banknotes when a bank's customers withdraw cash.

#### The procedure

1. **Record any new lending.** A loan and a deposit appear together. Reserves do not change.
2. **Find the net outflow.** Payments inside one bank need no reserves. Between banks, take payments out minus payments in (if the system combines them).
3. **Find the gap.** A bank usually wants some reserves left over as a cushion:

   $$
   \text{amount to borrow} = \text{net outflow} + \text{cushion} - \text{reserves held}
   $$

   If the result is zero or negative, no borrowing is needed.
4. **Fund the gap.** Here, by interbank borrowing: reserves move from lender to borrower, and the borrower records a debt.
5. **Settle.** The paying bank loses deposits and reserves. The receiving bank gains both.
6. **Check.** Each balance sheet balances, and total reserves across the banks are unchanged.

#### Worked example: Tern Builders pays Cole Steel

Alder Bank lends **£30m** to Tern Builders. Tern then pays all £30m to Cole Steel, which banks at Birch. Alder wants to keep a **£5m** cushion.

**Step 1: lend.** Alder adds £30m to its loans and £30m to its deposits. Its reserves stay at £10m. *Why:* Tern has no account at the central bank. Alder did not take reserves and hand them to Tern.

**Steps 2 and 3: find the gap.** The outflow is £30m, so Alder must borrow $30 + 5 - 10 = £25\text{m}$. *Why:* the deposit cost nothing in reserves to create, but spending it at another bank does require them.

**Step 4: borrow.** Birch has spare reserves and lends Alder £25m overnight. *Why Birch agrees:* it earns interest. At 3.65% a year, one day costs Alder $25{,}000{,}000 \times 0.0365 \times \frac{1}{365} = £2{,}500$.

**Step 5: settle.** Alder reduces Tern's deposit by £30m and sends £30m of reserves. Birch receives them and credits Cole £30m.

**Step 6: check.**

| Alder Bank (£m) | Start | After lending | After borrowing | After payment |
| --- | --- | --- | --- | --- |
| Reserves | 10 | 10 | 35 | 5 |
| Loans to customers | 90 | 120 | 120 | 120 |
| **Total assets** | **100** | **130** | **155** | **125** |
| Deposits | 90 | 120 | 120 | 90 |
| Owed to Birch | 0 | 0 | 25 | 25 |
| Net worth | 10 | 10 | 10 | 10 |
| **Liabilities + net worth** | **100** | **130** | **155** | **125** |

| Birch Bank (£m) | Start | After lending | After borrowing | After payment |
| --- | --- | --- | --- | --- |
| Reserves | 40 | 40 | 15 | 45 |
| Loan to Alder | 0 | 0 | 25 | 25 |
| Loans to customers | 60 | 60 | 60 | 60 |
| **Total assets** | **100** | **100** | **100** | **130** |
| Deposits | 90 | 90 | 90 | 120 |
| Net worth | 10 | 10 | 10 | 10 |
| **Liabilities + net worth** | **100** | **100** | **100** | **130** |

Total reserves were £50m at the start and are £50m at the end ($5 + 45$). Customer deposits rose from £180m to £210m. That £30m rise in broad money came from the **loan**; neither the interbank borrowing nor the payment changed the total.

```mermaid
sequenceDiagram
    participant T as Tern Builders
    participant A as Alder Bank
    participant CB as Central bank
    participant B as Birch Bank
    participant C as Cole Steel
    A->>T: Step 1 - lend, new deposit of £30m
    B->>CB: Step 2 - lend £25m of reserves to Alder
    CB->>A: Alder reserve account rises £25m
    T->>A: Step 3 - pay Cole £30m
    A->>CB: Send £30m to Birch
    CB->>B: Birch reserve account rises £30m
    B->>C: Cole deposit rises £30m
    A-->>B: Next day - repay £25m plus £2,500
```

#### When payments run both ways

Suppose that on the same day Birch customers also paid Alder customers £22m, and the system settled only the difference (**netting**). Alder's net outflow would be $30 - 22 = £8\text{m}$, and it would need to borrow $8 + 5 - 10 = £3\text{m}$. Some systems net like this; others settle each payment one at a time.

> [!question] Check the two tempting stories  
> Using the Tern example, what is wrong with each claim?
>
> 1. "Alder lent its reserves to Tern."
> 2. "Alder created the money, so it never needed to find any."

> [!check]- Answer & Why
>
> 1. Alder's reserves were £10m both before and after the loan. Tern received a deposit, and it cannot hold a central-bank account. Reserves moved only when a **bank** had to pay a **bank**.
> 2. Alder needed £25m of borrowed reserves once the deposit was spent at Birch. Creating a deposit and keeping it are different things. Deposits that stay, or are replaced by incoming payments, save the bank from having to find reserves elsewhere.

### Faded Example

Cedar Bank lends **£20m** to a bakery chain. The chain pays all of it to an equipment maker at Dune Bank. The same day, Dune customers pay Cedar customers **£6m**. The system nets the payments. Cedar wants a **£4m** cushion, and Dune lends Cedar whatever it needs.

| £m | Cedar start | Dune start |
| --- | --- | --- |
| Reserves | 12 | 30 |
| Loans to customers | 88 | 50 |
| Deposits | 90 | 72 |
| Net worth | 10 | 8 |

> [!question] Fill in the blanks
>
> 1. After lending, Cedar's loans are **108**, its deposits are **110** and its reserves are **___**.
> 2. Cedar's net outflow is **___**.
> 3. Cedar borrows **___** + **___** − **___** = **___**.
> 4. After settlement, Cedar's reserves are **___** and its deposits are **___**.
> 5. After settlement, Dune's reserves are **___** and its deposits are **___**.
> 6. Do total reserves and both balance sheets check out?

> [!check]- Answer & Why
>
> 1. Reserves are **12**. Lending creates a deposit and leaves reserves alone.
> 2. $20 - 6 = $ **£14m**. Incoming payments offset outgoing ones.
> 3. $14 + 4 - 12 = $ **£6m**.
> 4. Reserves: $12 + 6 - 14 = $ **£4m**, exactly the cushion. Deposits: $110 - 20 + 6 = $ **£96m**.
> 5. Reserves: $30 - 6 + 14 = $ **£38m**. Deposits: $72 + 20 - 6 = $ **£86m**.
> 6. Total reserves: $12 + 30 = 42$ before and $4 + 38 = 42$ after.  
>    Cedar: assets $4 + 108 = 112$; liabilities plus net worth $96 + 6 + 10 = 112$.  
>    Dune: assets $38 + 6 + 50 = 94$; liabilities plus net worth $86 + 8 = 94$.
>
> Dune's £6m loan to Cedar stays on Dune's balance sheet as an asset. Dune has swapped reserves for Cedar's promise to repay.

### Boundary Conditions & Failure Modes

| Situation | What changes | Why |
| --- | --- | --- |
| Payer and receiver use the same bank | No reserves move | The bank only relabels which customer it owes |
| A customer withdraws banknotes | The bank loses reserves and deposits, and no other bank's reserve account gains | The bank obtains notes by drawing on its reserves |
| Taxes paid to a government that banks at the central bank | Reserves held by commercial banks fall | The money leaves the commercial banks' accounts |
| The central bank lends to banks or buys assets from them | Total reserves rise | The total is not fixed; the central bank can add to or remove from it |
| The central bank lets banks overdraw during the day | Payments can go out before the funding arrives | Timing shifts, but the shortfall still has to be covered |
| Other banks refuse to lend | Step 4 fails | Spare reserves existing somewhere does not oblige anyone to lend them |

That last row is the dangerous one. A bank can try other ways of **funding** itself, meaning getting reserves in: attracting deposits, selling assets to customers of other banks, or asking the central bank for emergency help. It can also slow its new lending to limit future outflows.

**Back to Northern Rock.** It relied heavily on borrowing from financial markets, with ordinary savers' deposits supplying only a minority of its funding. In August 2007 those markets largely stopped lending to it. Old borrowing kept falling due and could not be rolled over. In September it received emergency support from the Bank of England, and the public queues followed. The withdrawals then added to the outflow of reserves.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: Elm and Fir
>
| £m | Elm | Fir |
| --- | --- | --- |
| Reserves | 8 | 35 |
| Loans to customers | 142 | 85 |
| Deposits | 135 | 108 |
| Net worth | 15 | 12 |
>
> Elm lends **£40m** to Kite Ltd. Kite pays **£15m** to a supplier that banks at Elm and **£25m** to a supplier that banks at Fir. Fir customers pay Elm customers **£10m**. Payments are netted. Elm wants a **£6m** cushion and borrows from Fir.
>
> Find (a) the amount borrowed, (b) both banks' final reserves and deposits, (c) the change in total customer deposits, and (d) one night's interest at 7.3% a year on a 365-day basis.

> [!check]- Answer & Why  
> **(a)** The £15m payment stays inside Elm, so it needs no reserves. Net outflow is $25 - 10 = 15$. Borrowing is $15 + 6 - 8 = $ **£13m**.
>
> **(b)** Elm reserves: $8 + 13 - 15 = $ **£6m**. Elm deposits: $135 + 40 - 25 + 10 = $ **£160m**.  
> Fir reserves: $35 - 13 + 15 = $ **£37m**. Fir deposits: $108 + 25 - 10 = $ **£123m**.
>
> **(c)** Total deposits rise from £243m to £283m, or **£40m**, exactly the new loan.
>
> **(d)** $13{,}000{,}000 \times 0.073 \times \frac{1}{365} = $ **£2,600**.
>
> **Check:** Elm has assets of $6 + 182 = 188$, matched by $160 + 13 + 15 = 188$. Fir has assets of $37 + 13 + 85 = 135$, matched by $123 + 12 = 135$. Total reserves remain £43m.

> [!question] Transfer: no loan in sight  
> A large retailer moves **£50m** of existing deposits from Oak Bank to Pine Bank. Oak holds £20m of reserves and wants to keep £10m. Rumours mean other banks will not lend to Oak.
>
> An Oak director says: "We made no new loan, so nothing needs funding. Anyway, the banking system has exactly as many reserves as yesterday." Assess both sentences and say what Oak could try.

> [!check]- Answer & Why  
> **First sentence: wrong.** The need for reserves comes from the **payment**, whether the deposit came from a new loan or had existed for years. Oak's gap is $50 + 10 - 20 = $ **£40m**. Even with no cushion it would be £30m short.
>
> **Second sentence: true but no help.** Reserves moved to Pine, so the system total is unchanged. Oak cannot use Pine's reserves unless Pine lends them or Oak gets them in exchange for something.
>
> **Options:** win new deposits from other banks' customers, sell assets to buyers who pay from other banks, or seek emergency reserves from the central bank. Cutting new lending may limit later outflows, but by itself it does not produce the £40m needed now.
>
> Broad money is unchanged: the retailer still has £50m, now as Pine's promise instead of Oak's.

### Retention Anchors

| When you see... | Ask... |
| --- | --- |
| "A bank made a loan" | What deposit appeared, and where will it be spent? |
| "Money moved to another bank" | What is the net outflow of reserves? |
| "Banks have plenty of reserves" | Which banks hold them, and will they lend to the one that is short? |
| "A bank cannot borrow" | What other source can bring in reserves, and how quickly? |

**Invariants**

- Lending creates deposits; it does not by itself move reserves.
- A payment between banks moves deposits and reserves together.
- Borrowing between banks moves existing reserves; it creates neither reserves nor broad money.

**Error traps**

- **"Banks lend reserves to households."** Households get deposits or banknotes, not central-bank accounts.
- **"A bank that creates money needs no funding."** It needs reserves when more flows out than it holds.
- **"Banks just lend out savers' deposits."** Lending creates a new deposit. Existing deposits still matter because keeping them keeps reserves from leaving.

**Carry forward:** if a bank can borrow the reserves it lacks, what stops it from lending without limit?
