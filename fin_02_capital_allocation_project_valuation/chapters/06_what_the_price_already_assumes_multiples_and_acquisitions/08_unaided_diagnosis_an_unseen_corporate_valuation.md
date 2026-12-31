## Unaided Diagnosis: An Unseen Corporate Valuation

### Advance Organizer

**Where you are:** Chapter 6 of 9, unit 48 of 62. You already have the parts. Now you use them together on a document nobody has checked for you.

**What you bring:**

- **Nominal versus real:** cash flows that include inflation need a rate that includes inflation.
- **Value driver formula:** growth must be paid for by reinvestment, and excess returns tend to fade under competition.
- **Project risk:** the required return depends on the risk of the thing being valued, not of whoever buys it.
- **Comparables, accretion, winner's curse, next dollar:** peers must share economics, higher earnings per share does not prove value, contested bids tend to overpay, and every dollar has other uses.

**The problem solved:** a memo hands you one confident number. You need to find what it silently assumes, test those assumptions, and replace the number with a range you can defend.

> [!question] Entry Prediction  
> A memo values a company two ways. Discounting its future cash flows gives $1,080m. Pricing it like similar companies also gives $1,080m. How much should the match raise your confidence?
>
> **A.** A lot, because two independent methods agree.  
> **B.** Very little, until you know what each method assumes.  
> **C.** Completely, because the figures match exactly.

> [!check]- Answer & Why  
> **B.** Agreement counts as evidence only if the two routes could have disagreed. If the same optimism feeds both, or one was tuned until it matched the other, you have one opinion written down twice.

### Concrete-to-Abstract Model

#### The case: Harborline Cold Storage

A buyer is offered Harborline, a company that runs refrigerated warehouses, for $1,000m. That price is for the **enterprise value**: the whole operating business, covering the claims of both lenders and owners. The seller's memo says:

| Memo line (next year, $m) | Value |
| --- | --- |
| EBITDA (operating profit before subtracting depreciation) | 120 |
| Depreciation | 40 |
| Operating profit | 80 |
| NOPAT (operating profit after 25% tax) | 60 |
| Net reinvestment (capital spending plus working capital increase, minus depreciation) | 6 |
| Free cash flow | 54 |
| Required return (WACC, the blended return lenders and owners demand) | 9% |
| Growth, every year forever | 4% |

The memo uses a **DCF** (discounted cash flow valuation: future cash converted to today's money). Harborline is a steady business, so this unit treats all of its value as one growing perpetuity.

$$
V=\frac{54}{0.09-0.04}=1{,}080
$$

It then checks this against a **multiple**: similar companies sell for 9 times EBITDA, and $9 \times 120 = 1{,}080$. The memo concludes that the value is "$1,080.00m, independently confirmed."

#### Two cracks before any correction

**The decimals prove nothing.** Move only the required return by half a point. At 8.5% the value is $1,200m, and at 9.5\% it is about $982m. A figure quoted to the nearest $10,000 swings by over $200m on a judgment call. This is Wreck 1 again: **precision is not accuracy**.

**The growth is nearly free.** Harborline reinvests only $6m of its $60m, which is 10%. Since growth equals reinvestment rate times return on new capital, 4% growth requires new capital to earn $4\% / 10\% = 40\%$. Today Harborline has $500m of invested capital and earns $60m on it, which is 12%.

#### The structure

```mermaid
flowchart TD
    A["Hidden assumptions:<br/>growth, return, rate, peers"] --> B["DCF value"]
    A --> C["Multiple value"]
    B --> D["Cross-check:<br/>why do they agree or differ?"]
    C --> D
    D --> E["Reverse-solve each<br/>hidden assumption"]
    E --> F{"Does evidence<br/>support it?"}
    F -->|Yes| G["Keep it"]
    F -->|No| H["Replace it"]
    G --> I["Coherent low, base<br/>and high cases"]
    H --> I
    I --> J["Defended range<br/>compared with price"]
```

#### The invariant

Every valuation, however it is presented, is a claim about cash, growth, the return needed to buy that growth, and risk. With $N$ as next year's NOPAT, $g$ as growth, $R$ as the return on new capital and $r$ as the required return:

$$
V=\frac{N\,(1-g/R)}{r-g}\qquad (g<r,\; R>0)
$$

Three tools follow from it:

- **Implied-assumption audit:** take a stated value or multiple, solve backwards for what it requires, and ask the diagnostic question: *what must be true?*
- **Cross-check of DCF against multiple:** compare the assumptions inside the two methods, not only their outputs. A gap is a clue, and so is a suspiciously neat match.
- **Defended value range:** low, base and high values, each produced by a consistent set of assumptions that you can support with evidence. Adding "plus or minus 10%" to a point estimate does not do this.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: auditing Harborline

**Step 1. Solve for the hidden return.**

$$
R=\frac{g}{1-V(r-g)/N}=\frac{0.04}{1-1{,}080\times0.05/60}=40\%
$$

*Why:* the memo never states $R$, but its value cannot exist without one. Here it is more than three times what the business earns today.

**Step 2. Replace it with an evidenced return.** Suppose recent expansions earned about 12%. Then the reinvestment rate must be $4/12 = 33.3\%$, free cash flow is $60 \times (1-0.333) = 40$, and value is $40/0.05 = 800$.

*Why:* keeping the growth means paying for it.

**Step 3. Ask what the $1,080m would need instead.** Hold $R$ at 12% and solve for growth:

$$
g=\frac{Vr-N}{V-N/R}=\frac{97.2-60}{1{,}080-500}\approx 6.4\%
$$

*Why:* this turns an argument about value into a question you can investigate. Can a mature warehouse business grow 6.4% a year **forever**, reinvesting over half its profit? With 3% inflation, that is about 3.3% real growth without end. Nothing in the memo supports it.

**Step 4. Check the rate.** The 9% and the 4% both include inflation, so they match. Comparable single-business cold-storage firms support a required return of 9% to 10%.

*Why:* the buyer's own cost of capital would measure the wrong risk.

**Step 5. Open up the multiple.** The memo's 9× peers are logistics-software firms earning about 25% on capital. They need far less equipment per dollar of EBITDA. Cold-storage operators with returns near 12% trade at 6.5× to 7.0×, giving **$780m to $840m**.

*Why:* EBITDA ignores capital spending, so capital-hungry and capital-light firms deserve different multiples. Assume you have checked that the $120m contains no one-off gains.

**Step 6. Build the defended range.**

| Case | $g$ | $R$ | $r$ | Value ($m) | Story |
| --- | --- | --- | --- | --- | --- |
| Low | 3% | 10% | 10% | 600 | Competition removes excess returns; growth adds nothing |
| Base | 4% | 12% | 9% | 800 | Recent performance continues |
| High | 4% | 15% | 9% | 880 | New automation lifts returns on expansion |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 200" role="img" style="max-width:100%;height:auto" font-family="sans-serif" font-size="13">  
<title>Harborline defended range versus memo and asking price (svg_diagram)</title>  
<line x1="40" y1="150" x2="600" y2="150" stroke="currentColor" />  
<g stroke="currentColor"><line x1="126" y1="146" x2="126" y2="154" /><line x1="212" y1="146" x2="212" y2="154" /><line x1="298" y1="146" x2="298" y2="154" /><line x1="385" y1="146" x2="385" y2="154" /><line x1="471" y1="146" x2="471" y2="154" /><line x1="557" y1="146" x2="557" y2="154" /></g>  
<g fill="currentColor" text-anchor="middle"><text x="126" y="170">600</text><text x="212" y="170">700</text><text x="298" y="170">800</text><text x="385" y="170">900</text><text x="471" y="170">1,000</text><text x="557" y="170">1,100</text></g>  
<rect x="126" y="52" width="241" height="16" fill="`#3b82f6`" opacity="0.6" />  
<line x1="298" y1="46" x2="298" y2="74" stroke="currentColor" stroke-width="3" />  
<text x="126" y="42" fill="currentColor">DCF cases 600 to 880</text>  
<rect x="281" y="94" width="52" height="16" fill="`#10b981`" opacity="0.7" />  
<text x="126" y="107" fill="currentColor">Closer peers 780–840</text>  
<line x1="471" y1="30" x2="471" y2="150" stroke="`#ef4444`" stroke-width="2" stroke-dasharray="5 4" />  
<text x="471" y="22" fill="currentColor" text-anchor="middle">Asking 1,000</text>  
<circle cx="541" cy="80" r="6" fill="`#f59e0b`" />  
<text x="541" y="105" fill="currentColor" text-anchor="middle">Memo 1,080</text>  
<text x="40" y="192" fill="currentColor">Enterprise value, USD millions (svg_diagram)</text>  
</svg>

**Step 7. Give a verdict.** The buyer expects synergies worth $50m today, after integration costs and after allowing for delay and doubt. In the base case, the most worth paying is $800+50=850$. At $1,000m the buyer loses $150m, and even the high case (930) falls short. **Reject at this price.** A rise in earnings per share would not change this, and in a bidding contest, $850m is the base-case walk-away line. With $300m of net debt, the standalone equity is worth about $500m in the base case (range $300m to $580m).

#### Misconception repair: "The DCF and the multiple agree, so both are right"

They agreed at $1,080m, and both were wrong: the DCF bought growth almost for free, and the multiple borrowed the economics of a different industry. After the audit they roughly agree again, near $800m. The second agreement deserves more weight because you can say **why** each input holds. It is still not proof, since peer prices can be too high or too low across a whole industry.

#### Misconception repair: "Debt is always cheaper, so use more of it"

The memo's appendix adds a twist. Its 9% is half debt (6% before tax, 4.5% after the tax saving on interest) and half equity (13.5%). It proposes 70% debt at the **same two rates**, so the required return falls to 7.2%. Even the corrected $40m of cash flow would then be "worth" $1,250m, above the asking price.

The error: debt is cheaper than equity at a given mix because lenders are paid first. More debt makes both claims riskier. Suppose lenders now want 8.5% and owners 19%:

$$
0.7\times8.5\%\times0.75+0.3\times19\%\approx10.2\%
$$

At that rate the value is about $649m. These new rates are illustrative assumptions. Borrowing can add some value through the tax saving, but distress costs eventually outweigh it. Never change the mix without repricing both sources.

#### Faded example: a toll-road partnership

A **public-private partnership (PPP)** is a deal in which a private company builds or runs a public asset for a government. Here it is a **concession**: the company pays to build a road, collects tolls for 25 years, then hands it back.

The bidder's memo forecasts 40,000 vehicles a day at a $6 toll, or $87.6m a year. Costs and tax are $17.6m (assume they stay fixed), leaving $70m. At 10%, the memo computes $70/0.10 = 700$. It notes that "toll roads sell at 10 times cash flow", also 700. The build cost is $700m.

**Audit step 1, done for you.** A perpetuity assumes the tolls never stop, but they stop after 25 years. The present value of $1 a year for 25 years at 10\% is $9.08 (use 9.077). So even with perfect traffic, value is $70 \times 9.077 \approx 635$. The 10× peers are not comparable unless their cash also ends in 25 years.

> [!question] Complete the audit  
> Assume that in a reference class of new toll roads, actual traffic averaged 80% of forecast.
>
> 1. What is the road worth at 80% traffic?
> 2. What share of forecast traffic is needed to recover $700m?
> 3. The contract also says the government will top up toll revenue to 90% of forecast. At 80% traffic, who pays what, and what is your verdict?

> [!check]- Answer & Why
>
> 1. Revenue is $0.8\times87.6=70.08$. Cash is $70.08-17.6=52.48$. Value is $52.48\times9.077\approx476$. A 20% traffic miss cuts cash by 25% because costs do not fall with traffic.
> 2. The required annual cash is $700/9.077\approx77.1$, so revenue must be about $94.7m, or **108% of forecast**. The bid needs traffic to beat its own forecast.
> 3. The government pays $78.84-70.08=8.76$, or about $8.8m in each year traffic is at 80\%. The bidder's cash becomes $61.24m, worth about $556m, still $144m short of cost. **Reject or renegotiate.** The government now carries part of the traffic risk. Over 25 such years its payments are worth about $80m today, using 10% for simplicity.

#### Misconception repair: "A PPP moves all the risk off the government's books"

Risk follows the contract terms and what happens in a failure, not the label "private". The top-up clause above is a public obligation that costs nothing until traffic disappoints. Whether accounting rules record it today is a separate question from whether taxpayers are exposed.

Transfer can be real: investors in Sydney's Cross City Tunnel took heavy losses when traffic fell far short of forecast. It can also reverse: when Metronet, a private contractor upgrading parts of the London Underground, collapsed in 2007, the public sector took the work back and taxpayers bore losses. A government usually cannot let an essential service simply stop. Ask of every PPP: **if the forecast fails, who pays, and can the government walk away?**

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In your own words, why can a DCF and a multiple match and both be badly wrong? What would you do to find out?

> [!check]- Answer & Why  
> Both can depend on the same hidden beliefs. The DCF states them as inputs (often without the return on new capital), while the multiple imports them through the chosen peers. If inputs or peers are selected until the two match, agreement is guaranteed and tells you nothing.
>
> To find out, solve each backwards for the growth, return and risk it requires. Test those against the business's record and comparable firms, then see whether the methods still agree.

> [!question] 2. Diagnose an unseen capex case  
> A bakery company proposes a new plant costing $200m. Verified NOPAT is $24m next year, and the required return is 10%. The memo assumes 6% growth forever with **no net reinvestment**, giving a value of $600m. It adds that fast-growing snack brands sell at 25 times NOPAT, also $600m.
>
> Your evidence: expansions have earned 15%; industry growth is about 3%; 6% is management's optimistic case; rivals could push returns on new capital down to 10%.
>
> Name the hidden assumptions, give a defended range, and give a verdict. Treat the plant as a perpetuity and ignore construction time.

> [!check]- Answer & Why  
> **Hidden assumptions:** growth with no reinvestment means new growth costs nothing, so no finite return on new capital can justify it. The snack-brand peers likely differ in growth, returns and risk, so their 25× confirms nothing.
>
| Case | $g$ | $R$ | Value ($m) |
| --- | --- | --- | --- |
| Low | any below 10% | 10% | $24/0.10 = 240$ |
| Base | 3% | 15% | $24\times0.8/0.07 \approx 274$ |
| High | 6% | 15% | $24\times0.6/0.04 = 360$ |
>
> **Range: about $240m to $360m, base $274m.** In the low case the growth rate drops out, because growth adds nothing when new capital earns only the required return.
>
> **Verdict: approve, and strike the $600m claim.** Every case exceeds the $200m cost. At the low-case return, NOPAT can fall from $24m to $20m, about 17%, before value drops below cost. A broken memo does not always mean a bad project.

### Retention Anchors

**Core primitives**

- **Audit:** turn a value or multiple back into the growth, return, rate and peers it requires.
- **Cross-check:** compare what the methods assume, not only what they output.
- **Defended range:** consistent low, base and high cases with evidence, then compare with the price.

**Causal edges**

- More growth with too little reinvestment → implied return rises → value is inflated.
- Peers with higher returns or lighter capital needs → higher multiple → false confirmation.
- More debt → both lenders and owners require more → the cheap-debt shortcut fails.
- Finite concession treated as endless → value is overstated.
- Guarantee or essential service → some risk can return to the public.

**Boundary conditions**

- The formula needs $g<r$ and a steady business. Uneven early years need an explicit forecast first.
- Agreement between methods is weak evidence, not proof.
- A range is only as good as the evidence behind each case.
- An audit can reject the memo's number and still approve the investment.
