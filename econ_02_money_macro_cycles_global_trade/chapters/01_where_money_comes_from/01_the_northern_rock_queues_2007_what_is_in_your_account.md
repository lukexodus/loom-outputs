## The Northern Rock Queues (2007): What Is in Your Account?

### Advance Organizer

This chapter asks where money comes from. It starts with the money you probably use most, the balance in a bank account.

In September 2007, people queued outside branches of Northern Rock, a British bank that mainly made **mortgages** (long-term loans to buy homes). It was the first run on the ordinary savers' deposits of a UK bank since Victorian times. The news that the bank had sought emergency help from the Bank of England (the country's **central bank**, the state's bank that issues banknotes) broke on the evening of 13 September. Over a few days, £4.6 billion was withdrawn. [Select Committee on Treasury Fifth Report +2](https://publications.parliament.uk/pa/cm200708/cmselect/cmtreasy/56/5603.htm)

The queues raise a simple question: if the money was "in the bank", why was there any problem handing it back?

**Refresher from ch00.it06:** a balance sheet lists **assets** (what you own or are owed) and **liabilities** (what you owe). **Net worth** is assets minus liabilities.

**Three new ideas**

- **Deposit:** a bank's promise to pay you.
- **Cash versus deposit money:** notes and coins, compared with that promise.
- **Bank run:** many depositors demanding payment together, each partly because others might.

> [!question] Entry Prediction  
> On Monday you pay £500 in notes into your account. On Thursday, what do you have?
>
> A. Your £500 in notes, stored for you in the vault (the bank's strongroom)  
> B. A right to be paid £500 by the bank  
> C. A share of whatever notes are in the vault

> [!check]- Answer & Why  
> **B.** The notes become the bank's property. In exchange, the bank owes you £500. A is how a locked storage box works, not an account. C is also wrong: your claim is for a fixed £500, however many notes the bank holds that day.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: at the counter

You hand over £500. The teller does not label an envelope with your name. The notes join the bank's other cash and may go to the next customer.

What changed is the record:

| Who | Assets | Liabilities |
| --- | --- | --- |
| You | Cash −£500, deposit +£500 | No change |
| The bank | Cash +£500 | Deposit owed to you +£500 |

Your asset is the bank's liability.

- **Cash** is the physical note or coin. You can hand it to someone without using your bank.
- **Deposit money** is a recorded promise by a bank. You can spend it without turning it into notes. If you and a shop use the same bank, paying by card lowers what the bank owes you and raises what it owes the shop.

In English law this has long been settled: in *Foley v Hill* (1848), money paid into a bank was held to become the banker's, leaving the customer as a creditor (someone who is owed).

#### Representational: a small bank

This bank is invented, with round numbers. It is not Northern Rock's balance sheet.

| Assets |  | Liabilities and net worth |  |
| --- | --- | --- | --- |
| Cash | £10m | Deposits, payable on demand | £92m |
| Loans | £90m | Net worth | £8m |
| **Total** | **£100m** | **Total** | **£100m** |

**On demand** means the depositor can ask for payment at any time. The loans are different: borrowers repay them gradually, over years.

#### Worked Example: £50m is demanded

Suppose the bank cannot borrow from anyone. To raise cash quickly it must sell loans, and buyers offer only 80p for each £1 of loans. A buyer is paying today's price for future payments, and a buyer with little time to check them offers less. All figures below are in £ millions.

| Step | Cash | Loans | Deposits | Net worth |
| --- | --- | --- | --- | --- |
| Start | 10 | 90 | 92 | 8 |
| 1. Pay 10 from cash | 0 | 90 | 82 | 8 |
| 2. Sell 25 of loans, pay 20 | 0 | 65 | 62 | 3 |
| 3. Sell 25 of loans, pay 20 | 0 | 40 | 42 | **−2** |

**Why each step happens**

1. Paying from cash lowers assets and liabilities equally, so net worth does not change.
2. To raise 20 at a price of 0.80, the bank must sell $20 / 0.80 = 25$ of loans. It gives up 25 of assets to cancel only 20 of debt, so it loses 5.
3. The same sale loses another 5. Net worth is now negative: the bank owes more than it owns.

The bank began with £8m to spare. The hurried selling **created** a £10m loss.

#### Faded Example: your turn

A bank has cash of £6m, loans of £54m, deposits of £54m and net worth of £6m. Loans can be sold quickly for 75p per £1. Depositors demand £21m.

- Step 1: £6m is paid from cash. Deposits fall to £48m and net worth stays £6m.
- Step 2: the remaining demand is £15m.

> [!question] Complete steps 3 and 4  
> 3. What value of loans must be sold?  
> 4. What are the loans, deposits and net worth afterwards?

> [!check]- Answer & Why  
> **3.** $15 / 0.75 = 20$, so £20m of loans.
>
> **4.** Loans are $54 - 20 = 34$. Deposits are $48 - 15 = 33$. Net worth is $34 - 33 = 1$ (all in £ millions).
>
> Net worth fell by £5m because £20m of assets paid off only £15m of promises. Just £3m more in withdrawals would require selling £4m of loans and would wipe out the last £1m.

#### Abstract: the rule

Let $D$ be deposits payable on demand, $C$ cash, $L$ loans, and $p$ the price received per £1 of loans sold in a hurry. With no outside help, the bank cannot pay everyone if:

$$
D > C + pL
$$

For the small bank, $92 > 10 + 0.8 \times 90 = 82$. It is exposed even though its net worth starts positive.

### First-Principles Mechanism & Misconceptions

#### Why a run feeds itself

Depositors are paid in the order they ask. Early ones receive every pound. Late ones face a bank with less to pay them from.

So you do not need to believe the bank's loans are bad. It can be enough to believe that **other people will withdraw first**.

```mermaid
flowchart TD
    A["Depositors fear they may not be paid"] --> B["Many ask for cash at once"]
    B --> C["Cash runs out"]
    C --> D["Assets must be turned into cash at a discount"]
    D --> E["Net worth falls"]
    E --> A
    B --> F["Others see the queues"]
    F --> A
```

Look again at the end of the worked example. The bank owes £42m and holds £40m of loans that would fetch only £32m in a hurry. Someone will go short, and nobody wants to be last.

#### Misconception 1: "My cash is in the vault"

- **Predict:** if this were true, every depositor could be paid on the same afternoon.
- **Refute:** the small bank owes £92m and holds £10m in cash.
- **Repair:** you hold a **claim** on the bank (a right to be paid), backed by all its assets, most of which are not cash.

This unit does not explain how those loans came to exist. The next one does, so do not yet assume that a bank simply collects notes and hands them to borrowers.

#### Misconception 2: "Only a bank that has lost everything can suffer a run"

- **Predict:** if this were true, a bank with positive net worth would be safe.
- **Refute:** the small bank started £8m in the positive and still could not survive heavy withdrawals.
- **Repair:** "owns more than it owes" and "can pay what is demanded today" are separate tests.

#### What actually happened at Northern Rock

The trouble began before the queues. The bank relied heavily on money from large investors and other institutions; savers' deposits were only 23 percent of its liabilities by the summer of 2007. In August, those other sources dried up, so the bank could not roll over (replace) borrowing as it had planned. [websites.umich.edu](https://public.websites.umich.edu/~kathrynd/ReflectionsonModernBankRuns_PU.pdf)

The authorities stated publicly that the bank was still solvent, meaning its assets covered its debts, and that its loans were of good quality. Withdrawals surged anyway. It received emergency loans from the Bank of England, so it did not follow the loan-selling steps in our model. On 17 September the government announced that it would put in place arrangements to guarantee retail deposits, meaning ordinary savers' money. That stopped the queues, though withdrawals did not end completely. The bank was taken into public ownership in February 2008. [nao](https://www.nao.org.uk/wp-content/uploads/2009/03/0809298.pdf)

#### Boundary conditions

A run is less dangerous when assets can be turned into cash at close to full value ($p$ near 1), when the bank holds more cash, or when depositors must wait before withdrawing. It also matters whether someone trusted will lend to the bank or promise that depositors will be paid.

### Contrasting Cases

| Case | What you have | Can a rush cause failure to pay? | Deciding feature |
| --- | --- | --- | --- |
| **Northern Rock, 2007** | Claim on a bank | Yes | Payment due sooner than assets bring in cash |
| **Fixed two-year deposit** | Claim payable on a set date | Much less quickly | No right to immediate payment, assuming no early withdrawal |
| **Silicon Valley Bank, 2023** | Claim on a bank | Yes: about $42 billion was requested in one day | Online requests need no queue. This bank also had large losses on its assets |
| **Non-example: locked storage box** | Your own notes, stored | No | The notes were never the firm's to use |
| **Non-example: busy payday** | Claim on a bank | Normally not | Expected withdrawals, with no fear driving people to get out first |

A queue alone does not make a run, and a run does not need a queue.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain how a bank that owns more than it owes can still end up unable to pay.

> [!check]- Answer & Why  
> Its deposits can be demanded now, but most of its assets pay over years. When cash runs out, it must sell assets quickly for less than their previous value. Those losses can use up its net worth. A good answer includes both the **timing gap** and the **discounted sale**.

> [!question] 2. Discrimination  
> Which is exposed to a run?
>
> A. A firm that stores each customer's gold bar in a numbered locker  
> B. A club that owes members their savings on request and has most of its assets in three-year loans  
> C. A firm that borrowed money it need not repay for five years, with no earlier exit for lenders

> [!check]- Answer & Why  
> **B.** It combines promises payable now with assets that pay later. In A, each bar still belongs to its customer. In C, lenders cannot demand repayment today, although the firm could still default in five years.

> [!question] 3. Novel transfer  
> A company owes 500 investors £1,000 each, repayable on any day. It holds £50,000 in cash and office buildings valued at £500,000. A quick sale would bring 70% of that value. Is its net worth positive? Could it pay everyone at once?

> [!check]- Answer & Why  
> It owes $500 \times £1{,}000 = £500{,}000$ and owns £550,000, so net worth is **+£50,000**.
>
> A rushed sale raises $0.70 \times £500{,}000 = £350{,}000$. With cash, that is £400,000, which leaves it **£100,000 short**. It is not a bank, but it has the same weakness, so each investor has a reason to leave first.

> [!question] 4. Spiral link (ch00.it06)  
> You withdraw £300 in notes. What happens to your net worth and the bank's?

> [!check]- Answer & Why  
> **Neither changes.** You swap one asset (deposit) for another (cash). The bank loses £300 of assets and £300 of liabilities. It does have less cash for the next request, which net worth alone does not show.

### Retention Anchors

**Primitives**

- Deposit = a bank's promise to pay; your asset, its liability.
- Cash = notes and coins; deposit money = a spendable bank promise.
- Bank run = a rush to be paid before others drain what is available.

**Causal edges**

- Immediate promises + slow assets → exposure.
- Fear of others withdrawing → more withdrawals.
- Hurried sales at a discount → losses → more fear.

**Refuted**

- "Each depositor's cash sits in the vault."
- "A run can only hit a bank that has already lost everything."

**Next Steps:** ch01.it02 moves to the other side of the bank's balance sheet and examines what happens when a bank makes a loan.
