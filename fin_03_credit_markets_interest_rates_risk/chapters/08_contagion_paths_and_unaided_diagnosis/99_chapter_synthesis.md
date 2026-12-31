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
