---
deck: Learning::fin_02_capital_allocation_project_valuation
tags: [weave, ch00]
status: draft
---

Q: [Ch0 / Percent Multipliers] Why can't you add successive percent changes to get the total change?

A: Each rate applies to a different base, so the multipliers must be multiplied.

Extra: Adding the rates assumes every change is measured against the original start.

---

Q: [Ch0 / Percent Multipliers] A volume falls 20% and then rises 20%. What is the net percent change?

A: Down 4%, since 0.80 × 1.20 = 0.96.

Extra: The 20% recovery is earned on a smaller base than the 20% loss.

---

Q: [Ch0 / Percent Multipliers] A price is 500 after a 25% increase. What was it before?

A: 500 ÷ 1.25 = 400.

Extra: Taking 25% off 500 gives 375 because it uses the end value as the base.

---

Q: [Ch0 / Percent Multipliers] Sales move from 80 to 68. What is the percent change?

A: −15%, since 68 ÷ 80 − 1 = −0.15.

Extra: This form of the rate calculation assumes a positive starting value.

---

Q: [Ch0 / Percent Multipliers] A margin rises from 10% to 12%. How does the change in percentage points differ from the percent change?

A: It is up 2 percentage points, which is a 20% increase relative to the original margin.

Extra: Ask "of what?": the 20% is measured against the starting margin of 10%.

---

Q: [Ch0 / Compounding] An amount grows from 100 to 144 in two years. What is its annualized growth rate?

A: 20%, since (144 ÷ 100)^(1/2) − 1 = 0.20.

Extra: Dividing the 44% total by 2 gives 22%, which would overshoot 144 when compounded.

---

Q: [Ch0 / Compounding] How many growth periods run from year-end 2021 to year-end 2026?

A: Five.

Extra: Count the jumps (2026 − 2021), not the six year labels.

---

Q: [Ch0 / Compounding] Why does 10% annual growth for ten years give about 159% total growth instead of 100%?

A: Each year's 10% also applies to all the growth accumulated before it.

Extra: The total multiplier is 1.10^10, or about 2.59.

---

Q: [Ch0 / Compounding] A value rises 50% in Year 1 and falls 50% in Year 2. Why is its 0% simple average rate misleading?

A: The value actually ends 25% lower, so the average does not rebuild the end figure.

Extra: The annualized rate is √0.75 − 1, about −13.4%.

---

Q: [Ch0 / Compounding] How do you check a calculated annualized growth rate?

A: Compound it forward from the start for every period and confirm that it lands on the end figure.

Extra: This checks the arithmetic, not whether the forecast end figure is believable.

---

Q: [Ch0 / Spreadsheet Formulas] What question tells you that a number needs its own input cell?

A: "Could someone change this number?"

Extra: Typing it once lets every dependent result update from the same source.

---

Q: [Ch0 / Spreadsheet Formulas] B1 holds a growth rate, B4 holds starting revenue, and B5 contains `=B4*(1+B1)`. What should B5 contain before you copy it down?

A: `=B4*(1+$B$1)`

Extra: The prior-year revenue reference should move, while the shared rate reference should stay fixed.

---

Q: [Ch0 / Spreadsheet Formulas] A fee is 30% of the cash in B2 but can never exceed 50. What formula calculates it?

A: `=MIN(30%*B2,50)`

Extra: `MIN` creates a ceiling; in a working model, the 30% and 50 belong in input cells.

---

Q: [Ch0 / Spreadsheet Formulas] A fee is 2% of the sales in B2 but can never be less than 10. What formula calculates it?

A: `=MAX(2%*B2,10)`

Extra: `MAX` creates a floor; in a working model, the 2% and 10 belong in input cells.

---

Q: [Ch0 / Spreadsheet Formulas] A formula gives the expected answer today. Why should you still change its input as a test?

A: A typed-in number can match today but fail to update when the input changes.

Extra: A correct-looking output and no error message do not prove the cells are linked.

---

Q: [Ch0 / Debt vs Equity] What separates a lender's claim from an owner's claim on a firm's cash?

A: The lender has a fixed, promised claim; the owner has the residual after prior claims.

Extra: A promise does not guarantee payment if the cash is insufficient.

---

Q: [Ch0 / Debt vs Equity] A forecast shows owners receiving 8 each year. Why is that not a debt-like entitlement?

A: A forecast is an expectation, not a promise of a fixed payment.

Extra: Owners' claim depends on what remains after prior claims.

---

Q: [Ch0 / Seniority] Cash is 80. A senior lender is promised 60 and a junior lender 40. How much does the junior lender receive?

A: 20.

Extra: The senior claim is filled first, so the junior lender bears the 20 shortfall.

---

Q: [Ch0 / Residual Claim] Debt is promised 100. Why does a fall in cash from 150 to 120 hit owners proportionally harder than the fall in total cash?

A: The lender still receives 100, so owners absorb the full 30 drop on a residual of only 50.

Extra: Cash falls 20%, but the owners' amount falls 60%, from 50 to 20.

---

Q: [Ch0 / Operating Lines] Revenue rises from 200 to 300 while operating profit rises from 40 to 45. What happens to operating margin?

A: It falls from 20% to 15%.

Extra: A larger profit amount can still be a smaller share of revenue.

---

Q: [Ch0 / Operating Lines] Operating profit is 80 and the tax rate is 25%. What is operating profit after tax?

A: 80 × (1 − 0.25) = 60.

Extra: This figure is measured before lender and owner payments, and it is not the same as cash.

---

Q: [Ch0 / Running vs Funding] Why is a payment to a lender kept out of operating costs?

A: It pays for funding the business, not for running it.

Extra: The separation lets you assess operations apart from how they are financed.

---

Q: [Ch0 / Operating Lines] A business case says "sales are up." What should you ask next before judging the improvement?

A: "By how much did costs go up?"

Extra: Higher sales can coexist with lower operating profit or a lower margin.

---

Q: [Ch0 / Profit vs Cash] A firm records a sale of 100 in December and is paid in February. How much cash does that sale bring in during December?

A: Zero.

Extra: The sale can count toward December profit while the money is still owed by the customer.

---

Q: [Ch0 / Profit vs Cash] Why can growth increase the cash need of a profitable firm that pays costs before collecting from customers?

A: Each increase in activity ties up more cash before the related receipts arrive.

Extra: Bills depend on cash available on their due date, not on reported profit.

---

Q: [Ch0 / Asset Spending] A machine is bought outright for 500 and depreciated by 100 a year for five years. Ignoring tax and other costs, what is its cash outflow in Year 2?

A: Zero.

Extra: Year 2 still shows a 100 depreciation charge, but the money left at purchase.

---

Q: [Ch0 / Depreciation] How can depreciation affect cash even though it is not itself a payment?

A: Where it is tax-deductible, it can reduce the tax paid.

Extra: The deduction used for tax can differ from the depreciation shown in the accounts.

---

Q: [Ch0 / Weighted Averages] There is a 60% chance of gaining 100 and a 40% chance of losing 50. How do the most likely result and the weighted average differ?

A: The most likely result is a gain of 100; the weighted average is a gain of 40.

Extra: The average is 0.60 × 100 + 0.40 × (−50), so the loss must keep its minus sign.

---

Q: [Ch0 / Scenarios] Cash will be 40 or 160 with equal probability, and a lender is promised 100. What is the lender's expected payment?

A: 0.50 × 40 + 0.50 × 100 = 70.

Extra: Applying the payment limit to average cash of 100 would wrongly give 100.

---

Q: [Ch0 / Scenarios] Why must a payment cap or floor be applied inside each scenario before averaging?

A: The rule may bind in some scenarios and not others, which averaging the inputs first can hide.

Extra: In general, the average of the payments differs from the payment on the average.

---

Q: [Ch0 / Sanity Check] Scenario values range from 20 to 90, but a model reports a weighted average of 130. What does this tell you?

A: There is an error in the calculation or its inputs.

Extra: With non-negative weights totaling 100%, the average must lie between the minimum and maximum.

---

Q: [Ch0 / Percentage Bases] One division earns a 10% margin on revenue of 900 and another 50% on revenue of 100. What is the combined margin?

A: 14%, since (90 + 50) ÷ 1,000 = 0.14.

Extra: The simple average of 30% ignores that the two margins have different revenue bases.

---

Q: [Ch0 / Base Case] A business case shows a single "base case" value. What must you establish before treating it as an expected value?

A: Whether it is one scenario or a probability-weighted result across scenarios.

Extra: The most likely case can sit well away from the weighted average when outcomes are uneven.
