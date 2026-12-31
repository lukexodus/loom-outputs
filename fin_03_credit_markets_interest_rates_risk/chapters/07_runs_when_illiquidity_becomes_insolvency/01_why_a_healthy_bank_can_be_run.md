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
