---
deck: Learning::fin_03_credit_markets_interest_rates_risk
tags: [weave, ch06]
status: draft
---

Q: [Ch06 / Exposure Mapping] A firm says, "We don't trade derivatives, so we have no rate or price position." What do you check first?
A: Write its business profit rule and find the prices or rates inside it.
Extra: Ordinary operations can create exposure without any derivative contract.

---

Q: [Ch06 / Exposure Mapping] A firm reports a large loss on its hedge. Why is that not enough to call the hedge a failure?
A: The hedge must be judged together with the business result it was meant to offset.
Extra: A hedge can lose precisely because the business did better than planned, though cash timing still needs a separate check.

---

Q: [Ch06 / Net Position] A firm's net exposure to an input price is zero for 1,000 units in March. Why can't you conclude that its June purchases are protected?
A: A net position applies only to one variable, quantity and time period.
Extra: Changing the date or quantity can reopen the exposure.

---

Q: [Ch06 / Forwards] An airline buys 10,000 units of fuel forward at USD 90. At delivery the market price is USD 70. What is its total effective fuel cost?
A: USD 900,000: fuel costs USD 700,000 and the forward loses USD 200,000.
Extra: The buyer's gain is $(S-K)Q$; this assumes the fuel and date match exactly.

---

Q: [Ch06 / Forwards] Why does adding a forward to a matching exposure lock the price instead of merely adding a second bet?
A: The forward gains and loses opposite to the exposure, so the unknown market price cancels.
Extra: The cancellation covers only the matched quantity, item and date.

---

Q: [Ch06 / Futures Margin] A producer hedges its future output by selling futures, then the price rises sharply. Why can it face trouble before selling anything?
A: The futures losses must be paid in cash daily, while the higher sales revenue arrives later.
Extra: A combined value that is on target does not supply today's cash.

---

Q: [Ch06 / Forward vs Futures] For the same locked price, what is the key cash-timing difference between a plain forward and a futures hedge?
A: A plain forward settles at the later date; futures gains and losses are paid daily.
Extra: Matching final totals ignores interest on daily cash and assumes every margin call is met.

---

Q: [Ch06 / Margin Failure] A hedger misses a futures margin call and is closed out. How can it then lose twice?
A: It has already lost on the futures, and a later reversal can now hurt its unhedged exposure.
Extra: Close-out removes the offset but does not return the losses already paid.

---

Q: [Ch06 / Swaps] A floating-rate borrower pays fixed on a matching swap. Rates fall and the swap loses. What happens to the combined interest cost?
A: It stays fixed, because lower loan interest offsets the swap payments.
Extra: This assumes the notional, dates and floating index match.

---

Q: [Ch06 / Swaps] A borrower repays its floating loan early but keeps the matching pay-fixed swap. What has the hedge become?
A: A standalone position that gains if rates rise and loses if rates fall.
Extra: A hedge needs a surviving exposure to offset.

---

Q: [Ch06 / Hedge Objective] When should a swap hedge be sized by matching loan notional and dates, and when by matching DV01?
A: Match notional and dates to protect interest payments; match DV01 to protect market value.
Extra: Decide what must be protected before choosing the size.

---

Q: [Ch06 / DV01 Sizing] A bond book loses USD 45,000 per basis point rise. A pay-fixed swap gains USD 450 per basis point per USD 1 million notional. What notional offsets it?
A: USD 100 million.
Extra: $45{,}000 / 450 = 100$ units of USD 1 million; this offsets only the assumed rate move.

---

Q: [Ch06 / DV01 vs Notional] Why does a longer swap need less notional than a shorter one to remove the same DV01?
A: The longer swap has more rate sensitivity per dollar of notional.
Extra: Notional multiplies payments but does not by itself measure rate risk.

---

Q: [Ch06 / DV01 Buckets] A book loses USD 10,000 per basis point rise at 2 years and gains USD 10,000 per basis point rise at 10 years. The 2-year rate rises 20 bp and the 10-year is unchanged. What happens?
A: It loses about USD 200,000, despite zero total DV01.
Extra: Zero total DV01 covers a parallel shift, not a curve twist.

---

Q: [Ch06 / Options] A floating-rate borrower wants a maximum rate but still wants to benefit if rates fall. Swap or cap?
A: Buy a cap.
Extra: The cap keeps the favorable side in exchange for a premium; a pay-fixed swap gives it up.

---

Q: [Ch06 / Options] A borrower's rate cap expires unused. Why was the premium not necessarily wasted?
A: It bought protection against outcomes that could have happened, even though they did not.
Extra: Judge the choice on the risk known at purchase, not only the outcome.

---

Q: [Ch06 / Cap Payoff] A USD 20 million loan has a 5% cap. For one annual period the rate is 7%, and the premium was USD 150,000. What is the cap's net benefit?
A: USD 250,000: a USD 400,000 payoff less the premium.
Extra: Ignores discounting and assumes a full-year period on matching terms.

---

Q: [Ch06 / Collar] A borrower turns a bought cap into a collar by selling a floor. What does it give up to reduce the premium?
A: Some of the benefit from falling rates: below the floor, it pays the difference.
Extra: A sold option creates an obligation, not another right.

---

Q: [Ch06 / CDS Payout] A CDS protects USD 10 million. Default occurs, recovery is 40%, and USD 2.5 million of collateral is already posted. How much more is due?
A: USD 3.5 million.
Extra: The total payout is $N(1-R)$ = USD 6 million, and posted collateral counts toward it.

---

Q: [Ch06 / CDS Collateral] Why can a CDS seller face a large cash demand when the borrower has not defaulted?
A: A wider spread raises the contract's value to the buyer, which can trigger collateral.
Extra: A collateral call is not the same as a default payout.

---

Q: [Ch06 / CDS Downgrade] The borrower's spread is unchanged, but the CDS seller is downgraded. Why might more collateral be due?
A: The downgrade can shrink the uncollateralized allowance $T$.
Extra: In the teaching contract, collateral is $\max(0, V-T)$, so a smaller $T$ can raise the call.

---

Q: [Ch06 / Basis Risk] A loan resets on one rate index and its swap on another. How can both sides move against the firm?
A: The two indexes can diverge, raising loan interest while the swap's receipt falls.
Extra: Similar variables are not identical ones.

---

Q: [Ch06 / Counterparty Risk] Why can a hedge's counterparty be most dangerous when the hedge shows its largest gain?
A: The gain is only a promise, and the same shock may have weakened the party that owes it.
Extra: A strong rating can be cut in a crisis; collateral can reduce but may not remove the risk.

---

Q: [Ch06 / Value vs Cash] A hedged firm's net value is unchanged, but it cannot meet a collateral call. Why can this cause lasting loss?
A: It may have to sell assets cheaply or close the hedge, locking in losses.
Extra: Value and cash availability need separate tests.

---

Q: [Ch06 / Credit Spread] A bond portfolio is DV01-hedged with interest-rate swaps. Government rates are flat, but the issuers' spreads widen. Is the loss offset?
A: No. The rate swaps do not cover the bonds' credit spread.
Extra: A high rating or a rate hedge does not remove market-price risk.

---

Q: [Ch06 / Over-hedging] A firm hedged 10,000 planned units, but now needs only 6,000. What is the extra 4,000-unit contract position?
A: A speculative bet with no matching exposure.
Extra: The hedge ratio has risen to about 1.67, even though no new trade was made.

---

Q: [Ch06 / Hedge Ratio] Hedge and exposure follow the same rate, with $h=1.3$. How large is the remaining value risk relative to the unhedged position, and in which direction?
A: 30% as large, in the opposite direction.
Extra: The $|1-h|$ shortcut fails to capture basis risk if the rates differ.

---

Q: [Ch06 / Leveraged Hedging] Two firms hold the same value-matched hedge, but one has a much smaller cash buffer. Why is its hedge less secure?
A: A smaller adverse move can force it to sell assets or cut the hedge.
Extra: Matching value does not show that the position can be carried to maturity.

---

Q: [Ch06 / Forced Sales] Many leveraged hedgers hold similar positions. Why can one rate shock keep producing larger margin calls?
A: Their forced sales push prices further against them, triggering more calls.
Extra: A market-wide loop can exceed what a single-firm scenario assumes.

---

Q: [Ch06 / Scenario Testing] A hedge passes a value test for rates up and down. What essential test is still missing for survival?
A: Cash needed by each deadline against cash available, including under combined shocks.
Extra: Passing covers only the scenarios and deadlines actually tested.

---

Q: [Ch06 / Convexity] A duration-matched hedge is tested with a large rate jump. Why should you not rely on the duration estimate alone?
A: Price sensitivity changes as rates move, so the straight-line estimate becomes less accurate.
Extra: Add a convexity correction or fully reprice both hedge and exposure.
