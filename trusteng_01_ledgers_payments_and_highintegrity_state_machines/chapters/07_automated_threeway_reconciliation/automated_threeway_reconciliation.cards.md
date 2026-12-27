---
deck: Learning::trusteng_01_ledgers_payments_and_highintegrity_state_machines
tags: [weave, ch07]
status: draft
---

Q: [Ch07 / Three Witnesses] Why can a correctly balanced ledger still disagree with reality?
A: Balancing only proves that its entries are internally consistent, not that the outside events happened as recorded.
Extra: A wrong amount posted equally to both sides still balances.

---

Q: [Ch07 / Three Witnesses] What can the bank statement confirm that the provider report cannot?
A: That money actually reached your account.
Extra: The report is the provider's claim about processing, fees and payouts.

---

Q: [Ch07 / Three Witnesses] A bank deposit is one lump sum, but the ledger holds individual sales. What bridges them?
A: The provider report, which breaks the payout into its sales, fees and refunds.
Extra: Combined payouts and deducted fees give the records different shapes.

---

Q: [Ch07 / Settlement Parsing] A settlement file has 999 good rows and one unparseable row. How many rows should be accepted?
A: Zero. Reject the whole file.
Extra: A partial load looks like real data while its count and totals are wrong.

---

Q: [Ch07 / Settlement Parsing] Every row parses without error. Why is that not proof the file is complete?
A: A truncated file can still contain only valid rows. Completeness needs an expected count and totals.
Extra: If the file carries no control totals, get them from an independent source.

---

Q: [Ch07 / Settlement Parsing] Your TypeScript parser computes `Number("1.15") * 100` to get centavos. What should it do instead?
A: Validate the text, then join the whole and fraction digits into an integer: `115`.
Extra: The float result is `114.99999999999999`, and rounding afterward can hide bad input.

---

Q: [Ch07 / Settlement Parsing] A file's totals agree with its rows. What has this **not** established?
A: That the amounts are true in the outside world.
Extra: The check shows the file agrees with itself. Other witnesses must still confirm it.

---

Q: [Ch07 / Idempotent Ingest] File fingerprint vs line key: what different repeat does each one detect?
A: The fingerprint detects the same bytes arriving again. The line key detects the same money movement inside any file.
Extra: A corrected file has a new fingerprint but may repeat most of its lines.

---

Q: [Ch07 / Idempotent Ingest] Why must the amount be left out of a settlement line's identity key?
A: A corrected amount would create a new key, so one money movement could be accepted twice.
Extra: Identity says which movement it is. Content is compared after identity matches.

---

Q: [Ch07 / Idempotent Ingest] A line arrives with an existing key but a different amount. What should ingest do?
A: Record it as a conflict and escalate, leaving the accepted row unchanged.
Extra: Overwriting destroys evidence, and ignoring it hides a disagreement.

---

Q: [Ch07 / Idempotent Ingest] The "file loaded" mark commits, then the process crashes before the lines commit. What goes wrong on retry?
A: The file is skipped as done, so its lines are silently lost.
Extra: Commit the mark with the lines, or only after all of them.

---

Q: [Ch07 / Matching] Why is matching on amount and date unsafe?
A: Unrelated money movements can share both, so the wrong records can be paired.
Extra: Match on a shared reference, then verify currency and amount.

---

Q: [Ch07 / Matching] One payout and currency has sales of 1,750.00, fees of 43.75 and refunds of 100.00. What must the bank line show?
A: 1,606.25.
Extra: Gross − fees − refunds must equal the bank amount with zero tolerance.

---

Q: [Ch07 / Matching] What protects one bank line from being claimed by two payout batches, even under concurrent runs?
A: A database unique constraint on the claimed bank line.
Extra: A check-then-insert in application code can race.

---

Q: [Ch07 / Break Classification] A record has no partner. Timing vs missing: what decides?
A: Whether a timing rule says where the partner is expected and the deadline has not passed.
Extra: Without both a reason and a deadline, it is not "just timing".

---

Q: [Ch07 / Break Classification] The provider report shows a successful charge that your ledger lacks. Name one cause to investigate.
A: A lost webhook (also possible: a false failure or a second charge).
Extra: "Provider only" is the observation. The cause still needs evidence.

---

Q: [Ch07 / Break Classification] The ledger says 150.00 PHP and the report says 15,000.00 PHP for one reference. What error should you suspect?
A: A currency exponent error, since the amounts differ by exactly ×100.
Extra: Treat the pattern as a lead to verify, not as the proven cause.

---

Q: [Ch07 / Break Classification] All three records agree on a charge. Why can it still be wrong?
A: They can all faithfully record something that should never have happened.
Extra: For example, a customer charged twice under two references can reconcile cleanly.

---

Q: [Ch07 / Item State Machine] Why must import never upsert `state = 'unmatched'` onto an existing reconciliation item?
A: A repeated file could erase progress or reopen a terminal item.
Extra: New input moves the state forward through a guarded transition or changes nothing.

---

Q: [Ch07 / Item State Machine] Why is it a bug to evaluate only items that received new records today?
A: An item whose partner never arrives gets no new input, so it can age past its window unnoticed.
Extra: The passage of time must also be able to trigger a transition.

---

Q: [Ch07 / Item State Machine] A record is missing vs two stored records disagree: how should the response differ?
A: Wait within the aging window for a missing record, but break immediately on a disagreement.
Extra: Time can supply a missing record. Waiting does not explain a conflict between existing ones.

---

Q: [Ch07 / Resolution] The bank received less than expected and the cause is unknown. Why not edit the ledger to match?
A: That would erase your claim and hide a difference that may be the bank's or provider's error.
Extra: Investigate first. External data does not automatically win.

---

Q: [Ch07 / Resolution] You recover a confirmed payment whose webhook was lost. Why post it under the normal business reference?
A: So a late webhook is recognized as the same event and does not post it again.
Extra: One economic fact gets one business reference.

---

Q: [Ch07 / Resolution] Unexplained cash has been posted to suspense. Is the break resolved?
A: No. The cash is recorded, but its cause and ownership are still open.
Extra: A resolved break has zero left in suspense.

---

Q: [Ch07 / Resolution] A write-off was approved for 0.01 PHP, but the difference is now 0.02 PHP. May it post under that approval?
A: No. Approval covers only the exact amount and currency.
Extra: A second person must approve the new figure.

---

Q: [Ch07 / Automated Run] The morning run reports "0 breaks". What should you check before trusting it?
A: How many items were in scope and examined.
Extra: A run that examined nothing also finds nothing.

---

Q: [Ch07 / Automated Run] Why can an inner `JOIN` that defines the reconciliation scope hide breaks?
A: It drops records with no partner, which are exactly the missing ones.
Extra: Define scope first, then classify every item in it.

---

Q: [Ch07 / Automated Run] What accounting check catches an item that a classification rule silently dropped?
A: Scope must equal the sum of all buckets, per source and currency.
Extra: Scope has to be computed independently of the bucket rules.

---

Q: [Ch07 / Automated Run] Why must the missing-run alarm live outside the reconciliation job?
A: A job that never starts or has crashed cannot report its own absence.
Extra: Every expected date needs either a complete run record or a page.
