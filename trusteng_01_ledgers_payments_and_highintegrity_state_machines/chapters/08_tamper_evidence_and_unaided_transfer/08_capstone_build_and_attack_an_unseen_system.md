## Capstone: Build and Attack an Unseen System

### Advance Organizer

**Goal.** You are handed a money or entitlement workflow you have never seen. By the end of this unit you can build it so that retries, simultaneous requests and crashes cannot *silently* lose or duplicate value, and you can show the evidence.

**Prerequisite refresher (ch08.it07).** In Transfer Drill 2 you chose a control for each invariant and defended why that one fits.

**Use this procedure when** value moves between several parties, an outside provider is involved, and a wrong number would matter.

**Held fixed.** Callers are already identified (OAuth/OIDC login), and you still check that each caller may act only on their own records. Provider messages carry a keyed-hash (HMAC) signature and a time window. The rest of this unit is about value.

**Three ideas this unit adds**

| Idea | Plain meaning |
| --- | --- |
| **End-to-end integration** | Connecting the controls so that *every* path by which value can move passes through them, including the handoffs between components |
| **Adversarial fault suite** | Automated tests that deliberately cause the bad events (duplicates, races, crashes, tampering) and then check the books |
| **Integrity evidence report** | A short document linking each promise to its controls, its attack tests, the results, and what can still go wrong |

A **webhook** is a message the provider sends to your server. An **idempotent** operation has the same effect whether it runs once or five times. A **centavo** is 1/100 of a peso, and all peso amounts in code are whole centavos.

> [!question] Entry Prediction  
> This handler passed the demo: one student paid, the tutor's balance went up, the screen looked right. Each statement commits on its own, under READ COMMITTED (each statement sees what others had committed when it began).
>
> 
>
```python
row = db.one("SELECT status FROM payments WHERE id=%s", pid)
if row.status != "captured":
    db.execute("UPDATE payments SET status='captured' WHERE id=%s", pid)
    db.execute("UPDATE wallets SET balance = balance + 99999 WHERE user_id=%s", uid)
    queue.publish("payment.captured", pid)
```
>
> Predict: how can this **duplicate** money, and how can it **lose** money?

> [!check]- Answer & Why  
> **Duplicate:** two copies of the webhook arrive together. Both read "not captured", both pass the `if`, and both add 99,999. The wallet shows 199,998. Each addition is safe by itself, but the *decision* to add was made on a stale read (check-then-act gap).
>
> **Lose:** the process dies after marking the payment captured but before the wallet update. The provider retries, the handler sees "captured", and skips. The credit never happens.
>
> **Also:** dying before `publish` leaves downstream services unaware (dual write). And the mutable `balance` keeps no record of *why* it holds its value, so nothing inside it can reveal the error.
>
> The demo exercised one order of events with no failures. It showed the code *can* work, not that it *cannot go wrong*.

---

### Conceptual Why + Worked Example

#### Four crimes to design against

| Crime | Concrete story | What stops or exposes it |
| --- | --- | --- |
| Double-spend | A tutor with ₱850 taps "withdraw" on two phones. Both requests read ₱850. | Make both contend on one locked row |
| Repeated or missing webhook | "Paid" arrives twice, or never | Inbox, guarded state change, unique posting reference, reconciliation |
| Lost message | Database commits, then the server dies before telling anyone | Outbox |
| Penny drift | ₱100.00 split three ways gives 33.33 × 3 = 99.99 | Declared rounding and remainder rules |

Drift also appears in currency conversion. At ₱58.50 per US dollar, three lines of 1 US cent are 58.5 centavos each. Rounding each half-up gives 177; rounding the total (175.5) gives 176. You must declare *where* rounding happens. Never use floating-point numbers for this: binary fractions cannot represent most decimal amounts exactly.

#### Why you cannot wrap it all in one transaction

A database transaction cannot include the provider's systems. **Two-phase commit** (2PC: ask every participant to *prepare*, then tell all to *commit*) needs the other side to support holding work in limbo until you decide. External payment APIs generally offer no such step. So you commit your intent locally, make the call, then commit the result. That is a **saga**: a chain of local commits with recovery between them.

The design rule that follows:

- **Inside your database:** state change, ledger entry, audit record and outgoing message commit **together**.
- **At every boundary:** assume the message is repeated, late, reordered, or missing.
- **After the fact:** compare against records you did not write.

#### The eight moves

| # | Move | Why it comes here |
| --- | --- | --- |
| 1 | Map parties, money movements, external calls | You cannot protect a path you have not listed |
| 2 | Write invariants (always-true statements) as queries | Defines "correct" before code can bias you |
| 3 | Design accounts and journal entries | Gives every movement a source and destination |
| 4 | Fill the state × event table | Forces a decision for every surprise |
| 5 | Wire the boundaries | Where retries and crashes bite |
| 6 | Add independent witnesses | Catches what prevention missed |
| 7 | Attack it | Tests the claim instead of the happy path |
| 8 | Report evidence | Makes the claim checkable by someone else |

#### Worked system: a tutoring marketplace

**Move 1: map it.** A student pays ₱999.99 through a provider. When the lesson is done, the platform keeps 15% and the tutor gets the rest. The tutor withdraws through a payout API. The provider later sends a settlement file, and the bank sends a statement.

```mermaid
flowchart TD
    U["Student or tutor request"] --> T["One DB transaction: state, entry, audit, outbox"]
    T --> R["Outbox relay"]
    R --> C["Consumer with inbox"]
    C -->|"idempotency key"| P["External provider"]
    P -->|"signed webhook"| I["Durable inbox"]
    I --> W["Processor"]
    W --> T
    P --> F["Settlement file"]
    B["Bank statement"] --> M["Three-way match"]
    F --> M
    T --> M
    M --> X["Breaks with an owner and a deadline"]
    T --> H["Audit hash chain"]
    H --> A["External anchor"]
```

**Move 2: invariants.**

| ID | Invariant | Prevented or detected? |
| --- | --- | --- |
| I1 | Every entry sums to zero per currency | Prevented at commit |
| I2 | No tutor's active holds exceed what we owe them | Prevented by lock, detected by query |
| I3 | Each captured payment has exactly one capture entry | Duplicates prevented, absence detected |
| I4 | Every entry has a matching, unaltered audit record | Detected |
| I5 | Every external line matches the ledger or is an open break | Detected within a time limit |

```sql
-- I1: must return no rows
SELECT entry_id, currency FROM postings
GROUP BY entry_id, currency HAVING SUM(amount) <> 0;

-- I2: must return no rows (we owe tutors, so their ledger sum is negative)
SELECT a.account_id FROM accounts a
WHERE a.kind = 'tutor_payable'
  AND - COALESCE((SELECT SUM(amount) FROM postings p
                  WHERE p.account_id = a.account_id), 0)
      < COALESCE((SELECT SUM(amount) FROM holds h
                  WHERE h.account_id = a.account_id AND h.status = 'active'), 0);
```

This is the move from ch01.it07: each crime becomes a check you can run at any time.

**Move 3: accounts and entries.** Debit is positive, credit is negative. The 15% fee is 14,999.85 centavos. Our declared rule is **round the fee down, and the tutor gets the remainder**: 99,999 − 14,999 = 85,000, so nothing can go unallocated. The provider's own fee (2,500) is copied from its report, not recomputed.

| Entry (unique reference) | Account | Amount |
| --- | --- | --- |
| `capture:pay_501` | provider_receivable (asset) | +99,999 |
|  | lesson_escrow (liability) | −99,999 |
| `complete:lesson_88` | lesson_escrow | +99,999 |
|  | tutor_payable:42 (liability) | −85,000 |
|  | platform_fee_revenue | −14,999 |
| `settle:B77` | bank_cash (asset) | +97,499 |
|  | provider_fee_expense | +2,500 |
|  | provider_receivable | −99,999 |
| `payout:po_9` | tutor_payable:42 | +85,000 |
|  | bank_cash | −85,000 |

Check the end state: bank cash is $97{,}499 - 85{,}000 = 12{,}499$, which equals revenue minus provider cost, $14{,}999 - 2{,}500$. All other balances are zero.

The database enforces the structure:

```sql
CREATE TABLE accounts (account_id text PRIMARY KEY, kind text NOT NULL);
CREATE TABLE entries  (entry_id bigserial PRIMARY KEY,
                       business_ref text NOT NULL UNIQUE,
                       effective_at timestamptz NOT NULL,
                       recorded_at  timestamptz NOT NULL DEFAULT now());
CREATE TABLE postings (entry_id bigint NOT NULL REFERENCES entries,
                       account_id text NOT NULL REFERENCES accounts,
                       currency char(3) NOT NULL,
                       amount bigint NOT NULL CHECK (amount <> 0));

CREATE FUNCTION check_balanced() RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN
  IF EXISTS (SELECT 1 FROM postings WHERE entry_id = NEW.entry_id
             GROUP BY currency HAVING SUM(amount) <> 0) THEN
    RAISE EXCEPTION 'entry % does not balance', NEW.entry_id;
  END IF;
  RETURN NULL;
END $$;

CREATE CONSTRAINT TRIGGER postings_balanced AFTER INSERT ON postings
  DEFERRABLE INITIALLY DEFERRED            -- check at COMMIT, after all lines
  FOR EACH ROW EXECUTE FUNCTION check_balanced();

REVOKE UPDATE, DELETE, TRUNCATE ON entries, postings FROM app_role;
```

Mistakes are fixed with **reversing entries**, never edits. A balance is *derived* from postings. You may store a copy for speed only if it is updated in the same transaction and rechecked against the postings. A free-standing mutable `balance` column is not safe for money.

**Move 4: state × event.** ✅ apply, ↩ already applied, ⚠ contradiction (escalate), ⛔ reject, ⏳ defer until resolved.

| State ↓ / Event → | paid | charge failed | lesson done | cancel | refund ok | refund failed |
| --- | --- | --- | --- | --- | --- | --- |
| capture_pending | ✅ captured | ✅ failed | ⛔ | ⏳ | ⚠ | ⚠ |
| captured | ↩ | ⚠ | ✅ completed | ✅ refund_pending | ⚠ | ⚠ |
| completed | ↩ | ⚠ | ↩ | ⛔ | ⚠ | ⚠ |
| refund_pending | ↩ | ⚠ | ⛔ | ↩ | ✅ refunded | ✅ captured, and escalate |
| refunded | ↩ | ⚠ | ⛔ | ↩ | ↩ | ⚠ |
| failed | ⚠ | ↩ | ⛔ | ↩ | ⚠ | ⚠ |

Notice that `refund_pending` blocks "lesson done". Moving there *before* calling the provider reserves the money, so it cannot be refunded and paid to the tutor at once.

**Move 5a: incoming boundary.** The endpoint verifies the signature, inserts the event into an `inbox` table keyed by the provider's event ID, commits, and replies "received". A worker then processes it. (`db` is a thin illustrative wrapper.)

```python
def process_capture(db, event_id):
    with db.transaction():                      # all of this, or none of it
        ev = db.one("""SELECT * FROM inbox
                       WHERE event_id=%s AND processed_at IS NULL
                       FOR UPDATE""", event_id)
        if ev is None:
            return                              # already handled
        changed = db.execute("""UPDATE payments SET state='captured'
            WHERE payment_id=%s AND state='capture_pending'
              AND amount=%s AND currency=%s""",
            ev.payment_id, ev.amount, ev.currency).rowcount
        if changed == 1:
            lines = [("provider_receivable", ev.currency,  ev.amount),
                     ("lesson_escrow",       ev.currency, -ev.amount)]
            post_entry(db, f"capture:{ev.payment_id}", lines)   # only posting path
            enqueue(db, "payment.captured", ev.payment_id)      # outbox row
            audit(db, "provider", "capture", ev.event_id, lines)  # always last
        else:
            classify(db, ev)    # already applied, or mismatch/contradiction -> escalate
        db.execute("UPDATE inbox SET processed_at=now() WHERE event_id=%s", event_id)
```

Why three layers? The inbox catches the **same event** twice. The state guard catches the **same fact under a new event ID**. The unique reference catches a **future code path** that forgets both.

**Move 5b: contended boundary (withdrawal).** Every request that spends a tutor's money first locks that tutor's account row, so they take turns.

```python
def request_payout(db, acct, amount, key):
    with db.transaction():                      # READ COMMITTED
        db.one("SELECT 1 FROM accounts WHERE account_id=%s FOR UPDATE", acct)
        old = db.one("SELECT * FROM payouts WHERE idem_key=%s", key)
        if old:
            return replay(old, acct, amount)    # rejects a changed request
        posted = -db.scalar("SELECT COALESCE(SUM(amount),0) FROM postings "
                            "WHERE account_id=%s", acct)
        held = db.scalar("SELECT COALESCE(SUM(amount),0) FROM holds "
                         "WHERE account_id=%s AND status='active'", acct)
        if amount <= 0 or amount > posted - held:
            return reject("insufficient available balance")
        payout_id = create_payout_and_hold(db, acct, amount, key)
        enqueue(db, "payout.send", payout_id)
        audit(db, acct, "payout.requested", payout_id, [])
        return payout_id
```

The second request waits at the lock. When it proceeds, its next queries see the first request's committed hold.

**Move 5c: outgoing boundary.** A relay reads unsent outbox rows (`FOR UPDATE SKIP LOCKED`), publishes them, then marks them sent. A crash between those two steps resends, so delivery is **at least once** and consumers must tolerate repeats.

```python
def send_payout(db, provider, payout_id):
    with db.transaction():                      # commit intent BEFORE calling
        db.execute("UPDATE payouts SET state='sending' "
                   "WHERE id=%s AND state='requested'", payout_id)
        p = db.one("SELECT * FROM payouts WHERE id=%s", payout_id)
    if p.state != "sending":
        return                                  # already resolved
    try:
        result = provider.create_payout(p.amount, p.currency,
                                        idempotency_key=p.id)
    except Timeout:
        return                                  # UNKNOWN: keep the hold
    apply_payout_result(db, p.id, result)       # guarded on state='sending'
```

On confirmed success, one transaction captures the hold, posts `payout:po_9`, and audits. On a definitive failure it releases the hold. On a timeout, a **recovery sweeper** asks the provider what happened, waiting longer between tries with random jitter, and sends exhausted cases to a person.

**Move 6a: reconciliation.** Store the raw files unchanged, fingerprint them so the same file cannot load twice, check their totals, and parse amounts with exact decimals.

```plaintext
batch,line,type,merchant_ref,gross_minor,fee_minor,net_minor,currency
B77,1,capture,pay_501,99999,2500,97499,PHP
```

Match three ways: ledger entry ↔ settlement line (by our `merchant_ref`, amount and currency), then batch net ↔ bank deposit of 974.99. Only then post `settle:B77`.

| Finding | Response |
| --- | --- |
| In file, not in ledger (webhook never came) | Fetch authoritative state, then use the **normal** capture path |
| In ledger, not yet in file | Timing difference; becomes a break after the aging window |
| Amounts differ | Open break, money to suspense if needed, adjustment linked to the break |

**Move 6b: tamper evidence.** Each audit record stores `hash = SHA-256(previous_hash + canonical_record)`, where *canonical* means one fixed byte layout for the same content. The record includes the posting lines. A single locked "chain head" row keeps the order, and it is always locked **last** to avoid deadlocks.

The independent verifier must (1) recompute the chain, (2) compare recorded lines with actual postings, (3) find entries with no audit record, and (4) compare the chain with a hash **anchored** outside your database. Without step 2, someone could alter a posting and leave the chain intact.

#### Move 7: the adversarial fault suite

**A working demo does not show that integrity holds.** A demo is one friendly schedule. Integrity is a claim about hostile schedules, so you must create them.

| Test | Inject | Must hold afterwards |
| --- | --- | --- |
| F1 | Same webhook twice; same fact with a new ID | One capture entry |
| F2 | Shuffled and late events | Legal state; contradictions escalated |
| F3 | Two ₱850 withdrawals forced to overlap | One hold, one payout |
| F4 | Crash after commit, before publish; after publish, before marking | Work finishes; one payout |
| F5 | Provider accepts, then times out | Hold stays until evidence arrives |
| F6 | Webhook never delivered | Reconciliation or sweeper finds the charge |
| F7 | Same file twice; altered amount | No double load; visible break |
| F8 | Edit a posting; delete an audit row | Verifier fails |
| F9 | Many random prices and splits | Parts always sum to the whole |

Replay testing from ch05.it07, with both kinds of check:

```python
def test_capture_replay(seed):
    setup_pending_payment("pay_501", 99_999)
    events = [capture("evt_1"), capture("evt_1"), capture("evt_2")]
    random.Random(seed).shuffle(events)
    for ev in events:
        deliver(ev); drain_workers()
        assert_invariants()                              # safety, every step
    assert balance("provider_receivable") == 99_999      # outcome
```

The last line matters. A system that does **nothing** satisfies "every entry balances". Also assert that value arrived, and that after recovery every in-flight item is finished or escalated.

For crashes (ch06.it08), place named failure points in the code, kill the worker there, restart it, run the sweeper, then assert. For races, pause both requests between read and write so the overlap is guaranteed, not lucky.

Then **sabotage** the system: switch off one control and confirm its test turns red. Removing `FOR UPDATE` should fail F3. Publishing directly after commit, without an outbox, should fail F4. With layered controls, F1 may stay green when one layer is removed because another covers it, so test each layer directly too.

#### Move 8: the integrity evidence report

Record the code version, random seeds and run counts, then one row per invariant. This excerpt shows the *format*; these are not real results.

| Invariant | Prevent | Detect | Attack | Sabotage | Residual risk |
| --- | --- | --- | --- | --- | --- |
| I2 | Account row lock | Hold query | F3 | Lock removed → must fail | A new write path that skips the lock |
| I3 | State guard, unique reference | Reconciliation | F1, F6 | Each layer tested alone | Charge stays unrecorded until the next sweep or file |
| I4 | Append-only rights | Verifier and anchor | F8 | Line check removed → must fail | Rewrite of records newer than the last anchor |

The honest conclusion is "no violation found under these injected faults, and these risks remain", not "proven safe".

---

### Faded Example

A coworking space sells **10 day passes for ₱1,999.99** (199,999 centavos) through a provider. A door system checks members in. Unused passes can be refunded pro rata. Passes are a **non-money unit** called PASS.

Given: revenue is earned as passes are used, 20,000 centavos for each of the first nine and 19,999 for the tenth.

> [!question] Step 1: Purchase  
> Write the postings once payment is confirmed: the PHP lines and the PASS lines.

> [!check]- Answer & Why
>
| Unit | Account | Amount |
| --- | --- | --- |
| PHP | provider_receivable | +199,999 |
| PHP | pass_liability | −199,999 |
| PASS | member_available | +10 |
| PASS | pass_issuance | −10 |
>
> We received money but owe service, so it is a liability, not revenue yet. The passes come *from* an issuance account, so entitlements are conserved: each unit sums to zero.

> [!question] Step 2: Check-in at two doors  
> The member has one pass left and scans at two doors at once. Write the statement that decides who gets in.

> [!check]- Answer & Why
>
> 
>
```sql
UPDATE pass_balances SET available = available - 1
WHERE member_id = 7 AND available >= 1;
```
>
> Admit only if one row was affected. The test and the change are one atomic step. `pass_balances` is a materialized balance, so the same transaction must also post the consumption lines, the revenue lines, the check-in record (with a unique scan reference, so a retried scan does not consume twice) and the audit record.

> [!question] Step 3: Consume entry  
> Write the postings for the first check-in.

> [!check]- Answer & Why  
> PHP: pass_liability +20,000, pass_revenue −20,000. PASS: member_available −1, pass_consumed +1. One event moves both ledgers, so both commit together. Otherwise a member could get service that was never recorded.

> [!question] Step 4: Refund with a timeout  
> After 3 check-ins the member requests a refund. The refund call times out. How much is it, what happens to the 7 passes, and what resolves the doubt?

> [!check]- Answer & Why  
> Refund $= 199{,}999 - 3 \times 20{,}000 = 139{,}999$ centavos. **Before** the call, move 7 passes from available to reserved (and reduce the materialized balance) and persist the refund intent. On timeout, leave them reserved. A sweeper queries by the same key. Confirmed success: post pass_liability +139,999, provider_receivable −139,999, and reserved −7, issuance +7. Definitive failure: return the passes to available. Releasing on timeout could give the member both the money and the passes.

> [!question] Step 5: Attack it  
> Write the assertions for "two doors, one pass". Then name the sabotage.

> [!check]- Answer & Why  
> Assert: exactly one admission; `available == 0`; consumed rose by exactly 1; PASS and PHP entries each sum to zero; the materialized balance equals the sum of postings. Sabotage: replace the conditional update with read, `if`, then write of the computed value, with a pause between. The test must go red. Asserting only `available >= 0` would miss this bug, because both doors could write 0 while both admit.

---

### Boundary Conditions & Failure Modes

#### Where the procedure as shown breaks

| Situation | Why it breaks | What to do |
| --- | --- | --- |
| REPEATABLE READ with a lock-only gate (PostgreSQL) | The waiting transaction keeps its old snapshot and can miss the new hold | Use READ COMMITTED for this gate, or also update the locked row (or use SERIALIZABLE) and retry on failure |
| Provider forgets idempotency keys after a time limit | A late resend becomes a second payment | Query before resending; escalate old unknowns |
| Provider has neither keys nor status lookup | Unknown outcomes cannot be resolved automatically | Never auto-retry; manual queue and reconciliation |
| Chargeback after the tutor withdrew | Debiting tutor_payable would take it past zero | In the chargeback entry, debit a `tutor_receivable` asset for the shortfall |
| A second spending path (admin tool, script) | It skips the lock and the posting function | Restrict database rights; test every path |

#### Limits of the guarantees

**Currencies.** Do not hard-code "× 100". The yen has no minor digits and the Kuwaiti dinar has three. A conversion records the rate on the entry, passes through foreign-exchange position accounts so each currency still balances, and books residue to an explicit rounding account.

**Tamper evidence is not tamper proofing.** A database administrator can change rows. The chain and external anchor make the change noticeable, and only if someone runs the verifier.

**Matching records can all be wrong.** If checkout charged ₱99.99 for a ₱999.99 lesson, ledger, provider and bank will agree. Only a check against the order's price catches it, so add that invariant.

**Restores.** Restoring an old database backup can erase your record of actions the provider already performed. Reconcile before resuming payouts.

---

### Exit Check (Unassisted Problem & Transfer)

Work on paper first, using the eight moves.

> [!question] Unassisted problem: neighbourhood group-buy  
> 20 neighbours each pledge ₱1,250 for bulk rice. A pledge only **authorizes** the card (the provider reserves the amount; no money moves). When the 20th pledge arrives before the deadline, all are **captured** (money is taken). If any capture definitively fails, the campaign is cancelled. The supplier gets 97% and the organiser 3%.
>
> Produce: (a) what posts at authorization, capture and supplier allocation; (b) the guard for the 20th pledge racing the deadline job; (c) the response when 18 captures succeed, 1 fails and 1 times out; (d) three fault tests.

> [!check]- Answer & Why  
> **(a)** Authorization posts **nothing**, because no value has moved. Record it as state only. Each capture: provider_receivable +125,000, campaign_escrow −125,000, keyed by pledge. After all 20: campaign_escrow +2,500,000, supplier_payable −2,425,000, organiser_payable −75,000.
>
> **(b)** Both contenders write the same campaign row:
>
> 
>
```sql
UPDATE campaigns
SET pledge_count = pledge_count + 1,
    status = CASE WHEN pledge_count + 1 = 20 THEN 'capturing' ELSE 'open' END
WHERE id=%s AND status='open' AND deadline > now() AND pledge_count < 20;

UPDATE campaigns SET status='expired'
WHERE id=%s AND status='open' AND deadline <= now() AND pledge_count < 20;
```
>
> Rows affected decides. Each pledge needs a unique record so a retry is not counted twice. A pledge authorized but refused by the count gets a void queued through the outbox.
>
> **(c)** Move to `cancelling`. Do not order the rice (the order is the point of no return, so it waits for all captures). Refund the 18 successful captures, posting each when confirmed. Void the failed card's authorization if it still exists. For the timeout, **query**: if captured, record it and refund it; if not, void it. Every compensation is idempotent and resumable, and a failed one goes to a stuck-saga queue with a runbook. Provider fees that are not returned appear in the settlement report and are booked as expense.
>
> **(d)** A forced race between the 20th pledge and expiry (exactly one status wins, and no authorization is left unaccounted for). Shuffled, duplicated capture webhooks (escrow equals 125,000 × captured pledges before allocation). A crash after the provider captures but before you record it (after recovery, the provider's captures and ledger entries match). Sabotage each control and confirm red.

> [!question] Transfer: no money at all  
> A university department grants GPU time. Submitting a job reserves estimated minutes. An external scheduler sends "job finished, used N minutes" webhooks, which may repeat or vanish. Unused grants are revoked at semester end.
>
> Design: (a) accounts and the conservation invariant; (b) actual use exceeding the reservation; (c) revocation while a job runs; (d) reconciliation. Then judge this report line: "All tests passed, so no GPU time can be lost or double-counted."

> [!check]- Answer & Why  
> **(a)** Unit: GPU-minutes, as integers. Accounts: grant_source, available, reserved, consumed, revoked. Every entry sums to zero, so total granted = available + reserved + consumed + revoked. Submit moves available → reserved. Finish moves actual use → consumed and the remainder → available, once per job ID.
>
> **(b)** Declare a policy. Either the scheduler enforces the reservation as a hard limit, or the excess is recorded in an explicit overrun account that blocks new reservations until resolved. Silently clamping N hides real consumption.
>
> **(c)** Revoke only `available`. Reserved minutes are still in doubt. When that job settles after semester end, its remainder is revoked. A lost webhook is resolved by querying the scheduler, not by guessing zero.
>
> **(d)** Compare the ledger with the scheduler's accounting export by job ID and minutes. If node meters exist, they are a third source. If not, say you have only two, and that a wrong scheduler figure would go unnoticed.
>
> **The report line overclaims.** Passing tests covers only the faults injected, in the runs performed. It should name the faults, the sabotage results, the detection delays and the residual risks. The structure transfers unchanged from money because the underlying problem is conservation under unreliable delivery.

---

### Retention Anchors

**Decision triggers**

| When you see… | Reach for… |
| --- | --- |
| Value moving | A balanced, append-only entry with a unique business reference |
| "Check, then spend" | Conditional update or lock on a shared row |
| A database change that must tell someone | Outbox |
| An incoming message | Signature check, durable inbox, guarded transition |
| An outgoing call that moves value | Persist intent, reserve, use one key per intent |
| A timeout | **Unknown**: query, never assume |
| Someone else's records | Scheduled reconciliation with aging and owners |
| "It works in the demo" | Fault suite, then sabotage |

**Invariants to carry anywhere**

1. Every entry balances to zero per unit.
2. History is added to, never edited.
3. State, entry, audit and outbox commit together.
4. Every in-flight item has someone or something that will resolve it.
5. Every discrepancy becomes visible within a stated time.

**Common error traps**

- Floating-point for currency.
- A mutable balance treated as the truth.
- Expecting 2PC from an external payment API.
- Believing inbox deduplication alone gives one effect.
- Releasing a hold on timeout.
- Testing only that nothing bad is recorded, not that the right thing happened.
- A hash chain with no external anchor or independent verifier.

**One sentence to keep:** prevent what you can, detect the rest within a known time, and prove both by attacking your own system.
