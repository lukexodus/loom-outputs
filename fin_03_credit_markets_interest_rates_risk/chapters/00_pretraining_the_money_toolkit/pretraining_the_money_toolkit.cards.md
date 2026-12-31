---
deck: Learning::fin_03_credit_markets_interest_rates_risk
tags: [weave, ch00]
status: draft
---

Credit-Markets-Interest-Rates-Risk tags: [weave, ch00]

Q: [Ch0 / Percentage points vs percent] A rate moves from 4% to 5.5%. How large is the move in basis points, and in relative terms?
A: 150 bp, which is a 37.5% increase in the rate.
Extra: Points come from subtraction (5.5 − 4); relative change divides that move by the old rate (1.5 / 4).

---

Q: [Ch0 / Ambiguous rate language] "The 5% rate rose 2%." Which two new rates could the speaker mean?
A: 7% (up 2 percentage points) or 5.1% (up 2% of the old rate).
Extra: Ask which base is meant before calculating any cost.

---

Q: [Ch0 / Cost of a rate move] A $10,000 loan's annual simple rate rises from 2\% to 3\%. Why is the extra yearly cost $100 and not $5,000?
A: The 1-point move applies to the $10,000; the 50% relative rise describes only the rate.
Extra: Applying 50% to the sum borrowed swaps one base for another.

---

Q: [Ch0 / Basis points] A $5,000,000 balance stays unchanged and its annual simple rate rises 40 bp. What is the extra interest per year?
A: $20,000.
Extra: 1 bp on $1,000,000 is $100 a year, so 40 × 5 × $100.

---

Q: [Ch0 / Loss and recovery] An investment falls 20%. Why is a 20% gain too small to restore it?
A: The gain is earned on the smaller remaining base; restoring it takes 25%.
Extra: $100 falls to $80, and $20 is 25\% of $80.

---

Q: [Ch0 / Rates on different bases] Which earns more interest in one year: 5% on $2,000 or 8\% on $1,000?
A: 5% on $2,000, which earns $100 against $80.
Extra: Rates applied to different amounts cannot be ranked by the percentage alone.

---

Q: [Ch0 / Writing rules] A 2% fee applies only to the part of balance $B$ above 10,000. What single rule gives the fee?
A: $0.02 \times \text{MAX}(B - 10{,}000,\ 0)$
Extra: `MAX` switches the fee off below the threshold instead of letting it turn negative.

---

Q: [Ch0 / Row-by-row tables] Year 1 of a debt table ends at 1,080 after all payments. Where must Year 2 start, and why?
A: At 1,080, because time passing between rows does not change the balance.
Extra: Restarting from the original amount silently drops everything that happened in Year 1.

---

Q: [Ch0 / Feedback between rows] Why can a fixed withdrawal in every row understate a bank run?
A: Each row's losses can make depositors more nervous, which raises the next row's withdrawals.
Extra: When news or nerves respond to results, the next row's rule must use this row.

---

Q: [Ch0 / Cash shortage] When can a temporary shortage of cash turn into a real loss?
A: When raising cash forces hurried sales below what the assets would otherwise fetch.
Extra: The rush for cash then creates the losses, which can deepen the rush.

---

Q: [Ch0 / Running total vs current year] A project's cumulative result is +60, but this year's result is −30. Why is "we're still ahead" an incomplete verdict?
A: The positive total reflects earlier gains and can hide that the project is losing now.
Extra: Read the change in each row as well as the running balance.

---

Q: [Ch0 / Hedging] A firm has fully hedged its borrowing rate, then its sales collapse. Why can it still fail to pay?
A: The hedge responds to the interest rate, not to sales.
Extra: "Hedged" is meaningful only after naming which input the hedge reacts to.

---

Q: [Ch0 / Hedge timing] A hedge will repay a firm's extra interest at year-end, but the interest is due monthly. What risk remains?
A: A cash shortfall in the months before the hedge pays.
Extra: A match over the whole year does not guarantee a match in each period.

---

Q: [Ch0 / Squaring a bracket] Why is $(1+x)^2 = 1 + x^2$ wrong for a nonzero $x$?
A: It omits the two cross-strips of the square, each of area $x$; the total is $1 + 2x + x^2$.
Extra: The strips picture assumes positive $x$, but the algebraic identity holds for any $x$.

---

Q: [Ch0 / Basis points as decimals] In $1 + x$, what value of $x$ represents 425 basis points?
A: $x = 0.0425$
Extra: Divide basis points by 10,000; entering 4.25 means 425%.

---

Q: [Ch0 / Small-change error in money] Using $1 - x$ for $1/(1+x)$ with $x = 0.0425$ misses about 0.00173. Why can't you yet call this negligible?
A: Its importance depends on the amount; on $10,000,000 it is about $17,300.
Extra: The exact gap is $x^2/(1+x)$, so scale it by the sum before judging.

---

Q: [Ch0 / Compounding shortcut] Why is a small $x$ alone not enough to trust $(1+x)^n \approx 1 + nx$?
A: With large $n$ the omitted terms build up, so $(n-1)x/2$ must also be small.
Extra: At $x = 1\%$ and $n = 30$, the shortcut gives 1.30 against an exact value of about 1.35.

---

Q: [Ch0 / When first-order terms cancel] A value rises 10% and then falls 10%. Why does it not return to its start?
A: The $+x$ and $-x$ terms cancel, leaving $(1+x)(1-x) = 1 - x^2$, a 1% loss.
Extra: When the $x$ terms vanish, the $x^2$ term is the effect.

---

Q: [Ch0 / Compounding] Why does $1,000 at 5\% a year grow to $1,102.50 in two years rather than $1,100?
A: The second year's 5% also applies to the first year's $50 of interest.
Extra: This assumes the interest stays invested and the rate is unchanged.

---

Q: [Ch0 / Present value] A payment of $1,210 is due in 2 years and the annual rate is 10%. What is it worth today, ignoring default?
A: $1,000.
Extra: $1,210 / 1.10² reverses two years of compound growth.

---

Q: [Ch0 / Discount rate direction] Why does a higher interest rate lower the present value of a fixed future payment?
A: Less money is needed today to grow into the same payment.
Extra: This applies when the promised amount and date stay fixed.

---

Q: [Ch0 / Time and rate sensitivity] The annual rate rises from 5% to 6%. Which single payment loses a larger percentage of present value: one due in 1 year or in 10 years?
A: The 10-year payment (about 9% against about 0.9%).
Extra: The change in the discounting rate is applied once for every year of waiting.

---

Q: [Ch0 / Time units] A rate is 1% per month, compounded monthly, for 2 years. What value of $n$ belongs with $r = 0.01$?
A: $n = 24$
Extra: The rate and the number of growth steps must use the same time unit.

---

Q: [Ch0 / Principal vs coupon] A borrower has paid every coupon on a bond so far. Why has the borrowed money not necessarily been returned?
A: Coupons pay for the borrowing; principal is the separate money to be returned.
Extra: For a bond repaid in one lump, the principal is still due at maturity.

---

Q: [Ch0 / Default vs loss] Why does a default not tell you that the lender lost everything?
A: Default means a payment promise was broken; some money may still be recovered.
Extra: How much is lost is a separate question from whether default happened.

---

Q: [Ch0 / Collateral] A loan is secured by a house. Why can the lender still lose money?
A: Seizing and selling the house may raise less than the amount owed.
Extra: Collateral is a source of recovery, not a guarantee of full repayment.

---

Q: [Ch0 / Deposit vs safe-deposit box] How does your claim on money in a bank account differ from your claim on items in a safe-deposit box?
A: With the account the bank owes you a sum; with the box the contents remain your property.
Extra: A deposit is therefore a debt of the bank and carries the question of whether it can pay.

---

Q: [Ch0 / Bond vs share] A company does very well. Why does an ordinary fixed-rate bondholder's promised payment stay the same while a shareholder may gain?
A: The bondholder is a lender owed set amounts; the shareholder owns part of what is left.
Extra: The fixed promise limits the lender's upside but does not guarantee payment.

---

Q: [Ch0 / Credit ratings] Why is "it's rated AAA, so my loss is limited" a faulty inference?
A: A top rating is a judgement of creditworthiness, not a promise of payment or a cap on loss.
Extra: Still ask how much is at stake if the unlikely default happens.

---

Q: [Ch0 / Equity is not cash] A firm reports large equity. Why might it still be unable to pay a bill today?
A: Equity is assets minus liabilities, not a stock of cash; the assets may be hard to turn into money quickly.
Extra: Capital adequacy and cash availability are separate questions.

---

Q: [Ch0 / Equity cushion] A bank has assets of 100 and liabilities of 92. Its assets fall by 4. What percentage of its equity is lost?
A: 50% (equity falls from 8 to 4).
Extra: The unmatched loss falls entirely on the thin residual, so a 4% asset fall is magnified.

---

Q: [Ch0 / Insolvency boundary] Assets are 100 and liabilities are 92. What does an asset loss of 11 do to the position?
A: Equity becomes −3, so the assets no longer cover what is owed.
Extra: Any unmatched loss larger than the starting equity of 8 crosses this line.

---

Q: [Ch0 / Matched changes] A depositor withdraws 10 and the bank pays from its cash. Why is the bank's equity unchanged?
A: Assets (cash) and liabilities (the deposit) both fall by 10.
Extra: The withdrawal can still strain liquidity even though equity does not move.

---

Q: [Ch0 / Asset swaps] A bank uses 10 of cash to make a new loan recorded at 10. Why does equity not change at that moment?
A: One asset is exchanged for another of equal value.
Extra: Equity changes later if the loan's value changes or it earns income.

---

Q: [Ch0 / Expected vs most likely] Of 1,000 loans, 970 lose nothing and 30 lose $40 each. Why is the expected loss per loan $1.20 when the most likely loss is zero?
A: Expected loss averages every case, including the 30 bad ones: $1,200 / 1,000.
Extra: Budgeting for the most likely result ignores the whole cost of the rare one.

---

Q: [Ch0 / Weighted average] You hold $9,000 at 2\% and $1,000 at 12%. Why is the portfolio rate 3% rather than 7%?
A: Each rate must be weighted by the amount it applies to.
Extra: Check: 3% × $10,000 = $180 + $120 of actual interest.

---

Q: [Ch0 / Repeated rare events] A 1-in-100 yearly event happened last year. With independent years and unchanged odds, what is its chance this year?
A: Still 1 in 100.
Extra: A recent occurrence does not use up the risk; linked years could even raise it.

---

Q: [Ch0 / Linked risks] Two borrowers each have a 10% default chance. Why might "both default" be far more than 10 cases in 1,000?
A: A shared cause can make them default together, so their chances cannot simply be multiplied.
Extra: Multiplying 10% × 10% assumes independence; in the fully linked case the count is 100 in 1,000.

---

Q: [Ch0 / Average vs worst row] Two bets have the same expected loss. What should you inspect before treating them as equally risky?
A: How bad the worst outcome is, and how often it occurs.
Extra: An average can hide a rare result large enough to wipe out the equity cushion.
