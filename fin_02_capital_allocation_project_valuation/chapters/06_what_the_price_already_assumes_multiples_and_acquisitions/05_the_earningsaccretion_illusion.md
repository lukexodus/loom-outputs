## The Earnings-Accretion Illusion

### Advance Organizer

**Goal.** Build a takeover that raises the buyer's profit per share while making its owners poorer, and explain to a board member how both can be true.

**Two refreshers.**

- **Who gets the value:** the buyer's gain is the target's standalone value, plus synergies, minus integration costs, minus the price.
- **Two kinds of claim:** lenders are owed a fixed promised amount first, and owners get whatever is left.

**When to use this procedure.** Use it whenever a deal is defended with the words "it adds to earnings per share in year one."

**Three new terms.**

| Term | Plain meaning |
| --- | --- |
| **Earnings per share (EPS)** | Earnings (profit left for owners after interest and tax) divided by the number of shares. A share is one equal slice of ownership. |
| **Accretion / dilution** | EPS is higher (accretion) or lower (dilution) with the deal than without it. |
| **Financing-mix effect** | Changing how you pay (borrowed money or new shares) changes EPS by arithmetic alone, even when the business bought is identical. |

You will also see the **price-to-earnings (P/E) multiple**: share price divided by EPS. It is what the market pays for each $1 of yearly earnings.

### Entry Prediction

> [!question] Entry Prediction  
> Harbor Foods pays $280M for Juniper Snacks, a business worth $200M on its own. Harbor borrows the whole price at 6%. The promised synergies are worth far less than the $80M premium.
>
> Juniper earns $20M a year and tax is 25%. Will Harbor's EPS go **up or down** in year one? Will its owners be **richer or poorer**? Commit to both before reading on.

> [!check]- Answer & Why  
> **EPS goes up, and the owners are poorer.** EPS only asks whether Juniper's $20M exceeds the after-tax interest on the loan ($12.6M). It never asks whether Juniper is worth $280M.
>
> If you predicted "down because they overpaid", you expected EPS to detect overpayment. It cannot do that.

### Conceptual Why + Worked Example

Earlier, in "The Good Company Bought Badly", a sound business became a bad investment because of its price. Here the same mistake comes with a number that appears to approve it.

**The facts.**

|  | Harbor (buyer) | Juniper (target) |
| --- | --- | --- |
| Yearly earnings | $100M | $20M, no debt, no growth |
| Shares | 50M at $30 each | not needed |
| P/E | 15 | $280M price ÷ $20M = 14 |

Juniper's required return is 10%. This is its weighted average cost of capital at a sensible debt level, so the normal tax benefit of borrowing is already included. Assume any tax saving from borrowing beyond that level is cancelled by added distress risk.

Synergies are worth $30M today, and integration costs are worth $10M today.

**Step 1. EPS without the deal.**

$$
\frac{100}{50} = \$2.00
$$

*Why:* accretion is a with-versus-without comparison, so you need the "without" first.

**Step 2. EPS with the deal, all borrowed.**

After-tax interest is $280 \times 6\% \times (1 - 0.25) = \$12.6\text{M}$.

$$
\frac{100 + 20 - 12.6}{50} = \$2.148
$$

*Why:* Harbor gains Juniper's earnings and takes on a new fixed charge. No shares are issued. Synergies are left out because they arrive later.

**Step 3. Accretion.**

$$
\frac{2.148}{2.00} - 1 = +7.4\%
$$

**Step 4. Value, tested separately.**

Juniper's standalone value is a level perpetuity: $20 / 0.10 = \$200\text{M}$.

$$
\text{Buyer's gain} = 200 + 30 - 10 - 280 = -\$60\text{M}
$$

*Why:* this test charges the 10% that the business's risk requires, and it counts the whole price. Per Harbor share, the loss is $60/50 = \$1.20$.

```mermaid
flowchart TD
    D["Deal: pay 280M with borrowed money"] --> E["EPS test"]
    D --> V["Value test"]
    E --> E1["Do added earnings exceed after-tax interest?"]
    E1 --> E2["20M beats 12.6M: EPS up 7.4%"]
    V --> V1["Is what we get worth more than what we pay?"]
    V1 --> V2["220M for 280M: owners lose 60M"]
```

The two tests share a starting point and then never meet. Borrowing cost decides the first. The risk of the business and the price decide the second.

**Step 5. Find the price range where the illusion works.**

- **Value break-even price:** $200 + 30 - 10 = \$220\text{M}$.
- **EPS break-even price:** the price at which after-tax interest eats all of Juniper's earnings, $20 / 0.045 = \$444\text{M}$.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 170" width="100%" role="img" aria-label="Price line showing that prices between 220 and 444 million raise earnings per share but destroy value">  
<title>Where EPS and value disagree (svg_diagram)</title>  
<text x="320" y="18" text-anchor="middle" font-size="13" fill="currentColor">Price paid for Juniper, in millions (svg_diagram)</text>  
<rect x="40" y="70" width="112" height="34" fill="currentColor" fill-opacity="0.08" stroke="currentColor" />  
<rect x="152" y="70" width="319" height="34" fill="currentColor" fill-opacity="0.25" stroke="currentColor" />  
<rect x="471" y="70" width="129" height="34" fill="currentColor" fill-opacity="0.08" stroke="currentColor" />  
<text x="96" y="91" text-anchor="middle" font-size="11" fill="currentColor">EPS up, value up</text>  
<text x="350" y="91" text-anchor="middle" font-size="13" font-weight="bold" fill="currentColor">TRAP: EPS up, value down</text>  
<text x="535" y="91" text-anchor="middle" font-size="11" fill="currentColor">EPS down, value down</text>  
<line x1="152" y1="62" x2="152" y2="118" stroke="currentColor" stroke-width="2" />  
<line x1="471" y1="62" x2="471" y2="118" stroke="currentColor" stroke-width="2" />  
<text x="152" y="134" text-anchor="middle" font-size="12" fill="currentColor">220: value break-even</text>  
<text x="471" y="134" text-anchor="middle" font-size="12" fill="currentColor">444: EPS break-even</text>  
<line x1="248" y1="44" x2="248" y2="70" stroke="currentColor" stroke-width="2" />  
<text x="248" y="38" text-anchor="middle" font-size="12" fill="currentColor">280: this deal</text>  
</svg>

Harbor could pay $400M, double Juniper's standalone value, and still report higher EPS.

**Step 6. Change only the financing.**

|  | All borrowed | Half and half | All new shares |
| --- | --- | --- | --- |
| Earnings ($M) | 107.4 | 113.7 | 120 |
| Shares (M) | 50 | 54.67 | 59.33 |
| EPS | $2.148 | $2.080 | $2.022 |
| Change from $2.00 | +7.4% | +4.0% | +1.1% |
| Deal's value result | loses money | loses money | loses money |

Juniper, the synergies and the price are the same in every column. The combined value falls $60M short in each. When Harbor pays in shares, the sellers become part-owners and absorb a slice of that loss, but Harbor's original owners still lose.

If Harbor's shares traded at $20 (a P/E of 10), the all-share deal would need 14M new shares. EPS would be $120/64 = \$1.875$, a **dilution** of 6.25%. The business being bought has not changed.

**The two shortcut rules**, which follow from asking when new EPS exceeds old EPS:

| Payment | EPS rises when | Reason |
| --- | --- | --- |
| All borrowed | target earnings ÷ price > after-tax borrowing rate | added earnings exceed added interest |
| All shares | buyer's P/E > price ÷ target earnings | you hand over less than your own share of earnings per new dollar gained |

Neither rule contains synergies, standalone value or the target's required return.

**Step 7. Expose the load-bearing assumption.**

A board member may say: "EPS is $2.148 and our P/E is 15, so the share price goes to $32.22." That assumes the P/E stays at 15.

If the market values the deal as we have, the share is worth $30 - 1.20 = \$28.80$. The P/E falls to $28.80 / 2.148 \approx 13.4$.

It falls because owners now hold a riskier claim with some slower-growing earnings. Here is the risk, in a year when operating profit drops 40% at both firms:

| EPS | Without deal | With borrowed deal |
| --- | --- | --- |
| Normal year | $2.00 | $2.148 |
| Bad year | $1.20 | $1.188 |

The accretion vanishes exactly when owners need it. This is leverage moving risk onto owners. The 6% loan is **not** cheap just because its stated rate is below 10%. Lenders accept 6% because they are paid first, and the owners behind them carry a larger swing and should require more.

**The board explanation:**

> "Earnings per share rises because Juniper earns more than the interest on the loan. That test is easy to pass with borrowed money. It does not show Juniper is worth $280M. We estimate we receive $220M of value for $280M, and we take on fixed payments to do it."

**How sure is the $60M?** It is an estimate, however exact it looks. It reaches zero if synergies are worth $90M (three times the promise), or if Juniper's required return is about 7.7% instead of 10%. Ask the board which of those they are prepared to defend.

### Faded Example

Northwind Tools earns $60M, has 30M shares priced at $40, and pays **entirely in new shares**. The target earns $15M. The price is $240M, standalone value $170M, synergies $40M today and integration costs $10M today.

> [!question] Fill the gaps
>
> 1. EPS without the deal = $60/30 = \$2.00$ (done for you). P/E = 20.
> 2. New shares issued = ______
> 3. EPS with the deal = ______, a change of ______ %
> 4. Buyer's gain = ______
> 5. Value break-even price = ______ and EPS break-even price = ______
> 6. In one sentence, why does EPS move the way it does?

> [!check]- Answer & Why  
> 2. $240/40 = 6\text{M}$ shares. The price is converted into slices of ownership.  
> 3. $(60+15)/36 = \$2.083$, **+4.2%**.  
> 4. $170 + 40 - 10 - 240 = -\$40\text{M}$.  
> 5. Value: $170 + 40 - 10 = \$200\text{M}$. EPS: buyer's P/E × target earnings $= 20 \times 15 = \$300\text{M}$.  
> 6. Northwind pays 16 times the target's earnings with shares valued at 20 times its own, so earnings grow faster than the share count.
>
> The trap range is $200M to $300M, and $240M sits inside it. A common slip is to subtract interest here. No money was borrowed; the cost appears as extra shares.

### Boundary Conditions & Failure Modes

**Accretion does not prove value destruction either.** Below $220M, the Juniper deal raises EPS *and* creates value. EPS direction alone settles nothing.

**A dilutive deal can create value.** Suppose Harbor issues 10M shares ($300M) for a fast-growing firm earning $10M that is worth $360M to Harbor. EPS falls to $110/60 = \$1.83$, yet the gain is $60M. Year-one earnings miss the later growth.

**Where the simple procedure needs repair:**

| Situation | What breaks | What to do |
| --- | --- | --- |
| Target earnings include a one-off or a cycle peak | Accretion is overstated | Normalize earnings first |
| Target needs heavy spending on assets or working capital | Earnings overstate the cash owners get | Value using free cash flow |
| The asset has a limited life | Year-one EPS hides the ending | Lay out every year |
| More borrowing raises the loan rate | Interest is understated | Use today's rate for the new debt level |
| Deal accounting revalues the target's assets and adds charges | Reported EPS differs from this simple sum | Show those charges separately; they are not automatically cash |

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: build the illusion  
> Alder Co. earns $90M, with 45M shares at $24. A target with no debt and no growth earns $18M a year, and its required return is 12\%. Synergies are worth $25M today and integration costs $5M. Alder can borrow at 8%, and tax is 25%.
>
> (a) Design an all-borrowed deal that raises EPS but destroys value: give the full price range, pick a price and show both tests.  
> (b) At your price, does paying in shares also raise EPS?  
> (c) Explain the mechanism to a board member in under 80 words.

> [!check]- Answer & Why  
> **(a)** Standalone value $= 18/0.12 = \$150\text{M}$. Value break-even $= 150 + 25 - 5 = \$170\text{M}$. EPS break-even $= 18/(0.08 \times 0.75) = \$300\text{M}$. Any price **between $170M and $300M** works.
>
> At $220M: EPS $= (90 + 18 - 13.2)/45 = \$2.107$, **+5.3%**. Value gain $= 170 - 220 = -\$50\text{M}$, about $1.11 per share.
>
> **(b)** Alder's P/E is 12 and the price is $220/18 = 12.2$ times earnings, so **no**. EPS $= 108/54.17 = \$1.994$, a 0.3\% dilution. With shares, the trap range is only $170M to $216M. If you chose a price in that range, your answer to (b) is yes.
>
> **(c)** Sample: "The target earns more than our after-tax interest, so EPS rises. But we pay $220M for something worth about $170M to us. EPS compares earnings with borrowing cost; it ignores the business's risk and its worth."
>
> A good answer names what EPS compares, what it leaves out, and the value result.

> [!question] Problem 2: transfer to a concession  
> An infrastructure firm earns $50M and has 25M shares. It borrows $200M at 6% to buy a toll-road concession with **8 years left**, after which the road returns to the government for nothing.
>
> Forecast yearly profit before depreciation and tax is $40M. Depreciation is $25M a year, tax is 25%, and no further asset or working-capital spending is needed. The required return for the road is 12%, and the eight yearly discount factors add to 4.968.
>
> Management says: "Accretive from year one. Approve." Give your verdict. Also test a traffic shortfall that cuts the $40M to $34M, and say what happens in year 9.

> [!check]- Answer & Why  
> **Year-one EPS.** Operating profit after tax is $(40-25) \times 0.75 = \$11.25\text{M}$. After-tax interest is $9M. EPS $= (50 + 2.25)/25 = \$2.09$, **+4.5%**.
>
> **Value.** Free cash flow $= 11.25 + 25 = \$36.25\text{M}$ a year. Value $= 36.25 \times 4.968 \approx \$180\text{M}$. Gain $\approx -\$20\text{M}$.
>
> **Traffic shortfall.** EPS $= [50 + (34-25)\times0.75 - 9]/25 = \$1.91$, now dilutive. Value is about $158M, a $42M loss.
>
> **Year 9.** The road's earnings are gone. If the loan has not been repaid from the road's cash, $9M of interest remains and EPS is $(50-9)/25 = \$1.64$, assuming the original business is unchanged.
>
> **Verdict: reject at $200M.** Revise only with a price below about $180M, or with credible evidence for higher cash flows. A thin year-one gain rests on the traffic forecast and says nothing about an asset that expires.

### Retention Anchors

**Decision triggers**

- "Accretive in year one" → ask for the value test: standalone + synergies − integration − price.
- "Cheap debt makes it work" → ask what happens to owners in a bad year.
- "Our P/E will lift the price" → ask why the P/E should stay the same.

**Invariants**

- EPS is earnings divided by shares. It is not value.
- All-borrowed: compare target earnings ÷ price with the after-tax borrowing rate.
- All-share: compare the P/E paid with the buyer's P/E.
- Changing the payment mix can change EPS without changing anything about the business bought.

**Error traps**

- Treating accretion as approval, or dilution as rejection.
- Forgetting after-tax interest on borrowed money, or new shares in a share deal.
- Reading a low loan rate as the cost of the whole risk.
- Stopping at year one.
