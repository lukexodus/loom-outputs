## Premiums and Synergies: Who Gets the Value

### Advance Organizer

**Goal.** Given a proposed purchase of a company, you will work out whether the buyer gains, how much the benefits of combining must be worth, and the most the buyer should pay.

**When this applies.** Use it whenever someone offers more for a business than it is worth on its own and justifies the extra with benefits of combining.

**Four terms first**

| Term | Plain meaning |
| --- | --- |
| **Buyer** and **target** | The company doing the buying, and the company being bought |
| **Synergy** | Extra cash that exists *only because* the two are combined, such as closing a duplicate warehouse |
| **Integration cost** | Money spent to combine them, such as moving costs, new systems and severance pay |
| **Standalone value** | What the target is worth if it carries on without this buyer |

**What you already know**

- **Wreck 2 (the good company bought badly):** a sound business can still be a bad purchase if the price is too high.
- **Multiples are compressed DCFs:** a price stated as "so many times cash flow" already contains assumptions about growth, return and risk.
- **Project risk, not company risk:** the discount rate comes from the risk of the cash being valued, whoever owns it.
- **Scenarios:** weight each outcome by its probability, with the weights adding to 100%.

### A broken model

Harbor Foods (a large, steady food company) wants to buy Isla Snacks. All figures are in ₱ millions.

| Harbor's deal pitch | Figure |
| --- | --- |
| Isla's free cash flow, every year, no growth | 120 |
| Claimed cost savings, before tax, every year from year 1 | 80 |
| Discount rate used (Harbor's own) | 8% |
| Value of Isla: 120 / 0.08 | 1,500 |
| Value of savings: 80 / 0.08 | 1,000 |
| Price | 1,300 |
| **Claimed gain to Harbor** | **+1,200** |

Every division is correct. The conclusion is badly wrong.

> [!question] Entry Prediction  
> Further facts: snack companies comparable to Isla need a **12%** return. Isla's own forecast of 120 already includes some of the claimed savings. Combining takes time and may fail.
>
> 1. Which single entry would you challenge first?
> 2. Can the two companies together be worth more, while Harbor still loses money?

> [!check]- Answer & Why
>
> 1. **The 8% rate.** It reflects the risk of Harbor's business, but the 120 comes from Isla's. At 12%, Isla alone is worth 120 / 0.12 = 1,000, not 1,500. That one entry overstates the gain by 500.
> 2. **Yes.** Combining can create value while the price gives the seller more than all of it. The question is not only "is value created?" but "who receives it?"

### Conceptual Why + Worked Example

#### Why the price splits the value

Suppose Isla is worth 1,000 on its own and Harbor pays 1,300. Isla's owners receive 300 more than they would have had by keeping it. That extra is the **premium**, and it is **value handed to the seller**.

The seller gets it in full, at closing. The buyer gets whatever the synergies turn out to be worth, later, if they arrive, after paying to achieve them.

```mermaid
flowchart TD
    S["PV of synergies"] --> N["Net value created by combining"]
    I["PV of integration costs"] -->|subtract| N
    N --> P["Premium goes to the seller, fixed at closing"]
    N --> B["Buyer keeps only what is left over"]
    P -->|"if premium exceeds net value"| L["Buyer loses, even though value was created"]
```

**PV** means present value: what future cash is worth today.

In symbols:

$$
\text{Buyer's gain} = \text{Standalone value} + PV(\text{synergies}) - PV(\text{integration costs}) - \text{Price}
$$

Since premium = price − standalone value, this is the same as:

$$
\text{Buyer's gain} = PV(\text{synergies}) - PV(\text{integration costs}) - \text{Premium}
$$

#### Worked example: rebuilding Harbor's case

**The facts the pitch left out**

- Of the 80 in savings, **16** comes from a warehouse closure Isla had already planned, and it is in the forecast of 120.
- Tax is assumed to be 25% of savings.
- No savings arrive in year 1, half arrive in year 2, and the full amount from year 3.
- Delivery: 60% chance of all the savings, 20% chance of half, 20% chance of none.
- Integration costs are 45 after tax, paid at the end of year 1 whether or not the savings arrive.

**Step 1: Value the target alone, at the target's risk.**  
$120 / 0.12 = 1{,}000$.  
*Why:* Harbor buying Isla does not make snack sales any safer.

**Step 2: State the premium.**  
$1{,}300 - 1{,}000 = 300$.  
*Why:* this is the amount the combination has to earn back before Harbor gains anything.

**Step 3: Keep only incremental savings.**  
$80 - 16 = 64$ before tax.  
*Why:* this is the with-versus-without test. The 16 happens without Harbor and is already inside the 1,000. Counting it again pays for it twice.

**Step 4: Take off tax.**  
$64 \times 0.75 = 48$.  
*Why:* lower costs raise profit, and higher profit is taxed.

#### Delay, failure and discounting

**Step 5: Put delay and failure into the cash flows.**

The expected share delivered is $0.60(1) + 0.20(0.5) + 0.20(0) = 0.70$.

| Year | 1 | 2 | 3 onward |
| --- | --- | --- | --- |
| Savings if fully delivered | 0 | 24 | 48 |
| Expected savings (× 0.70) | 0 | 16.8 | 33.6 |

*Why:* integration failure is a risk particular to this deal, so it belongs in the cash flows. Do not also raise the discount rate for the same failure, which would penalise it twice.

**Step 6: Discount at the risk of the cash.**

The level stream starting in year 3 is worth $33.6 / 0.12 = 280$ at the **end of year 2**. Add year 2's own cash and bring both back two years:

$$
PV(\text{synergies}) = \frac{16.8 + 280}{1.12^2} = 236.6
$$

*Why 12%:* these savings arise in the snack operations, so they carry roughly that business's risk.

**Step 7: Subtract integration costs.**  
$45 / 1.12 = 40.2$.

**Step 8: Find who gets the value.**

| Item | ₱ millions |
| --- | --- |
| PV of synergies | 236.6 |
| Less PV of integration costs | (40.2) |
| **Net value created** | **196.4** |
| Less premium paid to the seller | (300.0) |
| **Buyer's gain** | **−103.6** |

Combining creates 196.4. The seller takes 300. Harbor makes up the difference from its own pocket.

The **most Harbor should pay** is $1{,}000 + 196.4 = 1{,}196.4$. At that price its gain is zero.

#### What would the premium require?

**Step 9: Reverse-solve for the needed savings.**

To break even, the PV of synergies must cover premium plus integration: $300 + 40.2 = 340.2$.

With the same delay, delivery odds and rate, 48 of after-tax savings is worth 236.6. So each 1 of annual savings is worth $236.6 / 48 = 4.93$.

$$
\text{Required after-tax savings} = \frac{340.2}{4.93} = 69.0 \qquad \text{Before tax} = \frac{69.0}{0.75} = 92.0
$$

**Verdict: reject at 1,300.** The deal needs about 92 a year of new pre-tax savings, and the case supports 64 even when fully delivered. In fact, with 100% delivery the gain is still about −2.

#### From +1,200 to −104

Fixing one error at a time shows which ones carry the most value. The size of each step depends partly on the order used.

| Correction | Change | Gain after |
| --- | --- | --- |
| Harbor's pitch |  | +1,200 |
| Value Isla alone at 12% | −500 | +700 |
| Value savings at 12% | −333 | +367 |
| Remove savings already in forecast | −133 | +233 |
| Apply tax | −133 | +100 |
| Apply delay | −62 | +38 |
| Apply delivery odds | −101 | −63 |
| Include integration costs | −40 | **−104** |

**"The synergies are huge, so the premium is fine."** A large yearly figure on a slide is not a present value. It may include savings the target would make anyway, ignore tax, arrive late or never arrive. Even a genuine, large synergy loses the buyer money if the premium is larger.

**"Use the buyer's cost of capital, since the buyer is paying."** The rate prices the risk of the cash, not the identity of the payer. Nor does Harbor's ability to borrow cheaply lower it: that cheap loan leans on Harbor's existing business, and more debt raises the return Harbor's owners require.

**"−103.6 is the answer."** The decimal is false precision, since every input is an estimate. The useful finding is the gap between the 92 required and the 64 supportable.

### Faded Example

> [!question] Complete the missing steps  
> Figures in ₱ millions.
>
> - Target's free cash flow: 90 a year, level, forever
> - Rate from comparable companies: 10%. The buyer can borrow at 6%.
> - Price: 1,170
> - Claimed savings: 60 a year before tax, of which 20 is already in the target's forecast
> - Tax: 25%
> - Savings start in year 2. There is an 80% chance of full delivery and a 20% chance of none.
> - Integration costs: 33 after tax at the end of year 1
>
> **Given:** standalone value = 90 / 0.10 = 900.
>
> 1. Premium = ______
> 2. Incremental after-tax savings = ______
> 3. Expected annual savings = ______
> 4. PV of synergies = ______
> 5. Buyer's gain = ______
> 6. Maximum price = ______
> 7. Required pre-tax incremental savings at a price of 1,170 = ______

> [!check]- Answer & Why
>
> 1. $1{,}170 - 900 = 270$.
> 2. $(60 - 20) \times 0.75 = 30$. The 20 is already paid for inside the 900.
> 3. $30 \times 0.80 = 24$.
> 4. At the end of year 1 the stream is worth $24 / 0.10 = 240$. Today it is $240 / 1.10 = 218.2$. The 6% borrowing rate is not used.
> 5. Integration PV is $33 / 1.10 = 30$. Gain $= 218.2 - 30 - 270 = -81.8$.
> 6. $900 + 218.2 - 30 = 1{,}088.2$.
> 7. Required PV is $270 + 30 = 300$. Each 1 of after-tax savings is worth $218.2 / 30 = 7.27$. So $300 / 7.27 = 41.25$ after tax, or **55 before tax**, against 40 supportable.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| The price covers only the shares, and the buyer also takes on the target's debt | The premium looks too small | Compare like with like: add net debt to the share price before comparing with the value of the whole business |
| Premium is quoted over the stock market price | Market price may differ from your standalone value | Compute the gain using your own standalone value, and test it |
| Synergy is extra **sales** | Sales are treated as if they were cash gain | Deduct the costs, tax, added equipment and working capital, plus any lost sales elsewhere |
| Savings will not last forever | A perpetuity overstates them | Stop or fade the cash flows when the advantage ends |
| Synergy has a different risk from the target | One rate is applied to unlike cash | Choose a rate matching that cash |
| Combining drives away customers or staff | Only the benefits are counted | Subtract these losses as negative synergies |

The procedure also cannot make weak inputs reliable. Delivery odds are judgements, so check them against how similar past mergers performed and test how far the answer moves.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: unassisted  
> Figures in ₱ millions.
>
> A buyer offers 520 for all the shares of a target and also takes on its net debt of 130. The target's free cash flow is 70 a year, level, forever. Comparable companies indicate 14%. The buyer's own rate is 9%.
>
> The pitch claims savings of 40 a year before tax. Of this, 8 is already in the target's forecast. Tax is 25%. Savings start in year 2, with a 75% chance of full delivery and a 25% chance of none. Integration costs are 22.8 after tax at the end of year 1.
>
> Find the buyer's gain, the maximum offer **for the shares**, and the pre-tax savings the offer requires. Give a verdict.

> [!check]- Answer & Why
>
> - **Standalone value:** $70 / 0.14 = 500$.
> - **Full price:** $520 + 130 = 650$, so the premium is 150. Using 520 alone would show a premium of only 20 and a false gain.
> - **Expected savings:** $(40 - 8) \times 0.75 \times 0.75 = 18$ a year. The first 0.75 is after tax, and the second is the delivery odds.
> - **PV of synergies:** $(18 / 0.14) / 1.14 = 112.8$.
> - **PV of integration:** $22.8 / 1.14 = 20$.
> - **Gain:** $112.8 - 20 - 150 = -57.2$.
> - **Maximum for the whole business:** $500 + 92.8 = 592.8$. **For the shares:** $592.8 - 130 = 462.8$.
> - **Required savings:** each 1 of after-tax claimed savings is worth $112.8 / 24 = 4.70$. So $170 / 4.70 = 36.2$ after tax, or about **48 before tax**, against 32 supportable.
> - **Verdict:** revise. Do not offer more than about 463 for the shares, and offer less if the buyer is to keep any gain.

> [!question] Problem 2: transfer  
> A logistics firm can buy a company whose only asset is a contract to run a port warehouse. The contract has **4 years left** and will not be renewed. It produces 100 a year in free cash flow at the end of each year. The rate for this risk is 10%, and the price is 400.
>
> The pitch adds expected after-tax savings of 20 a year and values them as 20 / 0.10 = 200. Integration costs are negligible.
>
> The one-year to four-year discount factors at 10% are 0.909, 0.826, 0.751 and 0.683. Should the firm buy?

> [!check]- Answer & Why
>
> - The factors add to 3.17 (using unrounded values).
> - **Standalone value:** $100 \times 3.17 = 317$.
> - **Premium:** $400 - 317 = 83$.
> - **Synergies:** they end when the contract ends, so $20 \times 3.17 = 63.4$, not 200.
> - **Gain:** $63.4 - 83 = -19.6$. **Do not buy at 400.** The most to pay is about 380.4.
> - **Why:** the pitch's perpetuity turned a loss of about 20 into an apparent gain of $317 + 200 - 400 = 117$. The load-bearing assumption was how long the savings last. Break-even needs about $83 / 3.17 = 26.2$ a year.

### Retention Anchors

**Decision triggers**

- "Strategic premium" or "the synergies justify it": compute what the synergies **must** be worth.
- "Our cost of capital is only X%": ask whose risk the cash carries.
- "Savings of N a year": ask whether they are new, after tax, when they start, how likely they are and how long they last.

**Invariants**

- Buyer's gain = PV of net synergies − premium.
- Maximum price = standalone value + PV of synergies − PV of integration costs.
- The premium is fixed when the deal closes. The synergies remain a forecast.
- Value created for the pair is not the same as value gained by the buyer.

**Common traps**

- Using the buyer's rate or borrowing rate for the target's cash.
- Counting the target's own planned improvements twice.
- Treating savings as immediate, certain, untaxed and permanent.
- Penalising the same failure risk in both the cash flows and the rate.
- Forgetting the debt taken on with the shares.
