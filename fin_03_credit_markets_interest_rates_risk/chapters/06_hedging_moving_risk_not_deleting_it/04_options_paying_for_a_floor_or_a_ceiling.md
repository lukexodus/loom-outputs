## Options: Paying for a Floor or a Ceiling

### Advance Organizer

In 2022, interest rates rose sharply. Silicon Valley Bank held a large stock of US government and government-agency bonds, which carried very little default risk. Their market value still fell. By the end of 2022, the unrealized loss on the bonds it held to maturity was about $15 billion, close to the size of its entire equity. A bank run followed in March 2023.

A strong rating speaks to **default**. It puts no limit on how far the **price** can fall when rates move. Nor does a top rating rule out a bad tail outcome: many AAA-rated mortgage securities lost heavily in 2007–2009.

Locking a price has its own danger. In 1993 the German firm Metallgesellschaft lost over $1 billion on an oil hedging programme. Prices moved against its futures, and margin calls demanded cash long before the offsetting gains could arrive.

**Refresher:** a forward or future locks a price, so you are *obliged* to trade at it whether the market later moves for you or against you.

This unit answers a different question: **can you pay to cut off the bad side and keep the good side?**

Your map so far:

1. Find the natural exposure (what moves, and which direction hurts).
2. Choose a hedge shape: a lock (previous units) or a one-sided limit (this unit).
3. Ask what risk is still left.

> [!question] Entry Prediction  
> A bank owns a bond worth $100 today. It pays $2 now for the right, but not the duty, to sell that bond for $96 in one year.
>
> 1. If the bond is worth $84 in a year, what does the bank end up with, after the $2?
> 2. If the bond is worth $108, what does it end up with? Was the $2 wasted?
>
> Write down your answers before reading on.

> [!check]- Answer & Why
>
> 1. **$94.** The bank uses its right, sells at $96, and has already paid $2.
> 2. **$106.** It ignores the right, since selling at $96 would be foolish, and keeps a $108 bond minus the $2.
>
> The $2 was not wasted. It bought the guarantee of at least $94 during a year when nobody knew which price would arrive.

---

### Intuition to Formalism (Concreteness Fading)

#### The words, attached to the bank's deal

| Term | Plain meaning | In the bank's deal |
| --- | --- | --- |
| **Option** | A right without an obligation: you *may* trade, you don't *have to* | May sell the bond |
| **Strike** | The agreed price or rate in the option | $96 |
| **Expiry** | The date the right is decided and then ends | One year from now |
| **Premium** | The price paid for the option, not refunded | $2 |
| **Payoff at expiry** | What the right is worth on that date, *before* subtracting the premium | $12 if the bond is at $84 |
| **Put** | A right to **sell** at the strike | This deal |
| **Call** | A right to **buy** at the strike | The mirror image |

"Premium" here means the price of an option. It is not the "risk premium" in a yield, or a bond priced at a premium to par.

Three simplifications apply throughout. Premiums are made-up numbers (this unit does not price options). Interest on the premium is ignored. The right can be used only on the expiry date.

#### Worked Example 1: a put puts a floor under a bond

**Step 1. Map the exposure.** The bank owns the bond, so a falling price hurts. A rising price helps.

**Step 2. Ask what must be kept.** The bank wants to keep the gain if rates fall and the price rises. A forward sale would give that up.

**Step 3. Choose the right.** The fear is a low selling price, so the bank buys a right to *sell*: a put with strike $96.

**Step 4. Build the table, one possible price at a time.** The bank uses the put only when $96 beats the market price. Assume a forward sale was also available at $100, for comparison.

| Bond price at expiry | Put payoff | Bond + payoff − $2 premium | Forward sale instead |
| --- | --- | --- | --- |
| $84 | $12 | **$94** | $100 |
| $90 | $6 | **$94** | $100 |
| $96 | $0 | **$94** | $100 |
| $102 | $0 | **$100** | $100 |
| $108 | $0 | **$106** | $100 |

**Step 5. Read the shape.** Below $96, each dollar the bond loses is replaced by a dollar of payoff, so the total stops falling at $94. Above $96, the put is worth nothing and the total rises with the bond.

The forward does better in bad years, and the put does better once the price ends above $102.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 330" role="img" aria-label="Bond outcomes at expiry under three hedging choices (svg_diagram)" width="100%" font-family="sans-serif" font-size="13">  
<title>Bond outcomes at expiry: unhedged, forward, put (svg_diagram)</title>  
<path d="M60 30 V270 H420" fill="none" stroke="currentColor" stroke-width="1.5" />  
<line x1="60" y1="270" x2="420" y2="30" stroke="`#888888`" stroke-width="2" stroke-dasharray="8 5" />  
<line x1="60" y1="110" x2="420" y2="110" stroke="`#d97706`" stroke-width="2.5" stroke-dasharray="2 4" />  
<polyline points="60,170 240,170 420,50" fill="none" stroke="`#2563eb`" stroke-width="4" />  
<line x1="240" y1="170" x2="240" y2="270" stroke="currentColor" stroke-width="1" stroke-dasharray="3 3" />  
<circle cx="240" cy="170" r="5" fill="`#2563eb`" />  
<circle cx="330" cy="110" r="4" fill="currentColor" />  
<g fill="currentColor">  
<text x="48" y="174" text-anchor="end">94</text>  
<text x="48" y="114" text-anchor="end">100</text>  
<text x="48" y="274" text-anchor="end">84</text>  
<text x="60" y="290" text-anchor="middle">84</text>  
<text x="240" y="290" text-anchor="middle">96 (strike)</text>  
<text x="330" y="290" text-anchor="middle">102</text>  
<text x="420" y="290" text-anchor="middle">108</text>  
<text x="240" y="315" text-anchor="middle">Bond price at expiry, in dollars</text>  
<text x="60" y="18">What you end with, in dollars</text>  
<text x="80" y="160">floor at 94</text>  
<text x="470" y="84">Bond + put</text>  
<text x="470" y="114">Forward sale</text>  
<text x="470" y="144">Unhedged</text>  
</g>  
<line x1="435" y1="80" x2="462" y2="80" stroke="`#2563eb`" stroke-width="4" />  
<line x1="435" y1="110" x2="462" y2="110" stroke="`#d97706`" stroke-width="2.5" stroke-dasharray="2 4" />  
<line x1="435" y1="140" x2="462" y2="140" stroke="`#888888`" stroke-width="2" stroke-dasharray="8 5" />  
</svg>

The solid line **bends at the strike**. That bend is the visual signature of an option.

#### Worked Example 2: a cap puts a ceiling over a borrowing cost

From early 2022 to mid-2023, the US policy rate rose from near 0% to above 5%, and short-term rates moved above long-term rates (an inverted curve). Borrowers on floating rates saw their interest bills jump.

A firm owes one year of floating interest on $10,000,000. It buys a **cap**: a right that pays when the floating rate ends above a strike rate. Its strike is 5\% and its premium $60,000. The $10,000,000 used to calculate the payment is called the **notional** amount.

**Why this shape?** The firm *pays* the rate, so a rise hurts and a fall helps. It wants the rise cut off and the fall kept.

| Rate at expiry | Loan interest | Cap pays the firm | Interest − payoff + premium | Swapped to 4% fixed instead |
| --- | --- | --- | --- | --- |
| 3% | $300,000 | $0 | **$360,000** | $400,000 |
| 5% | $500,000 | $0 | **$560,000** | $400,000 |
| 7% | $700,000 | $200,000 | **$560,000** | $400,000 |
| 10% | $1,000,000 | $500,000 | **$560,000** | $400,000 |

The cost can never exceed $560,000, which is 5.6% of the notional. A real multi-year loan would use a series of these, one for each interest date.

A **floor** is the reverse: it pays when the rate ends *below* the strike. It suits a lender who receives a floating rate and fears rate cuts.

#### The abstract rule

Let $S$ be the price at expiry, $K$ the strike price, $r$ the rate at expiry, $K_r$ the strike rate, and $N$ the notional (for one year of interest). The expression $\max(a,0)$ means "take $a$ if it is positive, otherwise take zero".

$$
\text{Call}=\max(S-K,\;0)\qquad\text{Put}=\max(K-S,\;0)
$$

$$
\text{Cap}=N\times\max(r-K_r,\;0)\qquad\text{Floor}=N\times\max(K_r-r,\;0)
$$

**Invariant:** for the holder, *net result of the option = payoff at expiry − premium*. A cap works like a call on a rate, and a floor works like a put on a rate.

> [!question] Faded Example: the call  
> An insurer will buy a bond in six months and fears its price will rise first. It buys a call with strike $104 for a premium of $1.50. Complete the last two rows.
>
| Price at expiry | Call payoff | Total cost = price − payoff + premium |
| --- | --- | --- |
| $92 | $0 | $93.50 |
| $104 | ? | ? |
| $112 | ? | ? |

> [!check]- Answer & Why
>
| Price at expiry | Call payoff | Total cost |
| --- | --- | --- |
| $104 | $0 | $105.50 |
| $112 | $8 | $105.50 |
>
> At $104, buying through the call is no better than buying in the market, so the payoff is zero. Above $104, each extra dollar of price is matched by a dollar of payoff. The ceiling is strike plus premium: $104 + $1.50.

---

### First-Principles Mechanism & Misconceptions

#### Why the line bends, and why it costs money

A forward binds you in every outcome, so your gains and losses on it form a straight line. An option holder uses the right only when it helps. Every harmful use is dropped, which leaves zero on one side and a payoff on the other.

The seller has the opposite position. The seller receives the premium and **must** pay whenever the holder's payoff is positive.

$$
\text{seller's result} = \text{premium} - \text{payoff}
$$

The bad outcomes have not vanished. They have **moved** to the seller, and the premium is what the holder pays to move them.

There is also a cash difference. In the usual pay-upfront form, a bought option costs the premium once and brings no later margin calls. A futures hedge can demand cash repeatedly on the way to expiry.

#### Collars: selling one side to pay for the other

A **collar** combines a bought option with a sold one. The floating-rate borrower keeps the 5% cap (pays $60,000) and **sells** a 3\% floor (receives $40,000). The net premium is $20,000.

**Worked row, rate ends at 8%:** interest is $800,000, the cap pays the firm $300,000, and the floor pays nothing. Cost = 800,000 − 300,000 + 20,000 = **$520,000**.

> [!question] Faded Example: the collar  
> Find the firm's total cost if the rate ends at (a) 2% and (b) 4%. Then state the range its cost can fall in.

> [!check]- Answer & Why
>
> - **(a) 2%:** interest $200,000, plus $100,000 owed on the sold floor, plus $20,000 net premium = **$320,000**.
> - **(b) 4%:** neither option pays, so $400,000 + $20,000 = **$420,000**.
> - **Range:** $320,000 to $520,000.
>
> The cheaper hedge is paid for partly in cash and partly by giving up the benefit of rates below 3%. The sold floor is an obligation, so it can require margin cash, much as a future can.

#### Where the protection stops

A hedge does not remove all risk. After the bank buys its put:

| What remains | Why |
| --- | --- |
| The drop from $100 to $94 | The strike sits below today's value, and the premium is spent |
| Losses before expiry | The $94 floor applies on the expiry date. The bond's market value can be lower in between, and the put's own interim value is not calculated here |
| Any uncovered amount | A put on $60 million of a $100 million holding leaves $40 million exposed |
| Other exposures | A rate cap does not promise that a loan will be renewed, or at what credit spread |

#### Misconception: "An unused option was wasted money"

> [!question] Predict  
> The firm's cap expires unused because the rate ended at 3%. The finance director says, "We threw away $60,000. Don't renew it." Is that sound reasoning?

> [!check]- Answer & Why  
> **No.**
>
> **Refute.** When the firm paid, the rate could have ended at 3% or at 10%. The cap covered both. By the director's test, the premium is "well spent" only when rates spike, which is the year the firm pays the most ($560,000 instead of $360,000). An unused cap means the feared event did not happen.
>
> **Repair.** The premium buys a **shape across all possible outcomes**, not a bet on one of them. Judge it with what was knowable at purchase: could the firm bear the uncapped bad outcome, and was the price of removing it acceptable?
>
> **Limits.** The premium is still a real cost, and a particular option can be overpriced. "Unused" alone proves neither.

It resembles fire insurance: a year without a fire does not make the policy pointless. The comparison breaks in one place. An option pays according to a market price or rate, whether or not you own anything or suffered a loss.

---

### Contrasting Cases

Start from the fear, then pick the shape.

```mermaid
flowchart TD
    A["Map the exposure: what moves and which way hurts?"] --> B{"Must you keep the good side?"}
    B -->|"No"| C["Lock it: forward, future or swap"]
    B -->|"Yes"| D{"What hurts?"}
    D -->|"Price falls"| E["Buy a put"]
    D -->|"Price rises"| F["Buy a call"]
    D -->|"Rate rises"| G["Buy a cap"]
    D -->|"Rate falls"| H["Buy a floor"]
    E --> I{"Give up some good side to cut the premium?"}
    F --> I
    G --> I
    H --> I
    I -->|"Yes"| J["Also sell the opposite option: a collar"]
    I -->|"No"| K["Keep the bought option alone"]
```

| Case | Stated fear | Shape | Upfront premium | Good side |
| --- | --- | --- | --- | --- |
| Bank holding bonds | Price falls | Put | Yes | Kept |
| Insurer about to buy bonds | Price rises | Call | Yes | Kept |
| Floating-rate borrower | Rate rises | Cap | Yes | Kept |
| Floating-rate lender | Rate falls | Floor | Yes | Kept |
| Borrower on a tight budget | Rate rises | Collar | Smaller, sometimes zero | Partly given up |
| **Non-example:** forward sale | Price falls | Obligation, **not an option** | None for a standard forward | Given up |

**Watch the word "floor".** The bank's put creates a floor under its bond *price*. The bank's fear, in rate terms, is that rates *rise*. An interest-rate floor pays when rates *fall*, so it would be the wrong product. Always ask: a floor on **what**?

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why a bought put gives a bent outcome line while a forward sale gives a flat one.

> [!check]- Answer & Why  
> A forward obliges you to sell at the agreed price in every outcome, so your total is the same whatever the market does. A put lets you choose: sell at the strike when the market is below it, otherwise keep the market price. That choice creates the bend at the strike.

> [!question] 2. Discrimination  
> Choose a shape for each.
>
> - (a) A fund will buy bonds next quarter. It fears yields will fall first, but wants to benefit if they rise.
> - (b) A lender receives floating interest and fears rate cuts.
> - (c) A dealer must receive a known amount for a bond and does not care about any gain above it.

> [!check]- Answer & Why
>
> - **(a) Call.** Falling yields mean rising prices, so the fund needs a ceiling on its purchase price.
> - **(b) Floor.** It pays when the rate ends below the strike, supporting the lender's income.
> - **(c) Forward sale.** A known amount is wanted and the good side has no value to the dealer, so there is no reason to pay a premium to keep it.

> [!question] 3. Novel transfer  
> A pension fund owns a bond worth $100. It buys a put with strike $95 for $2.50 and sells a call with strike $105 for $2.50. Find its ending value if the bond finishes at $85, $100 and $115. A trustee says, "This hedge was free and removed our risk." Respond.

> [!check]- Answer & Why  
> The two premiums cancel.
>
| Bond at expiry | Put payoff received | Call payoff owed | Fund ends with |
| --- | --- | --- | --- |
| $85 | $10 | $0 | **$95** |
| $100 | $0 | $0 | **$100** |
| $115 | $0 | $10 | **$105** |
>
> **Not free:** the fund paid by surrendering every gain above $105. **Not risk-free:** it can still lose $5 by expiry, and its value can move outside this range before then.

> [!question] 4. Spiral link: prepayment  
> A mortgage borrower may repay the loan early at its face amount. Who holds the option, is it a call or a put on the loan, and what does it do to the investor who owns the loan?

> [!check]- Answer & Why  
> The **borrower** holds a **call**: the right to buy back their own debt at face value. The investor is on the seller's side.
>
> When rates fall, the loan would be worth more, but borrowers refinance and repay at face value. This limits the investor's gain, which is the source of negative convexity. When rates rise, borrowers repay more slowly (extension), and the call gives the investor no floor. The investor is typically compensated through a higher yield rather than a separate premium payment.

---

### Retention Anchors

**Primitives**

- **Option:** a right without an obligation for the holder, and an obligation for the seller.
- **Premium:** paid for the right, and not returned.
- **Payoff at expiry:** zero or positive for the holder. Subtract the premium to get the net result.
- **Put / call:** a right to sell / to buy.
- **Cap / floor / collar:** pays above a rate / pays below a rate / buy one and sell the other.

**Causal edges**

- Holder chooses → harmful uses are dropped → the outcome line bends at the strike.
- Premium paid → bad outcomes move to the seller.
- Sold leg → lower net premium → some good side is lost.
- Exposure mapped → fear named → shape chosen.

**Refuted**

- "An unused option was wasted." It covered outcomes that could have happened.
- "Hedged means riskless." Gaps, premium, interim value changes and uncovered exposures remain.
- "A safe rating means a safe price." Ratings address default, and rates can still move prices sharply.
