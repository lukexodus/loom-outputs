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
