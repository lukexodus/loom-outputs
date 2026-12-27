## Chapter 7 Synthesis: Automated Three-Way Reconciliation

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Separate writers, fees, combined payouts, settlement lag"] --> B["Three witnesses: ledger, provider report, bank statement"]
    B --> C["Parse outside files exactly: all rows or none"]
    C --> D["Ingest safely: file fingerprint plus line key"]
    D --> E["Match: references first, then decompose payout batches"]
    E -->|"records agree"| F["Item: matched"]
    E -->|"no partner or disagreement"| G["Classify: partner, currency, amount"]
    G -->|"expected, within its window"| H["Item waits, age keeps counting"]
    H -->|"new record arrives"| E
    H -->|"window expires"| I["Item: break"]
    G -->|"unexpected"| I
    I --> J["Investigate the cause"]
    J --> K["Resolve with new linked entries, never edits"]
    K --> L["Item: resolved"]
    M["Automated run: scope equals sum of buckets"] --> E
    M --> N["Every expected date: complete run or page"]
    O["Watchdog outside the job"] --> N
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when... | Use the second when... | Failure if you confuse them |
| --- | --- | --- | --- |
| **File fingerprint** vs **line key** | Asking "are these the exact same bytes?" | Asking "is this the same money movement?" | A corrected file duplicates its unchanged rows |
| **Already present** vs **conflict** | Same key, same content | Same key, different content | A changed amount is silently lost or overwrites evidence |
| **File control totals** vs **three-way match** | Checking that a file is complete and agrees with itself | Checking that outside records support each other | A well-formed but wrong file is trusted |
| **Reference match** vs **batch decomposition** | Pairing one sale with its ledger entry | Explaining one deposit made of many sales, fees and refunds | Good payouts look like breaks, or unrelated amounts get paired |
| **Timing** vs **missing** | You can say where the record will appear and by when | No rule explains the absence, or the deadline passed | Real losses wait forever, or normal lag floods the queue |
| **Correction** vs **dispute** | Your own entry is wrong | Their amount is wrong | You erase a claim to money you are still owed |
| **Suspense** vs **write-off** | Cash moved but its cause is unproven | A second person approves accepting the exact loss or gain | A parked problem is treated as solved |
| **Zero breaks** vs **complete run** | Reporting what was found among examined items | Proving the whole scope was examined | A job that did nothing looks like success |

### Interleaved Practice Set

> [!question] Problem 1: The "corrected" file  
> Payout PO-88 (PHP) was loaded and matched. It held charge `ch_1` (gross 1,000.00, fee 35.00), charge `ch_2` (gross 2,500.00, fee 87.50) and refund `rf_1` (400.00). The bank received 2,977.50.
>
> A new file for PO-88 arrives. It passes its own control totals, but `ch_2` now shows a fee of 90.00.
>
> Does the original batch balance? What happens to each row of the new file? May you update the stored fee?

> [!check]- Answer & Why  
> **The original balances.** Gross 3,500.00 − fees 122.50 − refunds 400.00 = **2,977.50**, equal to the deposit.
>
> **The new file** has different bytes, so its fingerprint is new. Line keys then decide row by row:
>
> - `ch_1` and `rf_1`: already present.
> - `ch_2`: same key, different content, so record a **conflict** and escalate.
>
> **Do not overwrite.** Keep both versions of the received bytes. The new fee would imply a net of 2,975.00, which does not agree with the bank. That is useful evidence, though it does not prove why the provider changed the row.
>
> The file may be marked loaded only if the conflict is saved in the same transaction as that mark, or before it.

> [!question] Problem 2: "Only 4 breaks, we're fine"  
> A run reports 200 PHP items in scope: 182 matched, 11 timing, 4 breaks. Two of the breaks are +500.00 and −500.00, so a teammate says they cancel out. The run is about to be marked `complete`.
>
> What do you do?

> [!check]- Answer & Why  
> **Stop the run from completing and page.** 182 + 11 + 4 = **197**, so 3 items have no bucket. One likely cause is a `JOIN` that drops rows with no partner, which are exactly the rows you most need to see. Define the scope first, then classify every item in it.
>
> **The ±500.00 breaks do not cancel.** They are two separate items with their own references and causes. Netting them hides both.
>
> Also check that the amounts, not only the counts, add up per source and currency.

> [!question] Problem 3: Two missing records  
> Both are found in the same run:
>
> - **A:** The provider report shows `ch_77`, PHP 750.00, succeeded yesterday morning. The ledger has no posting for it, the order still says "pending", and the aging window has passed.
> - **B:** The ledger shows `ch_78`, posted at 23:58. The report closed at 23:55.
>
> Classify each and say what happens next.

> [!check]- Answer & Why  
> **A is missing from the ledger**, and it is a break. A lost webhook is a good suspect, but the label is not the cause. Confirm the event with the provider, then apply the **normal payment transition under the normal business reference**. A late webhook will then find the work already done and will not post twice. Link the entry to the break and resolve it.
>
> **B is timing**, assuming the 23:55 cut-off is a documented rule. State **where** (the next provider report) and **by when** (that report's expected date). Post nothing. Keep the same item and do not reset its age. If it misses the deadline, it becomes a break, missing from the provider report.

> [!question] Problem 4: The short deposit  
> A payout's rows correctly decompose to a net of PHP 9,650.00. The bank received PHP 9,550.00. Nobody knows why. A teammate suggests editing the ledger amount to 9,550.00.
>
> What should be recorded instead?

> [!check]- Answer & Why  
> **Do not edit history.** Record only the cash that actually arrived, with a balanced entry linked to the break:
>
| Account | Debit | Credit |
| --- | --- | --- |
| Bank | 9,550.00 |  |
| Provider receivable |  | 9,550.00 |
>
> This leaves **100.00 still owed** by the provider in your books. Open a dispute and keep the break open.
>
> If the business later chooses to give up the 100.00, a **second person** must approve exactly PHP 100.00 before a write-off entry posts (debit a loss account, credit the receivable).

### Novel Transfer Challenge

> [!question] Cash on delivery  
> An online shop uses a courier that collects cash from buyers. The courier sends a remittance file, keeps fees and deposits the rest in the shop's bank account.
>
> Remittance `R-12` (PHP) lists:
>
> - Parcels P1, P2 and P3, delivered: 1,250.50, 899.00 and 2,100.00
> - A 25.00 handling fee for each delivered parcel
> - Parcel P4, returned: nothing collected, 60.00 return fee
> - Footer: 4 parcel rows, net 4,114.50
>
> The bank receives 4,114.50. The shop's records also show P5 (500.00) delivered after the courier's cut-off.
>
> Two days later, `R-12-final.csv` arrives. It repeats the four rows and adds P6, delivered, 300.00, fee 25.00. Its footer says 5 rows, net 4,389.50. No new money has arrived. The shop's records show P6 as delivered.
>
> 1. Name the three witnesses.
> 2. Verify the first payout.
> 3. Handle P5.
> 4. Handle the second file and P6.
> 5. The reconciliation job sends its own "I failed" alert. Is that enough?

> [!check]- Answer & Why  
> **1. Witnesses.** The shop's ledger and parcel records (what the shop believes), the courier's remittance file (what the courier says), and the bank statement (what arrived). The courier plays the role of the payment provider.
>
> **2. First payout.** Collected: 1,250.50 + 899.00 + 2,100.00 = 4,249.50. Fees: 75.00 + 60.00 = 135.00. Net: **4,114.50**, matching the footer and the bank. In integer centavos: 424950 − 13500 = 411450. P1 to P4 can be matched, and the bank line is now claimed.
>
> **3. P5** is **timing** if the cut-off rule is documented. It should appear in the next remittance by a stated date. It stays open and ages until then.
>
> **4. Second file.** Check it on its own first: 4,549.50 collected − 160.00 fees = 4,389.50, and it has 5 rows. It is acceptable to load.
>
> - P1 to P4 are already present by line key. The new filename does not matter.
> - P6 is a new line.
> - `R-12` now implies 275.00 more than the deposit. Record that difference against P6 and the revised batch.
>
> Do **not** reopen the matched items or claim the old bank line again. P6 gets its own item. It can wait only if a rule or confirmed schedule says where the 275.00 will arrive and by when. Otherwise it is a break, missing at the bank. Ask the courier.
>
> A clean footer proves the file agrees with itself, not that the shop received the money.
>
> **5. Not enough.** A job that never starts cannot report its failure. A check **outside the job** must look for a `complete` run record on every expected date and page when there is none.
