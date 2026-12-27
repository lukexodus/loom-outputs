## Why Two-Phase Commit Cannot Cover a Payment API

### Advance Organizer

You already know the dual-write problem from *Crime Scene 4: Saved but Never Announced* (ch01.it06): a program saves to its database, dies before publishing the message, and the two systems disagree. The **outbox** fixes that particular gap. It records the message in the same commit, and a relay delivers it at least once.

The outbox does not let the receiver say **no** before you commit. Selling a ticket needs the money and the seat to succeed together or fail together. This unit examines the classic protocol for that, what it costs, and why a payment provider usually cannot join it.

| Problem | Tool | What it gives you |
| --- | --- | --- |
| Several rows in **one** database | Local transaction | All or nothing |
| Save locally, then **tell** another system | Outbox and consumer inbox | Delivery eventually, effect processed once |
| Several systems must **all agree** before any finalizes | **Two-phase commit (this unit)** | All or nothing, if every system supports it |

> [!question] Entry Prediction  
> A program asks two databases, Ledger and Tickets, "Can you commit this sale?" Both answer yes. The program's machine then dies. Ten minutes later, Ledger has heard nothing. Should Ledger **commit**, **roll back**, or **keep waiting**? Write down your choice and your reason.

> [!check]- Answer & Why  
> **Keep waiting.** Before dying, the program may have recorded "commit" and already told Tickets. It may equally have decided nothing. Ledger sees the same silence in both cases. Committing on a guess, or rolling back on a guess, can leave the two databases with opposite outcomes.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one sale, two databases

A buyer spends $40.00 of wallet credit (4000 minor units) on seat A12. The wallet ledger and the seat inventory live on **two separate PostgreSQL servers**.

With two ordinary commits, a crash between them leaves money moved and no seat, or a seat sold and no money. So we split committing into two steps. Two roles are involved:

- The **coordinator** is the program that runs the protocol and makes the final decision.
- A **participant** is each system that holds part of the change. Here these are the two databases.

**Phase 1, prepare.** The coordinator asks each participant to do its work and then *promise* it can commit. The participant saves everything to disk without finalizing it, and answers yes or no. This answer is its **vote**.

**Phase 2, commit.** If every vote is yes, the coordinator writes "COMMIT" to its own **log** (a record forced to disk), then tells everyone to commit. Otherwise it tells everyone to roll back.

PostgreSQL has real commands for this. The feature is off by default, so `max_prepared_transactions` must be set above zero.

```sql
-- On the LEDGER server
BEGIN;
UPDATE wallet_balances
   SET available_minor = available_minor - 4000
 WHERE account_id = 'buyer_wallet' AND currency = 'USD'
   AND available_minor >= 4000;              -- must report 1 row
INSERT INTO entries (id, business_ref) VALUES (7001, 'order-7');
INSERT INTO postings (entry_id, account_id, amount_minor, currency)
VALUES (7001, 'buyer_wallet',    4000, 'USD'),  -- debit: we owe the buyer less
       (7001, 'seller_payable', -4000, 'USD');  -- credit: we owe the seller more
PREPARE TRANSACTION 'order-7';               -- the "yes" vote, if it succeeds

-- On the TICKETS server
BEGIN;
UPDATE seats SET status = 'sold', order_id = 7
 WHERE seat_id = 'A12' AND status = 'free';  -- must report 1 row
PREPARE TRANSACTION 'order-7';

-- Later, on each server, only when the coordinator says so:
COMMIT PREPARED 'order-7';      -- or: ROLLBACK PREPARED 'order-7';
```

If an update reports 0 rows, the coordinator issues an ordinary `ROLLBACK` there, and that participant's vote is no. Your commit-time balance check also runs at `PREPARE`, so an unbalanced entry is rejected before the vote.

#### Representational: the messages

```mermaid
sequenceDiagram
    participant C as Coordinator
    participant L as Ledger DB
    participant T as Ticket DB
    Note over C,T: Phase 1 - prepare
    C->>L: Do the work and prepare order-7
    L-->>C: Yes, locks still held
    C->>T: Do the work and prepare order-7
    T-->>C: Yes, locks still held
    C->>C: Write COMMIT to durable log
    Note over C,T: Phase 2 - commit
    C->>L: Commit prepared order-7
    L-->>C: Done
    C->>T: Commit prepared order-7
    T-->>C: Done
```

The coordinator's logic is short:

```python
def buy_ticket(gid):
    votes_yes = ledger.prepare(gid) and tickets.prepare(gid)
    if not votes_yes:                # a "no", or no reply at all
        log.force_write(gid, "ABORT")
        ledger.rollback(gid)         # safe to repeat, harmless if never prepared
        tickets.rollback(gid)
        return "aborted"
    log.force_write(gid, "COMMIT")   # the outcome is decided at this line
    ledger.commit(gid)               # re-sent until acknowledged
    tickets.commit(gid)
    return "committed"
```

`rollback` and `commit` here are wrappers that handle errors and repeats. Raw `ROLLBACK PREPARED` raises an error if nothing by that name exists.

Notice how this uses *Three Outcomes, Not Two* (ch04.it01). A missing prepare reply is an **unknown** outcome. Before logging a decision, the coordinator may safely choose abort, because nobody is allowed to commit without its word. It must still send rollback to the silent participant, which may have prepared.

#### Abstract: the rule

> **Atomic commit rule.** No participant commits unless every participant voted yes. A yes vote gives up the participant's right to decide on its own.

This is where **the participant support requirement** comes from. **Every** participant must be able to do all five of these:

| # | Demand on each participant |
| --- | --- |
| D1 | **Prepare on request:** do the work and checks, without making the result final or visible. |
| D2 | **Keep the yes:** be able to commit later, even after its own crash and restart. |
| D3 | **Stay reversible:** be able to roll back completely until the decision arrives. |
| D4 | **Never decide alone:** no expiry or timeout may override a yes vote. |
| D5 | **Accept the verdict late:** recognize the transaction ID whenever the decision comes. |

### First-Principles Mechanism & Misconceptions

#### In-doubt blocking: trace the dead coordinator

A participant that has voted yes and not yet heard the decision is **in doubt**. It holds its locks for as long as that lasts. This is **in-doubt blocking**.

Here is the worked trace. Follow each row and ask what the participant can actually see.

| Coordinator dies... | Ledger | Tickets | On restart, coordinator... |
| --- | --- | --- | --- |
| 1. before asking anyone | nothing | nothing | has nothing to do |
| 2. after Ledger's yes, before asking Tickets | **in doubt** | unprepared | finds no COMMIT, so rolls back |
| 3. after both yes, before writing the log | **in doubt** | **in doubt** | finds no COMMIT, so rolls back |
| 4. after writing COMMIT, before sending it | **in doubt** | **in doubt** | finds COMMIT, so commits both |
| 5. after Ledger committed, before telling Tickets | committed | **in doubt** | finds COMMIT, so commits Tickets |

Compare rows 3 and 4. The participants are in **identical** situations, yet the correct outcomes are **opposite**. The only thing that differs is in the coordinator's log, which they cannot read while it is down. That is why guessing is unsafe.

Row 5 shows the damage a timeout would do. If Tickets gave up and rolled back, the buyer would have paid and seat A12 would be free again.

Participants can ask each other. That helps in row 5, because Ledger knows the outcome. It does not help in rows 3 or 4, where nobody reachable knows.

**What stalls.** While in doubt:

- Any other purchase that updates this buyer's wallet row **waits**.
- Any other attempt to update seat A12 **waits**.
- A plain `SELECT` is not blocked. It still sees the old committed values, so the seat *looks* free while nobody can take it.
- Restarting the database does not help, because prepared transactions survive restarts and keep their locks. You can find them in the `pg_prepared_xacts` view.

The wait has no built-in limit. A 40-minute coordinator outage can mean 40 minutes of blocked wallet updates. An operator can force an outcome by hand, but may pick the opposite of what the coordinator logged.

#### The same idea as a state machine

This connects to *From Scattered Flags to Explicit States* (ch05.it01).

```mermaid
stateDiagram-v2
    [*] --> Working
    Working --> Prepared: prepare succeeds, vote yes
    Working --> Aborted: own error or timeout, vote no
    Prepared --> Committed: coordinator says commit
    Prepared --> Aborted: coordinator says rollback
    Committed --> [*]
    Aborted --> [*]
```

`Prepared` is an **in-flight state with a named resolver**, and the resolver is the coordinator. There is deliberately no arrow out of `Prepared` labeled "timeout".

**Boundary conditions**

- 2PC is a real, useful protocol. Some distributed databases use it internally, and a standard interface called **XA** lets supporting databases and queues take part. Replicating the coordinator and participants shortens blocking, but every participant must still implement prepare.
- 2PC promises one shared outcome, **not** simultaneous visibility. Between the two `COMMIT PREPARED` calls, a reader can see one side updated and the other not.
- PostgreSQL's documentation intends prepared transactions for transaction-manager software, not ordinary application code. Forgotten ones also interfere with routine storage cleanup (vacuuming).

#### Misconception 1: "We can run 2PC across our database and the payment API"

> [!question] Predict  
> A developer writes: `BEGIN; record the journal entry; call PayCo to charge the card; COMMIT;` and says the database transaction now covers the charge. The card is charged, then the database connection drops before `COMMIT`. What is the final state?

> [!check]- Answer & Why  
> The journal entry is rolled back and **the card stays charged**: an orphaned charge. The database can only undo its own rows. PayCo never voted and never agreed to wait. Placing a network call between `BEGIN` and `COMMIT` changes where the code sits, not who can undo what.

**Refute.** Take a fictional but representative contract:

```text
POST /v1/charges                        -> succeeded | declined      (moves money now)
POST /v1/authorizations                 -> authorized | declined     (reserves funds)
POST /v1/authorizations/{id}/capture    -> captured | rejected
POST /v1/authorizations/{id}/void       -> releases the reservation
GET  /v1/authorizations/{id}            -> current status
Note: uncaptured authorizations expire after 7 days. Captures may be rejected.
All POST calls accept an idempotency key.
```

`/charges` fails D1 immediately. It has one step, so there is nothing to prepare. Idempotency keys and status queries help you learn **what happened**. They do not give you a chance to vote before it happens.

**Repair.** Before assuming any atomic guarantee, check the contract for D1 to D5. A participant cannot be given a prepare phase from the outside. Its owner has to build it.

> **A sharper objection.** "Prepare my databases, call PayCo, then commit or roll back according to the answer." Here PayCo is not a participant. It acts as the **decider**. This can be made to work only with durable records and a reliable status query. Your locks now stay held through PayCo's slowness, timeouts and outages. It also cannot handle two such providers, since neither will wait for the other. *Reserve-before-call* is usually better: **commit** a hold record locally, release the row locks, then call.

#### Misconception 2: "Authorize then capture *is* prepare then commit"

> [!question] Predict  
> Your coordinator gets `authorized` from PayCo and a yes from Tickets. It logs COMMIT, commits Tickets, then crashes for eight days. What happens when it restarts and calls capture?

> [!check]- Answer & Why  
> Under this contract the authorization **expired on day seven**, so capture is rejected. The ticket is committed but the money is not collected. PayCo decided alone (breaking D4), and its earlier "yes" could not be honored (breaking D2). A real prepared participant would still be waiting.

**Refute**, demand by demand:

| Demand | Authorize and capture | Verdict |
| --- | --- | --- |
| D1 prepare, not yet visible | Reserves funds, and the cardholder can typically see a pending charge | Partial |
| D2 yes is kept | Capture may be rejected | **Fails** |
| D3 can roll back | `void` releases it before capture | Passes |
| D4 never decides alone | Expires on its own | **Fails** |
| D5 late verdict accepted | Capture after expiry is refused | **Fails** |

**Repair.** Authorization is a **reservation with a deadline**, much like your hold records with expiry. It is very useful: it makes later failure less likely. Model it as explicit states, including `expired` and `capture_rejected`. Do not treat it as a promise that commit will succeed.

`[Inference]` Providers have good reason not to offer an open-ended prepare: it would let a customer's broken coordinator keep cardholders' funds frozen indefinitely. Exact expiry and capture rules vary, so read the actual contract.

#### Faded example: you finish the check

A loyalty-points service, PointsBank, documents:

```text
POST   /reservations               -> holds points; expires after 15 minutes
POST   /reservations/{id}/confirm  -> confirmed | refused (e.g. account frozen)
DELETE /reservations/{id}          -> releases held points
```

D1 is met for its own balance (points are held, not spent). D3 is met (`DELETE` releases them).

> [!question] Complete D2, D4 and D5  
> Give a verdict and the contract line that supports it. Then decide whether PointsBank can be a 2PC participant.

> [!check]- Answer & Why
>
> - **D2 fails:** `confirm` can be refused, so the reservation was not a binding yes.
> - **D4 fails:** it expires after 15 minutes without any instruction from you.
> - **D5 fails:** a verdict arriving after expiry cannot be carried out.
>
> It **cannot** participate. One failed demand is enough, because the coordinator's COMMIT record must be achievable at every participant.

### Contrasting Cases

<!-- tapestry-visual:start id=ch06.it04.v1 -->
![Left: two offices with padlocked open drawers and waiting queues while the coordinator's chair is empty. Right: the same offices with their own ledgers closed and queues moving, one clerk passing a new reversing slip to the other.](Attachments/ch06_it04_v1.jpg)
*Waiting for a shared verdict keeps drawers locked. Committing separately unlocks them, but disagreement must be corrected by a new record.*
<!-- tapestry-visual:end id=ch06.it04.v1 -->

In the picture, a **locked drawer** stands for a row lock held by a prepared transaction, and the **empty chair** for the dead coordinator. On the right, each office commits alone, so for a while the two sets of books can disagree. The **reversing slip** is a new journal entry that leaves the old one in place.

The picture simplifies in two ways. Real database readers are not queued the way these customers are, since plain reads still proceed. A refund also remains visible to the customer alongside the original charge. It does not make the charge never have happened.

| Case | All parties vote before finalizing? | Why |
| --- | --- | --- |
| **Fits:** two PostgreSQL servers you control, using prepared transactions | Yes | Both implement D1 to D5. You accept blocking and must run a durable coordinator. |
| **Does not fit:** your database and PayCo | No | PayCo offers no binding prepare. |
| **Non-example:** journal tables and seat table in **one** database | Not needed | One ordinary transaction already gives all or nothing. |
| **Near miss:** your database and an email service fed by an outbox | No | The message is delivered eventually, but the receiver cannot veto your commit. |

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> From memory: what happens in each phase, and why may a participant that voted yes not roll back after a timeout?

> [!check]- Answer & Why  
> **Prepare:** each participant does its work, saves it durably without finalizing, and votes. **Commit:** the coordinator logs its decision, then tells all participants to commit, or to roll back. A yes voter cannot time out because the coordinator may already have logged COMMIT, and another participant may already have committed. Silence does not reveal which.

> [!question] 2. Discrimination  
> The coordinator dies. (a) Participant X has not yet voted. (b) Participant Y voted yes. Which may roll back on its own, and why?

> [!check]- Answer & Why  
> **X may.** It has promised nothing, and without its yes no commit decision is possible. It must then answer no if asked to prepare later. **Y may not.** It gave up that right when it voted, so it stays in doubt and keeps its locks.

> [!question] 3. Novel transfer  
> A software vendor offers `prepare`, `commit` and `rollback` endpoints for licenses. Its documentation adds: "If we receive neither commit nor rollback within 24 hours, we roll back." Your ledger is the other participant. Can you rely on 2PC? Give a concrete failure.

> [!check]- Answer & Why  
> **No.** It breaks D4 and therefore D5. Both vote yes, the coordinator logs COMMIT, then stays down for 30 hours before reaching the vendor. On recovery the ledger can commit, but the vendor has already rolled back. The buyer pays and gets no license. An endpoint named `prepare` is not enough: check what the promise says.

> [!question] 4. Spiral link  
> (a) In *Saved but Never Announced*, why does an outbox solve the lost message but not replace a participant's vote? (b) In explicit-state terms, what is special about `Prepared`?

> [!check]- Answer & Why  
> (a) The outbox commits your change **first** and delivers the message afterwards. It guarantees the receiver hears about it, not that the receiver can accept it. (b) `Prepared` is non-terminal, and only the coordinator's verdict may move it onward. The participant's own timer is not a legal event for leaving it.

### Retention Anchors

**Primitives**

- **Prepare and commit phases:** collect binding votes, record one decision, then carry it out.
- **In doubt:** voted yes, verdict unknown, locks held.
- **Participant support requirement:** every participant must implement a binding prepare itself.

**Causal edges**

- Yes vote → participant loses the right to decide alone.
- Coordinator dies after votes → participants wait → locks stay → other writers stall.
- One participant without prepare → no atomic commit across the group.
- Payment call inside a local transaction → rollback undoes your rows, not the charge.

**Refuted**

- "2PC can simply span our database and the payment API." The provider must offer prepare, and a typical payment contract does not.
- "Authorize and capture is prepare and commit." An authorization can expire and a capture can be rejected.

**Carry forward:** when a participant cannot wait for your verdict, each step has to commit locally, and a later failure has to be handled by new, recorded actions. That is the problem the next unit takes up.
