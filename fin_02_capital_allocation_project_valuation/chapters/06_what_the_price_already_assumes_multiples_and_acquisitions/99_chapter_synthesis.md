## Chapter 6 Synthesis: What the Price Already Assumes: Multiples and Acquisitions

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Share price x share count = equity value"] -->|"add debt and other claims, subtract spare assets"| B["Enterprise value (EV)"]
    B -->|"divide by next year's NOPAT"| C["Observed multiple"]
    C -->|"solve backward"| D["Implied growth, RONIC and risk"]
    E["Peer multiples"] -->|"carry peer assumptions"| F{"Same economics?"}
    F -->|"yes, after normalizing"| G["Useful cross-check"]
    F -->|"no"| H["False value estimate"]
    D --> I["Defended standalone value"]
    G --> I
    I -->|"add PV of synergies, subtract integration costs"| J["Maximum price"]
    J -->|"compare with price paid"| K["Buyer's gain or loss"]
    L["EPS accretion"] -.->|"does not measure value"| K
    M["Many bidders and high uncertainty"] -->|"highest estimate wins"| N["Winner's curse"]
    H --> N
    N --> K
    K -->|"if loss is recognized, often later"| O["Goodwill write-down"]
    K --> P["Rank next use: reinvest, acquire, repay, return"]
    P --> Q["Unaided audit: what must be true for this price?"]
    Q -->|"test against evidence"| I
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first for | Use the second for | Failure if confused |
| --- | --- | --- | --- |
| **Enterprise value** vs **equity value** | The whole operating business, for all capital providers | The owners' claim and value per share | Debt is ignored or cash is counted twice |
| **Justified multiple** vs **peer multiple** | What the business's own growth, RONIC and risk support | What the market pays for similar economics | A borrowed number is treated as proof |
| **EV/EBITDA** vs **EV/NOPAT** | A quick screen of firms with similar asset wear and tax | Comparing value after asset wear and tax | Capital-heavy firms look cheap or are overpriced |
| **Forward** vs **trailing** multiple | Value over next year's expected profit | Value over last year's reported profit | Peer and target years do not match |
| **Standalone value** vs **maximum price** | The business without the buyer | The most this buyer can pay without losing value | All synergies may be handed to the seller |
| **Value gain** vs **EPS accretion** | Deciding whether the buyer's owners benefit | Describing the change in earnings per share | Cheap borrowing makes a bad deal look good |
| **Winner's curse** vs **goodwill write-down** | Explaining why the winning bid may be too high | Recognizing a lost accounting amount later | The loss is thought to begin at the write-down |
| **RONIC** vs **return on price paid** | Returns on new money put into operations | Returns on everything the buyer paid, premium included | A good business is mistaken for a good purchase |

### Interleaved Practice Set

> [!question] Problem 1: The "fair" share price  
> Alon Foods trades at ₱40 per share with 50 million shares. It has ₱700 million of debt and ₱200 million of cash, of which ₱50 million is needed to operate. Next year's NOPAT is ₱170 million.
>
> An analyst says, "Peers trade at 15 times forward NOPAT, so the price is fair." Those peers earn 40% on new capital. Alon's record supports only 16%. Use WACC = 10% and growth = 4%.
>
> 1. What EV/NOPAT is the market paying for Alon?
> 2. What value per share do Alon's own economics support?
> 3. At a 16% RONIC, what permanent growth does the market price require?

> [!check]- Answer & Why  
> **1. Market multiple**
>
> Spare cash is ₱150 million.
>
> $$
> EV = 40(50) + 700 - 150 = 2{,}550 \text{ million}
> $$
>
>
>
> $$
> EV/NOPAT = 2{,}550/170 = 15.0
> $$
>
> **2. Justified value**
>
> $$
> M = \frac{1 - 0.04/0.16}{0.10 - 0.04} = 12.5
> $$
>
> EV = 12.5 × 170 = ₱2,125 million. Equity = 2,125 − 700 + 150 = ₱1,575 million, or **₱31.50 per share**.
>
> **3. Implied growth**
>
> $$
> 15 = \frac{1 - g/0.16}{0.10 - g} \quad\Rightarrow\quad g \approx 5.71\%
> $$
>
> **Why:** Alon matches the peer multiple but not the peer economics. At 4% growth, a 40% RONIC supports 15 times, while 16% supports only 12.5 times. The market price needs about 5.7% growth forever, which requires separate evidence.

> [!question] Problem 2: The accretive purchase  
> A buyer offers ₱1,040 million for all shares of a target whose standalone equity is worth ₱800 million. The purchase is fully borrowed at 7%, and the tax rate is 25%. The target's net earnings are ₱70 million.
>
> Expected savings are ₱30 million a year before tax. They arrive first at the end of year 2 and then continue without growth. Their risk calls for a 10% rate. Integration costs have a present value of ₱40 million.
>
> 1. Is the deal accretive before savings and integration costs?
> 2. Does the buyer gain value?
> 3. What annual pre-tax savings would break even?

> [!check]- Answer & Why  
> **1. Accretion**
>
> After-tax interest = 1,040 × 7% × 0.75 = ₱54.6 million. Target earnings of ₱70 million exceed this by ₱15.4 million, so the deal is **accretive**.
>
> **2. Value**
>
> After-tax savings = ₱22.5 million.
>
> $$
> PV = \frac{22.5/0.10}{1.10} \approx 204.5 \text{ million}
> $$
>
> Maximum price for the shares = 800 + 204.5 − 40 = **₱964.5 million**.
>
> Buyer's gain = 964.5 − 1,040 = **−₱75.5 million**.
>
> **3. Break-even savings**
>
> The savings must cover the ₱240 million premium and ₱40 million of integration costs.
>
> $$
> \frac{0.75S}{0.10 \times 1.10} = 280 \quad\Rightarrow\quad S \approx 41.1 \text{ million}
> $$
>
> **Why:** The accretion test compares earnings with interest. It leaves out whether the premium is recovered and whether the rate reflects the risk of the cash flows.

> [!question] Problem 3: The winning bid and the later write-down  
> A target has EBITDA of ₱100 million and yearly asset wear of ₱40 million. Its asset-light peers have the same EBITDA but wear of only ₱10 million, and trade at 10 times EBITDA. The tax rate is 25%. Assume growth, RONIC and risk otherwise match.
>
> A buyer wins a crowded auction at ₱1,050 million, with no debt or cash involved. Identifiable net assets have a fair value of ₱700 million. Later, goodwill is written down by ₱200 million. NOPAT stays at its original level, and the required return is 10%.
>
> 1. What EV does a like-for-like NOPAT multiple suggest?
> 2. What goodwill is first recorded?
> 3. Did the write-down improve the acquisition?

> [!check]- Answer & Why  
> **1. Adjust the comparison**
>
> Peer NOPAT = (100 − 10) × 0.75 = ₱67.5 million. Peer EV is ₱1,000 million, so EV/NOPAT ≈ 14.81.
>
> Target NOPAT = (100 − 40) × 0.75 = ₱45 million.
>
> Suggested EV = 14.81 × 45 ≈ **₱667 million**, or about 6.7 times EBITDA.
>
> **2. Goodwill**
>
> 1,050 − 700 = **₱350 million**.
>
> **3. Effect of the write-down**
>
> - Return on the price paid: 45/1,050 ≈ **4.3%**.
> - Return on the reduced recorded amount: 45/850 ≈ **5.3%**.
>
> **Why:** Nothing operational improved. Only the denominator fell. The borrowed EBITDA multiple ignored heavier asset wear, and the crowded auction raised the chance that the most optimistic estimate would win. Both returns remain below 10%.

> [!question] Problem 4: Where should ₱500 million go?  
> A company has ₱500 million of surplus cash and four options:
>
> - **Expand:** pay ₱500 million for cash flows worth ₱600 million, with a plausible range of ₱450 million to ₱650 million.
> - **Buy back:** repurchase shares at ₱25 that are worth ₱20 each.
> - **Acquire:** pay ₱500 million for a firm worth ₱380 million alone, plus ₱90 million of net synergies.
> - **Repay debt:** gain ₱15 million in present value, mainly from lower distress risk.
>
> Management prefers the buyback because it raises EPS. Rank the options and test the ranking.

> [!check]- Answer & Why
>
| Use | Value added per peso | Base rank |
| --- | --- | --- |
| Expand | 100/500 = **+0.20** | 1 |
| Repay debt | 15/500 = **+0.03** | 2 |
| Acquire | (380 + 90 − 500)/500 = **−0.06** | 3 |
| Buy back | 20/25 − 1 = **−0.20** | 4 |
>
> **Sensitivity:** Expansion ranges from −0.10 to +0.30 per peso. Its first place is **not robust**, because repayment wins in the low case.
>
> **Decision:** Investigate the evidence behind the expansion forecast before committing. Stage the investment if possible. Choose repayment if the low case cannot reasonably be ruled out and staging is unavailable.
>
> **Why:** A buyback above worth moves wealth from remaining owners to sellers, even if fewer shares raise EPS.

### Novel Transfer Challenge

> [!question] The solar farm with an expiry date  
> A solar farm will produce ₱120 million a year of operating cash flow, after tax and reinvestment, for 10 years. It will then have no net value. The required return is 10%. It has ₱300 million of debt and ₱50 million of spare cash.
>
> Your company is one of five bidders. The deal memo says:
>
> - "Utilities trade at 10 times this cash flow, so EV is ₱1,200 million."
> - "A ₱900 million bid for the shares is therefore cheap."
> - "Borrowing at 6% makes it accretive, with first-year target earnings of ₱75 million."
>
> Maintenance synergies add ₱10 million a year after tax for the same 10 years, at the same risk. The tax rate is 25%. There are no integration costs.
>
> Audit the memo. Find the defended value, what the bid requires, the maximum price and your recommendation.

> [!check]- Answer & Why  
> **Standalone value**
>
> The 10-year annuity factor at 10% is about 6.145.
>
> - EV = 120 × 6.145 ≈ **₱737 million**
> - Equity = 737 − 300 + 50 ≈ **₱487 million**
>
> **What the bid requires**
>
> - Implied EV = 900 + 300 − 50 = ₱1,150 million
> - Required yearly cash flow without synergies = 1,150/6.145 ≈ **₱187 million**, about 56% above forecast
>
> **Maximum price**
>
> - PV of synergies = 10 × 6.145 ≈ ₱61 million
> - Maximum price for the shares ≈ 487 + 61 = **₱549 million**
> - Loss at ₱900 million ≈ **₱351 million**
>
> **Why the memo fails**
>
> - **Comparables:** long-lived utilities do not match an asset whose cash flow ends in year 10. Their multiple imports a much longer life.
> - **Accretion:** earnings of ₱75 million exceed after-tax interest of ₱40.5 million, but this says nothing about recovering the price before the cash flows stop.
> - **Auction:** five bidders make it important to bid below your estimate of value. The ₱549 million figure is a ceiling, not a target.
>
> **Recommendation:** Reject the ₱900 million bid. Bid below ₱549 million, leaving room for estimation error and a gain to your owners. Revisit the ceiling only with evidence of higher cash flow, longer life or lower risk.

**Next Steps**

- Redo Problems 1 and 2 from a blank page, writing the EV-to-equity bridge and the value test before calculating.
- For any price you meet, finish this sentence: "This is justified only if…"
- Revisit the solar farm with a 15-year life and see how far the conclusion moves.
