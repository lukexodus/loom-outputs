## The Anomaly: A Profitable Wholesaler Runs Out of Cash

Northgate Wholesale, an invented but realistic business, sells cartons of canned goods to small shops. It buys each carton for $60 and sells it for $100.

March was its best month yet, with a **$6,000 profit**, up from $4,000 in February and $2,000 in January. On 31 March, its $2,000 payroll (wages and rent) was refused because the bank held only $1,000.

Nobody stole anything, and nobody added wrongly.

### Advance Organizer

You already have three tools:

- **Trades and promises:** value can change hands now while payment is only promised (credit), and both lenders and owners can fund a business.
- **Snapshots and spans:** a balance describes one instant, while activity describes a period.
- **Running tallies:** closing = opening + increases − decreases, and parentheses such as (500) mean a negative amount.

This unit keeps **two tallies** over the same three months: how much value the business *gained*, and how much money *moved*. Keeping them apart is the reason companies publish more than one financial report. The next unit introduces the first formal one, the income statement.

> [!question] Entry Prediction  
> Northgate's owner and a lender put in $31,000 at the start of January. Profit over the next three months totalled $12,000. Which best explains the failed payroll?
>
> (a) The profit figure must be false.  
> (b) Profit counted value that had not yet arrived as money.  
> (c) Money had been turned into something other than money.  
> (d) Both (b) and (c).

> [!check]- Answer & Why  
> **(d).** Some customers had received cartons but had not paid, so profit counted a gain the bank had not seen. Northgate had also paid for cartons still sitting on its shelves, so money had left without reducing profit. The rest of the unit measures both.

### Intuition to Formalism (Concreteness Fading)

#### Three new terms

- **Profit:** value earned minus value used up during a period. You earn value when you hand goods to a customer. You use up value when those goods leave you, or when you consume a month of work or shop space. A negative profit is called a **loss**.
- **Cash movement:** money actually entering or leaving the business (here, its bank account).
- **Timing gap:** the delay between the date profit counts something and the date the matching money moves.

#### Concrete: follow one carton

```mermaid
flowchart LR
    A["5 Jan: pay supplier 60<br/>Profit: no change<br/>Bank: down 60"] --> B["20 Jan: hand over carton, customer signs a slip for 100<br/>Profit: up 40<br/>Bank: no change"]
    B --> C["20 Mar: customer pays 100<br/>Profit: no change<br/>Bank: up 100"]
    C --> D["Trade finished<br/>Total profit: 40<br/>Total bank change: 40"]
```

A **slip** here is the customer's signed promise to pay later.

- On 5 January nothing is used up. Northgate swapped $60 of money for $60 of goods.
- On 20 January it earns $100 and uses up a $60 carton, so profit is $40. No money moves.
- On 20 March money arrives, but the gain was already counted.

The two tallies **agree at the end and disagree in the middle**. From 20 January until 20 March, profit says you are $40 ahead while your bank says you are $60 behind.

#### Worked example: all three months

Customers pay two months after receiving cartons. Suppliers, wages and rent are paid at once. The lender is repaid, with interest, after the period shown.

Ask two separate questions about every event:

1. **Was value earned or used up?** If so, record it in profit.
2. **Did money move?** If so, record it in the bank tally.

All table amounts are dollars.

| When | Event | Profit | Bank movement | Bank balance |
| --- | --- | --- | --- | --- |
| 1 Jan | Owner puts in money | none | +21,000 | 21,000 |
| 1 Jan | Lender lends money | none | +10,000 | 31,000 |
| Jan | Buy 150 cartons | none | (9,000) | 22,000 |
| Jan | Hand over 100 on slips | +4,000 | none | 22,000 |
| 31 Jan | Pay wages and rent | (2,000) | (2,000) | 20,000 |
| Feb | Buy 200 cartons | none | (12,000) | 8,000 |
| Feb | Hand over 150 on slips | +6,000 | none | 8,000 |
| 28 Feb | Pay wages and rent | (2,000) | (2,000) | 6,000 |
| Mar | January slips are paid | none | +10,000 | 16,000 |
| Mar | Buy 250 cartons | none | (15,000) | 1,000 |
| Mar | Hand over 200 on slips | +8,000 | none | 1,000 |
| 31 Mar | Wages and rent fall due | (2,000) | **refused** | **1,000** |

Why the key rows behave this way:

- **Owner and lender money** raises the bank but earns nothing. The business has traded nothing for a gain.
- **Buying cartons** lowers the bank but uses nothing up.
- **Handing over cartons** records the gain per carton, $40, whether or not anyone has paid.
- **March wages** count against profit even though unpaid, because the work and space were used.

Monthly profit is therefore $2,000, then $4,000, then $6,000.

#### Representational: where did the profit go?

| Step from profit to bank | Amount | Why |
| --- | --- | --- |
| Three-month profit | 12,000 | value gained |
| Less unpaid slips (February and March) | (35,000) | counted, not received |
| Less 150 unsold cartons × 60 | (9,000) | paid for, not used up |
| Plus wages and rent still owed | 2,000 | used up, not paid |
| **Bank change apart from owner and lender money** | **(30,000)** |  |

Starting with $31,000 and subtracting $30,000 leaves **$1,000**, exactly the bank balance. That is too little for a $2,000 payroll.

#### Abstract: the invariant rule

$$
\text{Profit} = \text{value earned} - \text{value used up}
$$

$$
\text{Closing bank} = \text{opening bank} + \text{money in} - \text{money out}
$$

The two answer different questions. To get from one to the other, start with profit and then:

- **subtract** any *rise* in unpaid customer slips and unsold goods;
- **add** any *rise* in bills you have not yet paid;
- **add** money from owners and lenders, and **subtract** money returned to them.

If one of those amounts falls instead, reverse its sign.

> [!question] Faded Example: finish the tallies  
> Bayview Paper starts May with $8,000 in the bank, no unsold goods, and one old customer slip for $3,000. Complete rows 2 to 4, then find May's profit and closing bank balance.
>
| Event | Profit | Bank |
| --- | --- | --- |
| 1. Buy 80 boxes at 50, paid now | none | (4,000) |
| 2. Hand over 60 boxes at 90, on slips | ? | ? |
| 3. Customer pays the old 3,000 slip | ? | ? |
| 4. Pay May wages of 1,500 | ? | ? |

> [!check]- Answer & Why
>
> - **Row 2:** profit +2,400 (60 × 40), bank none. The gain is earned at handover, but only promises were received.
> - **Row 3:** profit none, bank +3,000. This gain was counted in an earlier month.
> - **Row 4:** profit (1,500), bank (1,500). Use and payment fall in the same month, so there is no gap.
>
> **Profit** = 2,400 − 1,500 = **$900**. **Closing bank** = 8,000 − 4,000 + 3,000 − 1,500 = **$5,500**.
>
> **Check:** unpaid slips rose from 3,000 to 5,400 (up 2,400), and unsold boxes rose by 20 × 50 = 1,000. So 900 − 2,400 − 1,000 = (2,500), which matches the fall from 8,000 to 5,500.

### First-Principles Mechanism & Misconceptions

#### Why growth squeezed Northgate

Each extra carton costs $60 **today** and brings back $100 **two months later**. When every month's order is bigger than the last, today's large payment has to be covered by money from an earlier, smaller batch.

#### Misconception 1: "Profit is the money the business made, so it should be in the bank"

**Predict:** $31,000 put in plus $12,000 profit should leave $43,000.

**Refute:** the bank holds $1,000.

**Repair:** the other $42,000 is accounted for. It sits in $35,000 of slips and $9,000 of cartons, less the $2,000 still owed for wages and rent. Profit measures gain, whatever form that gain currently takes.

#### Misconception 2: "A profitable company cannot run out of money"

**Predict:** every carton gains $40, so selling more each month must make Northgate safer.

**Refute:** suppose it had instead bought and handed over just 100 cartons every month, with the same prices and payment terms.

| After three months | Growing Northgate | Steady Northgate |
| --- | --- | --- |
| Total profit | 12,000 | 6,000 |
| Bank before March wages | 1,000 | 19,000 |
| Can pay 2,000 wages? | **No** | **Yes** |

**Repair:** bills are paid with money, on the date they are due. The growing version earned twice the profit but tied up far more money while waiting. More sales, taken alone, do not show that a business is healthy.

#### Boundary conditions

- **A gap can close.** April brings in February's $15,000 of slips, but that is too late for a 31 March payroll unless someone agrees to wait or provides money.
- **Steady trading narrows the difference.** In the steady version, from March onward each month's $2,000 profit matches a $2,000 rise in the bank.
- **A slip is only a promise.** This unit assumes every customer pays. If one never does, part of the recorded gain never becomes money.

### Contrasting Cases

Compare two wholesalers over one month. Each starts with $10,000 and hands over 100 cartons at $100 that cost $60 each, with $2,000 of wages and rent.

- **Wholesaler A** is paid immediately and buys only the 100 cartons it hands over.
- **Wholesaler B** accepts slips and buys 150 cartons.

<!-- tapestry-visual:start id=ch01.it01.v1 -->
![Side-by-side storerooms. Both shipped the same cartons. Wholesaler A has a full cash box and clear shelves. Wholesaler B has a nearly empty cash box, a drawer of unpaid customer slips and shelves of unsold cartons.](Attachments/ch01_it01_v1.jpg)
*Same sales and same profit, but B's value is held in slips and unsold goods instead of money.*
<!-- tapestry-visual:end id=ch01.it01.v1 -->

Both earn $2,000. A's **full cash box** holds that gain as money. B's **nearly empty cash box** sits beside **unpaid customer slips** and **unsold goods**.

Now add two more cases. C and D are paid immediately and buy only what they hand over, but their wages and rent are $5,000. C also borrows $8,000.

| One month | A: paid now | B: waiting | C: losing, borrowed | D: plain loss |
| --- | --- | --- | --- | --- |
| Opening bank | 10,000 | 10,000 | 10,000 | 10,000 |
| Customer money | 10,000 | 0 | 10,000 | 10,000 |
| Cartons bought | (6,000) | (9,000) | (6,000) | (6,000) |
| Wages and rent | (2,000) | (2,000) | (5,000) | (5,000) |
| Loan | 0 | 0 | 8,000 | 0 |
| **Closing bank** | **12,000** | **(1,000)** | **17,000** | **9,000** |
| **Profit** | **2,000** | **2,000** | **(1,000)** | **(1,000)** |
| **Bank change** | **+2,000** | **(11,000)** | **+7,000** | **(1,000)** |

B's negative closing figure means it cannot actually pay all its wages.

- **A against B:** equal profit, opposite bank movement.
- **B against C:** the profitable business is short of money, while the losing one looks comfortable.
- **D is the non-example.** Its bank falls, but there is **no timing gap**: it simply used up more than it earned. A shrinking bank alone does not tell you which problem you have.

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> In your own words, define profit and cash movement. Then name one event that lowers the bank without lowering profit, and one that raises profit without raising the bank.

> [!check]- Answer & Why  
> Profit is value earned minus value used up. Cash movement is money actually entering or leaving. Buying goods that remain unsold lowers the bank only, because nothing has been used up. Handing goods over on a slip for more than they cost raises profit only, because the value is earned but the money has not arrived.

> [!question] 2. Discrimination  
> For each event, does it change this month's profit, the bank, both or neither?  
> (a) A lender lends $5,000.  
> (b) You pay this month's wages this month.  
> (c) You pay a supplier for goods you received and handed on last month.  
> (d) A supplier delivers goods today, to be paid next month, and they stay unsold.

> [!check]- Answer & Why
>
> - **(a) Bank only.** Borrowed money comes with a promise to repay, so nothing has been earned.
> - **(b) Both.** Work is used and paid for in the same period.
> - **(c) Bank only.** The goods counted against profit last month, when they left you.
> - **(d) Neither.** No money has moved and nothing has been used up. You have more goods and also owe more.

> [!question] 3. Novel transfer  
> Cedar Tile starts April with $12,000 and no slips, unsold goods or unpaid bills.
>
> - It buys 300 boxes at $20 and pays now.
> - It receives another 100 boxes at $20, to be paid in May.
> - It hands over 100 boxes at $35 for immediate payment.
> - It hands over 150 boxes at $35 on slips.
> - It pays $2,500 of wages and rent.
>
> Find April's profit and closing bank balance, and explain the difference between profit and the bank change.

> [!check]- Answer & Why  
> **Profit:** 250 boxes × (35 − 20) − 2,500 = **$1,250**.
>
> **Bank:** 12,000 − 6,000 + 3,500 − 2,500 = **$7,000**, a change of (5,000).
>
> **Bridge:** profit 1,250, less unpaid slips 5,250, less unsold boxes 150 × 20 = 3,000, plus 2,000 owed to the supplier, gives (5,000). The business gained value while its money fell, mainly because of the slips and the tiles still on hand.

> [!question] 4. Reverse the trap (spiral link: who funds a business)  
> A bakery's bank balance rose by $9,000 in June, and the owner calls it a great month. During June the owner put in $12,000. Everything else was earned, used and paid within June. What was June's profit, and why is the $12,000 left out?

> [!check]- Answer & Why  
> Using bank change = profit + owner money: 9,000 = profit + 12,000, so profit = **(3,000)**, a loss. The owner's money is funding, not value earned from customers. It increases the owner's stake in the business without showing that the baking pays.

> [!question] 5. Running tally (spiral link: negative numbers)  
> A business opens with $4,000, receives $7,000 and must pay $12,500. Write the roll-forward and interpret the result. Can you tell from this whether it made a profit?

> [!check]- Answer & Why  
> 4,000 + 7,000 − 12,500 = **(1,500)**. It is $1,500 short of what it must pay. You **cannot** tell the profit, because these figures do not say what value was earned or used up. The payments might include goods still unsold, or the business might be losing money.

### Retention Anchors

**Primitives**

- **Profit:** earned minus used up, over a period.
- **Cash movement:** money in and money out, over a period.
- **Timing gap:** the two tallies record parts of one trade on different dates.

**Causal edges**

- Handover on a slip → profit moves now, bank moves later.
- Buying unsold goods → bank falls now, profit is unaffected until they leave.
- Unpaid bills → value may be used before money leaves.
- Owner or lender money → bank rises, profit is unaffected.
- Faster growth with slow-paying customers → more money tied up.

**Refuted**

- ~~Profit equals the money generated.~~
- ~~A profitable business cannot run out of money.~~
- ~~A rising bank balance proves the business is earning.~~

**One question to carry forward:** *if the gain is not in the bank, where is it?*
