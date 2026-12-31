---
deck: Learning::fin_03_credit_markets_interest_rates_risk
tags: [weave, ch05]
status: draft
---

Q: [Default Arithmetic / LGD] A borrower owes 200 at default and the expected recovery rate is 40%. How much is lost if default happens?

A: 120.

Extra: LGD is what is *not* recovered: $200 \times (1 - 0.40)$.

---

Q: [Default Arithmetic / Expected Loss vs Outcome] A single loan has a one-year expected loss of 2.4 and a loss of 120 if it defaults. Why will the lender never actually lose 2.4 on it?

A: With two outcomes, the loan loses either 0 or 120. The 2.4 is their probability-weighted average.

Extra: Expected loss is useful for pricing and averages, but it does not show the size of the hit to survive.

---

Q: [Default Arithmetic / Frequency vs Severity] Loan A has PD 1%, EAD 1,000 and LGD 80%. Loan B has PD 8%, EAD 100 and LGD 100%. Both have expected loss of 8. Which needs a bigger loss buffer if held alone?

A: Loan A, because its default costs 800 against B's 100.

Extra: PD sets how often the loss arrives, while EAD × LGD sets how large it is.

---

Q: [Default Arithmetic / Time Horizon] Borrower X has a constant PD of 1% per year. Borrower Y has a cumulative five-year PD of 4%. Which is more likely to default within five years?

A: X, at about 4.9% against Y's 4%.

Extra: $1 - 0.99^5 \approx 4.9\%$, so PDs must be put on the same horizon before comparing.

---

Q: [Spreads / Breakeven] A one-year bond has PD 3% and LGD 60%, and its spread is 300 bp. How much of the spread is left after covering average default loss, approximately?

A: About 120 bp, since breakeven is about 180 bp.

Extra: PD × LGD is a small-value shortcut, and PD and LGD are estimates.

---

Q: [Spreads / Risk Premium] Two bonds have the same expected loss, but one tends to lose money in recessions. Why should it pay a wider spread?

A: Its losses arrive when investors can least afford them, so they demand a larger risk premium.

Extra: Expected loss measures the average, not when the loss hurts.

---

Q: [Spreads / Liquidity vs Default] A bond's PD and LGD are unchanged, but it becomes much harder to sell. What happens to its spread, and why?

A: It widens, because buyers pay less for a bond that may be costly to exit.

Extra: A wider spread does not by itself prove that default risk rose.

---

Q: [Spreads / Realised Return] A risky bond goes a full year without default. Why does this not show that its extra yield was free money?

A: The yield was payment for bearing a loss that could have happened.

Extra: One good outcome does not reveal the odds that applied beforehand.

---

Q: [Spread Blowout / Both Legs] A plain fixed-rate bond has rate and spread duration of 5. The government yield falls 1 point while the spread widens 3 points. What is the approximate price change?

A: About −10%.

Extra: $-5(-1\%) - 5(+3\%) = -10\%$, a first-order estimate that needs no default.

---

Q: [Spread Blowout / Rate vs Spread Duration] Why can a floating-rate corporate note with little rate duration still fall sharply in price?

A: Its coupon resets with the base rate, but its contractual margin stays fixed, so wider market spreads lower its price.

Extra: "Low duration" must say which duration, because spread duration can be much longer than rate duration.

---

Q: [Spread Blowout / Hedging] A corporate bond position is hedged by shorting government bonds. Which price move is still unprotected, apart from default itself?

A: A widening of the credit spread.

Extra: A government-bond hedge targets the rate leg, and the two legs can move in opposite directions.

---

Q: [Spread Blowout / Solvency vs Cash] A leveraged fund's bonds have all paid on time, but spreads have widened sharply. How can it still fail?

A: Lower market values shrink its equity and can trigger cash demands it cannot meet.

Extra: Compare the loss with both equity and the cash lenders can call for.

---

Q: [Ratings / Rank vs Price] Why can't a credit rating alone tell you what spread a bond should pay?

A: A rating ranks credit quality, while price also reflects things such as liquidity and when losses are likely to arrive.

Extra: Bonds with the same letters can trade at different spreads.

---

Q: [Ratings / Default vs Downgrade] How can a downgrade cause a large loss even when every payment is still expected to be made?

A: Rules or funding terms can force holders to sell, pushing the price down.

Extra: This matters most where many holders face the same trigger, such as a fall from BBB− / Baa3 to high yield.

---

Q: [Ratings / Downgrade Loop] After a downgrade forces some sales, what turns the first price fall into further selling?

A: The lower price cuts holders' equity, which forces them to sell more.

Extra: The loop is strongest when holders are leveraged and own the same assets.

---

Q: [Credit Cycle / Tight Spreads] Credit spreads are unusually tight. Why is this not proof that credit risk is low?

A: A tight spread shows only that risk is cheaply priced now, which competition among lenders can cause.

Extra: Price and risk can move apart during long calm periods.

---

Q: [Credit Cycle / Calm and Fragility] How can easy refinancing make defaults look low while the system becomes more fragile?

A: Weak borrowers repay old debt with new debt, which hides their weakness as borrowing builds up.

Extra: The weakness shows when new credit stops.

---

Q: [Credit Cycle / Covenants] What does a lender mainly give up when covenants are weakened?

A: The ability to get an early warning and act before the borrower's position deteriorates further.

Extra: A loan can look calm for longer simply because fewer tests can be failed.

---

Q: [Credit Cycle / Refinancing Wall] A sound borrower has a large debt due just as new lending dries up. How can this cash problem become insolvency?

A: It may have to sell assets at forced-sale prices, and those losses can wipe out its equity.

Extra: A credit crunch can cut off even sound borrowers, so maturity dates matter as much as asset quality.

---

Q: [Common Cause / Equal Expected Loss] Pool A holds loans that default independently. Pool B holds loans with the same individual PDs and LGDs but a shared driver. Which has the fatter loss tail?

A: Pool B, because its defaults can bunch together.

Extra: Correlation changes how losses cluster without changing expected loss, if each loan's inputs stay fixed.

---

Q: [Common Cause / Diversification] Why does adding more loans exposed to the same shock fail to remove the risk of a large loss?

A: It averages out borrower-specific luck, but the shock still hits them all.

Extra: Ask what single event could hurt many borrowers and the lender's funding at once.

---

Q: [Tranching / Loss Waterfall] A pool has 20% of its loans default with 50% LGD, assuming equal-sized loans. What fraction of a 5%–15% tranche is lost?

A: 50%.

Extra: Pool loss is 10%, so 5 points of the tranche's 10-point width are gone.

---

Q: [Tranching / Risk Transfer] Why can a senior tranche be safer than the loans in its pool even though tranching removes no pool loss?

A: Junior tranches absorb losses first, so the risk is reassigned away from the senior slice.

Extra: In a simplified structure, tranche dollar losses always add up to the pool loss.

---

Q: [Tranching / Cliff Thickness] Tranches covering 5%–7% and 5%–15% attach at the same point. At a 7% pool loss, why is the thin one hit much harder?

A: The loss uses up all of its 2-point width, but only 2 of the thick tranche's 10 points.

Extra: The thin slice loses 100% and the thick one 20%.

---

Q: [AAA Cliff / Correlation Assumption] Every loan-level PD and LGD estimate is right. How can a AAA tranche still be far riskier than modelled?

A: The model can understate how likely the loans are to default together.

Extra: Clustering makes it more likely that pool loss passes the senior attachment point.

---

Q: [AAA Cliff / Senior vs Equity] In a standard pooled structure, expected pool loss is fixed and default correlation rises. How do the senior and first-loss tranches differ in effect?

A: The senior's expected loss rises, while the first-loss tranche's expected loss falls.

Extra: Outcomes become more extreme: more often very few defaults, and more often very many.

---

Q: [AAA Cliff / Crisis Timing] A senior tranche and a corporate bond both carry AAA. Why might the tranche deserve a wider spread?

A: Its losses may be concentrated in severe crises, when losses are most painful.

Extra: Similar letters do not imply similar timing or severity of loss.

---

Q: [AAA Cliff / Funding] A holder of a AAA tranche funds it with short-term borrowing. Why can it fail before the tranche suffers any credit loss?

A: A price fall or higher haircut demands cash at once, which can force a sale at a low price.

Extra: In a panic, illiquidity and insolvency can each cause the other.

---

Q: [Tail Risk / Hedge Failure] A correctly sized hedge will eventually offset a position's loss. Why can it still fail to protect the holder?

A: It may demand cash before the offsetting gain can be realised.

Extra: A hedge can also be wrongly sized, so check both its fit and its cash needs.
