## Credit Default Swaps: Insurance Against Default

### Advance Organizer

**Two failures, two different dangers**

- **Silicon Valley Bank, March 2023.** Interest rates had risen, so its long-term government and government-backed bonds had lost market value. Depositors rushed to withdraw, and the bank failed. Those bonds had not defaulted, so insurance against default would not have covered that loss.
- **AIG, September 2008.** A unit of this insurance group had promised to cover losses on large amounts of mortgage-linked debt, much of it rated AAA. As values fell and AIG's own rating was cut, its contracts required it to hand over cash it could not readily raise. The Federal Reserve stepped in with a loan of up to $85 billion.

AIG had sold **credit default swaps** (CDS). A CDS is a contract in which one side pays a regular fee, and the other pays compensation if a named borrower defaults.

**Where you are:** Chapter 6 is about moving risk rather than deleting it. A CDS moves default risk from one balance sheet to another.

**What you need from earlier units**

- **Default arithmetic (ch05.it01):** loss given default is the share not recovered, so it equals $1 - \text{recovery rate}$.
- **Ratings (ch05.it04):** letter grades rank credit quality, but they do not tell you how far market values can fall before any default.
- **Options (ch06.it04):** you can pay a premium for protection that pays only in bad outcomes, and a CDS shares that basic shape.

> [!question] Entry Prediction  
> A seller has promised to cover default on $100 million of a company's debt for a fee of $1 million a year. No payment has been missed, but the market now sees the company as much riskier, and the seller's own rating has been cut.
>
> Does the seller owe (A) nothing, (B) the full default compensation, or (C) something in between? Commit to one, with a reason.

> [!check]- Answer & Why  
> **Usually C, if the contract requires collateral.** Collateral here means cash or safe assets handed to the buyer as security. No default has happened, so no compensation is due yet. But the promise has become more valuable to the buyer and the seller looks less able to keep it. A contract can require security for both reasons.

### Concrete-to-Abstract Model

#### The concrete case

Harbor Pension owns $100 million of five-year bonds issued by Northfield Freight. It worries that Northfield might default, so it signs a CDS with Atlas Insurance.

| Role | Who | What they do |
| --- | --- | --- |
| **Protection buyer** | Harbor | Pays the fee and receives compensation after a credit event |
| **Protection seller** | Atlas | Collects the fee and pays compensation after a credit event |
| Named borrower | Northfield | Its debt is what the contract refers to; it is not a party to the CDS |

A **credit event** is a trigger defined in the contract, typically bankruptcy or failure to pay, and in some contracts a forced change to the debt's terms. A wider spread or a rating downgrade of the borrower is ordinarily **not** a credit event.

#### The structure

```mermaid
flowchart TD
    Q{"Has the named borrower had a credit event?"}
    Q -->|No| F["Buyer keeps paying the fee"]
    Q -->|Yes| P["Fee stops. Seller pays the compensation, less collateral already held"]
    F --> V{"Is the contract's value to the buyer above the seller's allowance?"}
    W["Borrower's spread widens"] -->|raises the value| V
    D["Seller is downgraded"] -->|can shrink the allowance| V
    V -->|Yes| C["Seller posts collateral"]
    V -->|No| N["No collateral needed"]
```

#### The rules

Let $N$ be the protected amount, $R$ the recovery rate and $s$ the yearly spread written in the contract.

**Yearly fee**

$$
\text{Fee} = s \times N
$$

**Credit-event payout:** what the seller owes once default is triggered. In practice $R$ is usually set by a market auction of the defaulted debt.

$$
\text{Payout} = N \times (1 - R)
$$

**Contract value to the buyer before default.** If new protection now costs more than the buyer locked in, the old contract is worth money. Using spread duration $D_s$ as a first-order estimate:

$$
V \approx (s_{\text{now}} - s) \times D_s \times N
$$

**Collateral posting trigger:** a contract condition that forces security to be handed over before any default. In our teaching contract, the seller has an **allowance** $T$, the value it may owe without posting anything. A lower seller rating means a smaller allowance.

$$
\text{Collateral required} = \max(0,\; V - T)
$$

This reads: take $V - T$, but never less than zero.

**The invariant:** collateral is an advance security deposit against the seller's obligation, not an extra fee. At default, collateral already held counts toward the payout.

### Worked → Faded Practice + Misconception Repair

#### Worked example A: who pays what

Terms: $N$ = $100m, $s$ = 100 basis points (1\%), $R$ = 40\%. The fee is therefore $1m a year. For simplicity, fees are paid once a year.

1. **If there is no default in five years,** Harbor pays $5m and receives no payout. Atlas earns $5m.
2. **If Northfield defaults at the end of year 3,** the payout is $100 \times (1 - 0.40) = 60$, or $60m.
3. **Harbor's position:** it recovers $40m on the bonds and $60m from Atlas, having paid $3m in fees.
4. **Atlas's position:** $3 - 60 = -57$, a $57m loss.

**Why this matters:** without the CDS, Harbor would have lost $60m of principal. With it, Harbor loses $3m and Atlas loses $57m. Together that is still $60m. The loss moved; it did not disappear.

#### Worked example B: cash due before default

In year 1, Northfield's spread jumps from 100 to 500 basis points. There is no credit event. Take $D_s = 4$.

**Step 1: value the promise.**

$$
V \approx (0.05 - 0.01) \times 4 \times 100 = 16
$$

Harbor's contract is now worth about $16m, because it pays 1% for protection that would now cost 5%. (For a move this large, the estimate is rough.)

**Step 2: apply the trigger at each seller rating.**

| Atlas's rating | Allowance | Total collateral | New cash call |
| --- | --- | --- | --- |
| AA | $10m | $6m | $6m |
| Cut to A | $4m | $12m | $6m more |
| Cut to BBB | $0 | $16m | $4m more |

**Why:** the downgrades raise the cash demand even though nothing further has happened to Northfield.

#### Worked example C: a cash need damages equity

Atlas starts with $8m cash and $112m of other assets, $100m of liabilities, and therefore $20m of equity.

1. **Mark the contract to market.** Atlas now has a $16m obligation, so equity is $120 - 100 - 16 = 4$. It is still solvent.
2. **Post $16m.** It has only $8m cash, so it needs $8m more.
3. **Sell assets quickly.** Suppose price impact means each $1 of book value sells for $0.80. Raising $8m requires giving up $10m of assets, a $2m loss.
4. **Recompute equity:** $4 - 2 = 2$.

Posting collateral is not itself a loss, since Atlas still owns it. The losses come from the higher value of its promise and from selling at reduced prices.

If Northfield now defaults with 40% recovery, Atlas owes $60m, of which $16m is already posted. It must find **$44m more**. Its obligation also rises from $16m to $60m, leaving equity at $2 - 44 = -42$. Atlas is insolvent.

#### Faded practice

> [!question] Complete the calculation  
> Beacon sells protection on $N$ = $50m at 200 basis points with $D_s = 3.5$. The borrower's spread rises to 600 basis points. Beacon's allowance is $3m at rating A and $0 at BBB.
>
> **Given:** the yearly fee is $0.02 \times 50 = 1$, or $1m.
>
> 1. What collateral is required while Beacon is rated A?
> 2. What additional call follows a cut to BBB?
> 3. The borrower then defaults, after two fees have been paid, with 30% recovery. How much more cash must Beacon deliver?
> 4. What is Beacon's net gain or loss on the contract?

> [!check]- Answer & Why
>
> 1. $V \approx (0.06 - 0.02) \times 3.5 \times 50 = 7$. Collateral is $7 - 3 = 4$, or **$4m**.
> 2. The allowance falls to zero, so total collateral is $7m. The additional call is **$3m**.
> 3. The payout is $50 \times 0.70 = 35$. With $7m already held, Beacon delivers **$28m** more.
> 4. $2 - 35 = -33$, a **$33m loss**. Collateral is not subtracted a second time because it is part of the $35m paid.

#### Misconception repair: "Payouts are rare, so selling protection is safe income"

Use frequencies (ch00.it07). Atlas writes 100 contracts like Northfield's, each on a different borrower. Assume any defaults happen at the end of year 5, so all fees are collected: **$500m**. Each default costs $60m.

On average, 5 borrowers in 100 default. But suppose a common shock produces two kinds of world:

| World | Chance | Defaults | Seller's result |
| --- | --- | --- | --- |
| Calm | 90% | 3 | $500 - 180 = +320$ |
| Crisis | 10% | 23 | $500 - 1380 = -880$ |
| **Weighted average** | 100% | 5 | $0.9(320) + 0.1(-880) = +200$ |

All results are in millions. The average is positive, yet one world in ten brings an $880m loss. The fee pays for expected loss plus risk and liquidity premiums (ch05.it02). It is payment for bearing this outcome, not proof that the outcome cannot happen. A seller also needs cash for collateral **before** the final default count is known.

Three related traps:

- **"The debt is AAA, so the tail is safe."** A top tranche can rarely default and still take heavy losses when many loans fail together. Its market value can also fall long before that, triggering calls, as AIG found.
- **"The buyer is hedged, so its risk is gone."** Harbor still pays fees and still bears interest-rate risk. If risk-free rates rise 2 percentage points and its bonds have modified duration 4.5, they lose about 9%, or $9m. The CDS pays nothing for that rate move.
- **"Running short of cash is separate from insolvency."** Example C shows the link: a collateral call forced a sale, and the sale reduced equity. In a panic, many forced sellers can push prices lower and spread losses to other holders.

**Scope note:** the allowance table is a simplified contract. Actual collateral terms vary. Since 2008, many CDS have been subject to central processing or stricter margin rules, often with daily calls based on value. Rating triggers are not universal.

### Exit Check (Production & Transfer)

> [!question] Explain and apply  
> Cobalt has sold protection on 10 borrowers, $20m each, at 150 basis points. It has $12m cash, $113m of other assets, $100m of liabilities and $25m of equity.
>
> A common shock moves every spread to 450 basis points, with $D_s = 4$. Cobalt is downgraded, and its total allowance drops to zero. Selling assets quickly raises $0.75 per $1 of book value. **No borrower defaults.**
>
> 1. How much collateral is required, and how large is the cash shortfall?
> 2. Is Cobalt solvent before and after selling assets?
> 3. Explain the causal chain, including how it could spread beyond Cobalt.
> 4. A bank insures its government bonds with CDS, then rates rise sharply without any default. What protection does it get against that price fall?

> [!check]- Answer & Why
>
> 1. $V \approx (0.045 - 0.015) \times 4 \times 200 = 24$. Cobalt must post **$24m** and is short $24 - 12 = 12$, or **$12m**.
> 2. Before the sale, equity is $25 - 24 = 1$, so it is barely solvent. Raising $12m requires giving up $12 / 0.75 = 16$ of assets, a $4m loss. Equity becomes **−$3m**, so it is insolvent.
> 3. Wider spreads raise the value of Cobalt's promises. The smaller allowance turns that value into a large cash call. The shortfall forces sales, and the reduced sale price wipes out the remaining equity. If other firms hold similar assets, lower prices reduce their equity too and may force further sales.
> 4. **Essentially none.** The CDS responds to default risk, while this loss comes from the interest-rate shock. It would gain value only if the market also saw the government's default risk as higher, and it pays out only after a credit event.

### Retention Anchors

**Core primitives**

- The **protection buyer** pays the fee; the **protection seller** takes the default loss on the protected amount.
- **Payout** $= N \times (1 - R)$.
- **Collateral** in the teaching contract $= \max(0, V - T)$.

**Causal edges**

- Borrower's spread widens → contract value $V$ rises → collateral call can grow.
- Seller is downgraded → allowance $T$ can shrink → more collateral is due.
- Cash shortfall → forced sale at a reduced price → equity falls → possible insolvency.

**Boundary conditions**

- A spread move can create a collateral call without creating a payout.
- Collateral already posted counts toward the payout.
- A CDS covers the defined credit event, not every way a bond can lose value.
- A rare payout can still be a very large one that arrives alongside many others.
