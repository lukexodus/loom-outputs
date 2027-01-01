---
deck: Learning::semiconductors_cyberphysical_automation
tags: [weave, ch08]
status: draft
---

Q: [Capital Bets / Payback: net gain] A pitch divides an automation cell's price by the wages it saves. Why is that not yet a payback estimate?

A: Only what remains after yearly running costs recovers the price, and wages saved may not be the only gain.

Extra: Rebuild both sides of the ledger against a stated alternative.

---

Q: [Capital Bets / Payback: application] Hypothetical: a cell costs 600k, saves 250k in wages per year and adds 100k in yearly running costs. There are no other changes. What is the payback?

A: 4 years: 600k / (250k − 100k).

Extra: Dividing by wages alone gives 2.4 years because it ignores the running costs.

---

Q: [Capital Bets / Payback: unequal years] A project costs 500k and nets 100k, 200k, then 400k. In which year does it pay back, and why can't you divide by the first year's net?

A: During year 3. Yearly gains differ, so you need a running total (100k, 300k, 700k).

Extra: Saying "2.5 years" also assumes year 3's money arrives evenly through the year.

---

Q: [Capital Bets / Payback vs total gain] Two 300k projects: A nets 150k per year for 3 years, and B nets 100k per year for 8 years. Which pays back sooner, and which has the larger undiscounted net gain?

A: A pays back sooner (2 vs 3 years). B gains more (500k vs 150k).

Extra: Payback ignores everything after recovery; compare NPVs before choosing.

---

Q: [Capital Bets / Payback: double counting] An installation stop is already included in the up-front cost. Why not also deduct it as yearly downtime?

A: It is the same loss, so it would be counted twice.

Extra: Recurring downtime is a separate item and still belongs in the yearly figures.

---

Q: [Capital Bets / Discounting: direction] With a positive rate r, why do you divide by (1+r) to bring next year's cash to today?

A: Today's money grows by a factor of (1+r) in a year, so going backward reverses that step.

Extra: For n years at a constant rate, divide by (1+r)^n.

---

Q: [Capital Bets / Discounting: compounding] At 10%, what is 100 received in 3 years worth today, and what is wrong with answering 70?

A: About 75.13 (100 / 1.1³). The answer 70 subtracts r × n instead of dividing by compounded growth.

Extra: Cash paid or received today is not discounted.

---

Q: [Capital Bets / Payback vs NPV] You pay 100 today and receive 105 in one year. The discount rate is 10%. You get your money back, so why decline?

A: NPV is about −4.55, so it is worse than the alternative earning 10%.

Extra: Recovering the nominal amount does not cover the cost of waiting.

---

Q: [Capital Bets / NPV: ramp slip] A ramp slips, so the same positive cash flows arrive later. What happens to NPV at a positive discount rate?

A: It falls.

Extra: Later cash is divided by more factors of (1+r), even if the undiscounted total is unchanged.

---

Q: [Capital Bets / NPV: what it claims] What does a positive NPV fail to establish on its own?

A: That the forecast behind it is true.

Extra: It means "better than the alternative at rate r" only if the forecast holds.

---

Q: [Capital Bets / Depreciation in NPV] You already counted a tool's purchase price when it was paid. Why not subtract its depreciation too?

A: Depreciation spreads that same capital across the books; it is not a second cash payment.

Extra: This chapter's simplified treatment leaves out tax effects.

---

Q: [Capital Bets / Utilization: application] A fab has a fixed bill of 900M per year and a per-wafer cost of 1,000. What is the cost per wafer at 300k wafers and at 200k wafers?

A: 4,000 and 5,500.

Extra: Fewer wafers means each one carries more of the fixed bill.

---

Q: [Capital Bets / Yield: application] A processed wafer costs 5,000 and has 500 dies. What happens to cost per good die if yield falls from 80% to 50%?

A: It rises from 12.50 to 20.

Extra: The wafer cost is spread over 250 good dies instead of 400.

---

Q: [Capital Bets / Automation: required volume] Automation adds 40M per year in fixed cost and saves 200 per wafer. With nothing else changing and no discounting, what yearly volume covers the added cost?

A: 200,000 wafers.

Extra: Below that volume, the savings do not cover the added yearly fixed bill.

---

Q: [Capital Bets / Utilization: boundary] Why is planning on 100% utilization risky for a fab line?

A: Queues of unfinished wafers tend to grow sharply as a line approaches full load.

Extra: Treating full capacity as reachable is a simplification.

---

Q: [Capital Bets / Flip point: application] You pay 500 today for three equal yearly net gains, discounted at 10%. What yearly gain flips the decision?

A: About 201, where NPV equals zero.

Extra: 500 / 2.487 ≈ 201; the result holds only for the stated cost, duration and rate.

---

Q: [Capital Bets / Linked scenarios] Why can testing yield and ramp delay separately miss a serious risk?

A: A shared cause may worsen both at once.

Extra: Move inputs together only when you can state the causal link.

---

Q: [Capital Bets / Swings vs scenario] Why rerun the model for a combined scenario instead of adding the individual NPV swings?

A: Inputs can interact, so their combined effect need not equal the sum.

Extra: Each swing also depends on how credible its input range is.

---

Q: [Capital Bets / Thesis-killer] Which features of an input should prompt you to examine it as a possible thesis-killer?

A: Little room before the answer flips, combined with weak supporting evidence.

Extra: A detailed spreadsheet does not strengthen weak evidence.

---

Q: [Capital Bets / Sales constraint] In matching units, fab supply is 100k, packaging supply is 60k and demand is 80k. What does expanding only the fab do to sales?

A: Nothing: sales remain 60k because packaging binds.

Extra: Removing a limit pays only while that limit binds.

---

Q: [Capital Bets / Series uptime] Three stations in series have no buffers, and each is independently up 95% of the time. What line uptime does the simple model give?

A: About 85.7% (0.95³).

Extra: Any one stopped station stops the line, so the uptimes multiply.

---

Q: [Capital Bets / Light dose trade-off] A pitch raises light dose to reduce random defects. What opposing effect must the value case include?

A: Slower printing.

Extra: A yield gain can be offset if printing is the step that limits output.

---

Q: [Capital Bets / Control: noise] Why can correcting a process for pure random noise make its spread larger?

A: The controller chases errors that would not have repeated and adds new variation.

Extra: This applies to pure noise; a persistent bias is a different problem.

---

Q: [Capital Bets / Averaging: noise vs bias] A sensor reads consistently high and is also noisy. What can more averaging improve, and what remains?

A: It can reduce random noise, but the bias remains.

Extra: The price of more averaging is more lag.

---

Q: [Capital Bets / Digital twin boundary] A digital twin is updated with live data. Why does this not validate its predictions under a new operating condition?

A: Tuning to data does not show that the model's physics is complete.

Extra: Trust a model only within conditions where it has been checked.

---

Q: [Capital Bets / Stage vs invest] What must be true of the first payment for "stage" to be a useful verdict?

A: It must be able to answer the open question that blocks the larger commitment.

Extra: State the result that would lead you to continue or stop.

---

Q: [Capital Bets / Die yield: application] Using Y = e^(−AD) with D = 0.5 defects/cm², what happens to yield when die area A doubles from 1 to 2 cm²?

A: It falls from about 61% to 37%.

Extra: The model assumes simple random defects; clustered or design-related defects can break it.

---

Q: [Capital Bets / Chiplets trade-off] Chiplets improve die yield. Why is that insufficient to show that the product is a better investment?

A: Added assembly steps and dependence on packaging supply can offset the gain.

Extra: Compare the cost and output of good finished products, not only good dies.

---

Q: [Capital Bets / Moving bottleneck] Three serial steps can process 100, 70 and 90 wafers per hour. What is line capacity after doubling the second step?

A: 90 wafers per hour; the third step now binds.

Extra: Recheck the limits after every fix.

---

Q: [Capital Bets / Automation in high-mix work] A pitch shows large labor savings from automating a line with many product types. Which challenge would you make before accepting the gain?

A: Ask whether changeovers, exceptions and retooling could outweigh the labor savings.

Extra: More automation creates value only if the net gain justifies its capital.

---

Q: [Capital Bets / Unknown limit] You cannot estimate a limit that could reverse your investment call. Should you treat it as passed?

A: No. Request the evidence and lower your confidence.

Extra: Missing evidence leaves the question open; it is not support for the claim.
