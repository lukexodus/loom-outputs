---
deck: Learning::fin_03_credit_markets_interest_rates_risk
tags: [weave, ch02]
status: draft
---

Q: [Ch2 / Bond as a bundle] Why can a fixed coupon bond be priced as a set of zero-coupon bonds?
A: Each promised payment is a separate claim on cash at one date, so each can be valued alone and the values added.
Extra: The final row includes both the last coupon and the principal.

---

Q: [Ch2 / Discounting] A bond pays 5 in one year and 105 in two. Why is it wrong to value it at 110 when discount rates are positive?
A: Future cash is worth less today, so each payment must be discounted before adding.
Extra: The simple total ignores timing and therefore overstates the price.

---

Q: [Ch2 / Coupon rate vs discount rate] A bond's discount rate rises but its contract is unchanged. Which changes: the cash paid or its value today?
A: Its value today falls. The cash paid stays the same.
Extra: The coupon rate sets the cash flows, while the discount rate converts them into present value.

---

Q: [Ch2 / Pricing transfer] Face value 100, annual coupon 5, two years remaining, discount rate 10% for both dates. What is the price?
A: $5/1.10 + 105/1.10^2 \approx 91.32$
Extra: It trades below face because the 5% coupon pays less than the 10% required rate.

---

Q: [Ch2 / Pricing check] How can rolling a calculated bond price forward reveal a pricing error?
A: Grow the balance at the discount rate and subtract each payment. It should finish at zero, apart from rounding.
Extra: The price is exactly the starting amount that funds every promised payment at that rate. This check does not catch a wrong payment schedule.

---

Q: [Ch2 / Yield to maturity] You know a bond's market price and promised payments. What does solving for its yield to maturity find?
A: The single rate that makes the total present value of those payments equal the market price.
Extra: It summarizes the price paid and is not a separate rate for each payment date.

---

Q: [Ch2 / Price and yield] Why does a higher yield lower the price of a bond with fixed positive payments?
A: Every payment is divided by a larger discount factor, so every present value falls.
Extra: This direct argument assumes the payments do not change when the yield changes.

---

Q: [Ch2 / Inverse-link boundary] Why can't you apply the fixed-bond price fall directly to a floating-rate bond when market rates rise?
A: Its coupons may rise too, so both the cash flows and the discount rates can change.
Extra: The net price effect depends on reset timing and on any change in the required spread.

---

Q: [Ch2 / Discount vs premium] A level-coupon bond has a 4% coupon rate and a 6% yield on a coupon date. Is it priced above or below face, and why?
A: Below face, because the price discount makes up for a coupon that is less than the required yield.
Extra: Coupon equal to yield gives par, and coupon above yield gives a premium.

---

Q: [Ch2 / Yield vs realized return] You buy a 10-year bond at a 5% yield, then sell after one year when its yield is much higher. Why might you earn far less than 5%?
A: The higher yield lowers the sale price, which can outweigh the coupon income.
Extra: Yield to maturity is not a guaranteed holding-period return.

---

Q: [Ch2 / Reinvestment] A bond is held to maturity and never defaults, but its coupons are reinvested below the original yield. How does the realized compound return compare with that yield?
A: It is lower.
Extra: Earning the yield on the whole investment to maturity requires reinvesting coupons at that same rate.

---

Q: [Ch2 / Credit risk vs rate risk] Why can an AAA-rated bond still suffer a large price fall?
A: The rating speaks to default risk, while the price also falls when the required yield rises.
Extra: A very safe long-dated bond can be highly rate-sensitive.

---

Q: [Ch2 / Forced sale] A bank must sell bonds priced below their book value. Through what mechanism can this reduce reported equity?
A: The sale realizes the loss, which is charged against equity if it was not already recognized there.
Extra: The fall in market value happened before the sale, even if the accounts had not yet shown it.

---

Q: [Ch2 / Maturity sensitivity] Two default-free zero-coupon bonds mature in 2 and 10 years. Both yields rise from 4% to 5%. Which loses the larger percentage, and why?
A: The 10-year, because the higher discount rate compounds over more years: about 9.1% versus 1.9%.
Extra: Equal freedom from default does not mean equal rate risk.

---

Q: [Ch2 / Repricing one payment] A single payment is due in $t$ years and its yield moves from $y_{old}$ to $y_{new}$. What fraction of its price is lost?
A: $1-\left(\dfrac{1+y_{old}}{1+y_{new}}\right)^t$
Extra: A negative result is a gain. The formula does not directly apply to a bundle with several payment dates.

---

Q: [Ch2 / Coupon sensitivity] Two bonds have the same maturity and yield. Why does the lower-coupon bond usually have the larger percentage price move?
A: More of its value arrives late, mainly through the final principal payment.
Extra: A higher coupon moves value earlier, where a yield change compounds over less time.

---

Q: [Ch2 / Maturity boundary] When can "the longer bond with the same coupon and yield is always more sensitive" fail?
A: For some very long coupon bonds priced far below face.
Extra: The rule does hold for zero-coupon bonds, where a longer maturity always means greater sensitivity.

---

Q: [Ch2 / Conflicting effects] Bond A has both a longer maturity and a higher coupon than Bond B. How do you decide which is hurt more by a yield rise?
A: Reprice both at the new yields and compare percentage changes.
Extra: Longer maturity and higher coupon usually push sensitivity in opposite directions.

---

Q: [Ch2 / Percentage vs money loss] A bond priced at 50 loses 5, while one priced at 120 loses 8. With the same money invested in each, which position loses more?
A: The bond priced at 50, which loses 10% against about 6.7%.
Extra: Loss per bond misleads when prices differ. Convert to percentages, then apply the amount held.

---

Q: [Ch2 / Hedge and cash timing] A firm's hedge offsets its bond losses in value. Why can the firm still run into trouble?
A: The hedge can demand margin cash before the offsetting gain is available as cash.
Extra: Matching values does not guarantee matching payment dates.

---

Q: [Ch2 / Liquidity vs solvency] A firm owes 92 and its assets would now fetch only 90. Why is calling this "only a liquidity problem" wrong on a market-value basis?
A: Its assets are worth less than its debts, so it also has a solvency problem.
Extra: A liquidity problem concerns getting cash in time, and it can exist even when assets exceed debts.

---

Q: [Ch2 / Yield curve comparability] Why should a yield curve meant to show the effect of time avoid mixing government and risky corporate debt?
A: Differences in default risk would be mixed in with differences in payment date.
Extra: The borrowers being compared should also be paying in the same currency.

---

Q: [Ch2 / Curve pricing] A bond pays 5 in year 1 and 105 in year 2. The single-payment rates are 3% and 4% a year. What is its price?
A: $5/1.03 + 105/1.04^2 \approx 101.93$
Extra: Each payment uses the rate for its own date, not one rate chosen for the whole bond.

---

Q: [Ch2 / Single-payment rate vs coupon-bond yield] Why shouldn't you automatically use a published 10-year coupon-bond yield to discount one payment due in 10 years?
A: It is a single summary rate across several payment dates and can differ from the 10-year single-payment rate.
Extra: Check what kind of rate a published curve reports before using it.

---

Q: [Ch2 / Funding squeeze] A bank funds fixed-rate loans with short-term borrowing. Why does a rise in short rates squeeze its margin?
A: Funding costs reprice upward while loan income stays fixed.
Extra: Slow-moving deposit rates can soften the squeeze as long as depositors stay.

---

Q: [Ch2 / Inversion boundary] The curve is inverted. Why does that alone not tell you whether a 10-year bond's price has fallen?
A: Inversion describes today's shape, while price changes depend on how the relevant rates moved.
Extra: A curve can become inverted while long rates fall and long bond prices rise.

---

Q: [Ch2 / Contagion] How can one institution's loss of funding put pressure on others holding similar assets?
A: Forced sales push asset prices down, which lowers the value of the others' holdings.
Extra: The spread is possible rather than automatic and depends on exposures, liquidity and equity buffers.
