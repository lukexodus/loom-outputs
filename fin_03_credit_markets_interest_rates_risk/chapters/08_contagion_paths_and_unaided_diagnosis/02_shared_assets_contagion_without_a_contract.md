## Shared Assets: Contagion Without a Contract

### Advance Organizer

In the direct chain (ch08.it01), loss travelled along a claim: A owes B, A fails, B loses. In the deleveraging spiral (ch04.it06), a firm sells, the price falls, and the lower price forces it to sell again.

This unit joins the two ideas. A loss can jump from one firm to another **through the price of something both own**, with no claim between them.

| Where you met it | Damage travels through | Question to ask |
| --- | --- | --- |
| Deleveraging spiral | A firm's own selling | Will my sale push my own price down? |
| Counterparty chain | A claim | Who owes me? |
| **This unit** | A shared market price | Who else holds what I hold? |

> [!question] Entry Prediction  
> Birch and Alder are two investment firms. They have never lent to each other, traded with each other or signed anything together. Both hold Bond X.
>
> Birch owns $6,000 of Bond X, paid for with $5,400 of borrowing and $600 of its own equity. Alder suddenly has to sell a large block of Bond X. Birch does nothing, and the bond's promised payments do not change.
>
> What happens to Birch's equity, and why?

> [!check]- Answer & Why  
> It can fall sharply. Alder's hurried selling lowers the market price. Birch's bonds are valued at that same price, while its $5,400 debt stays the same size. Equity is what is left over, so it takes the whole loss. The worked example below shows how large the loss can be.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one bond, several firms

Each unit of Bond X trades at $100. Alder has received a margin call and must sell 80 units today.

| Firm | Holds | Assets | Borrowed | Equity | Leverage (assets ÷ equity) |
| --- | --- | --- | --- | --- | --- |
| Birch | 60 units of X | $6,000 | $5,400 | $600 | 10 |
| Cedar | 60 units of X | $6,000 | $3,000 | $3,000 | 2 |
| Dune | 60 units of Bond Y | $6,000 | $5,400 | $600 | 10 |

**Assumed market rule for this example:** every 10 units force-sold push Bond X's price down by $1. Buyers are limited today, so they take more only at a lower price. Real price impact is not this tidy.

**Worked example, round 1**

1. **Price drop:** $80 \times 0.10 = 8$, so the price goes from $100 to $92. This is Alder's price impact.
2. **Birch's loss:** $60 \times 8 = 480$. Every unit is marked to the new price, including units Birch never tried to sell.
3. **Birch's equity:** $600 - 480 = 120$. The debt is a fixed promise, so equity absorbs the loss.
4. **Cedar's equity:** $3{,}000 - 480 = 2{,}520$. It takes the same dollar loss from a thicker cushion.
5. **Dune's equity:** still $600, assuming Bond Y's price is unaffected.

An 8% price drop removed **80%** of Birch's equity and **16%** of Cedar's. Shared holdings decide *who is hit*. Leverage decides *how badly*.

#### Representational: follow the arrows

```mermaid
flowchart TD
    A["Alder is forced to sell Bond X"] --> P["Bond X price falls"]
    P --> B["Birch's bonds are worth less"]
    P --> C["Cedar's bonds are worth less"]
    B --> BE["Birch equity shrinks"]
    C --> CE["Cedar equity shrinks"]
    BE -->|"if a limit is breached"| S["Birch is forced to sell"]
    S --> P
    D["Dune holds only Bond Y"]
```

No arrow runs from Alder straight to Birch or Cedar. Everything passes through the price.

<!-- tapestry-visual:start id=ch08.it02.v1 -->
![Three unconnected buildings on one frozen lake. A worker cuts ice beside one, and cracks spread under the other two. A fourth building on rocky shore is unaffected.](Attachments/ch08_it02_v1.jpg)
*No bridge joins these firms, only the ice: one hurried cut weakens the footing of everyone standing on it.*
<!-- tapestry-visual:end id=ch08.it02.v1 -->

**How to read the picture:** the ice is Bond X, the hurried cut is Alder's forced sale, the cracks are the falling price, and the building on the shore is Dune.

**Where the analogy breaks:**

- Cracks weaken with distance, but a price drop applies equally to every unit, wherever its owner is.
- Cut ice leaves the lake, but sold bonds only change owners. What shrinks is their price.
- A price can recover once forced selling stops, if the promised payments are still sound.

#### Abstract: name it and write the rule

- **Common asset exposure:** two or more firms hold the same asset, so their equity depends on the same price.
- **Price-mediated contagion:** one firm's selling lowers that price and so passes losses to other holders. Research on fire sales distinguishes this from contagion through direct links between balance sheets ([Cont and Schaanning](https://www.fmg.ac.uk/sites/default/files/images/1.Eric%20Shaanning%20paper.pdf)). [fmg](https://www.fmg.ac.uk/sites/default/files/images/1.Eric%20Shaanning%20paper.pdf)
- **Crowded trade:** many players hold the same position, and together it is large compared with the buyers available if they need to get out at once.

For holder $i$:

$$
\text{loss}_i = h_i \times k \times S
$$

$$
\text{equity after}_i = E_i - h_i \times k \times S
$$

| Symbol | Meaning |
| --- | --- |
| $h_i$ | Units the holder owns |
| $k$ | Price drop per unit force-sold |
| $S$ | Units force-sold by others |
| $E_i$ | Holder's equity before the sale |

**The invariant:** no term asks whether holder $i$ has ever dealt with the seller. In this simple model, the holder is insolvent if $h_i \times k \times S > E_i$.

> [!question] Your turn: finish the example  
> Fir holds 40 units of Bond Z at $100, with $3,700 borrowed and $300 of equity. A stranger force-sells 120 units. Each 20 units sold lowers the price by $1.
>
> - Step 1, done for you: the price drop is $120 \times 0.05 = 6$.
> - Step 2: what is Fir's loss?
> - Step 3: what are its new equity and leverage?
> - Step 4: how large a forced sale would wipe out its equity exactly?

> [!check]- Answer & Why
>
> - **Loss:** $40 \times 6 = 240$, because all 40 units are marked down.
> - **Equity:** $300 - 240 = 60$. Assets are $40 \times 94 = 3{,}760$, so leverage is $3{,}760 \div 60 \approx 62.7$. It started near 13.3.
> - **Wipe-out sale:** $40 \times 0.05 \times S = 300$, so $S = 150$ units. A sale only 30 units larger than this one would take all of Fir's equity.

### First-Principles Mechanism & Misconceptions

#### Why a stranger's sale changes your wealth

A market price reflects what the next buyer will pay. A forced seller cannot wait for a better buyer, so it accepts lower offers. Those trades then become the price used to value everyone else's identical units.

| Condition | What changes the outcome |
| --- | --- |
| **Overlap** | A firm with none of the asset takes no direct price loss from this sale. |
| **Price impact** | A deep market with many buyers absorbs the sale with a smaller drop. |
| **Accounting** | At amortized cost, the books may show nothing, but market value is still lower (ch04.it03). |
| **Ability to wait** | A holder that need not sell may recover if the price rebounds. A forced seller locks in the loss. |

#### Round 2: the spiral jumps firms

Suppose Birch's lender requires assets to be no more than 23 times equity. After round 1, Birch is at $5{,}520 \div 120 = 46$.

1. To meet the limit at $92, it may hold $23 \times 120 = 2{,}760$ of bonds, or 30 units. It must sell 30.
2. Those sales push the price down another $30 \times 0.10 = 3$, to $89. Assume the units sold in this round fetch $89.
3. Birch raises $2,670 and repays it, leaving $2,730 of debt. Its remaining 30 units are worth $2,670. **Equity is −$60: insolvent.**
4. Cedar's equity falls again, to $60 \times 89 - 3{,}000 = 2{,}340$.

Birch planned a sale that would satisfy its lender, but its own price impact defeated the plan. Cedar has now lost $660 without selling anything.

#### Misconception: "No claim on them, so we're safe"

> [!question] Predict  
> Before round 1, Birch's risk officer checks who owes Birch money, finds nothing from Alder, and writes "Alder risk: none." Would you sign that report?

> [!check]- Answer & Why  
> **No.** The report is right that Alder owes Birch nothing, and wrong that Alder cannot hurt Birch.
>
> **Refute:** Alder's sale alone removed $480 of Birch's $600 equity.
>
> **Repair:** ask two separate questions: "Who owes me?" and "Who holds what I hold, and could be forced to sell it?"

Notice also what happened between cash and solvency. Alder needed **cash**. Its sale cut Birch's **equity**, which forced Birch to raise cash, which finished off its equity. During forced selling, you cannot judge illiquidity and insolvency separately.

### Contrasting Cases

| Case | Claim on the seller? | Holds what is sold? | Result |
| --- | --- | --- | --- |
| Birch | No | Yes, highly leveraged | Price loss, then failure |
| Cedar | No | Yes, lightly leveraged | Price loss, survives |
| Dune (non-example) | No | No | No loss in this model |
| A lender Alder fails to repay (non-example) | Yes | Not needed | Counterparty loss, not price-mediated |

**Thin versus deep market.** If $k$ were 0.01 instead of 0.10, Alder's 80 units would move the price by only $0.80. Birch would lose $48 instead of $480. Many holders alone do not make a trade dangerously crowded. The size of the exit matters too.

#### A rate shock and a hedge: UK government bonds, 2022

UK government bonds are called *gilts*. Liability-driven investment (LDI) funds were used by pension schemes to match their assets to their long-term promises. They were a form of hedge, but they used borrowed money. When interest rates on gilts jumped, gilt prices fell and the funds needed cash quickly. [bankofengland](https://www.bankofengland.co.uk/-/media/boe/files/working-paper/2024/fire-sales-of-safe-assets)

- Bank of England staff research estimates that LDI forced sales produced price discounts of around 10%, about half of the whole fall ([working paper](https://www.bankofengland.co.uk/-/media/boe/files/working-paper/2024/fire-sales-of-safe-assets)). [bankofengland](https://www.bankofengland.co.uk/-/media/boe/files/working-paper/2024/fire-sales-of-safe-assets)
- A second staff study found that three firms made over 70% of the sector's gilt sales to the main dealers, the firms that trade directly in that market ([working paper](https://www.bankofengland.co.uk/-/media/boe/files/working-paper/2023/an-anatomy-of-the-2022-gilt-market-crisis)). [bankofengland](https://www.bankofengland.co.uk/-/media/boe/files/working-paper/2023/an-anatomy-of-the-2022-gilt-market-crisis)

[Inference] In this unit's terms, a few sellers moved a price that applied to every gilt holder. The hedge matched one risk but left the funds needing cash at the wrong time.

#### A crowded trade: share funds, August 2007

Several hedge funds that chose shares using computer rules suffered sudden, very large losses. Khandani and Lo **hypothesize** that the losses began when one or more large portfolios were rapidly sold off. In their account, funds whose holdings overlapped most with the first seller's lost the most ([study](https://w4.stern.nyu.edu/finance/docs/pdfs/Seminars/083w-lo.pdf)). This is a reconstruction from market data, not a direct record of who sold what. [mit](https://www.mit.edu/~alo/Papers/august07.html)[stern.nyu.edu](https://w4.stern.nyu.edu/finance/docs/pdfs/Seminars/083w-lo.pdf)

#### A top rating

Suppose Bond X is rated AAA. The arithmetic above does not change. A rating addresses credit quality and is not a measure of what the asset is worth ([S&P guide](https://spglobal.com/_assets/documents/guide-to-credit-rating-essentials_2024.pdf)). A low chance of default does not rule out a large price drop when holders are forced to sell. [spglobal](https://spglobal.com/_assets/documents/guide-to-credit-rating-essentials_2024.pdf)

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, write the causal chain from "Alder needs cash" to "Birch's equity falls."

> [!check]- Answer & Why  
> Alder needs cash → it sells Bond X in a hurry → limited buyers require a lower price → Birch's identical bonds are marked down → Birch's debt is unchanged → its equity falls. The price is the link, so no contract between the two is needed.

> [!question] 2. Discrimination  
> A fund is collapsing. Which of these firms face price-mediated contagion?
>
> - (a) A bank that lent to the fund and holds none of its assets
> - (b) An insurer that never dealt with the fund but owns the bonds it is dumping
> - (c) A firm with no claim on the fund that owns assets in an unaffected market

> [!check]- Answer & Why  
> Only **(b)**. It has common asset exposure. Firm (a) is exposed through a claim, which is a counterparty chain. Firm (c) has neither link in this description. That does not prove it is safe from every other source of loss.

> [!question] 3. Novel transfer  
> Gale holds 200 units of a AAA-rated company bond at $100, with $18,500 borrowed and $1,500 of equity. It records the bonds at amortized cost and has no spare cash.
>
> An unrelated fund, facing withdrawals, force-sells 300 units. Each 10 units sold lowers the price by $0.20.
>
> What do Gale's books show, what is its equity at market value, and what could turn the gap into a realized loss?

> [!check]- Answer & Why
>
> - **Price:** $300 \times 0.02 = 6$, so it falls to $94.
> - **Books:** equity still shows $1,500, because amortized cost does not follow the market price.
> - **Market value:** Gale loses $200 \times 6 = 1{,}200$, leaving **$300**.
> - **Trigger:** if lenders want repayment, Gale has no spare cash and must sell. That realizes the loss, and its own selling may lower the price further.
>
> Neither the AAA rating nor the absence of a claim on the fund prevents the loss in market value.

> [!question] 4. Spiral link  
> How does round 2 extend the deleveraging spiral of ch04.it06?

> [!check]- Answer & Why  
> The loop is the same: lower price → breached limit → forced sale → lower price. What is new is that one firm's selling can **start the loop in another firm**, and that firm's selling then hurts every remaining holder. Cedar never breached a limit, yet lost equity in both rounds.

### Retention Anchors

**Primitives**

- **Common asset exposure:** we own the same thing.
- **Price-mediated contagion:** your forced sale lowers the value of my holding.
- **Crowded trade:** too many holders for the available exit.

**Causal edges**

- Forced sale + limited buyers → lower price
- Lower price × units held → equity loss
- Higher leverage → a larger share of equity lost
- Equity loss + a binding limit → more forced selling

**Refuted beliefs**

- "No claim means no risk." A shared price can carry the loss.
- "AAA means the price is safe." A rating is not a price guarantee.
- "Hedged means safe." A leveraged hedge can still demand cash at the worst time.
- "It's only a liquidity problem." Forced selling can turn it into a solvency problem.
