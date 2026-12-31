---
deck: Learning::fin_03_credit_markets_interest_rates_risk
tags: [weave, ch07]
status: draft
---

Q: [Ch7 / Maturity transformation] Why does funding long-dated loans with on-demand deposits create run exposure?
A: Depositors can demand cash before the assets repay.
Extra: The mismatch creates the exposure; a loss arises if meeting it requires selling below what holding would repay.

---

Q: [Ch7 / Illiquidity vs insolvency] How can a solvent but illiquid bank be made insolvent by a run?
A: It sells assets at a discount to pay withdrawals, and the losses exceed its equity.
Extra: A shortage of cash becomes a shortage of value through forced-sale prices.

---

Q: [Ch7 / First-come, first-served] A depositor believes the bank is sound if everyone stays. Why might she still withdraw?
A: If she expects others to leave, getting out early can secure full payment before the money is gone.
Extra: Running can be each person's best reply while leaving the group worse off.

---

Q: [Ch7 / Fire-sale threshold] A bank has cash 10 and equity 8. Every asset sale takes a 20% discount, and it has enough assets to sell. What is the largest withdrawal it can pay before equity is used up?
A: $W^* = 10 + 8 \times \frac{0.8}{0.2} = 42$
Extra: Equity is exactly zero at 42; any larger withdrawal makes the bank insolvent.

---

Q: [Ch7 / Sale amount] A bank with cash 10 must pay withdrawals of 34 and sells assets at a 20% discount. How much pre-discount asset value must it sell?
A: $(34-10)/(1-0.2) = 30$
Extra: Selling only 24 would raise just 19.2, because each unit sold brings in 0.8.

---

Q: [Ch7 / Cash vs sales] Why does paying a withdrawal from cash leave equity unchanged, while paying it through a fire sale lowers equity?
A: Cash payment cuts assets and debt equally; a fire sale gives up more asset value than the debt it repays.
Extra: The difference between value sold and cash raised is the loss borne by equity.

---

Q: [Ch7 / Discount sensitivity] With cash and equity unchanged, what happens to the withdrawal threshold $W^*$ when the fire-sale discount deepens?
A: It falls.
Extra: Each unit of cash raised destroys more equity, since the loss per unit is $d/(1-d)$.

---

Q: [Ch7 / Sale slices] A bank has cash 10 and equity 8. Its first 20 of assets sell at a 10% discount; a large second slice sells at 25%. What is $W^*$?
A: $46$: withdrawals of 28 paid by cash and slice one, then $6 \times \frac{0.75}{0.25} = 18$ more.
Extra: Use the discount of the slice where equity runs out, after deducting losses on earlier slices.

---

Q: [Ch7 / Large-sale pricing] A dealer quotes a 2% discount on a small sale. Why can't you apply it to a run that forces a very large sale?
A: A large sale can require progressively deeper discounts.
Extra: A threshold based on the small-sale quote can overstate how much the bank can withstand.

---

Q: [Ch7 / Market loss vs fire-sale discount] Bonds carried at 100 now trade at 90, and reported equity of 15 ignores the drop. Before any forced sale, what equity should the run analysis start from?
A: $15 - 10 = 5$
Extra: The fire-sale discount is the extra fall below 90, so count the market loss once, separately.

---

Q: [Ch7 / Margin calls] During a run, a bank faces withdrawals of 30 and a margin call of 5. It has cash 10 and sells at a 20% discount. What is its fire-sale loss?
A: Sell $25/0.8 = 31.25$, for a loss of $6.25$.
Extra: A margin call drains cash like a withdrawal, so add it to the outflows.

---

Q: [Ch7 / Solvency verdict] Why is "illiquid but solvent" incomplete without a withdrawal amount and sale prices?
A: The bank may stay solvent only up to a certain withdrawal at certain discounts.
Extra: A larger run or lower prices can reverse the verdict.

---

Q: [Ch7 / Run triggers] What must a piece of bad news do to turn latent fragility into a run now?
A: Get many depositors to doubt the bank, or expect others to leave, at the same time.
Extra: A shared signal coordinates exits that the maturity mismatch only made possible.

---

Q: [Ch7 / Asset uncertainty] Why can uncertainty about asset quality start a run even when the central estimate shows positive equity?
A: Depositors cannot rule out the bad end of the value range, where equity is inadequate.
Extra: The equity that calms depositors is the equity they can believe.

---

Q: [Ch7 / Vulnerability test] Runnable money is 60, cash is 10, the discount is 20%, and believable equity is 8. Can a full run break the bank?
A: Yes: the loss would be $(60-10) \times \frac{0.2}{0.8} = 12.5$, which exceeds 8.
Extra: This assumes all runnable money leaves and enough assets exist to sell.

---

Q: [Ch7 / Run speed] Why do connected depositors and fast transfers make a run more dangerous even if the total runnable money is unchanged?
A: Money leaves faster, giving less time to raise cash or respond.
Extra: Waiting until the run starts can mean the threshold is crossed first.

---

Q: [Ch7 / Rating tail risk] Why does a AAA rating not show that a security is safe to sell in a common shock?
A: A top-rated slice can still suffer a sudden, large cliff loss.
Extra: Check what happens to its price and losses when many underlying assets sour together.

---

Q: [Ch7 / Hedge liquidity] A bank says its position is hedged. What cash-timing problem can remain?
A: The hedge can demand cash before the offsetting gain arrives.
Extra: A hedge covers particular risks and can introduce others.

---

Q: [Ch7 / Haircut run] A firm borrows against collateral worth 100. The repo haircut rises from 2% to 10%. What effective withdrawal does it face on renewal?
A: 8, as borrowing capacity falls from 98 to 90.
Extra: This causes failure only if spare cash, sales and equity cannot absorb the gap.

---

Q: [Ch7 / Repo loop] How can a haircut increase become self-reinforcing?
A: The cash gap forces sales, lower prices deepen doubt, and lenders raise haircuts again.
Extra: Lower collateral prices also shrink how much can be borrowed at any given haircut.

---

Q: [Ch7 / Money fund first mover] A fund has 100 shares and assets worth 99. It redeems 20 shares at 1.00 each. What is each remaining share worth?
A: $79/80 = 0.9875$, down from 0.99.
Extra: Paying leavers more than their share is worth pushes the loss onto stayers.

---

Q: [Ch7 / Floating share price] Why can a money fund with a floating share price still face a run?
A: Paying early leavers may force costly sales whose cost falls on those who stay.
Extra: Floating prices weaken the first-mover reward only to the extent they capture the cost of leaving.

---

Q: [Ch7 / Money fund spillover] How can redemptions from a money market fund create a cash shortage at a firm that holds no shares in it?
A: The fund buys less of the firm's short-term IOUs, leaving maturing debt harder to replace.
Extra: One run becomes another because the fund is a supplier of short-term money.

---

Q: [Ch7 / Locked funding] Why can't a firm suffer a wholesale funding run when its funding is locked in until its assets repay?
A: Lenders cannot demand repayment before the asset cash arrives.
Extra: This removes the run channel here, not the chance of losses on the assets.

---

Q: [Ch7 / Emergency lending] A central bank lends 20 to a bank against collateral. What is the immediate effect on the bank's equity?
A: None: cash and debt each rise by 20.
Extra: The loan can prevent future fire-sale losses but cannot fill an existing equity gap.

---

Q: [Ch7 / Lending to the insolvent] A bank has assets of 90 and deposits of 100. A secured central bank loan of 40 lets early depositors withdraw 40 in full. Ignoring interest, what can the remaining depositors recover?
A: $90 - 40 = 50$ for claims of 60, about 83 cents per unit.
Extra: The loan moves the whole gap of 10 onto those who stayed.

---

Q: [Ch7 / Subsidised lending] When can an emergency loan hand value to the borrower?
A: When it is unusually cheap or exceeds what the collateral is worth.
Extra: The lender then bears cost or risk, so the liquidity support contains a subsidy.

---

Q: [Ch7 / Redemption gates] Why can an expected redemption gate speed up a run?
A: Holders rush to leave before the gate shuts.
Extra: A gate changes the timing of exits, not the value of the assets.

---

Q: [Ch7 / Deposit insurance] Why might an uninsured depositor run despite a credible deposit insurance scheme?
A: The promise does not cover her money, so she can still lose by waiting.
Extra: Insurance calms only those who are covered and believe it.

---

Q: [Ch7 / Moral hazard] What is the incentive cost of protecting funders from losses?
A: It invites more risk-taking.
Extra: Those who expect protection have less reason to monitor or charge for risk.

---

Q: [Ch7 / Loan vs equity] A bank has a cash shortage and an equity gap. Why can new capital address both when a loan cannot?
A: Capital brings cash without creating a matching debt.
Extra: It works only if enough is raised, which is hardest when the gap is large or unknown.

---

Q: [Ch7 / Horizon vs verdict] A bank has "plenty of sellable assets". How do its payment horizon and its solvency verdict test that claim differently?
A: The horizon sets how much cash must arrive by when; the verdict asks whether equity survives the prices needed to raise it.
Extra: A shorter deadline can force a deeper discount, so timing can change the verdict.

---

Q: [Ch7 / Rescue choice] One rescue offer is cheapest but delivers cash after payments fall due. Why should it be rejected?
A: It fails the timing test, and price only ranks offers that pass both cash timing and solvency.
Extra: A late rescue can leave fire sales or missed payments to happen first.
