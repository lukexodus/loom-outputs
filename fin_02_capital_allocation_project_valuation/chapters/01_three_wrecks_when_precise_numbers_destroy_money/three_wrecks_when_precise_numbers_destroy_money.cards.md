---
deck: Learning::fin_02_capital_allocation_project_valuation
tags: [weave, ch01]
status: draft
---

Q: [Ch1 / Required Return] A venture is about as risky as a fund you expect to earn 11%. Your insured deposit pays 3%. Which rate should discount the venture's cash, and why?
A: 11%, because it is what your alternative of similar risk would earn.
Extra: Using 3% ignores the extra return you give up for comparable risk, so it overstates the value of positive future cash.

---

Q: [Ch1 / Discounting] With $r > 0$, why is a positive amount due later worth less than the same amount today?
A: A smaller sum today could earn $r$ and grow into that later amount.
Extra: Discounting runs compounding backwards to find that smaller sum.

---

Q: [Ch1 / Zero Inflation vs Zero Return] Inflation is expected to be zero. Does that make 1,000 next year equal to 1,000 today?
A: No. They are equal only if the required return is also zero.
Extra: A similar-risk alternative can still earn a positive return when prices are flat.

---

Q: [Ch1 / Negative Rates] The required return is −0.5%. Is the present value of 1,000 due in one year above or below 1,000?
A: Above: $1{,}000/0.995 \approx 1{,}005.03$.
Extra: Dividing by a number below 1 raises the value.

---

Q: [Ch1 / Uncertain Cash] In one year you receive 1,000 with probability 60%, otherwise nothing. Similar-risk alternatives earn 10%. What is the present value?
A: $600/1.10 \approx 545.45$.
Extra: The scenarios determine $C$, while the similar-risk alternative determines $r$.

---

Q: [Ch1 / Timing] You pay 100 today and receive 115 in three years. Your required return is 8%. Is the deal worth its price?
A: No. PV is about 91.29, so NPV is about −8.71.
Extra: Getting back more than you paid is not enough if it arrives too late to meet the required return.

---

Q: [Ch1 / NPV Chain] You pay 100 today for 60 in year 1 and 60 in year 2. At 10%, what is the NPV?
A: About +4.13.
Extra: Each payment is brought to today before adding, then the price is subtracted.

---

Q: [Ch1 / NPV Meaning] A stream pays back more cash than its price but has a negative NPV. What does the negative sign mean?
A: The stream is worth less than its price at your required return.
Extra: A gain in undiscounted cash can still be worse than your similar-risk alternative.

---

Q: [Ch1 / Today's Price] Why is a price paid today subtracted without being discounted?
A: It is already stated at today's date, so $t = 0$ and its factor is 1.
Extra: Only amounts at the same date can be added or subtracted.

---

Q: [Ch1 / Empty Years] Cash arrives in years 1 and 3, with nothing in year 2. Why must the second payment still use $t = 3$?
A: $t$ measures the true number of years from today, not the payment's place in the list.
Extra: Closing the gap discounts too little when $r > 0$ and overstates a positive payment.

---

Q: [Ch1 / Time Units] The required return is an effective annual rate $r$, but cash arrives monthly. What discount factor applies to month $m$?
A: $1/(1+r)^{m/12}$.
Extra: The exponent must measure time in the rate's units, here years.

---

Q: [Ch1 / Spreadsheet Chain] Your discount rate is in `B1`. Why write it as `$B$1` before filling the factor formula down?
A: To keep every row pointing to the same rate.
Extra: A relative reference moves down; if it lands on a blank cell, the rate reads as zero and the factor becomes 1.

---

Q: [Ch1 / False Precision] A valuation built on a guessed growth rate reports a result to the cent. What do the cents show about its accuracy?
A: Nothing. Finer output detail does not improve the input behind it.
Extra: Repeating the same calculation also repeats its errors.

---

Q: [Ch1 / More Rows] An analyst splits each forecast year into 12 monthly rows. When could this make the valuation more accurate?
A: When the monthly detail brings better evidence, such as observed seasonal patterns.
Extra: Spreading the same annual guess across more rows adds detail without adding knowledge.

---

Q: [Ch1 / Assumption vs Output] Year-5 cash is calculated by formula from a growth rate someone typed in. Does the formula provide evidence for that year-5 figure?
A: No. It is a computed output that depends on an unproved assumption.
Extra: Correct arithmetic shows what follows from the input, not whether the input is true.

---

Q: [Ch1 / First-Year Cash] Every future cash flow is built from year-1 cash using fixed growth rates. If year-1 cash rises 10%, how much does the stream's present value rise?
A: 10%.
Extra: Every cash flow scales equally, but NPV can change by a different percentage because the price does not scale.

---

Q: [Ch1 / Horizon Sensitivity] Why can the same change in growth cause a larger value swing over a longer forecast horizon?
A: The gap between the growth paths compounds over more years.
Extra: Discounting reduces the weight of distant differences but does not erase them.

---

Q: [Ch1 / Discount-Rate Sensitivity] The required return rises from 8% to 10%. Which loses a larger share of its present value: a payment due in year 2 or in year 10?
A: The year-10 payment.
Extra: The higher rate compounds in the denominator for more periods.

---

Q: [Ch1 / Sensitivity Habit] Why predict the direction and rough size of a value change before altering a model input?
A: So a surprising result can expose a model error or a mistaken expectation.
Extra: Holding other inputs fixed lets you attribute the change to the one you moved.

---

Q: [Ch1 / Good Company vs Good Investment] A firm is excellent and worth 500 on its own. You pay 700. What must justify the other 200?
A: Extra cash from the combination with a present value of at least 200.
Extra: The quality already reflected in standalone value cannot be counted again to justify the premium.

---

Q: [Ch1 / Who Gets the Gain] The acquisition premium exactly equals the present value of the synergies. How much of the synergy value does the buyer keep?
A: None; the seller captures it all.
Extra: The buyer pays today for the full value of what it hopes to create.

---

Q: [Ch1 / Delayed Synergies] A buyer pays a premium of 200 and expects one synergy payment in year 3. At 10%, what payment is needed to justify the premium?
A: 266.20.
Extra: $200 \times 1.1^3 = 266.20$; a later payment must be larger to have the same present value.

---

Q: [Ch1 / Full Plan vs Shortfall] The premium is 200. Synergies have a present value of 260 if the plan succeeds and 80 if it falls short, with equal chances. Is the premium justified?
A: No. Expected value is 170, leaving an expected NPV of −30 on the premium.
Extra: Success covering the price does not make up for an insufficient scenario-weighted value.

---

Q: [Ch1 / Non-Recourse Debt] A toll-road project company defaults on a non-recourse loan. Can lenders claim its parent company's other assets on that loan?
A: No. Their claim is against the project company only.
Extra: A separate parent guarantee would change the exposure.

---

Q: [Ch1 / Priority vs Recovery] A lender is paid first and is owed 100, but only 60 is available. How much can payment priority deliver?
A: At most 60.
Extra: Priority sets who is paid before whom; it cannot create cash.

---

Q: [Ch1 / Forecast and Debt] Why can an optimistic traffic forecast endanger lenders as well as owners?
A: It can support a loan too large for the actual traffic to repay.
Extra: Thin traffic first wipes out the owners' stake, then leaves lenders exposed to the remaining shortfall.

---

Q: [Ch1 / Public Exposure] A private firm runs a toll road, but the government guarantees revenue of 80 a year. Revenue is 50. Who bears the 30 gap under the guarantee?
A: The government, and therefore potentially taxpayers.
Extra: Private operation does not transfer risks that public guarantees retain.

---

Q: [Ch1 / Concession Boundary] A toll-road concession lasts 30 years, but the operator's model includes tolls through year 35. When would years 31–35 be valid?
A: Only if the contract grants the operator rights to that later cash, such as through an extension.
Extra: The asset can keep earning after the operator's right to its earnings has ended.

---

Q: [Ch1 / Load-Bearing Assumption] Base NPV is +100. Over believable ranges, input A gives NPV from +60 to +400, while input B gives −20 to +130. Which is load-bearing for the accept/reject decision?
A: Input B, because a believable change in it reverses the decision.
Extra: A larger numerical swing matters less to this decision if it never crosses zero.

---

Q: [Ch1 / Reverse-Solving] A price of 900 buys the same cash amount at the end of years 1 and 2. At 10%, what yearly amount must be true?
A: About 518.57.
Extra: Set value equal to price: $C(1/1.1 + 1/1.1^2) = 900$.

---

Q: [Ch1 / Solving Method] When reverse-solving for a growth rate that sits inside several powers, what practical method can you use?
A: Try different rates until value equals price.
Extra: Rearranging is simpler when the unknown is a common multiplier.

---

Q: [Ch1 / One Unknown] Why can't one price equation by itself pin down both required cash flow and required growth?
A: Many combinations of the two can produce the same price.
Extra: Fix one using stated evidence, then solve for the other and record what was held fixed.

---

Q: [Ch1 / Testing the Implied Number] Reverse-solving says a toll road needs 40,000 paying vehicles a day. What should you do next?
A: Test that requirement against real evidence, such as traffic on comparable roads and road capacity.
Extra: An implied number becomes useful when it can be challenged in real-world terms.

---

Q: [Ch1 / Assumption Ledger] An analyst records the required sales figure but not the fixed margin used to derive it. Why is the ledger incomplete?
A: The required sales figure depends on that margin.
Extra: A reverse-solved answer is only as sound as the inputs held fixed.

---

Q: [Ch1 / Believable vs Proven] A price's required sales level passes your evidence check. Have you proved the deal is good?
A: No. Only that particular challenge has failed to defeat it.
Extra: Other load-bearing assumptions may still be wrong.
