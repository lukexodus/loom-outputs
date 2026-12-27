## Chapter 8 Synthesis: Tamper Evidence and Unaided Transfer

This chapter joins two skills: **making changes to history visible**, and **designing an unfamiliar system without a template**. The thread through both is to prevent what you can, detect the rest within a stated time, and name what is left over.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    I["Intent<br/>unique business reference + correlation ID"] --> G["Guard<br/>conditional update or lock"]
    G -->|refused| X["No effect"]
    G -->|allowed| T["One commit<br/>state + balanced entry + audit record + outbox"]

    T --> O["Outbox calls the outside party"]
    O --> R{"Definite answer?"}
    R -->|yes| S["New commit<br/>consume or release the hold"]
    R -->|timeout| U["Unknown<br/>keep the hold and query"]
    U --> R

    T -->|serialized head: same commit| C["Hash chain link"]
    T -.->|batched: sealer links later| C
    C --> A["External anchor<br/>out of the writers' reach"]
    C --> V["Independent verifier<br/>recomputes from raw contents"]
    A --> V

    T --> Q["Balance checks and reconciliation"]
    E["Separate source<br/>provider, meter, statement"] --> Q

    V --> D["Alarm with a named owner"]
    Q --> D
```

The settling commit (`consume or release`) is a change like any other. It also needs its entry, audit record and chain link.

### Side-by-Side Discrimination Table

| Confusable pair | Use A for | Use B for | What goes wrong if you mix them up |
| --- | --- | --- | --- |
| **A:** audit record **B:** debug log | Business evidence of who did what and why | Diagnosing how the code behaved | The "evidence" can be missing, deleted or describe a rolled-back change |
| **A:** unique business reference **B:** correlation ID | Stopping one intent from taking effect twice | Linking all records in one flow | Making the correlation ID unique blocks legitimate follow-up records; using it only as a label stops no duplicates |
| **A:** hash chain **B:** external anchor | Linking each record to the one before | Fixing what the history was at an earlier time | A chain alone accepts a full rewrite or a cut-off end |
| **A:** tamper-evident **B:** tamper-proof | Change can be detected | Change cannot happen | Promising B when you built A |
| **A:** serialized head **B:** batched sealing | Sealing at commit, when the write rate fits | Higher write rates, when a sealing delay is acceptable | A: writers queue. B: recent events are not yet sealed |
| **A:** chain verification **B:** balance check **C:** reconciliation | A: was history altered? | B: do the books agree internally? C: do they agree with a separate source? | A passing check is taken to answer a question it never asked |
| **A:** release **B:** revoke | Undoing a reservation | Taking an entitlement back | The history records the wrong reason for the movement |
| **A:** failed **B:** unknown | The other side definitely did not act | You have no definite answer, for example after a timeout | Releasing on B lets the same value be spent twice |

One point to keep straight: "the entry and its chain row commit together" applies to the **serialized head**. With **batched chaining**, the entry commits together with what the sealer needs to find it, and the link comes later. That delay is part of your residual risk.

### Interleaved Practice Set

Try each one before opening the answer.

> [!question] Problem 1: The vanishing revoke  
> A training platform tracks exam-attempt credits as ledger entries, chained with a serialized head. There are 900 entries, and the hash at position 800 is anchored externally. An insider with database access removes one whole revoke entry and fixes the cached balance to match.
>
> For each case, say what detects it:
>
> 1. Entry 600 is deleted and nothing else in the chain changes.
> 2. Entry 600 is deleted, later entries are renumbered, and all later hashes are recomputed.
> 3. The same as case 2, but the deleted entry is 850.
>
> Would a zero-sum check or a cached-balance check help?

> [!check]- Answer & Why
>
> 1. **The chain check fails.** There is a position gap, and the next link no longer matches. The failure position shows where the chain stops agreeing, not proof of exactly what someone did.
> 2. **The chain alone passes, but the anchor fails.** Position 800 now holds a different hash. This needs an independent verifier that actually compares against the anchor.
> 3. **Neither detects it.** Positions 1 to 800 are unchanged, and everything after the anchor was rebuilt consistently. Only separate evidence, such as records from the exam system, might expose it.
>
> **Balance checks do not help here.** Removing a whole entry removes all its postings, so what remains still sums to zero. The cached balance was edited to agree.
>
> **Why it matters:** an anchor protects only what it covers, and only if it was taken before the change.

> [!question] Problem 2: The busy ticket drop  
> A platform grants and consumes event tickets as ledger units. Each append locks one chain head until commit, for 5 ms. A ticket drop produces 350 appends per second for 60 seconds.
>
> 1. What happens to the queue?
> 2. A developer proposes batched sealing: "every 10 seconds, seal all entries with an ID above the last one I sealed." Find the flaw.
> 3. With a working 10-second sealer and an anchor every 5 minutes, about how long can a new entry go without anchor coverage?
> 4. Does batched sealing change how you stop overselling?

> [!check]- Answer & Why
>
> 1. The head allows at most $1 / 0.005 = 200$ appends per second. The queue grows by $350 - 200 = 150$ per second, so about **9,000** writers are waiting after 60 seconds. Clearing them takes another **45 seconds** even with no new arrivals. In practice, many would probably time out first.
> 2. IDs do not follow commit order. A transaction holding a lower ID can commit after a higher one was sealed, and it is then **skipped silently**. Select entries that are not yet marked as sealed, and record the link and the mark in one commit.
> 3. About $10 \text{ s} + 300 \text{ s} = 310 \text{ s}$, plus the run time of the sealer and anchor jobs. If the sealer stops, the window keeps growing, so alert on the age of the oldest unsealed entry.
> 4. **No.** Overselling is stopped by the conditional update on the ticket pool row. Chaining records history and does not check stock.

> [!question] Problem 3: The helpful cleanup job  
> A seller has 1,500 available. A refund of 1,200 is reserved and sent to a payment provider. The call times out. A cleanup job releases the hold, and the seller withdraws all 1,500. Then a webhook reports that the refund succeeded.
>
> What was the root mistake, how do you repair the books, and what should the audit trail show?

> [!check]- Answer & Why  
> **Root mistake:** a timeout was treated as failure. The state was **unknown**, so the hold should have stayed while the system queried the provider. Any resend must use the same key for the same intent. A "not found" reply just after a timeout may not be final, because the request could still arrive.
>
> **Repair:** never delete the release or the withdrawal. Record the successful refund with a **new** entry. The seller's account now shows the real shortfall of **1,200**, which goes to a named owner for recovery.
>
> **Audit trail:** the release should show the cleanup job as actor, the action, the time, the reason ("timeout") and the affected entry. A correlation ID stored **before** the provider call links the refund request, the release and the late webhook.
>
> **Also check:** a repeated webhook must not post the refund twice. Use a signature check, a durable inbox and a guarded transition, plus a unique business reference on the entry.

> [!question] Problem 4: Green dashboard, red auditor  
> A team's design works like this:
>
> - Each hash is computed over the previous hash and `actor + amount + time`, joined as text.
> - The anchor is kept in another table in the same database.
> - The app's verifier checks only that each row's `prev_hash` equals the previous row's `row_hash`. It stays green.
>
> After a deploy changed the timestamp format, an auditor's script, which recomputes hashes from row contents, fails on every newer row. Find the problems.

> [!check]- Answer & Why
>
> 1. **Unstable bytes.** The same record must always produce the same bytes. Fix one encoding and version it, with the version included in the hashed bytes. Do not rewrite old rows to silence the alarm.
> 2. **No field boundaries.** Actor `user1` with amount `23` gives the same text as actor `user12` with amount `3`. Use an encoding that marks where each field starts and ends.
> 3. **Missing coverage.** Action, reason and links to the cause are not hashed, so they can be edited unnoticed.
> 4. **Weak verifier.** Comparing stored hashes never tests whether the row contents match them. Changing an amount alone would stay green.
> 5. **Anchor within reach.** Whoever can rewrite the chain can rewrite the anchor table. Store anchors outside the writers' control, and run the verifier outside the insider's control.

### Novel Transfer Challenge

> [!question] The irrigation cooperative  
> A farming cooperative gives each member a seasonal water allocation in litres. A member requests a delivery. A contractor's controller then opens the gate, and it sometimes times out. A separate flow meter reports what was actually delivered. A drought officer may cut unused allocations. Members suspect that someone has been quietly editing past deliveries.
>
> A member has 5,000 litres available. Requests for 4,000 and 3,000 arrive at the same moment. Later, the meter reports 4,150 litres for the 4,000-litre request.
>
> Design it unaided:
>
> 1. Units and accounts
> 2. The entries for this story
> 3. At least four invariants and failure points
> 4. A defence against quiet edits
> 5. One residual risk statement

> [!check]- Answer & Why  
> This is one sound design. Yours can differ if it keeps the same promises.
>
> **1. Units and accounts.** The unit is a whole litre for one season, for example `L-2027-DRY`. Accounts are `allocation pool`, `member available`, `member reserved` and `delivered`. Grants move units from the pool to the member.
>
> **2. Entries.** A conditional update lets only one request reserve first, because $4{,}000 + 3{,}000 > 5{,}000$. Assume the 4,000 request wins.
>
| Step | Available | Reserved | Delivered |
| --- | --- | --- | --- |
| Reserve | −4,000 | +4,000 | 0 |
| Settle at 4,150 | −150 | −4,000 | +4,150 |
>
> Each row sums to zero. The member ends with $5{,}000 - 4{,}150 = 850$ litres available. The water has already flowed, so record the truth and flag the 150-litre overrun. A rejected entry cannot put water back.
>
> **3. Invariants and failure points.**
>
| Invariant | Failure point | Prevent | Detect |
| --- | --- | --- | --- |
| No reservation exceeds what is available | Two requests together | Conditional update | Recompute balances from postings |
| One request gives one delivery | Retry or duplicate message | Unique reference, one key per intent if the controller supports it | Match controller and meter records |
| No hold is released on a guess | Controller timeout | **Unknown** state, query first | Age of unresolved holds, with an owner |
| Books match water delivered | Overrun or faulty meter | Volume limit on the gate, if available | Reconcile meter, controller and canal totals |
| Cuts take only unused water | Cut races with a request | Conditional revoke from `available` | Audit record with officer and reason |
>
> If the controller cannot deduplicate commands or report their status, do **not** resend blindly. Check the meter and escalate to a person.
>
> At season end, a scheduled job expires unused water with a new entry. Holds still unknown stay open until resolved.
>
> **4. Quiet edits.** Keep history append-only, with corrections as new entries. Chain the entries along with their audit fields. Anchor the head somewhere cooperative staff cannot change, and let a members' representative run a verifier that recomputes from raw records.
>
> **5. Residual risk (assuming a serialized head and daily anchoring).** "Entries created since the last anchor, up to about one day of activity, could be rewritten consistently without the chain check noticing. The amount at risk is everything recorded in that period. The treasurer compares meter and controller records daily and investigates any mismatch."
>
> **The limit to notice:** if the meter reports a false number, the chain faithfully preserves a false number. Only another source can challenge it. Cutting the anchor interval reduces exposure to rewrites but does nothing about bad readings.

**Final self-test:** for any system you design, can you say what is **prevented**, what is **detected**, **how soon**, **by whom**, and what **remains exposed**?
