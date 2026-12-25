## Replay: A Valid Tag Can Arrive Twice

### Advance Organizer

**Goal.** You will replay a captured payment webhook, then write acceptance logic that applies each payment once, even when copies arrive at the same moment.

**Prerequisite refreshers.**

- *Name the attacker first:* write down what the attacker can see, send and change before choosing a defence.
- *Verify what you act on:* check the MAC over the exact raw bytes received, then parse those same bytes.

**When this procedure applies.** Use it whenever receiving a genuine message a second time would cause harm: crediting money, shipping goods, unlocking a door, granting access.

**Terms used below.**

| Term | Plain meaning |
| --- | --- |
| **Replay attack** | Sending a copy of a genuine, previously created message so the receiver acts on it again |
| **Concurrently** | At overlapping times, for example two servers handling two copies at once |
| **Atomic** | Happens completely or not at all, and nothing can slip in halfway |
| **Transaction** | A group of database changes that are all saved (*commit*) or all undone (*rollback*) |
| **Unix time** | A clock reading written as seconds since 1 January 1970 (UTC) |

---

> [!question] Entry Prediction  
> This handler runs in production. It uses HMAC-SHA-256 with a secret random key, compares tags in constant time and verifies the raw body.
>
> 
>
```python
def handle(headers, raw_body):
    expected = hmac.new(WEBHOOK_KEY, raw_body, hashlib.sha256).hexdigest()
    if not hmac.compare_digest(expected.encode(), headers["X-Pay-Tag"].encode()):
        return 401                      # rejected
    event = json.loads(raw_body)
    credit_account(event["account"], event["amount_cents"])
    return 200                          # received
```
>
> An attacker finds one genuine request, worth 5000 cents, in a log file. They do **not** have the key. They send the identical request three more times over HTTPS. How much is credited in total?

> [!check]- Answer & Why  
> **20000 cents ($200.00) instead of 5000.**
>
> HMAC gives the same tag for the same key and bytes. The copied bytes and the copied tag still match, so all three copies pass. The attacker never had to compute a tag, so the key stayed secret and the money was still lost.
>
> HTTPS does not help. It protects bytes while they travel through one connection. It does not stop someone who already holds a copy from opening a new connection and sending it.

---

### Conceptual Why + Worked Example

#### What a valid tag does and does not say

```mermaid
sequenceDiagram
    participant P as Payment provider
    participant R as Your webhook handler
    participant L as Request log
    participant A as Attacker without the key
    P->>R: body plus tag
    R->>R: Tag valid, credit 5000
    R->>L: Full request is logged
    L-->>A: Attacker copies one entry
    A->>R: Same body plus same tag
    R->>R: Tag valid, credit 5000 again
```

Tag verification answers one question: *did someone holding the key compute this tag over these exact bytes?* The verifier has no clock and no memory.

| Question the receiver needs answered | Does a valid tag answer it? |
| --- | --- |
| Did a key holder create these bytes? | Yes |
| Are the bytes unchanged? | Yes |
| Were they sent recently? | **No** |
| Is this the first time I am acting on them? | **No** |

The same gap exists with AEAD. In the ciphertext integrity game behind IND-CCA security, the attacker wins only by producing a **new** ciphertext that opens successfully. Resubmitting one the sender already made does not count as a forgery, so the guarantee says nothing about it. A longer key does not help either, because replay never uses the key.

Duplicates also happen without an attacker. Providers commonly resend a webhook when they do not receive a success reply in time.

#### Worked example: building the acceptance logic

**Requirement.** Each payment event changes a balance at most once.

**Attacker.** Holds copies of genuine requests, can send any number of them at any time (including simultaneously), can edit headers and body, and does not have the MAC key.

**Step 1: Put an ID and a timestamp under the tag.**

The sender attaches two values:

- A **message ID**, unique to the payment event. It stays the same when the provider retries.
- A **timestamp** for this delivery attempt. A retry gets a new timestamp and therefore a new tag.

Both must be covered by the MAC. Otherwise the attacker simply edits them. Frame every field with its length so that bytes cannot shift from one field into the next:

```python
def lp(field: bytes) -> bytes:        # 4-byte length, then the bytes
    return len(field).to_bytes(4, "big") + field

def mac_input(msg_id, ts, raw_body):
    return lp(b"pay-webhook-v1") + lp(msg_id) + lp(ts) + lp(raw_body)
```

**Step 2: Reject old messages with an authenticated timestamp window.**

An **authenticated timestamp window** accepts a message only if its MAC-covered time is close to the receiver's clock. Here the allowed difference is $W = 300$ seconds, a chosen default:

$$
|\text{now} - t| \le 300
$$

The check works in both directions. Sender and receiver clocks differ slightly, so a small future time is normal. A time far in the future must be rejected, or that message would stay usable for a long while.

For a message stamped $t = 1798156800$ (25 December 2026, 00:00 UTC):

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 185" width="100%" role="img" aria-label="Timeline showing replays inside the accepted time window" fill="currentColor" font-family="sans-serif" font-size="13">  
 <title>Freshness window (svg_diagram)</title>  
 <text x="20" y="20" font-weight="bold">Freshness window (svg_diagram): shaded times pass</text>  
 <rect x="120" y="80" width="300" height="40" fill="`#3b82f6`" fill-opacity="0.2" stroke="`#3b82f6`" />  
 <line x1="20" y1="100" x2="620" y2="100" stroke="currentColor" stroke-width="2" />  
 <text x="480" y="94">. . . .</text>  
 <circle cx="271" cy="100" r="6" fill="`#16a34a`" />  
 <text x="255" y="62" text-anchor="middle">genuine, t+2</text>  
 <line x1="271" y1="68" x2="271" y2="94" stroke="currentColor" />  
 <circle cx="300" cy="100" r="6" fill="`#dc2626`" />  
 <line x1="300" y1="106" x2="300" y2="154" stroke="currentColor" />  
 <text x="300" y="168" text-anchor="middle">replay t+60: passes</text>  
 <circle cx="390" cy="100" r="6" fill="`#dc2626`" />  
 <line x1="390" y1="68" x2="390" y2="94" stroke="currentColor" />  
 <text x="400" y="62" text-anchor="middle">replay t+240: passes</text>  
 <circle cx="560" cy="100" r="6" fill="`#dc2626`" />  
 <text x="560" y="140" text-anchor="middle">replay t+3600: rejected</text>  
 <text x="120" y="138" text-anchor="middle">t−300</text>  
 <text x="270" y="138" text-anchor="middle">t</text>  
 <text x="420" y="138" text-anchor="middle">t+300</text>  
</svg>

**The window alone does not prevent replay.** It limits *how long* a copy stays useful, not *how many times* it works. A script can send hundreds of copies inside those five minutes.

**Step 3: Remember IDs, and see why the obvious code fails.**

```python
if not db.seen(msg_id):        # check
    credit_account(...)        # act
    db.mark_seen(msg_id)       # record
```

This passes a one-at-a-time test. With two copies running concurrently on workers A and B (two running copies of the handler):

| Time | Worker A | Worker B |
| --- | --- | --- |
| 1 | seen? **no** |  |
| 2 |  | seen? **no** |
| 3 | credits 5000 |  |
| 4 |  | credits 5000 |
| 5 | records ID |  |
| 6 |  | records ID |

The gap between checking and recording is the bug. This is called a *race condition*: the result depends on which worker gets where first.

**Step 4: Claim the ID atomically.**

**Atomic message-ID deduplication** lets the database check and record in a single indivisible operation. The table forbids two rows with the same sender and ID:

```sql
CREATE TABLE processed_messages (
    sender     TEXT   NOT NULL,
    msg_id     TEXT   NOT NULL,
    first_seen BIGINT NOT NULL,
    PRIMARY KEY (sender, msg_id)      -- no duplicates allowed
);
```

`INSERT ... ON CONFLICT DO NOTHING` then means "add this row unless it already exists", and reports whether a row was added. In PostgreSQL with default settings, a second worker inserting the same key **waits** for the first transaction to finish. If the first commits, the second adds nothing. If the first rolls back, the second may proceed.

**Step 5: Save the claim and the effect in the same transaction.**

| Design | Crash between the two saves | Result |
| --- | --- | --- |
| Save ID, then save credit | ID saved, no credit | Retry looks like a duplicate: **payment lost** |
| Save credit, then save ID | Credit saved, no ID | Retry looks new: **paid twice** |
| One transaction for both | Neither is saved | Retry applies it once |

**Complete handler.** Here `tx.execute` is a small helper that returns the number of rows changed.

```python
TOLERANCE_S = 300

def handle(headers, raw_body, db):
    msg_id = headers.get("X-Pay-Id", "")
    ts_text = headers.get("X-Pay-Time", "")
    tag = headers.get("X-Pay-Tag", "")

    # 1. Authenticity first: until this passes, every value is attacker input.
    data = mac_input(msg_id.encode(), ts_text.encode(), raw_body)
    expected = hmac.new(WEBHOOK_KEY, data, hashlib.sha256).hexdigest()
    if not hmac.compare_digest(expected.encode(), tag.encode()):
        return 401

    # 2. Freshness: now safe to trust the timestamp.
    if abs(time.time() - int(ts_text)) > TOLERANCE_S:
        return 401

    event = json.loads(raw_body)          # the same bytes that were verified

    # 3. Claim and effect: saved together or not at all.
    with db.transaction() as tx:          # commits on exit, rolls back on error
        claimed = tx.execute(
            "INSERT INTO processed_messages (sender, msg_id, first_seen) "
            "VALUES (%s, %s, %s) ON CONFLICT DO NOTHING",
            ("payprovider", msg_id, int(time.time())))
        if claimed == 0:
            return 200                    # duplicate: do nothing, stop retries

        changed = tx.execute(
            "UPDATE accounts SET balance_cents = balance_cents + %s WHERE id = %s",
            (event["amount_cents"], event["account"]))
        if changed != 1:
            raise UnknownAccount()        # also undoes the claim
    return 200
```

Why verify before claiming? If IDs were recorded first, an attacker who guessed a future ID could claim it with a junk request. The genuine payment would then be discarded as a duplicate.

```mermaid
flowchart TD
    Q["Request: ID, time, body, tag"] --> M{"Tag valid over ID, time, body?"}
    M -- No --> X["Reject"]
    M -- Yes --> W{"Time within 300 s?"}
    W -- No --> X
    W -- Yes --> I
    subgraph TX["One database transaction"]
        I{"Did inserting sender and ID add a row?"} -- Yes --> E["Apply credit"]
    end
    I -- No --> D["Duplicate: reply 200, change nothing"]
    E --> C["Commit, then reply 200"]
```

#### How long to keep the IDs

An ID must be remembered for as long as *any* acceptable copy of that event could arrive.

- One tagged copy can pass from $t - W$ to $t + W$, a span of $2W = 600$ seconds.
- Retries carry **new** timestamps. If the provider retries for up to $R$ seconds, the minimum retention is $R + 2W$.

With retries for 3 days ($R = 259200$), that is $259200 + 600 = 259800$ seconds. If someone can manually resend old events with new timestamps, this bound no longer holds. For payments, the safe default is to keep the IDs permanently.

---

### Faded Example

A warehouse service receives "release shipment" commands from an order service. It uses the headers `X-Id`, `X-Time` and `X-Tag`. The allowed clock difference is 120 seconds, and the sender retries for up to 24 hours.

> [!question] Fill in the four blanks, then answer part 5
>
> 
>
```python
data = ________________________________          # (1)
expected = hmac.new(SHIP_KEY, data, hashlib.sha256).hexdigest()
if not hmac.compare_digest(expected.encode(), tag.encode()):
    return 401
if ____________________________________:         # (2)
    return 401
order = json.loads(raw_body)
with db.transaction() as tx:
    claimed = tx.execute(______________________)  # (3)
    if claimed == 0:
        return ______                             # (4)
    tx.execute("INSERT INTO pick_queue (order_id) VALUES (%s)",
               (order["order_id"],))
return 200
```
>
> **(5)** What is the minimum time to keep each ID?

> [!check]- Answer & Why  
> **(1)** `lp(b"ship-release-v1") + lp(msg_id.encode()) + lp(ts_text.encode()) + lp(raw_body)`  
> The ID and time must be covered so they cannot be edited. Length prefixes keep the field boundaries unambiguous. The label keeps this use separate from other message types.
>
> **(2)** `abs(time.time() - int(ts_text)) > 120`  
> Taking the absolute value rejects both stale and far-future times.
>
> **(3)**
>
> 
>
```python
"INSERT INTO processed_messages (sender, msg_id, first_seen) "
"VALUES (%s, %s, %s) ON CONFLICT DO NOTHING",
("order-service", msg_id, int(time.time()))
```
>
> One operation both checks and claims. The sender name comes from which key your code used, not from an editable header.
>
> **(4)** `200`. The work was already committed, so tell the sender to stop retrying. An error reply would cause more retries of something already done.
>
> **(5)** $86400 + 2 \times 120 = 86640$ seconds.

---

### Boundary Conditions & Failure Modes

**The list of seen IDs lives in one server's memory.** A second server has its own list, and a restart empties it. All receivers need one shared, durable store. A cache that may discard entries to free space is also unsafe.

**The effect is outside your database.** A rollback cannot unsend an email or undo a call to a bank. In the transaction, record the ID and a "pending job". A separate worker then performs the job. That worker may crash after the call but before marking the job done, so it will sometimes call twice. Pass an *idempotency key* (an ID that tells the other service to perform the request only once), if that service supports it. Without such support, your database alone cannot guarantee exactly one external effect.

**The store is unavailable.** Fail closed: change nothing and return an error such as 503 ("try again later"). Skipping deduplication "just this once" opens the replay hole precisely when the system is under stress.

**The sender gives one event two IDs.** Deduplication sees two different messages. A unique business value, such as a payment number inside the authenticated body, can serve as the deduplication key instead.

**Messages arrive out of order.** A "cancel" may arrive before its "create". Replay defence stops repeats. It does not put messages in order.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: audit and repair  
> The provider retries for up to 48 hours. Find the flaws, state the cheapest way to get a second refund from one request captured last month, and describe the repair.
>
> 
>
```python
def handle_refund(headers, raw_body):
    ts, msg_id = headers["X-Time"], headers["X-Msg-Id"]
    expected = hmac.new(KEY, raw_body, hashlib.sha256).hexdigest()
    if not hmac.compare_digest(expected.encode(), headers["X-Tag"].encode()):
        return 401
    if time.time() - int(ts) > 300:
        return 401
    if cache.get(msg_id):
        return 200
    bank_refund(json.loads(raw_body))
    cache.set(msg_id, 1, expire_seconds=60)
    return 200
```

> [!check]- Answer & Why  
> **Cheapest attack:** keep the body and tag, set `X-Time` to now and `X-Msg-Id` to a new value. The tag covers only the body, so it still verifies, and both defences accept the attacker's invented values.
>
> **Flaws**
>
> 1. Time and ID are not authenticated.
> 2. The window is one-sided, so far-future times pass.
> 3. Check and record are separate, so concurrent copies both refund.
> 4. A 60-second memory is shorter than the window and far shorter than the retry period.
> 5. A crash after `bank_refund` leaves no record, so a retry refunds again. A cache may also lose entries.
>
> **Repair**
>
> - MAC the length-framed label, ID, time and raw body. The sender must change too.
> - Verify the tag, then require `abs(now - ts) <= 300`.
> - In one transaction, insert (sender, ID) under a uniqueness rule and insert a pending refund job. A duplicate returns 200.
> - A worker sends the job to the bank with the event ID as the idempotency key.
> - Keep IDs at least $172800 + 600 = 173400$ seconds, preferably permanently for refunds.

> [!question] Problem 2: transfer to a new setting  
> A battery-powered door lock receives "unlock" commands by radio, sealed with AES-GCM using correct, never-repeating nonces. The lock has **no clock**. An attacker records an unlock command and plays it back that night.
>
> Why does the door open, what would you change, and what does your design still not prevent?

> [!check]- Answer & Why  
> **Why it opens:** AEAD open proves that a key holder sealed these bytes and that they are unchanged. It does not remember earlier nonces or commands. The sender never reusing a nonce does not make the receiver reject a repeated one.
>
> **Change:** the sender gives each command a strictly increasing number and includes it in the AAD (sending it alongside the ciphertext). The lock keeps the highest accepted number in storage that survives power loss. It opens the message, requires `number > stored`, saves the new number as one atomic step, and only then unlocks. Each remote needs its own stored number.
>
> **Why save before unlocking:** if power fails in between, the user presses again and sends a higher number. In the reverse order, a power failure leaves the old command replayable. The chosen order fails closed.
>
> **Remaining gap:** a command that was recorded but **never reached** the lock still has a higher number than the stored one. The attacker can use it later. A counter detects repeats and older commands, but cannot tell how old an unseen command is.

---

### Retention Anchors

**Decision trigger.** Ask: *"What happens if this exact genuine message arrives again, a thousand times, all at once?"* If the answer is harmful, you need replay defence.

**Invariants**

- The ID and timestamp are covered by the MAC tag or AEAD tag.
- Verify before trusting or storing anything from the message.
- One atomic operation claims the ID.
- The claim and its effect commit together.
- Retention covers every acceptable retry, not only one time window.

**Error traps**

| Tempting belief | Correction |
| --- | --- |
| "The MAC is valid, so the message is new." | A copy of a valid message is equally valid. |
| "We check timestamps, so replay is handled." | Copies inside the window still work. |
| "We check the ID before processing." | A separate check and record can be raced. |
| "It is sent over HTTPS." | A captured request can be sent again over a new HTTPS connection. |

**One-line model:** the tag says *who made it*, the window says *recent enough*, and the atomic claim says *not already done*.
