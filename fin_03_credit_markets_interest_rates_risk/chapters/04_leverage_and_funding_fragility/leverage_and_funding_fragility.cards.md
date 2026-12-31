---
deck: Learning::fin_03_credit_markets_interest_rates_risk
tags: [weave, ch04]
status: draft
---

Q: [Ch4 / Leverage] With debts fixed, why is a firm's wipe-out asset loss equal to $1/L$?
A: Equity is the fraction $E/A = 1/L$ of assets and absorbs the whole loss, so losing that fraction leaves nothing.
Extra: Higher leverage means a thinner equity cushion under the same assets.

---

Q: [Ch4 / Leverage] A firm has assets of 200 and debt of 190. Assets fall 3%. What fraction of equity is lost?
A: 60% ($L = 20$, so $20 \times 3\%$).
Extra: Judge an asset loss only after finding $L$.

---

Q: [Ch4 / Leverage] A holding that is 40% of assets falls 10%, and $L = 15$. What fraction of equity is lost?
A: 60%. The loss on total assets is $f = 4\%$, and $15 \times 4\% = 60\%$.
Extra: $f$ is the loss on total assets, not on the damaged holding.

---

Q: [Ch4 / Leverage] Why does a loss raise the leverage ratio of an indebted firm that remains solvent?
A: The same loss comes off assets and equity, but it is a larger share of the smaller equity.
Extra: This assumes debt is unchanged and nothing else moves.

---

Q: [Ch4 / Leverage] Why can a highly leveraged holder of AAA bonds still be ruined without any default?
A: Rates can push the bonds' price down by more than the holder's $1/L$ cushion.
Extra: A credit rating addresses repayment risk, not price sensitivity to rates.

---

Q: [Ch4 / Duration Gap] A bank has assets 100 ($D_A = 5$) and liabilities 90 ($D_L = 1$). Rates rise 2 percentage points. Approximately what fraction of equity is lost?
A: 82%. $\Delta A \approx -10$, $\Delta L \approx -1.8$, so $\Delta E \approx -8.2$ on equity of 10.
Extra: Compute $\Delta A - \Delta L$, then divide by equity rather than assets.

---

Q: [Ch4 / Duration Gap] Why can $D_A - D_L$ be negative while rising rates still hurt equity?
A: Each duration applies to a different amount, so compare $D_A A$ with $D_L L$.
Extra: With $D_A = 2$, $D_L = 2.1$ and $L/A = 0.9$, the gap per unit of assets is $+0.11$.

---

Q: [Ch4 / Duration Gap] A firm holds short assets against long-dated promises, so $D_A A < D_L L$. Which direction of rates hurts it?
A: Falling rates.
Extra: The value of its promises rises by more than the value of its assets.

---

Q: [Ch4 / Duration Gap] Does $D_A A = D_L L$ mean the balance sheet has no risk?
A: No. It only makes small parallel rate shifts roughly cancel.
Extra: Large moves, curve-shape changes, credit losses and funding runs can still reduce equity.

---

Q: [Ch4 / Hidden Losses] How do amortized cost and mark-to-market differ when rates jump after a bond is bought?
A: Amortized cost stays on its original-yield path, while mark-to-market drops to today's price.
Extra: The gap between them is an unrealized loss on a bond not yet sold.

---

Q: [Ch4 / Hidden Losses] A bank reports equity of 8. Its securities are booked at 40 but worth 34, and all other items are at market value. What is its economic equity?
A: 2.
Extra: Positive reported equity can greatly overstate the economic cushion.

---

Q: [Ch4 / Hidden Losses] A bond is certain to repay in full at maturity. Why can holding it after a rate rise still be costly?
A: The money is locked into a below-market yield, so higher income is given up.
Extra: Book and market value converge at maturity, but the forgone income is not recovered.

---

Q: [Ch4 / Hidden Losses] Why can withdrawals turn an unrealized loss into a growing run?
A: Forced sales put losses into the accounts, which deepens solvency doubts and triggers more withdrawals.
Extra: Funding determines whether a firm can wait for prices or maturity.

---

Q: [Ch4 / Sticky Money] What separates sticky funding from funding that has merely stayed a long time?
A: Sticky funding has a reason to stay that still holds on the bad day.
Extra: A calm history may only show that the reason to leave has not yet appeared.

---

Q: [Ch4 / Sticky Money] Two banks have the same uninsured deposit total. Why is the one with a few connected depositors more fragile?
A: Its depositors are more likely to withdraw large sums at the same time.
Extra: Concentration and coordination matter alongside the uninsured amount.

---

Q: [Ch4 / Sticky Money] A depositor splits an over-limit balance into two accounts at one bank. Why should you not assume both are fully insured?
A: The limit applies per depositor under the scheme's rules, not automatically per account.
Extra: Check how the specific scheme treats ownership categories before counting money as protected.

---

Q: [Ch4 / Sticky Money] A bank with a positive duration gap overstates how long deposits will stay. Why is its hedge likely too small?
A: $D_L$ is overstated, so the measured gap $D_A A - D_L L$ is smaller than the true gap.
Extra: Behavioral maturity is an assumption, and a hedge inherits its error.

---

Q: [Ch4 / Repo and Haircuts] A lender advances 95 cash against collateral worth 100. What maximum leverage does this haircut allow?
A: 20 times ($h = 5\%$, $1/h = 20$).
Extra: The haircut is the part of the asset the borrower must fund with equity.

---

Q: [Ch4 / Repo and Haircuts] A borrower at maximum leverage sees the haircut double from 5% to 10%, with equity unchanged and no new equity. What fraction of holdings must be sold?
A: Half ($1 - h_{old}/h_{new}$).
Extra: This also assumes sales at market value.

---

Q: [Ch4 / Repo and Haircuts] A borrower holds 60 of assets on equity of 5 when the haircut rises to 10%. How much must be sold?
A: 10, because the new maximum is $E/h_{new} = 50$.
Extra: The $1 - h_{old}/h_{new}$ shortcut fails here because the borrower started below maximum leverage.

---

Q: [Ch4 / Repo and Haircuts] What does longer-term funding protect against, compared with what it leaves exposed?
A: It delays the renewal test, but the asset's price risk remains.
Extra: The contract may still permit calls for more collateral before maturity.

---

Q: [Ch4 / Repo and Haircuts] How can a temporary cash shortage turn a solvent borrower into an insolvent one?
A: It forces sales at a discount, and the discount comes out of equity.
Extra: Insolvency follows if the accumulated losses exceed the equity cushion.

---

Q: [Ch4 / Deleveraging Spiral] A firm with a leverage limit of 10, previously at that limit, loses 2. How much must it sell to restore the limit?
A: 18, from $S = (L-1) \times \text{loss}$.
Extra: Selling only 2 ignores that each unit of lost equity supported $L$ units of assets.

---

Q: [Ch4 / Deleveraging Spiral] Many firms hold the same asset. Why must their sales be added together before estimating the next price fall?
A: The price responds to total selling: next fall $= k \times$ total sales.
Extra: A sale that is harmless alone can be damaging when everyone makes it.

---

Q: [Ch4 / Deleveraging Spiral] After a firm sells to restore leverage, which assets take the next round's price fall?
A: Only the assets it still holds.
Extra: Sold assets are no longer exposed to later price changes.

---

Q: [Ch4 / Deleveraging Spiral] A round of losses takes equity to zero or below. What happens to the $S = (L-1) \times \text{loss}$ calculation?
A: Stop applying it, because the firm is insolvent.
Extra: No asset sale can restore a leverage target without positive equity.

---

Q: [Ch4 / Deleveraging Spiral] A position is described as hedged, but the hedge requires cash before the offsetting gain arrives. What risk remains?
A: Liquidity risk, which can force a sale before the hedge pays off.
Extra: Matching values is not the same as matching the timing of cash.

---

Q: [Ch4 / Stress Test] Collateral worth 100 falls to 96 and its haircut rises from 5% to 10%. A loan was at the old maximum. How much cash is needed?
A: 8.6, because the loan falls from 95 to $96 \times 90\% = 86.4$.
Extra: Both the lower price and the higher haircut shrink borrowing capacity.

---

Q: [Ch4 / Stress Test] A firm needs 5.6 in cash beyond its buffer and can sell only at a 20% discount to market value. What equity loss does the sale cause?
A: 1.4. It must sell 7 of market value to receive 5.6.
Extra: Divide the cash needed by one minus the discount.

---

Q: [Ch4 / Stress Test] Why does repaying a loan with existing cash differ from funding repayment through a discounted sale?
A: Cash repayment leaves equity unchanged, while the sale discount reduces it.
Extra: With cash, assets and liabilities shrink by the same amount.

---

Q: [Ch4 / Stress Test] A firm has large assets that are already pledged as collateral. Why exclude them from its liquid buffer?
A: They are not free to be sold or borrowed against again to meet new cash demands.
Extra: A buffer counts only resources usable within the stated stress window.
