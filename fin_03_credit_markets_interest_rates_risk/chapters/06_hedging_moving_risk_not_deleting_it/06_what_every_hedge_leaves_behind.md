## What Every Hedge Leaves Behind

### Advance Organizer

You can now size a hedge: forwards, swaps, options and credit default swaps (CDS) each offset an exposure. A rate-shock failure such as Silicon Valley Bank in 2023 shows what unprotected rate exposure can contribute to. The natural reply is "so hedge it." This unit asks **what is still there after you do.**

**Quick refresher:**

- A **forward or futures contract** locks a price today for a later date, and futures settle gains and losses in cash daily.
- A **swap** can exchange fixed payments for floating ones, and **DV01 matching** sizes it so that a small rate move changes hedge and exposure by equal and opposite amounts.
- A **CDS** is bought protection: you pay a premium, and the seller pays you if a named borrower has a credit event.

> [!question] Entry Prediction  
> Northgate Bank (fictional) owns $100m of 10-year corporate bonds. They lose $75,000 for each 1 bp rise in their yield. It adds a swap that gains $75,000 for each 1 bp rise in the swap market's rate.
>
> What is the worst this hedge allows?  
> **A.** Nothing, because gains and losses cancel.  
> **B.** A small loss, always less than with no hedge.  
> **C.** A loss *bigger* than with no hedge.

> [!check]- Answer & Why  
> **C.** The bonds follow the *corporate bond yield*, while the swap follows the *swap rate*. These are different numbers and can move in opposite directions. Then both positions lose at once. A matched DV01 says how much each side moves per basis point, not that both rates will move together.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: Northgate's bad days

Northgate **pays fixed and receives floating** on the swap, so the swap gains when swap rates rise and loses when they fall. It has $3m of spare cash. All figures are first-order estimates (convexity is ignored).

**The day the hedge was built for.** Both rates rise 100 bp. The bonds lose $7.5m and the swap gains $7.5m. Net: zero.

**Bad day 1: the rates part ways.** In a panic the swap rate *falls* 50 bp while the bond yield *rises* 100 bp, because the credit spread has blown out. The bonds lose $7.5m and the swap loses another $3.75m. Total loss: $11.25m, compared with $7.5m if Northgate had never hedged.

This is **basis risk**: the thing you own and the thing your hedge tracks are similar but not identical, and the gap between them (the *basis*) can change.

**Bad day 2: the cash leaves first.** Both rates fall 100 bp. The bonds gain $7.5m and the swap loses $7.5m, so net value is unchanged. But the swap requires the losing side to hand over cash **collateral** now. The bond gain is only on paper. Northgate needs $7.5m and has $3m.

This is **collateral-cash risk**: the hedge demands cash before the offsetting gain turns into cash.

**Bad day 3: the other side fails.** Both rates rise 100 bp, so the swap owes Northgate $7.5m. The firm on the other side defaults. Under this contract's terms Northgate holds only $2m of collateral, and it recovers 40% of the rest:

$$
\text{Loss} = (\$7.5\text{m} - \$2\text{m}) \times (1 - 0.40) = \$3.3\text{m}
$$

It also has no hedge from that moment on. This is **counterparty risk**: the other side of your contract may not pay what it owes you.

**Bad day 4: the wrong length.** Suppose Northgate had instead used **2-year** swaps, with the same total DV01. The 10-year rate rises 100 bp but the 2-year rate rises only 20 bp. The bonds lose $7.5m, the swaps gain $1.5m, and the net loss is $6.0m.

This is **tenor mismatch**. *Tenor* means how long a contract runs. The mismatch hurts in two ways: the two maturities sit at different points on the yield curve, and the 2-year hedge also **ends** while the bonds have 8 years left.

#### The physical picture

<!-- tapestry-visual:start id=ch06.it06.v1 -->
![A hand squeezes a balloon. The pressed spot, marked price risk, shrinks, while four smaller bulges appear, marked basis, counterparty, cash calls and tenor mismatch.](Attachments/ch06_it06_v1.jpg)
*The hedge presses price risk down; other risks bulge out around it.*
<!-- tapestry-visual:end id=ch06.it06.v1 -->

**How the picture maps:** the hand is the hedge, the dent is the price risk you removed, and each bulge is a risk that remains or arrived with the hedge contract.

**Where it breaks:** a balloon keeps the same air, so squeezing never reduces the total. A good hedge usually *does* reduce total risk, often by a lot. The bulges have no fixed size, and they may stay invisible until a bad day.

#### Representational: the same days in one table

Amounts are in $ millions. Bad day 4 uses the 2-year swap.

| Day | Bonds | Hedge | Net value | Cash to hand over |
| --- | --- | --- | --- | --- |
| Designed-for | −7.5 | +7.5 | 0 | 0 |
| Basis | −7.5 | −3.75 | −11.25 | 3.75 |
| Collateral cash | +7.5 | −7.5 | 0 | 7.5 |
| Counterparty | −7.5 | +4.2 | −3.3 | 0 |
| Tenor | −7.5 | +1.5 | −6.0 | 0 |

Read the last two columns separately. **Value can be fine while cash is not.**

#### Abstract: the invariant

A hedge cancels only what it matches, only for as long as it lasts, only if the other side pays, and only if you survive its cash demands.

$$
\text{Net result} = \text{change in exposure} + \text{change promised by hedge} - \text{counterparty shortfall}
$$

$$
\text{Cash gap} = \text{cash due now} - \text{cash you can raise now}
$$

A positive cash gap is a crisis even when the net result is zero.

| Residual risk | Question to ask | How to build the bad scenario |
| --- | --- | --- |
| Basis | Same underlying thing? | Move the two rates or prices differently |
| Tenor mismatch | Same length and curve point? | Twist the curve, or let the hedge end early |
| Counterparty | Will they pay? | Make the hedge valuable, then weaken the payer |
| Collateral cash | Can I pay while waiting? | Move against the hedge and count today's cash |

### Worked Example: a floating-rate borrower

A company borrows $50m for 5 years at its **bank's base rate + 2%**. It signs a **3-year** swap: pay 4% fixed, receive a published **market benchmark rate**.

**Step 1. Find what the hedge does when terms match.** If the base rate and the benchmark are equal, the floating parts cancel. The cost is 4% + 2% = 6%, or $3.0m a year. *Why start here:* you need the intended result to measure each failure against.

**Step 2. Basis: separate the two rates.** The base rate is 6.5% and the benchmark is 5.0%. The loan costs 8.5%. The swap returns 5.0% − 4% = 1%. Net cost is 7.5%, or $3.75m. *Why:* only the benchmark is hedged, so the 1.5-point gap lands on the company.

**Step 3. Tenor: go past the hedge's end.** In year 4 the base rate is 7%. The loan costs 9%, or $4.5m, with no swap payment to offset it. *Why:* the debt lasts 5 years and the protection lasts 3.

**Step 4. Collateral cash: move against the hedge.** After year 1, the market's fixed rate for the remaining 2 years drops to 2%. The company is stuck paying 2 points above market, which is $1.0m a year:

$$
\text{Swap loss} \approx \frac{\$1.0\text{m}}{1.02} + \frac{\$1.0\text{m}}{1.02^2} \approx \$1.94\text{m}
$$

If the contract requires full collateral, $1.94m is due **now**. The cheaper loan interest arrives over two years. *Why:* the loss is a present value, collected today.

**Step 5. Counterparty: make the hedge valuable.** Instead, the market fixed rate rises to 6%. The swap is then worth about $1.83m to the company. If the other side fails with no collateral posted and 40\% recovery, the loss is $0.60 \times \$1.83\text{m} \approx \$1.10\text{m}$. *Why:* only someone who owes you money can cause this loss.

### Faded Example: protection with gaps

A lender holds $20m of **7-year** bonds issued by Cobalt Services. It buys **3-year** CDS protection from a dealer on Cobalt's **parent company**, which does not guarantee the bonds. Recovery on either company's debt is 40%. Ignore premiums.

**Step 1 (done for you): basis.** Cobalt Services defaults and the parent does not. The bonds lose $20m × 60\% = $12m. The CDS pays nothing, because its named borrower did not default.

> [!question] Step 2: tenor  
> Both companies default in year 5. What does the lender lose, and why?

> [!check]- Answer & Why  
> **$12m.** The CDS ended after year 3, so it pays nothing. The protection was correct about *whom* but too short about *when*.

> [!question] Step 3: counterparty  
> Both companies default in year 2, and the dealer fails that same week. The lender holds $3m of collateral from the dealer and recovers 20% of the rest of its claim. What is the net loss?

> [!check]- Answer & Why  
> The CDS owes $12m. After the $3m collateral, $9m is unpaid, and 20\% of that is $1.8m. The lender receives $4.8m, so its net loss is **$12m − $4.8m = $7.2m**. The dealer's failure matters most exactly when the CDS is owed a large payout.

> [!question] Step 4: collateral cash  
> The parent's credit spread narrows sharply, and the contract requires collateral on losses. Who may have to post, and why can that hurt even if the Cobalt Services bonds rise?

> [!check]- Answer & Why  
> **The lender, as protection buyer.** Its contract locks in a premium that is now expensive compared with the market, so the contract has lost value. A rise in the bonds is a paper gain, while the collateral is cash due now.

### First-Principles Mechanism & Misconceptions

#### Why residual risk exists

A hedge is a **second contract with its own terms**: what it tracks, how long it runs, who must pay, and when cash moves. Every difference between those terms and your needs is a gap.

Closing one gap can widen another:

- **Demanding more collateral** from each other reduces counterparty risk but raises the cash you may need on a bad day.
- **A custom contract** can match your asset and dates closely, but leaves you relying on whoever writes it.
- **A standard exchange-traded contract** reduces counterparty risk through a central body that stands between traders, but may not match your asset or dates, and it calls margin daily.

**Boundary conditions.** If the hedge tracks exactly your rate on exactly your dates, basis risk and tenor mismatch can be near zero. If you **buy** an option, such as a rate cap, and pay the premium up front, you normally face no margin calls on it. You still face the risk that its seller fails.

#### The risks can arrive together

One common shock can trigger several gaps. Here is Northgate's panic, assuming it has $10m of equity:

```mermaid
flowchart TD
    S["Panic"] --> A["Swap rate falls"]
    S --> B["Credit spread widens more"]
    S --> C["Swap counterparty may weaken"]
    A --> D["Swap loses 3.75m"]
    B --> E["Bond yield rises: bonds lose 7.5m"]
    D --> F["Cash call 3.75m against 3m held"]
    D --> G["Total loss 11.25m exceeds 10m equity"]
    E --> G
    F --> H["Forced sale or emergency borrowing"]
    H --> I["Further losses if prices or terms are poor"]
```

Running short of cash and being insolvent (assets worth less than liabilities) are different measurements, but in a panic they are hard to keep apart. A cash shortage can force sales at depressed prices, which destroys equity. Doubts about equity can make lenders refuse to lend cash.

**A high rating does not remove this.** AIG held a AAA rating until 2005 and needed a government rescue in 2008 after heavy collateral demands on protection it had sold. Several bond insurers rated AAA lost that rating in 2008. A rating is an opinion about default likelihood, and it can be cut during the very event you hedged against.

#### Misconception: "We are fully hedged, so we have no risk"

> [!question] Predict, then test  
> Northgate's treasurer says: "Our DV01 is matched one for one. There is nothing left to monitor." Name one day that proves this wrong on **value** and one that proves it wrong on **cash**.

> [!check]- Answer & Why  
> **Refute.** On value: the panic day, with an $11.25m loss, worse than not hedging. On cash: the day all rates fall 100 bp, when net value is unchanged but $7.5m is due and only $3m is available.
>
> **Repair.** "Fully hedged" means one sensitivity has been offset under an assumed move. The accurate statement is: "We are protected if these two rates move together, for this period, while the other side pays and we can fund the calls."

### Contrasting Cases

| Case | What happened | What broke |
| --- | --- | --- |
| **Metallgesellschaft, 1993.** A US subsidiary promised fixed-price oil for up to 10 years and hedged with short-term contracts it kept renewing. | Oil prices fell. The hedges demanded cash now, while gains on customer contracts lay years ahead. The parent closed positions, with losses of about $1.3 billion. | Tenor mismatch and collateral cash |
| **Lehman Brothers, 2008.** Many firms had swaps with Lehman. | Lehman failed. Those firms had to replace hedges, and those still owed money became claimants in bankruptcy. | Counterparty |
| **Northgate's panic day** | Safe rates fell while corporate yields rose. | Basis (then cash) |
| **Non-example: an unused cap.** A borrower pays for a rate cap, and rates fall. | The cap expires worthless, and the borrower enjoys cheaper interest. | **Nothing.** The premium was the known price of protection. |

Economists still disagree about whether Metallgesellschaft's strategy was sound and whether closing it made things worse. The cash strain itself is the lesson to keep.

A loss **on the hedge leg** is not evidence of failure. Judge the exposure and hedge together, then check cash.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, name the four residual risks and explain why each exists.

> [!check]- Answer & Why
>
> - **Basis:** the hedge tracks something different from what you hold.
> - **Tenor mismatch:** the hedge has a different length or curve point.
> - **Counterparty:** the payment is a promise from someone who can default.
> - **Collateral cash:** hedge losses can require cash before offsetting gains arrive.
>
> Each comes from a difference between the hedge contract's terms and your needs.

> [!question] 2. Discrimination  
> Classify each, including any that is **not** a hedge failure.
>
> - **P.** Your loan's rate rises 2 points and your swap's floating rate rises 1 point.
> - **Q.** A swap loses $6m, your bonds gain $6m, and you hold $1m of cash. Collateral is due.
> - **R.** Your hedge ends in year 3 and your obligation runs to year 12.
> - **S.** You paid for a cap, and rates never reached it.
> - **T.** A bank owes you $5m on a forward and then defaults.

> [!check]- Answer & Why
>
> - **P: basis.** The two rates moved by different amounts.
> - **Q: collateral cash.** Value offsets, but cash does not.
> - **R: tenor mismatch.** Nine years are left unprotected.
> - **S: not a failure.** The protection was available and not needed.
> - **T: counterparty.** The gain existed only as a promise.

> [!question] 3. Novel transfer  
> A firm will issue $40m of 10-year bonds in **6 months** and fears higher borrowing costs. The present-value cost of a 1 bp rise is $32,000. It sells **3-month** futures on **5-year government bonds**, matched at $32,000 per bp. These gain when 5-year government yields rise, and are margined daily.
>
> (a) Build a loss or cash scenario for each residual risk.  
> (b) Before issue, the 5-year government yield falls 60 bp, the 10-year government yield falls 20 bp, and the firm's spread widens 50 bp. Compute the hedged result, the unhedged result and the cash needed.

> [!check]- Answer & Why  
> **(a)**
>
> - **Basis:** government yields fall while the firm's spread widens, so the futures lose as borrowing gets dearer.
> - **Tenor:** the 10-year yield rises while the 5-year stays flat, so the hedge gains nothing. Also, the futures end at month 3. Unless renewed, a jump in month 5 is unhedged.
> - **Counterparty:** small for exchange-traded futures but not zero, since a broker or the central body could fail while owing money.
> - **Collateral cash:** government yields fall, and margin is due daily while any cheaper borrowing cost is felt only over the bonds' 10 years.
>
> **(b)** The firm's borrowing yield changes by −20 + 50 = **+30 bp**, costing $30 \times \$32{,}000 = \$0.96\text{m}$. The futures lose $60 \times \$32{,}000 = \$1.92\text{m}$.
>
> - Hedged: **−$2.88m**
> - Unhedged: **−$0.96m**
> - Cash needed for margin: **$1.92m**

> [!question] 4. Spiral link: buckets and cash  
> Return to Northgate with 2-year swaps and total DV01 matched. The 2-year rate **falls** 30 bp and the 10-year rate **rises** 30 bp. What happens to value and cash? Connect this to *Twists and Buckets* and *The Hedge That Ran Out of Cash*.

> [!check]- Answer & Why  
> The bonds lose $30 \times \$75{,}000 = \$2.25\text{m}$. The swaps also lose $2.25m, for a total of **−$4.5m**, and up to $2.25m of collateral is due.
>
> **Buckets:** total DV01 nets to zero, but the 10-year bucket and the 2-year bucket each remain exposed, so a twist can hit both. **Cash:** the swap leg can demand money on the same day that the portfolio is losing value.

### Retention Anchors

**Primitives**

- **Basis risk:** *similar* is not *identical*.
- **Tenor mismatch:** wrong length or wrong curve point.
- **Counterparty risk:** a hedge gain is a promise.
- **Collateral-cash risk:** pay now, benefit later.

**Causal edges**

- Rates diverge → both legs can lose.
- Hedge ends or curve twists → exposure reappears.
- Common shock → counterparty weakens when payment matters most.
- Hedge loses → collateral due → cash gap → forced action → possible lasting loss.

**Refuted**

- "Matched DV01 means no risk." It offsets one assumed move.
- "Net value unchanged means safe." Check cash separately.
- "A AAA counterparty cannot be the problem." Ratings can be cut in a crisis.

**The four questions:** *Same thing? Same time? Will they pay? Can I pay?*
