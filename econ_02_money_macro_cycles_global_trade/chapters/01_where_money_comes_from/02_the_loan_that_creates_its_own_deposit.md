## The Loan That Creates Its Own Deposit

### Advance Organizer

**Where you are:** Chapter 1, *Where Money Comes From*. This is unit 9 of 54.

**What you bring:**

- From *The Northern Rock Queues*: your bank balance is the bank's **promise to pay you**. It is your asset and the bank's liability.
- From *IOUs Over Time*: a loan is a promise to repay, usually with interest, and the borrower might default.

**The problem to solve:** if a deposit is a bank's promise, what brings a *new* one into existence, and what makes one disappear? You will need this later to trace how central-bank decisions and inflation shocks travel through an economy.

> [!question] Entry Prediction  
> Harbour Bank's savers have £100,000 in their accounts. The bank now lends £10,000 to Maya, a baker, by adding it to her account. Immediately afterwards, which is true?
>
> - **A.** Savers' balances fall by £10,000 in total, so total deposits are unchanged.
> - **B.** Savers' balances are unchanged, so total deposits rise to £110,000.
> - **C.** Total deposits fall to £90,000 because money has been lent out.
>
> Choose one and say *what caused* the result.

> [!check]- Answer & Why  
> **B.** No saver is told that their balance has shrunk. Each can still spend the full amount. Maya can now spend £10,000 too. The bank created her balance by making a new promise to pay, in exchange for her new promise to repay.
>
> **A** describes moving existing money from one person to another. **C** treats deposits as a pile of notes that gets smaller when lending happens.

### Concrete-to-Abstract Model

#### A real episode

In 2014 the Bank of England (the UK's central bank, a public institution at the centre of the money system) published an article called *Money creation in the modern economy*. It said that a familiar account, in which banks wait for savers' deposits and then lend them out, does not describe how lending works. Instead, **the act of lending creates a deposit**.

The article also reported that bank deposits made up about 97% of the UK's broad money (defined below) at the end of 2013. Notes and coins were only the small remainder.

#### The grounded case

Maya needs a £10,000 oven. Harbour Bank approves a loan. No one carries cash anywhere and no saver's account is touched. The bank records two things at once:

1. Maya owes the bank £10,000. This is an **asset** for the bank.
2. The bank owes Maya £10,000, shown as her balance. This is a **liability** for the bank.

A **loan-created deposit** is the new account balance that appears because a bank has made a loan.

To record this we use a **T-account**: a two-column record with what someone **owns** (assets) on the left and what they **owe** (liabilities) on the right.

Compare the two stories in the picture. In **"Mistaken story: cash moves"**, a saver's cash travels to the borrower. In **"Actual bank lending"**, a **new loan** appears under **bank assets** and a **new deposit** appears under **bank liabilities**, together.

<!-- tapestry-visual:start id=ch01.it02.v1 -->
![Left, a crossed-out scene of a saver's cash passing to a borrower. Right, a bank ledger with a new loan under assets and an equal new deposit under liabilities, appearing together.](Attachments/ch01_it02_v1.jpg)
*A bank loan does not have to move a saver's money: the loan and a matching deposit are recorded together.*
<!-- tapestry-visual:end id=ch01.it02.v1 -->

#### From one loan to the whole money stock

**Broad money** is the cash and bank deposits held by households and businesses. It counts what the public can use as money. Cash sitting inside a bank is not counted. Official measures differ somewhat between countries, but this core is enough here.

Broad money is a **stock**, an amount at a moment in time. In *Tubs and Taps* terms, it is the water in the tub:

- New bank lending is the **tap**, a flow that adds money.
- Repaying the **principal** (the amount borrowed, not counting interest) is the **drain**, a flow that removes it. This is **money destruction on repayment**.

```mermaid
flowchart LR
  L["New bank loans<br/>flow: pounds per month"] -->|"create deposits"| M[("Broad money<br/>stock: pounds at a date")]
  M -->|"cancel deposits"| R["Principal repaid<br/>flow: pounds per month"]
  S["Payments between people"] -. "move deposits, total unchanged" .-> M
```

**The invariant** (the rule that stays true): when a bank lends, its loan asset and the public's deposits rise by the same amount. When principal is repaid from a deposit, both fall by the same amount.

Considering only lending and repayment, with everything else held equal:

$$
\Delta \text{Broad money} = \text{new bank loans} - \text{principal repaid}
$$

Here $\Delta$ means "change in".

### Worked -> Faded Practice + Misconception Repair

#### The four-step method

1. Name the event and who is involved.
2. For each party, record what changes in its assets and liabilities.
3. Check each party: change in assets minus change in liabilities equals change in net worth.
4. Count the change in the **public's** cash plus deposits.

#### Worked example: Maya's loan from birth to repayment

At the start, the public holds £5,000 in cash and £100,000 in deposits, so broad money is **£105,000**. Maya has no deposit yet, and everyone here banks at Harbour.

**Step 1: the loan is made**

| Harbour Bank: assets | Harbour Bank: liabilities |
| --- | --- |
| Loan to Maya **+£10,000** | Maya's deposit **+£10,000** |

| Maya: assets | Maya: liabilities |
| --- | --- |
| Deposit **+£10,000** | Loan owed **+£10,000** |

*Why:* two promises are exchanged. Neither party is richer, because each gains an asset and an equal liability. Broad money rises to **£115,000**, because the bank's promise can be spent as money and Maya's promise to the bank cannot.

**Step 2: Maya buys the oven from Sam**

Maya's deposit falls by £10,000 and Sam's rises by £10,000. Maya now owns an oven instead of a deposit.

*Why it matters:* broad money stays at **£115,000**. Spending moves money to someone else. Maya still owes the loan.

**Step 3: Maya sells £2,500 of bread**

Customers' deposits fall by £2,500 and Maya's rises by £2,500. Broad money is still **£115,000**.

**Step 4: Maya repays £2,000 of principal**

| Harbour Bank: assets | Harbour Bank: liabilities |
| --- | --- |
| Loan to Maya **−£2,000** | Maya's deposit **−£2,000** |

| Maya: assets | Maya: liabilities |
| --- | --- |
| Deposit **−£2,000** | Loan owed **−£2,000** |

*Why:* Maya uses the bank's promise to her to cancel part of her promise to the bank. Both promises shrink. Broad money falls to **£113,000**. Her net worth does not change at this step, since she gives up £2,000 of assets and sheds £2,000 of debt.

#### Faded practice

> [!question] Faded step 1: a new loan  
> Broad money is £113,000. Harbour lends Leo £6,000 for a van.
>
| Harbour Bank: assets | Harbour Bank: liabilities |
| --- | --- |
| Loan to Leo +£6,000 | Leo's deposit +£6,000 |
>
> Write **Leo's** two entries and the new level of broad money. Then say what happens to broad money when Leo pays the £6,000 to a van seller at Harbour.

> [!check]- Answer & Why  
> Leo's assets: deposit **+£6,000**. Leo's liabilities: loan owed **+£6,000**. His net worth is unchanged.
>
> Broad money rises to **£119,000** because a new spendable bank promise exists. Paying the van seller leaves it at £119,000, since the deposit only changes owner.

> [!question] Faded step 2: repayment  
> Leo later receives £1,500 from customers and uses it to repay principal. Write **both** ledgers for the repayment, and give the new level of broad money. You are starting from £119,000.

> [!check]- Answer & Why
>
| Party | Assets | Liabilities |
| --- | --- | --- |
| Harbour Bank | Loan to Leo −£1,500 | Leo's deposit −£1,500 |
| Leo | Deposit −£1,500 | Loan owed −£1,500 |
>
> Broad money falls to **£117,500**. Receiving the £1,500 from customers did not change the total. The repayment did, because it cancelled £1,500 of deposits.

#### Misconception repair 1: "Banks just lend out savers' deposits"

**Test it against the ledger.** If Maya had been given savers' money, some saver's balance should have fallen. None did. Her deposit is an additional one.

**Contrast case:** suppose your friend lends you £100 by bank transfer. Her deposit falls £100 and yours rises £100. Broad money is **unchanged**, because she handed over money that already existed. A bank is different because its own promise *is* money.

**Do not over-correct.** Deposits still matter to banks, and banks cannot create money without limit. A borrower has to want the loan, the bank has to be willing to make it, and there are further constraints covered later. Why a bank cares about keeping deposits starts with what happens when Maya pays someone at a *different* bank, which is the next unit.

#### Misconception repair 2: "Repaid principal piles up, ready to be lent again"

**Look for the pile.** At Step 4 the bank gained no new asset. Its loan asset fell by £2,000 and its debt to Maya fell by £2,000. There is no £2,000 set aside anywhere.

The bank may well lend again, but that next loan records a **new** loan and a **new** deposit. It does not draw on a stored heap of repayments.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A classmate says, "When Maya repays, she hands money to the bank, so the bank has that money and the total stays the same." Explain the error in two or three sentences, naming both sides of the bank's ledger.

> [!check]- Answer & Why  
> Repaying from a deposit does not transfer a spendable object into a bank store. The bank's **asset** (the loan) falls, and its **liability** (Maya's deposit) falls by the same amount. The deposit was part of broad money and nothing replaces it in the public's hands, so broad money shrinks.

> [!question] 2. A new situation  
> In a made-up economy over one year, banks make £80 billion of new loans, borrowers repay £95 billion of principal, and households withdraw £3 billion of cash from their accounts. Considering only these events, how does broad money change, and why?

> [!check]- Answer & Why  
> It **falls by £15 billion**: £80 billion − £95 billion. Banks are still lending, but the drain is running faster than the tap.
>
> The cash withdrawal has no effect on the total. The public's deposits fall by £3 billion and its cash rises by £3 billion, so only the form of money changes.

> [!question] 3. Transfer: same sum, different lender  
> Dan needs £3,000. In case X he borrows it from a bank, which credits his account. In case Y his aunt sends it from her account. For each case, write the lender's and borrower's entries and the change in broad money.

> [!check]- Answer & Why
>
| Case | Lender's entries | Dan's entries | Broad money |
| --- | --- | --- | --- |
| X: bank | Assets: loan +£3,000. Liabilities: Dan's deposit +£3,000 | Assets: deposit +£3,000. Liabilities: debt +£3,000 | **+£3,000** |
| Y: aunt | Assets: deposit −£3,000, IOU from Dan +£3,000 | Assets: deposit +£3,000. Liabilities: debt +£3,000 | **No change** |
>
> Dan's ledger looks the same in both. The difference is on the lender's side. The bank adds a new promise that counts as money, while the aunt swaps money she already had for Dan's IOU, which is not counted as money.

### Retention Anchors

**Core primitives**

- **Loan-created deposit:** a new balance recorded at the same moment as a bank loan.
- **Broad money:** cash and bank deposits held by households and businesses.
- **Money destruction on repayment:** repaying bank-loan principal cancels deposits and loan together.

**Causal edges**

- Bank lends → loan asset and deposit appear → broad money rises.
- Borrower spends → deposit changes owner → broad money unchanged.
- Principal repaid → loan and deposits shrink → broad money falls.
- New lending greater than repayment → broad money grows, other things equal.

**Boundary conditions**

- **Non-bank lending** between friends or family moves existing money and does not create it.
- **Cash withdrawals** swap deposits for cash and leave broad money unchanged.
- **Interest** is not principal. Paying it from a deposit lowers that deposit and raises the bank's net worth. Money returns to the public's accounts when the bank pays it out, for example as staff wages.
- **Default** is not repayment. If Maya defaults after paying Sam, Sam keeps his deposit. The bank loses the loan asset, so its net worth falls.
- **The equation is partial.** Events other than lending and repayment can also change broad money.
