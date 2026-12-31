## Chapter 6 Synthesis: Hedging: Moving Risk, Not Deleting It

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Business profit rule"] --> B["Map exposure: variable, quantity, time, sign"]
    B --> C{"What must be protected?"}
    C -->|"A known price"| D["Forward or futures: lock it"]
    C -->|"Loan payments or market value"| E["Swap: match notional and dates, or DV01"]
    C -->|"Only the bad side"| F["Option, cap or floor: pay a premium"]
    C -->|"A borrower's default"| G["CDS: transfer default loss"]
    D --> H["Leftover risk"]
    E --> H
    F --> H
    G --> H
    H --> I["Basis and tenor: the hedge may not fit"]
    H --> J["Counterparty: they may not pay"]
    H --> K["Collateral cash: you may not be able to pay"]
    I --> L{"Scenario test: value AND cash"}
    J --> L
    K --> L
    L -->|"Passes"| M["Hedge, within the tested cases"]
    L -->|"Fails"| N["Resize, change tool or add cash"]
    N --> C
    B -->|"Exposure shrinks, hedge stays"| O["h above 1: the excess is a bet"]
    O --> L
```

### Side-by-Side Discrimination Table

| Confusable pair | Use or suspect A when | Use or suspect B when | Failure if you mix them up |
| --- | --- | --- | --- |
| **A:** Forward / **B:** Futures | You want a private contract, settled at the end in the plain version | You accept daily cash settlement through margin | You lock the price but miss a margin call |
| **A:** Lock (forward or swap) / **B:** Option or cap | The exposure is fairly certain and you will give up the good side | You want to keep the good side, or the exposure may vanish | A lock with no exposure becomes a bet |
| **A:** Match notional / **B:** Match DV01 | You are protecting interest payments | You are protecting market value | Equal face amounts can leave large rate risk |
| **A:** Interest rate swap / **B:** CDS | The danger is a move in the benchmark rate | The danger is the borrower's credit | A rate hedge leaves credit spread exposure open |
| **A:** CDS collateral call / **B:** CDS payout | Contract value moves past the allowance | A defined credit event happens | You expect a payout when only the spread widened |
| **A:** Basis risk / **B:** Tenor mismatch | The hedge follows a similar but different variable | The hedge has the wrong length or curve point | You fix the wrong part of the hedge |
| **A:** Counterparty risk / **B:** Collateral-cash risk | They owe you and may not pay | You must pay before your benefit arrives | You check their rating and forget your own cash |

### Interleaved Practice Set

> [!question] 1. The shrinking order  
> A bakery expects to buy 10,000 kg of wheat in three months. It buys futures on 10,000 kg at $2.00 per kg and has $3,000 of spare cash.
>
> After one month the futures price is $1.60. Later, a lost customer cuts the need to 6,000 kg. At the end, the futures and market prices are both $1.70.
>
> Assume the bakery meets every margin call, and ignore interest.
>
> 1. Is the spare cash enough after month one?
> 2. What is the final cost per kg actually bought?
> 3. How much of the result comes from the hidden bet?

> [!check]- Answer & Why
>
> 1. **No.** The call is $(2.00-1.60)\times10{,}000=\$4{,}000$, so the bakery is $1,000 short. It must find that money or be closed out.
> 2. The total futures loss is $(2.00-1.70)\times10{,}000=\$3{,}000$. Wheat costs $6{,}000\times1.70=\$10{,}200$. Total cost is $13,200, or **$2.20 per kg**.
> 3. The hedge ratio is $h=10{,}000/6{,}000\approx1.67$. The extra 4,000 kg lost $4{,}000\times0.30=\$1{,}200$.
>
> A 6,000 kg hedge would have locked $2.00 per kg. Its month-one call would have been $2,400, within the spare cash.

> [!question] 2. The "fully hedged" bond  
> A fund holds $10 million of a company's bonds with a DV01 of $4,500. A suitable pay-fixed swap has a DV01 of $900 per $1 million of notional.
>
> 1. What swap notional matches the DV01?
> 2. Benchmark and swap rates then **fall** 20 bp while the company's credit spread **widens** 60 bp. Estimate the combined result. Assume the bond's spread DV01 is also $4,500.
> 3. What kind of contract targets the part the swap missed?

> [!check]- Answer & Why
>
> 1. $4{,}500/900=5$, so the notional is **$5 million**.
> 2. The bond yield changes by $-20+60=+40$ bp, so the bond loses $40\times4{,}500=\$180{,}000$. The pay-fixed swap loses $20\times4{,}500=\$90{,}000$ because rates fell. The **combined loss is about $270,000**.
> 3. **Bought CDS protection** on the company targets its credit risk. It gains value when the CDS spread widens, even without a default. Basis risk remains because the CDS and bond spreads need not move equally.
>
> The DV01 match worked for the move it was built for. It never covered the credit spread. The swap may also require $90,000 of collateral.

> [!question] 3. The loan that might disappear  
> A firm has a $2,000,000 floating-rate loan for one year, with one interest payment at the end. It may repay early. Ignore the loan's credit margin and the time value of money.
>
> - **Swap:** pay 5% fixed and receive floating.
> - **Cap:** strike 5%, premium $15,000.
>
> Compare both when the floating rate is 3% and when it is 8%, first with the loan in place and then with the loan repaid before the year starts. Assume both contracts stay in place.

> [!check]- Answer & Why  
> **Loan in place (total cost)**
>
| Floating rate | Swap | Cap |
| --- | --- | --- |
| 3% | $100,000 | $75,000 |
| 8% | $100,000 | $115,000 |
>
> **Loan repaid (gain or loss on the contract left behind)**
>
| Floating rate | Swap | Cap, after premium |
| --- | --- | --- |
| 3% | −$40,000 | −$15,000 |
| 8% | +$60,000 | +$45,000 |
>
> The swap fixes the cost while the loan exists. Without the loan, it is a two-way bet. The leftover cap is also a position without an exposure, but its further loss is limited to the premium already paid.
>
> Neither is best in every case. The choice depends on how likely early repayment is and how much cost uncertainty the firm can bear.

> [!question] 4. The protection seller's bad week  
> A fund sold CDS protection on $10,000,000. Collateral is $\max(0,V-T)$, where $V$ is the contract's value to the buyer.
>
> At first, $V=\$300{,}000$ and $T=\$500{,}000$. Then spreads widen so that $V=\$900{,}000$, and the seller is downgraded so that $T=\$200{,}000$. The fund has $400,000 of spare cash. It can sell other assets at only 80% of fair value.
>
> 1. What happens to its cash and equity?
> 2. A default then occurs with 40% recovery. What is still owed after the posted collateral?
> 3. Why should the buyer still worry?

> [!check]- Answer & Why
>
> 1. Collateral rises from zero to $900{,}000-200{,}000=\$700{,}000$. The cash gap is $300,000. Raising it requires selling $300{,}000/0.80=\$375{,}000$ of assets at fair value, an extra **$75,000 loss of equity**.
> 2. The payout is $10{,}000{,}000\times(1-0.40)=\$6{,}000{,}000$. After $700,000 of collateral, **$5,300,000** remains.
> 3. That $5.3 million depends on the seller being able to pay. Default risk on the borrower has been exchanged partly for **counterparty risk** on the seller.

### Novel Transfer Challenge

> [!question] The wind farm on a calm day  
> A wind farm expects to produce 10,000 MWh next quarter. It sells all of it forward at $60 per MWh. Its costs and loan payments for the quarter total $450,000, and it has $150,000 of spare cash.
>
| Scenario | Output | Market price |
| --- | --- | --- |
| Windy | 10,000 MWh | $40 |
| Calm | 6,000 MWh | $100 |
>
> Calm weather across the region cuts supply, which raises the price. The contract requires collateral equal to any current loss on the forward, due before electricity revenue arrives.
>
> 1. Test the 10,000 MWh hedge in both scenarios.
> 2. Compare it with hedging 3,000 MWh.
> 3. Does passing these two scenarios make the smaller hedge safe?

> [!check]- Answer & Why  
> Result = electricity sales + forward gain − $450,000.
>
| Forward size | Windy | Calm | Collateral if price is $100 |
| --- | --- | --- | --- |
| 10,000 MWh | +$150,000 | −$250,000 | $400,000 |
| 3,000 MWh | +$10,000 | +$30,000 | $120,000 |
| None | −$50,000 | +$150,000 | $0 |
>
> 1. **The full hedge fails.** In the calm case, $h=10{,}000/6{,}000\approx1.67$. The farm must cover 4,000 MWh it did not produce. The collateral call also exceeds spare cash by $250,000.
> 2. **The smaller hedge passes both.** Low output tends to come with a high price here, so sales revenue already has a partial natural offset. A large forward removes that offset and then adds a bet.
> 3. **No.** With low output (6,000 MWh) *and* a low price ($40), the 3,000 MWh hedge leaves $240{,}000+60{,}000-450{,}000=-\$150{,}000$. That could happen if mild weather cut demand while wind was weak.
>
> **Transfer lesson:** when quantity is uncertain, hedging 100% of the *expected* amount is not automatically the safest choice. Test price and quantity together, then check the cash deadline.

**Chapter line to keep:** *Name the exposure, pick the shape of protection, then ask what is left and whether you can pay for it.*
