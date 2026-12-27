## Sagas: Local Commits plus Compensations

### Advance Organizer

A checkout touches things that no single database transaction can cover: your tables, a card provider's systems, a ticket, an email. You already have three tools that matter here:

- **Correct by adding (ch02.it09):** you fix a wrong journal entry by posting a new one, never by editing the old one.
- **Transactional outbox (ch06.it01):** you save a state change and the "do the next thing" message in one commit, and a relay delivers that message at least once.
- **Why not two-phase commit (ch06.it04):** an ordinary payment API offers no "prepare, then wait for my decision" step, so you cannot make its work and yours commit together.

That leaves a problem. If step 3 of a checkout fails after steps 1 and 2 have already committed, **what puts things right?** This unit answers that with an ordering discipline. Assume throughout that callers are already authenticated. The focus here is keeping value correct.

> [!question] Entry Prediction  
> A checkout first **captures** (actually takes) $50.00 from Ana's card, then tries to reserve a concert seat. No seats are left. The error handler runs `ROLLBACK`.
>
> 1. Does Ana get her money back?
> 2. What would you change?

> [!check]- Answer & Why
>
> 1. **No.** `ROLLBACK` discards only the uncommitted changes of the current database transaction. The capture happened in the provider's system. If your record of the charge was in that same uncommitted transaction, the rollback removes your only evidence and leaves an **orphaned charge**.
> 2. Record the intent to charge before calling the provider. Return the money with a **refund**, which is a new action. Better still, **reserve the seat before capturing**, so that "sold out" is discovered while no money has moved.

### Intuition to Formalism (Concreteness Fading)

#### The concrete scenario

Ana buys the last seat for $50.00. The seller earns $45.00 and the platform keeps $5.00. The work is:

1. Reserve the seat.
2. **Authorize** the card (the bank sets the money aside but does not move it).
3. Capture the card.
4. Grant the ticket (her **entitlement**, meaning her right to attend).
5. Email a receipt.

Each step commits on its own. So for every step, ask two questions:

- **Can it say "no"?** A permanent refusal, such as "sold out" or "card declined", is different from "not yet", such as a brief outage.
- **Can it be undone, and at what cost?**

#### Three new terms

- A **saga** is one business operation carried out as a sequence of separately committed steps, with a planned response for failure at each step.
- A **compensating action** is a *new* operation that counteracts an earlier committed step. Releasing a seat counteracts reserving it. **Voiding** (cancelling an uncaptured authorization) counteracts authorizing.
- The **point of no return** (often called the *pivot*) is the step whose success commits you to finishing. Before it, a definitive failure is answered by compensating. After it, failures are answered by retrying.

#### The representation

| # | Step | Can it say "no"? | Compensating action | Position |
| --- | --- | --- | --- | --- |
| 1 | Reserve seat | Yes, sold out | Release seat | Before |
| 2 | Authorize $50.00 | Yes, declined | Void authorization | Before |
| 3 | Capture $50.00 | Yes, capture refused | None planned | **Point of no return** |
| 4 | Grant ticket | Must not; only "not yet" | None, retry | After |
| 5 | Email receipt | Never a reason to cancel | None, retry | After |

A bounced receipt goes to the escalation queue for exhausted retries. It never triggers a refund.

```mermaid
flowchart TD
    S1["1. Reserve seat"] -->|reserved| S2["2. Authorize card"]
    S1 -->|sold out| X["Order cancelled"]
    S2 -->|authorized| S3{"3. Capture card<br/>POINT OF NO RETURN"}
    S2 -->|declined| C1["Release seat"]
    S3 -->|definite failure| C2["Void authorization"]
    C2 --> C1
    C1 --> X
    S3 -->|unknown outcome| Q["Query provider"]
    Q -->|answer found| S3
    S3 -->|success| S4["4. Grant ticket<br/>retry until done"]
    S4 --> S5["5. Send receipt<br/>retry until done"]
```

Notice the direction of travel. Compensations run **backwards**, newest first, because later steps were built on earlier ones. After the pivot there are no backward arrows.

#### The abstract rule

Number the steps $s_1, \dots, s_n$. Let $s_p$ be the point of no return and $c_i$ the compensation for step $s_i$. A finished saga ends in one of two shapes:

$$
\text{success: } s_1, \dots, s_n
$$

$$
\text{cancelled at step } k \le p: \quad s_1, \dots, s_{k-1},\; c_{k-1}, \dots, c_1
$$

The ordering rule behind this is:

> **Whatever can say "no" goes at or before the point of no return. Whatever comes after it can only say "not yet".**

#### Worked example: building the Ana checkout

**Step 1: reserve the seat.** In one local transaction, take the seat with an atomic conditional update (`... SET seats_left = seats_left - 1 WHERE seats_left > 0`). Insert a reservation with status `held` and an expiry, and write an outbox message "authorize this order".  
*Why:* check-then-act under READ COMMITTED could sell the last seat twice. The outbox closes the gap between committing and publishing.

**Step 2: authorize.** Record the intent and an idempotency key, commit, call the provider, then record the result.  
*Why:* a redelivered outbox message reuses the same key, so it does not create a second authorization. No money has moved, so there is no journal entry yet.

**Step 3a: prepare to capture.** A seat hold can expire. If it expired after capture, step 4 could say "no". So make the reservation firm *before* the pivot:

```sql
BEGIN;
UPDATE reservations SET status = 'firm'
 WHERE order_id = :order AND status = 'held' AND expires_at > now();

UPDATE orders SET status = 'capturing', capture_key = :key
 WHERE id = :order AND status = 'authorized';
-- Each UPDATE must affect 1 row. Otherwise ROLLBACK and do not call.
COMMIT;
```

*Why:* the expiry check sits inside the write, so no gap separates checking from acting. If the hold has lapsed, start cancelling: void the authorization and release the seat.

**Step 3b: capture, then record the evidence.** Call the provider outside any database transaction. On confirmed success, one local transaction moves the order from `capturing` to `captured`, writes the outbox message "grant ticket", and posts:

| Account | Debit (USD cents) | Credit (USD cents) |
| --- | --- | --- |
| Provider receivable | 5000 |  |
| Seller payable |  | 4500 |
| Platform fee revenue |  | 500 |

*Why:* the status change and the posting succeed or fail together. A duplicate capture webhook is caught by the inbox and the guarded status change, so it posts nothing.

**Steps 4 and 5: finish forward.** Grant the ticket once per order (unique business reference), then send the receipt. Retry temporary failures with backoff and jitter.  
*Why:* Ana has paid. The correct response to a slow ticket service is to deliver the ticket late, not to take apart a valid sale.

#### Faded example

> [!question] Complete the design  
> A live course has limited seats. An external learning platform must hold Ben's account, and it can **permanently reject** an email address. It supports creating a *disabled* account, activating it, and deleting a disabled one. Activation of an existing account only fails temporarily.
>
> Order these actions, give the compensations, and mark the point of no return: *capture payment, activate account, hold seat, create disabled account, authorize card.* Assume the seat hold is made firm before capture, as above.

> [!check]- Answer & Why
>
| # | Step | Compensation |
| --- | --- | --- |
| 1 | Hold seat | Release seat |
| 2 | Create disabled account | Delete account |
| 3 | Authorize card | Void authorization |
| 4 | **Capture payment (point of no return)** | none planned |
| 5 | Activate account | retry |
>
> The platform's ability to say "no" lives in account *creation*, so creation must come before capture. *Activation* can only say "not yet", so it is safe afterwards. Splitting one action into a refusable part and a sure-to-finish part is a powerful way to satisfy the ordering rule. Steps 2 and 3 could be swapped, since both are cleanly reversible.

### First-Principles Mechanism & Misconceptions

#### Why the pieces fit together

A database can roll back because it controls the changes and has not yet made them permanent. Once a step commits, or an outside system acts, that control is gone. A saga therefore makes recovery **explicit**: you write the undoing operations yourself.

The chain between steps relies on what you already know. Each local commit records the new status and the next outbox message together. Delivery is at least once, so every receiver must cope with duplicates.

#### Boundary: "unknown" is not "no"

Suppose the capture call times out. The money may or may not have moved. Voiding and releasing the seat now could give away a seat Ana has paid for. Granting the ticket could give away a ticket she has not paid for.

Do neither. Keep the order in `capturing`, **query the provider**, and act on the evidence. Compensate only on definitive failure.

#### Misconception 1: "Compensation erases the step, like a rollback"

> [!question] Predict  
> A badly ordered checkout captured $50.00, then found no seat and refunded it. The provider keeps its $1.75 processing fee. Is everything as if the order never happened?

> [!check]- Answer & Why  
> **Refute: no.** The journal holds three entries, all permanent (amounts in cents):
>
| Entry | Debit | Credit |
| --- | --- | --- |
| Capture | Provider receivable 5000 | Seller payable 4500; Platform fee revenue 500 |
| Processing fee | Provider cost 175 | Provider receivable 175 |
| Refund | Seller payable 4500; Platform fee revenue 500 | Provider receivable 5000 |
>
> Seller payable and fee revenue return to zero. But you are **175 cents poorer**: provider cost shows 175, and provider receivable shows a 175 credit balance, meaning you now owe the provider. Ana's statement can show both a charge and a refund.
>
> **Repair:** a compensation is a new forward operation with its own idempotency key, evidence and posting. It can also time out, so give it the same care as the original call. It restores what the *business* cares about, not the past.

The same reasoning applies to plain rows. To release a seat, never write back the old count, which would overwrite other buyers' changes (a lost update). Change the reservation from `held` or `firm` to `released` with a guarded update, and only if that affects one row, run `seats_left = seats_left + 1` in the same transaction.

#### Misconception 2: "A saga hides its intermediate states"

> [!question] Predict  
> Ana's saga has reserved the last seat, and her card will be declined in ten seconds. Ben asks for a seat five seconds from now. What does he see?

> [!check]- Answer & Why  
> **Refute: he sees "sold out".** Step 1 committed, so READ COMMITTED readers see it immediately.
>
| Time | Ana's saga | Ben |
| --- | --- | --- |
| 0 s | Reserves last seat, commits |  |
| 5 s | Waiting on the card | Sees 0 seats and leaves |
| 10 s | Declined; releases seat | Already gone |
>
> A stronger isolation level does not help. Isolation protects **one transaction**, and a saga is several.
>
> **Repair:** design as if every intermediate state will be read. Label it honestly (`held`, not `sold`). Make readers respect the label. Do not expose anything spendable or usable while it might still be compensated.

The risk is larger with money. In the badly ordered checkout, a payout job could read the 4500 seller payable *before* the refund and send it to the seller. The refund would then leave the seller owing you $45.00. If funds can still be reversed by the saga, keep them out of the **available** balance.

#### Boundary: after the sale

If Ana changes her mind after capture, that is a **new** refund operation with its own rules. It does not reopen the backward path of the finished checkout.

### Contrasting Cases

|  | Ticket checkout | Wallet payout | Wallet-to-wallet transfer |
| --- | --- | --- | --- |
| Where the work happens | Your database and a provider | Your database and a bank | One database only |
| Before the pivot | Hold seat, authorize | Move funds into "payouts in progress" | Not needed |
| Point of no return | Capture | Bank accepts the payout | Not needed |
| Definitive failure | Void, release | Post funds back to the wallet | `ROLLBACK` |
| Can others see half-done work? | Yes | Yes | No |
| Use a saga? | **Yes** | **Yes** | **No** |

**The payout is something you have already built.** "Reserve, Call, Confirm" (ch05.it05) is a small saga. Reserving is compensable, the bank call is the pivot, and confirming is retried forward. "Release only on definitive failure" is the rule for when to compensate.

**The transfer is the non-example.** Both postings fit in one transaction. Splitting them into a saga would create a visible moment where the money has left one wallet and not reached the other, plus compensation code you never needed.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back: how does the response to failure differ before and after the point of no return? Why must steps that can refuse come before it?

> [!check]- Answer & Why  
> Before it (or at it, on a definitive failure), compensate the completed steps in reverse order. After it, retry forward until done. A permanent refusal after the pivot would leave you unable to finish and with no planned way back, for example a customer who has paid for a seat that does not exist. An unknown outcome is neither success nor failure, so resolve it before choosing a direction.

> [!question] 2. Discrimination  
> Label each as **rollback**, **compensating action**, or **unsafe**:
>
> - (a) A uniqueness violation aborts an uncommitted transaction.
> - (b) You void an authorization after the seat turns out to be unavailable.
> - (c) You delete the captured order's journal entry after refunding.
> - (d) You post a reversing entry for a committed reservation of funds.

> [!check]- Answer & Why
>
> - (a) **Rollback.** Nothing was committed, so the database discards it.
> - (b) **Compensating action.** It is a new operation against an earlier successful one.
> - (c) **Unsafe.** It destroys history, and the refund then has no original to offset, so balances become wrong.
> - (d) **Compensating action.** Both entries remain, and their effects net to zero.

> [!question] 3. Novel transfer  
> A travel package needs: a hotel booking (free to cancel), card authorization, card capture (refundable, but you lose the fee), and a **non-refundable** flight purchase that the airline may refuse as sold out. It ends with an itinerary email. Order the steps and choose the point of no return. Justify why capture is or is not the pivot here.

> [!check]- Answer & Why
>
> 1. Book hotel (compensation: cancel)
> 2. Authorize card (compensation: void)
> 3. Capture card (compensation: refund)
> 4. **Buy flight (point of no return)**
> 5. Send itinerary (retry)
>
> **Capture is not the pivot.** It has a workable, though costly, compensation. The flight has none. Buying the flight before capturing would be wrong: capture can still say "no", leaving you with a flight you paid for and cannot return. The price of this order is that a sold-out flight forces a refund and a lost fee. That is cheaper than an unpaid, non-refundable ticket. A timeout on the flight purchase means asking the airline what happened *before* refunding.

> [!question] 4. Spiral link (ch02.it09 and ch05.it05)  
> A user withdraws $30.00. You moved it from their wallet to "payouts in progress" (a holding account for money you still owe) and called the bank. (i) The bank definitively rejects. What do you post? (ii) What changes if the call only timed out?

> [!check]- Answer & Why  
> (i) Post a **new** entry: debit payouts in progress 3000, credit user wallet 3000 (USD cents), in the same transaction as the guarded status change to failed. The original reservation entry stays, so the history shows both the attempt and its reversal.
>
> (ii) Post nothing yet. The bank may have paid. Query first. Returning the funds on a timeout could let the user spend $30.00 that has already left, which is a double-spend.

### Retention Anchors

**Primitives**

- **Saga:** separately committed steps with a planned response to failure.
- **Compensating action:** a new operation that counteracts a committed one.
- **Point of no return:** the step after which you only go forward.

**Causal edges**

- Committed or external work cannot be rolled back → undoing must be designed as new work.
- A step can refuse → place it at or before the pivot.
- Each step commits → others can see the half-finished operation.
- Outcome unknown → resolve it before going backward or forward.

**Refuted**

- ✗ "Compensation erases." → History remains, and costs may remain too.
- ✗ "A saga isolates like a transaction." → Every committed step is visible.
- ✗ "Every multi-step flow needs a saga." → If one local transaction can cover it, use that.
