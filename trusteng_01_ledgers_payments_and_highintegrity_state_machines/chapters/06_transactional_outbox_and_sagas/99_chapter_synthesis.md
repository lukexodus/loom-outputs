## Chapter 6 Synthesis: Transactional Outbox and Sagas

The chapter answers one question: **how do you finish one business action across several systems when any process can die at any moment?**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["One business action across several systems"] --> B{"Can every participant do a binding prepare?"}
    B -->|"Yes"| C["2PC is possible, but in-doubt participants hold locks"]
    B -->|"No"| D["Saga: local commits plus planned responses"]
    D --> E["Orchestrator: saga position is committed"]
    E --> F["One commit: state, history, outbox command, any ledger entry"]
    F --> G["Relay: claim, publish, mark"]
    G --> H["Duplicates and reordering can happen"]
    H --> I["Receiver: idempotency key, or inbox plus per-entity number"]
    I --> J{"What came back?"}
    J -->|"Success"| K["Commit the next step"]
    J -->|"No answer"| L["Query, or resend with the same key"]
    J -->|"Refused before or at the pivot"| M["Compensate with a new operation"]
    L --> J
    K --> F
    M -->|"Confirmed"| N["Compensated"]
    M -->|"Refused or attempts exhausted"| O["STUCK with owner, reason and alert"]
    P["Crash-injection drill"] -.->|"tests"| F
    P -.->|"tests"| G
    P -.->|"tests"| I
    P -.->|"tests"| M
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | What goes wrong if you mix them up |
| --- | --- | --- | --- |
| **Local transaction** vs **saga** | All changes fit in one database | Steps commit in separate systems | A needless saga exposes half-finished work. A "transaction" around an API call cannot undo the call. |
| **2PC** vs **saga** | Every participant supports prepare, and waiting with locks is acceptable | A participant cannot prepare or cannot wait | 2PC is impossible without support. A saga gives no isolation. |
| **Rollback** vs **compensation** | The work is not committed yet | The work is committed or external | Deleting history hides what happened to the money. |
| **Outbox** vs **inbox** | You must not lose a message you owe | You must not apply a received message twice | An outbox alone still delivers duplicates. |
| **Deduplication** vs **sequencing** | The question is "Have I done this already?" | The question is "Is it this event's turn?" | A new event can still arrive too early. |
| **`SKIP LOCKED`** vs **plain `FOR UPDATE`** | Workers take independent jobs | Contenders must see each other's result | Skipping a locked balance or limit row means deciding without it. |
| **Refusal** vs **no answer** | The receiver definitely said no | You do not know what happened | Compensating on silence can undo one side while the other succeeds. |
| **Retry** vs **`STUCK`** | The failure may pass and attempts remain | Refusal is permanent or attempts are used up | Endless retries hide the problem. Early escalation floods people. |
| **Before the pivot** vs **after the pivot** | You can still go backward | You only go forward | A step that can refuse, placed too late, leaves no clean way out. |

### Interleaved Practice Set

> [!question] Problem 1: The shuffled order  
> Two relay copies use `FOR UPDATE SKIP LOCKED` on the outbox. A consumer has `applied_seq = 0` for order 42. It receives these messages, in this order:
>
| Arrival | Sequence number | `message_id` |
| --- | --- | --- |
| 1st | 1 | `a` |
| 2nd | 3 | `c` |
| 3rd | 2 | `b` |
| 4th | 2 | `b` |
| 5th | 3 | `c` |
| 6th | 2 | `z` |
>
> What does the consumer do with each one? How could arrivals 2 and 4 happen without any bug in the relay?

> [!check]- Answer & Why
>
| Arrival | Action | `applied_seq` after |
| --- | --- | --- |
| 1, `a` | record, apply, advance, commit, ack | 1 |
| 3, `c` | gap, so retry later | 1 |
| 2, `b` | record, apply, advance, commit, ack | 2 |
| 2, `b` again | ack, change nothing | 2 |
| 3, `c` again | record, apply, advance, commit, ack | 3 |
| 2, `z` | escalate: same number, different event | 3 |
>
> **Early arrival:** one relay copy can claim an earlier row while the other skips it and publishes a later row first.
>
> **Duplicate:** a relay can publish, then crash before setting `sent_at`. The next relay sends the row again.
>
> **The lesson:** the relay keeps messages from being lost. The consumer makes repeats harmless and restores the order.

> [!question] Problem 2: Find the four faults  
> A seat booking has already committed the seat reservation. Then this runs:
>
> 
>
```python
try:
    provider.charge(card, amount, key=str(uuid4()))
except Timeout:
    release_seat(order_id)
    set_state(order_id, "CANCELLED")
    db.commit()
    broker.publish("OrderCancelled", order_id)
```
>
> Name four faults and give the fix for each.

> [!check]- Answer & Why
>
> 1. **No committed intent before the call.** If the process dies during the charge, nothing says a charge was attempted. Commit a `CHARGING` state and the key first, with the command in the outbox if a worker makes the call.
> 2. **A new key on every attempt.** The provider cannot recognise a resend, so the customer can be charged twice. Store one key for this step and reuse it.
> 3. **Timeout treated as failure.** The charge may have succeeded. Query the provider or resend with the same key, within the time it still honours that key.
> 4. **Publish after commit.** A crash between the two loses the message. Write an outbox row in the same commit as the state change.
>
> The `try/except` also gives no protection against a dead process, because the handler never runs.

> [!question] Problem 3: The refund that will not finish  
> A hotel refuses a booking after the customer has paid ₱3,000, so your saga requests a refund. Consider three separate outcomes:
>
> - (a) The request times out.
> - (b) The provider replies `PENDING`.
> - (c) The provider replies that the refund is permanently refused.
>
> For each one, what should the saga do? When do you post the refund to the ledger?

> [!check]- Answer & Why
>
> - **(a) Unknown.** Look up the refund, or resend with the same idempotency key. Use limited backoff with jitter. If attempts run out, move to `STUCK`.
> - **(b) Not success yet.** Stay in a waiting state with a scheduled check, so someone or something looks again.
> - **(c) Stuck.** In one commit, save `STUCK`, the owner, the reason and an outbox alert. A person then follows the runbook: gather evidence, decide, act through guarded paths and verify.
>
> **Ledger:** post the refund only when the return of money is confirmed, in the same commit as the state change. Add new balanced entries in integer minor units (300000 centavos). Keep the original charge entries.
>
> `STUCK` means the problem is visible. The customer still has not been repaid.

> [!question] Problem 4: The green test  
> A crash test kills the worker after the fake provider accepts a charge but before the worker records it. After restart, the test asserts that all ledger entries sum to zero. It passes. What might still be wrong, and what should the test assert?

> [!check]- Answer & Why  
> A zero sum only shows that the posted entries balance. It can pass when:
>
> - the provider charged twice and the ledger recorded one charge
> - the provider charged once and the ledger recorded nothing
> - the crash point never ran
>
> Assert all of these:
>
> 1. The crash point actually fired.
> 2. For this reference, the provider shows one charge (or none, if the order ended without one).
> 3. The ledger agrees with the provider.
> 4. The entitlement (the seat, the access) agrees with both.
> 5. Any unfinished saga is scheduled to move or is stuck with a named owner.

### Novel Transfer Challenge

> [!question] Prepaid electricity  
> A customer in a village pays through a mobile wallet to buy 20 kWh. Your server then tells the customer's smart meter to add the credit, and finally sends a receipt by SMS.
>
> - The meter connects over a weak network and can be offline for two days.
> - The meter can refuse, for example if it has been decommissioned.
> - Once credit is on the meter, the customer can use it immediately.
> - The meter also receives disconnect and reconnect commands.
>
> Design the workflow. Cover:
>
> 1. Why not use 2PC?
> 2. Where is the point of no return?
> 3. What must the meter do with repeated or out-of-order commands?
> 4. The meter has been silent for two days. Do you refund?
> 5. Name three places to inject a crash.

> [!check]- Answer & Why  
> **1. Why not 2PC.** It needs the wallet and the meter to offer a binding prepare. The scenario gives no such support, and a participant that voted yes and then lost the network would be left waiting. Use an orchestrated saga.
>
| Step | Committed state | If it fails |
| --- | --- | --- |
| Create order, store payment key, queue charge | `PAYMENT_PENDING` | Local rollback, nothing sent |
| Wallet confirms; post ledger, queue meter command | `CREDIT_PENDING` | A wallet refusal ends the order |
| Meter confirms credit | `CREDITED` | A definite refusal starts a refund |
| Send SMS receipt | `COMPLETED` | Retry forward only |
>
> **2. Pivot.** It is the meter accepting the credit, because the electricity may be used at once. A failed SMS must not reverse the top-up.
>
> **3. Meter behaviour.** It saves the command's identity and the new balance together, so that a power cut cannot separate them. A repeat returns the stored result without adding another 20 kWh. Commands for one meter carry a producer-assigned sequence number, so a late disconnect or reconnect cannot apply out of turn.
>
> **4. Silence.** Do not refund on silence alone. The meter may already have the credit, or a delayed command may still arrive. Keep a non-terminal state with scheduled status checks and a deadline. After the deadline, mark it `STUCK` with an owner. Refund only with evidence that the credit was not applied **and can no longer be applied**, such as a cancellation that the meter has saved and confirmed.
>
> **5. Crash points.**
>
> - After the wallet accepts the charge, before your server records it.
> - After the relay publishes the meter command, before it marks the row sent.
> - After the meter saves the credit, before its reply reaches you.
>
> In every case, check that money, ledger and meter credit agree for that order.
>
> **What is new here:** the receiver is a small physical device. The same rules still apply, but only if the device can remember what it has done. If it cannot deduplicate or report a command's status, blind resending is unsafe.
