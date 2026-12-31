---
deck: Learning::fin_03_credit_markets_interest_rates_risk
tags: [weave, ch03]
status: draft
---

Q: [Ch03 / Single-payment shortcut] A zero matures in 10 years and yields 5% (annual compounding). Estimate its percentage price change if the yield rises 10 bp.
A: About $-\dfrac{10}{1.05}\times 0.001 \approx -0.95\%$.
Extra: Divide maturity by $(1+y)$ and enter 10 bp as 0.001; this is a small-move estimate, not an exact reprice.

---

Q: [Ch03 / Single-payment shortcut] Why does the same small yield rise cut a long zero's price by a larger percentage than a short zero's, at the same starting yield?
A: The higher discount rate compounds over more years, so $T/(1+y)$ is larger.
Extra: Face value changes the money lost, not the percentage lost.

---

Q: [Ch03 / Credit vs rate risk] A colleague says a long AAA bond cannot lose much value because default is very unlikely. What is the flaw?
A: A high rating speaks to repayment risk, while the price can still fall sharply when yields rise.
Extra: Check rate sensitivity (duration and DV01) separately from the rating.

---

Q: [Ch03 / Macaulay duration] A 2-year bond priced at 100 pays a 10% annual coupon and yields 10%. What is its Macaulay duration?
A: About 1.91 years: $\dfrac{9.09}{100}(1)+\dfrac{90.91}{100}(2)$.
Extra: The weights are each payment's share of present value, not its share of undiscounted cash.

---

Q: [Ch03 / Duration vs maturity] Two bonds have the same maturity and yield, but one pays a higher coupon. Which has the shorter duration, and why?
A: The higher-coupon bond, because more of its present value arrives early.
Extra: Duration equals maturity for a zero-coupon bond, which has only one payment date.

---

Q: [Ch03 / Duration and yield] Why does a coupon bond's duration shorten when its yield rises?
A: Distant payments lose proportionally more present value, shifting weight toward early dates.
Extra: A zero's Macaulay duration does not shift this way because all its weight stays on one date.

---

Q: [Ch03 / Macaulay vs modified] Which duration measures approximate percentage price sensitivity to yield: Macaulay or modified?
A: Modified duration, $D_{mac}/(1+y)$.
Extra: Macaulay duration is a value-weighted payment time in years; the formula here assumes annual compounding.

---

Q: [Ch03 / Portfolio duration] A portfolio holds USD 9M at modified duration 2 and USD 1M at modified duration 12. What is its modified duration?
A: $(9\times2+1\times12)/10=3$.
Extra: Weight by market value; a simple average would give 7 and badly overstate the exposure.

---

Q: [Ch03 / DV01] Position A is USD 10M at modified duration 2; B is USD 3M at modified duration 9. Which carries more parallel-rate risk?
A: B, with DV01 of USD 2,700 against USD 2,000 for A.
Extra: Exposure depends on duration times market value, so neither size nor duration alone settles it.

---

Q: [Ch03 / Signed DV01] A book has a long position with DV01 of +USD 5,000 and a hedge with DV01 of −USD 3,000. Estimate the result of a 10 bp parallel rise.
A: A loss of about USD 20,000: net DV01 of +2,000 times 10.
Extra: A position that gains when yields rise has negative DV01.

---

Q: [Ch03 / DV01 inputs] Why is DV01 calculated from market value instead of face value?
A: The percentage price sensitivity applies to what the position is worth now.
Extra: A bond far from par would have its money exposure misstated if face value were used.

---

Q: [Ch03 / Convexity correction] A 20-year zero at 4% has $D_{mod}\approx19.23$ and $C\approx388$. Estimate its price change for a 100 bp rise using both.
A: About $-19.23\%+1.94\%=-17.29\%$.
Extra: Exact repricing gives about −17.42%, so the correction greatly reduces the error but does not remove it.

---

Q: [Ch03 / Large shocks] Why does the straight-line duration estimate deteriorate quickly as the yield move grows?
A: The omitted curvature term scales with $(\Delta y)^2$, so doubling the move roughly quadruples it.
Extra: Higher-order terms also remain, so reprice exactly for long bonds or large shocks.

---

Q: [Ch03 / Convexity sign] For a long position in a plain fixed-payment bond, how does a duration-only estimate err after a large rise or fall in yield?
A: It overstates the loss on a rise and understates the gain on a fall.
Extra: The squared correction is positive in both directions; a short position reverses the effect on your P&L.

---

Q: [Ch03 / DV01-matched hedge] You are long a more convex position and short a less convex one with equal DV01. What leftover P&L should a large parallel move produce in either direction?
A: A gain, to second-order approximation.
Extra: Matching DV01 cancels the initial slope, not the difference in curvature; curve twists can change the result.

---

Q: [Ch03 / Prepayment and extension] Why can a rise in rates lengthen a mortgage bond's duration?
A: Borrowers refinance less, pushing principal repayment later.
Extra: The sensitivity rises just as rates are moving against the holder, which deepens losses.

---

Q: [Ch03 / Negative convexity] Why does a mortgage bond typically gain less than a comparable plain bond when rates fall?
A: Borrowers refinance more, returning principal early and shortening duration.
Extra: The borrower's right to repay limits the holder's upside.

---

Q: [Ch03 / Positive vs negative convexity] For equal-sized yield moves up and down, what P&L asymmetry identifies negative convexity?
A: The loss from the rise exceeds the gain from the fall.
Extra: A plain long bond has the opposite asymmetry.

---

Q: [Ch03 / Hedging prepayment risk] A long mortgage position is DV01-hedged by shorting plain bonds. After rates rise and mortgage duration extends sharply, how is the hedge likely mismatched?
A: It is now too small, leaving the book exposed to further rate rises.
Extra: This assumes extension outweighs the effect of the lower market value on DV01; recompute both sides.

---

Q: [Ch03 / Forced selling] How can withdrawals turn a fund's unrealised bond losses into a self-reinforcing problem?
A: Forced sales lock in losses, which can prompt more withdrawals and more sales.
Extra: In a run, cash trouble can damage the fund's worth, so the two cannot be judged separately.

---

Q: [Ch03 / Curve buckets] A book is long 2-year risk (DV01 +USD 1,000) and short 10-year risk (DV01 −USD 1,000). The 2-year yield rises 5 bp and the 10-year rises 25 bp. Estimate the P&L.
A: A gain of about USD 20,000: −5,000 on the 2-year and +25,000 on the 10-year.
Extra: Total DV01 is zero, but the book still has exposure to the curve's slope.

---

Q: [Ch03 / Parallel vs slope risk] With two buckets and zero total DV01, what kind of rate move drives the first-order P&L?
A: The change in the spread between the two bucket yields.
Extra: Equal moves cancel; steepening and flattening produce opposite P&L signs.

---

Q: [Ch03 / Coupon bucketing] Why should a coupon bond's DV01 not all be assigned to its maturity bucket?
A: Each coupon is exposed to the rate for its own payment date.
Extra: Lumping everything at maturity can hide curve exposure or suggest a hedge that is not there.

---

Q: [Ch03 / Hedge cash timing] A hedge offsets an asset's value changes but requires daily margin. Why can it still cause trouble?
A: Cash may be due on the hedge before the offsetting asset gain can be turned into cash.
Extra: Test who must pay cash when, in addition to net value.

---

Q: [Ch03 / Scope of rate measures] A bond's duration and convexity look modest. Why does this not establish that it is safe to hold?
A: These yield-based measures do not tell you whether the borrower will pay.
Extra: Credit risk needs its own assessment alongside rate sensitivity.
