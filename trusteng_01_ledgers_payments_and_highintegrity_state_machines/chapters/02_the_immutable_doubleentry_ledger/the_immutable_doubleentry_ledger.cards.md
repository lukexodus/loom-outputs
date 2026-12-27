---
deck: Learning::trusteng_01_ledgers_payments_and_highintegrity_state_machines
tags: [weave, ch02]
status: draft
---

Q: [Ch02 / Balance history] Why can't an overwritten balance column explain a wrong total?
A: Different histories can end in the same number, and the old values are gone.
Extra: Wrapping the overwrite in a transaction does not preserve history.

---

Q: [Ch02 / Derived balance] A wallet's rows are +50,000, −20,000 and +5,000 PHP minor units, plus +1,000 USD minor units. What balances do you derive?
A: [Inference] ₱350.00 and $10.00, kept separate.
Extra: Sum by currency, because unlike units cannot be added.

---

Q: [Ch02 / Logs vs journal] Why is an application log weaker than a journal stored with the data?
A: The log does not commit together with the data.
Extra: One can succeed while the other fails.

---

Q: [Ch02 / Chart of accounts] The platform holds ₱500.00 for a customer. How do the cash and the wallet differ in type?
A: The cash is the platform's asset. The wallet is its liability to the customer.
Extra: Classify each stake from the platform's point of view.

---

Q: [Ch02 / Revenue timing] A customer prepays ₱1,200.00 for 12 equal months of service. What changes after the first month is delivered?
A: [Inference] The liability falls by ₱100.00 and revenue rises by ₱100.00.
Extra: [Inference] This assumes revenue is earned evenly as each month is delivered.

---

Q: [Ch02 / Zero-sum] Why test each journal entry instead of only the grand total?
A: Opposite errors in different entries can cancel in a grand total.
Extra: Every entry must net to zero separately in each currency.

---

Q: [Ch02 / Zero-sum boundary] A sale is recorded twice, and both entries net to zero. What has the zero-sum check failed to detect?
A: A duplicate business event.
Extra: Balanced means internally consistent, which is weaker than correct.

---

Q: [Ch02 / Sale lifecycle] As agent, the platform confirms a ₱500.00 charge with ₱50.00 commission. What signed lines do you post?
A: [Inference] Receivable +₱500.00, seller payable −₱450.00, fee revenue −₱50.00.
Extra: A confirmed charge gives a claim on the provider. The cash has not necessarily arrived.

---

Q: [Ch02 / Settlement] A ₱500.00 receivable has a ₱12.00 provider fee deducted, and the platform bears it. What deposit clears the receivable?
A: [Inference] ₱488.00.
Extra: [Inference] 500 − 12 − 488 = 0, so this sale has nothing left outstanding.

---

Q: [Ch02 / Seller payable] With debit positive, what would a seller payable balance above zero signal in this sale workflow?
A: [Inference] The seller has been debited more than was owed, such as by a double payout.
Extra: A fully paid seller's payable is exactly zero.

---

Q: [Ch02 / Equal split] Split ₱100.00 among A, B and C, giving leftover centavos in that order. What are the shares?
A: [Inference] ₱33.34, ₱33.33, ₱33.33.
Extra: A stated order makes the result repeatable and the parts sum to the total.

---

Q: [Ch02 / Separate rounding] Why can rounding each half of ₱1.01 half-up break the split?
A: [Inference] Each 50.5 centavos becomes 51, giving 102 and creating one centavo.
Extra: Allocate the remainder instead of rounding every share independently.

---

Q: [Ch02 / Rounding mode] A 10% fee on 1,005 centavos is rounded to a whole centavo. How do half-up and half-even differ?
A: [Inference] Half-up gives 101. Half-even gives 100.
Extra: Declare the mode, because a library's default is not your money policy.

---

Q: [Ch02 / FX entry] Why does a currency conversion need two balanced halves in one entry?
A: Each currency must net to zero by itself, and both sides of the conversion must commit together.
Extra: A per-currency FX position account takes the platform's other side.

---

Q: [Ch02 / Captured rate] Why store the conversion rate, direction and rounding mode on the entry?
A: Recalculating with a later rate or rule would change the apparent history.
Extra: Verify by recalculating forward and comparing exactly, not by converting backward.

---

Q: [Ch02 / Currency exponents] At a hypothetical rate of 0.40 PHP per JPY, how many PHP minor units is ¥1,000?
A: [Inference] 40,000, which is ₱400.00.
Extra: Apply 10^(e_dst − e_src), here 10^(2 − 0).

---

Q: [Ch02 / Rounding residual] A conversion leaves a difference larger than the allowed rounding bound. What should happen?
A: Stop. Do not post it to the residual account.
Extra: That account is not for fees, rate differences or unexplained mismatches.

---

Q: [Ch02 / Duplicate delivery] Why doesn't a unique row ID stop the same payment message being recorded twice?
A: The second delivery simply gets a new ID.
Extra: Put a unique constraint on the business reference shared by every code path.

---

Q: [Ch02 / Check-then-insert] Two sessions both check that a reference is absent before inserting. Why is the check not enough?
A: Both can pass before either one's insert is visible to the other.
Extra: The database's uniqueness constraint must enforce the rule.

---

Q: [Ch02 / Posting currency] How can the schema stop a USD posting from landing on a PHP account?
A: [Inference] Use a foreign key on account ID and currency together.
Extra: [Inference] In PostgreSQL, the referenced column pair needs a unique or primary key constraint.

---

Q: [Ch02 / Row vs group rules] Why can't a line-level `CHECK` enforce that an entry sums to zero?
A: It tests one row, while the rule covers a group of rows.
Extra: Use a deferred constraint trigger, which can test the group at `COMMIT`.

---

Q: [Ch02 / Empty entry] A zero-sum trigger fires only on inserted postings. What happens to an entry with no postings?
A: [Inference] The trigger never fires, so the entry needs its own deferred check.
Extra: Every committed entry must have at least two postings.

---

Q: [Ch02 / Commit] A posting function returns an entry ID. Why can't the caller report success yet?
A: The transaction can still fail at `COMMIT`.
Extra: Deferred checks may run only at that point.

---

Q: [Ch02 / Immutability boundary] The app role has no `UPDATE` or `DELETE` privilege. Who can still change history?
A: Roles with enough authority, such as the database owner or an administrator.
Extra: Append-only privileges restrict particular roles, not everyone.

---

Q: [Ch02 / Reversal] Why negate the stored lines instead of recalculating them when reversing a mistake?
A: [Inference] Recalculation may use changed rates or rules and fail to cancel exactly.
Extra: Commit the reversal and replacement together so no half-corrected view appears.

---

Q: [Ch02 / Refund vs reversal] A correctly recorded sale is later refunded. Why is this not a reversal of a mistake?
A: The refund is a new business event, while the original sale really happened.
Extra: A ledger entry records money movement. It does not send the money.

---

Q: [Ch02 / Two times] An event counts on 30 November but is written to the ledger on 3 December. Which date is which?
A: [Inference] Effective time is 30 November. Recorded time is 3 December.
Extra: A closed-period policy may require the correction to be effective in an open period.

---

Q: [Ch02 / Cutoff] Why might a rerun include an entry stamped before a cutoff that the first report missed?
A: PostgreSQL's `now()` gives the transaction's start time, and the commit may come after the report.
Extra: Use a cutoff older than the longest allowed posting transaction, and save issued figures.

---

Q: [Ch02 / Cached balance] Why update a materialized balance in the same transaction as its postings?
A: Lines and totals then commit or roll back together.
Extra: This holds only for writers that follow the posting function, so keep checking.

---

Q: [Ch02 / Cache disagreement] The cache says ₱500.00 but the postings sum to ₱450.00. What should you do?
A: [Inference] Treat ₱450.00 as the ledger balance, report the mismatch, fix its cause and rebuild the cache.
Extra: The journal wins over the cache, but it can still disagree with real money.

---

Q: [Ch02 / Trial balance vs recomputation] A balanced entry commits but updates none of its cached totals. Which check exposes this?
A: [Inference] Recomputing each account's total from postings and comparing it with the cache.
Extra: A trial balance can still net to zero when whole balanced updates are missing.

---

Q: [Ch02 / Double-spend] Why can an accurate, balanced ledger still allow the same ₱100.00 to be spent twice?
A: Two concurrent requests can both see the funds before either spend is applied.
Extra: Preventing overspending needs separate concurrency control.
