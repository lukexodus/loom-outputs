## Chapter 5 Synthesis: Idempotent State Machines for Money

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Scattered boolean flags"] -->|"allow contradictory rows"| B["One status field and a transition table"]
    B -->|"moves must be enforced"| C["Guarded compare-and-set update"]
    C -->|"1 row changed"| D["Apply the transition"]
    C -->|"0 rows changed"| E["Classify: missing, already applied or not allowed"]
    D -->|"money moved"| F["State and journal entry in one transaction"]
    F -->|"keyed by business fact"| G["One fact, at most one posting"]
    D -->|"next step leaves the database"| H["Reserve and record intent, then commit"]
    H --> I["Call provider with a stable key"]
    I -->|"success is certain"| F
    I -->|"failure is certain"| J["Release the hold"]
    I -->|"unknown or only accepted"| K["Waiting state with resolver and clock"]
    K -->|"evidence arrives"| C
    K -->|"limit reached"| L["Escalate and keep the hold"]
    E -->|"facts cannot both be true"| L
    F -->|"later money moves"| M["Refunds and disputes as new records and entries"]
    M -->|"refunds share a limit"| N["Gate requests through one locked row"]
    O["Replay tests: shuffle, redeliver, twin, assert"] -.->|"challenge"| C
    O -.->|"challenge"| G
    O -.->|"challenge"| K
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | Failure if confused |
| --- | --- | --- | --- |
| **A:** Status guard **B:** Version guard | The machine only moves forward | The machine can loop back to a status | A stale writer matches a status that has come around again |
| **A:** Already applied **B:** Not allowed | The row or its history shows this move happened | The move never happened and is not legal from here | Retries become errors, or real conflicts are reported as success |
| **A:** Event ID **B:** Business key | Recognizing the same message again | Preventing the same money move from posting twice | A twin message posts a second time |
| **A:** One transaction **B:** Reserve, call, confirm | All effects are in your database | Value moves at an outside provider | A rollback erases your record but not the provider's action |
| **A:** Release **B:** Keep held and escalate | It did not happen and will not happen | The outcome is unknown, even after the retry limit | Money is spent twice |
| **A:** Ignore **B:** Defer | The fact adds nothing to act on | The fact may apply once an earlier one arrives | A needed event is never applied |
| **A:** Late event **B:** Contradiction | Both statements can be true | Both cannot be true | Normal reordering raises alarms, or real conflicts are buried |
| **A:** Refund **B:** Chargeback | You initiate the return of money | A dispute is opened against a captured payment | A forced debit is rejected by your refund limit and goes unrecorded |
| **A:** Gate a decision **B:** Record a fact | You can still refuse, such as a new refund request | The outside world has already acted | Your books hide money that has moved |

### Interleaved Practice Set

> [!question] Problem 1: The handler that says "success"  
> A capture webhook handler runs this, returning success if the update changes 0 rows and the status is already `captured`:
>
> 
>
```sql
-- Transaction 1
UPDATE payment SET status = 'captured'
WHERE id = :id AND status = 'capture_pending';
COMMIT;

-- Transaction 2
INSERT INTO journal_entry (business_ref) VALUES (:event_id);
-- entry lines inserted here
COMMIT;
```
>
> The process crashes between the two transactions, and the provider redelivers. What happens, and what must change?

> [!check]- Answer & Why  
> The redelivery changes 0 rows, finds `captured`, and returns success. The provider stops retrying, so **the entry is never posted**. The trial balance still sums to zero, because a missing entry unbalances nothing.
>
> Fix:
>
> - Put the status change and the posting in **one transaction**.
> - Use a unique business key such as `payment:{id}:captured`, not the event ID.
> - Recognize "already applied" from later states too. A payment that is now refunded was still captured.
> - Query for payments that were captured but have no capture entry, to find rows already damaged.

> [!question] Problem 2: Three refunds and a leftover centavo  
> A payment captured 10,000 minor units. Refunds of 3,000 are confirmed and 4,000 are pending.
>
> 1. Can a new request for 4,000 proceed? What is the most that can?
> 2. Two workers each request 2,000 at the same time. Each runs `SELECT SUM(...)` over the refund rows, sees room, and inserts. What goes wrong?
> 3. On a different 10,000 payment, a fee of 100 is returned in proportion across refunds of 3,333, 3,333 and 3,334. How much goes back each time?

> [!check]- Answer & Why
>
> 1. No. 3,000 + 4,000 + 4,000 = 11,000, which exceeds 10,000. The most is **3,000**. The pending amount counts because that money may already have moved.
> 2. Both can read a total of 7,000 and both insert, giving 11,000. This is write skew. Lock the parent payment row before summing and inserting, or store the reserved total on that row and update it conditionally.
> 3. Round the cumulative total down, then subtract what was already returned:
>
| Cumulative refund | Cumulative fee | This refund's share |
| --- | --- | --- |
| 3,333 | 33 | 33 |
| 6,666 | 66 | 33 |
| 10,000 | 100 | 34 |
>
> Rounding each share on its own gives 33 + 33 + 33 = 99 and loses one unit.

> [!question] Problem 3: Sort the mail  
> A payment is `captured` for PHP 5,000.00 under charge `ch_1`. Choose apply, ignore, defer or escalate:
>
> 1. A new event ID reports `ch_1` captured, PHP 5,000.00.
> 2. An event reports `ch_1` captured, PHP 4,500.00.
> 3. The authorization success for `ch_1` arrives only now.
> 4. An event reports that the capture of `ch_1` failed.
> 5. A dispute arrives for a *different* payment that is still `capture_pending`.

> [!check]- Answer & Why
>
> 1. **Ignore** and record it. It is a twin: a new message about the same fact.
> 2. **Escalate.** Same charge, different amount, so it is not a harmless repeat.
> 3. **Ignore** and record it. It is late, but authorization followed by capture can both be true.
> 4. **Escalate.** A single capture cannot have both succeeded and failed. Keep the evidence and freeze automatic changes.
> 5. **Defer**, with a cap and a resolver. A dispute implies a capture you have not yet recorded, so ask the provider. Apply the capture and then the dispute once confirmed, or escalate at the limit.

> [!question] Problem 4: The helpful cleanup job  
> A job finds payouts stuck in `sending` for 10 minutes, marks them `failed`, releases the hold, and lets the seller retry with a new key. All its updates use status guards. Is it safe?

> [!check]- Answer & Why  
> **No.** The guard stops two workers from both making the same move. It cannot tell you whether the move is *true*. Ten minutes of silence does not prove failure, so the first payout may still succeed while the retry also pays.
>
> The job should ask the provider about the original intent. If it resends, it uses the **same key**, and only while the provider still honors that key. If the outcome stays unknown, keep the hold and escalate.

### Novel Transfer Challenge

> [!question] The prepaid electricity kiosk  
> A customer's wallet holds 50,000 centavos available. She buys a 30,000 electricity token from a utility. The utility's API may answer "accepted" and report the result later by webhook. An issued token can also be voided later if unused.
>
> This happens:
>
> 1. Your worker calls the utility and the call times out.
> 2. She taps "buy 30,000" again as a separate purchase.
> 3. A `token.issued` webhook arrives for the first purchase.
> 4. The worker's timeout handler now runs.
> 5. A second `token.issued` arrives with a different event ID.
> 6. A `token.rejected` arrives for the same purchase.
>
> Trace the state and balances. Then answer: what changes if step 6 arrives *before* step 3, and how would a later `token.voided` differ from step 6?

> [!check]- Answer & Why  
> **Setup.** In one transaction, conditionally move 30,000 from available to held (only if available is at least 30,000) and store the purchase intent with its key. Then move `reserved → sending`, commit, and only then call.
>
| Step | Action | State of first purchase | Available / held |
| --- | --- | --- | --- |
| 1 | Outcome unknown, nothing released | `sending` | 20,000 / 30,000 |
| 2 | Refused: 20,000 is less than 30,000 | `sending` | 20,000 / 30,000 |
| 3 | Guarded move, clear hold and post entry in one transaction | `issued` | 20,000 / 0 |
| 4 | Guarded `sending → pending` changes 0 rows, so read and leave it | `issued` | 20,000 / 0 |
| 5 | Twin with matching details: record and ignore | `issued` | 20,000 / 0 |
| 6 | Contradiction: keep evidence, freeze, assign a person | `issued`, flagged | 20,000 / 0 |
>
> The entry at step 3 is keyed `purchase:{id}:issued`. It reduces what you owe the customer by 30,000 and raises what you owe the utility by 30,000, so its lines sum to zero.
>
> **If rejection arrives first**, you release the hold and record `failed`, giving 50,000 / 0. The later `token.issued` contradicts that and must be escalated, not ignored because `failed` is terminal. She may have spent the released money by then. Resolution may require a new entry that leaves her balance negative.
>
> **A void is different** because "issued" and "later voided" can both be true. It is a legal new event: keep the original entry, post a reversing entry, and credit the wallet once, keyed to the void.
>
> **Replay test.** Shuffle and duplicate steps 3, 5 and 6, and run step 4 at different positions. After every step, assert that:
>
> - held equals the total of unfinished purchases
> - each purchase has at most one issue entry
> - state and ledger agree
> - both conflicting reports end with an open case
>
> Test concurrent purchases separately, because passing replay tests does not prove concurrency safety.
