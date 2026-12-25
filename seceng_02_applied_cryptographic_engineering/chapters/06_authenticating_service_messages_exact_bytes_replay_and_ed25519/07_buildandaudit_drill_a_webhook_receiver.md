## Build-and-Audit Drill: A Webhook Receiver

### Advance Organizer

**Goal.** Write a webhook receiver from a blank page, then find planted bugs in someone else's. The bugs come in four families: **byte handling, timing, replay, and key selection**.

**When this applies.** Use this procedure whenever a message from another system can make your system *do* something, such as mark an order paid, grant access or open a door.

**Prerequisite refreshers**

- *What Exactly Was Signed?* A signature or tag covers one exact byte string, so sender and receiver must build the same bytes, with every security-relevant field framed inside them.
- *Publishing, Rotating, and Revoking Message Keys:* The receiver keeps trusted keys under key IDs, accepts old and new keys during a rotation overlap, and stops accepting a revoked key at once.

**Earlier drills you will combine**

| Earlier lesson | What returns today |
| --- | --- |
| The webhook check that leaks through time | Constant-time tag comparison |
| Verify one thing, act on another | Act only on what was verified |
| A valid tag can arrive twice | Timestamp window and message-ID deduplication |

**Two new ideas**

- **Verification pipeline ordering.** A *pipeline* is a fixed series of steps, each able to stop the request. The *order* of the steps is itself a security decision.
- **Rejection-path testing.** This means testing that bad requests are refused, for the intended reason, without changing anything.

---

> [!question] Entry Prediction  
> In this library, `ed25519_verify` raises an error when a signature is bad. The team has one test: send a correctly signed payment event, then check for a success reply and a paid order. The test passes.
>
> 
>
```python
def receive(req, now):
    event = json.loads(req.raw_body)
    try:
        ed25519_verify(PUBLIC_KEY, req.raw_body,
                       base64_decode(req.headers["X-Signature"]))
    except Exception:
        log.warning("signature check failed")
    mark_order_paid(event["order_id"])
    return ok()
```
>
> What happens when a stranger sends a made-up event with a junk signature over HTTPS?

> [!check]- Answer & Why  
> **The order is marked paid.** Verification raises, the handler logs a warning, and execution continues to `mark_order_paid`. The check runs but controls nothing.
>
> The test still passes because it only asks, "Can the receiver say yes?" A verifier exists to say **no**, and nothing ever asked it to. A receiver with no verification at all would pass the same test.
>
> HTTPS does not help. It protects bytes while they travel through the pipe, but anyone can open a pipe to a public URL. It does not tell you who wrote the message.

---

### Conceptual Why + Worked Example

#### The requirement

A payment provider, Acme, sends events to our shop. Acme's published contract says:

- Each request carries four headers: `X-Key-Id`, `X-Msg-Id`, `X-Timestamp` (seconds since 1 January 1970) and `X-Signature` (Base64 Ed25519).
- The signature covers a label, the intended audience, the key ID, the message ID, the timestamp and the raw body, each length-prefixed.
- Acme retries for up to 72 hours. Each retry keeps the message ID but gets a new timestamp and signature.

**Why Ed25519?** Our shop only needs to *check* Acme's messages. With a public key, we can verify but cannot forge, so a break-in at the shop does not hand the attacker Acme's signing ability.

#### Concrete: the exact signed bytes

Each field is written as a 4-byte length (largest byte first), then the field itself.

| Length (hex) | Field bytes | Where the receiver gets it |
| --- | --- | --- |
| `00 00 00 0F` | `acme-webhook-v1` | Its own code |
| `00 00 00 09` | `shop-prod` | Its own configuration |
| `00 00 00 0C` | `acme-2026-12` | Header |
| `00 00 00 08` | `evt_81f3` | Header |
| `00 00 00 0A` | `1798156800` | Header |
| `00 00 00 30` | `{"type":"payment.succeeded","order_id":"A-1009"}` | Raw body |

The total is 6 × 4 length bytes plus 102 field bytes, or **126 bytes**. The audience comes from our configuration. If Acme signed the message for `shop-staging` (our test system), the rebuilt bytes differ and verification fails.

#### Representational: the pipeline

```mermaid
flowchart TD
    R["Request arrives"] --> S1
    subgraph U["UNVERIFIED: may reject, must not write or act"]
        S1["1. Shape: size cap and strict headers"] --> S2["2. Key: look up the ID in our table"]
        S2 --> S3["3. Rebuild the signed bytes"]
        S3 --> S4["4. Verify the signature"]
    end
    subgraph V["VERIFIED: the sender's key signed these bytes"]
        S5["5. Check freshness"] --> S6["6. Parse the same body bytes"]
        S6 --> S7["7. One transaction: claim the ID and apply the effect"]
    end
    S4 -- valid --> S5
    S7 --> OK["Reply success"]
    S1 -- fail --> X["Reject"]
    S2 -- fail --> X
    S4 -- fail --> X
    S5 -- fail --> X
    S6 -- fail --> X
```

#### The complete receiver

`ed25519_verify` returns `True` or `False` here. A **database transaction** is a group of writes that either all happen or none happen.

```python
MAX_BODY  = 65536                 # bytes
WINDOW    = 300                   # seconds, past or future
RETENTION = 4 * 24 * 3600         # longer than 72 h of retries plus the window
AUDIENCE  = b"shop-prod"          # who WE are
LABEL     = b"acme-webhook-v1"

# Filled by us from an authenticated source, never from a request.
KEYS = {
    b"acme-2026-08": Key(sender="acme", public=PUB_AUG, status="revoked"),
    b"acme-2026-11": Key(sender="acme", public=PUB_NOV, status="accept"),
    b"acme-2026-12": Key(sender="acme", public=PUB_DEC, status="accept"),
}

def frame(x):
    return len(x).to_bytes(4, "big") + x

def signed_bytes(label, kid, msg_id, ts, body):
    fields = (label, AUDIENCE, kid, msg_id, ts, body)
    return b"".join(frame(f) for f in fields)

def receive(req, now):
    # 1. Shape: cheap checks, no writes
    body = req.raw_body                       # exact bytes as received
    if len(body) > MAX_BODY:                  # also cap while reading
        return reject("too_big")
    try:
        # one_header: exactly one copy, ASCII, short; returns bytes
        kid    = one_header(req, "X-Key-Id")
        msg_id = one_header(req, "X-Msg-Id")
        ts     = one_header(req, "X-Timestamp")
        sig    = base64_decode_strict(one_header(req, "X-Signature"))
    except BadInput:
        return reject("bad_header")
    if len(sig) != 64 or not is_short_decimal(ts):   # 1 to 12 digits
        return reject("bad_format")

    # 2. Key: the request picks a ROW, never a key or an algorithm
    key = KEYS.get(kid)
    if key is None or key.status != "accept":
        return reject("bad_key")

    # 3 and 4. Rebuild and verify
    msg = signed_bytes(LABEL, kid, msg_id, ts, body)
    if not ed25519_verify(key.public, msg, sig):
        return reject("bad_signature")

    # 5. Freshness: ts is now known to be what the sender signed
    if abs(now - int(ts)) > WINDOW:
        return reject("stale")

    # 6. Parse the very bytes that were verified
    try:
        event = parse_event(body)             # allows only expected shapes
    except BadInput:
        return reject("bad_event")

    # 7. Claim and act together
    with db.transaction():
        if not db.insert_if_absent("seen", (key.sender, msg_id),
                                   expires=now + RETENTION):
            return ok("duplicate")            # success, so retries stop
        mark_order_paid(provider=key.sender, order_id=event.order_id)
        # mark_order_paid refuses orders that belong to another provider
    return ok("processed")
```

`reject(reason)` sends the caller the **same** generic refusal every time and records `reason` in a private log. Your tests can read the reason, but an attacker cannot.

#### Why this order

| Decision | Reason | If done wrong |
| --- | --- | --- |
| Size and shape first | Cheap, and protects later steps | Huge or malformed input reaches costly code |
| Key from our own table | We decide whom to trust | An attacker supplies their own key |
| Verify before parsing | The parser sees only signed input | Unverified values leak into decisions |
| Claim the ID **after** verifying | Only genuine messages may use up an ID | A forgery with ID `evt_81f3` blocks the real `evt_81f3` |
| Claim and effect together | A crash undoes both | The ID is recorded, the order stays unpaid, and the retry is ignored |
| Sender taken from the key row | The signature proves which key signed | A body field lets one provider act as another |

**The governing rule:** unverified data may cause a **rejection**, but never an acceptance, a write or an action. A timestamp check placed *before* verification would therefore also be safe as a cheap filter, because it only rejects. A deduplication *write* placed there would not be safe.

#### Testing the "no" answers

Start from one valid request and introduce **exactly one defect**. Then check three things: it was refused, the reason is the intended one, and nothing changed.

```python
def test_stale_but_genuinely_signed():
    req = make_request(ts=NOW - 301)      # sign AFTER choosing the old time
    result = receive(req, now=NOW)
    assert result.reason == "stale"
    assert not order_is_paid("A-1009")
```

If you instead edit the timestamp *after* signing, the request fails at step 4. The test would go green even with the freshness check deleted.

| Test (reset state before each) | Expected outcome |
| --- | --- |
| **Control:** unchanged valid request | `processed`, order paid |
| One body byte changed after signing | `bad_signature` |
| Signed by an attacker's key, claiming `acme-2026-12` | `bad_signature` |
| Signed for audience `shop-staging` | `bad_signature` |
| Signed by the revoked August key | `bad_key` |
| Genuinely signed, 301 s old | `stale` |
| Genuinely signed, 301 s in the future | `stale` |
| Signature header sent twice | `bad_header` |
| Valid request sent twice | Second is `duplicate`, one effect only |
| Forgery using ID `evt_81f3`, then the real message | First rejected, second `processed` |

The control matters. A receiver that rejects *everything* passes every rejection test.

---

### Faded Example

A second provider, LegacyPay, cannot use Ed25519. It sends an HMAC-SHA-256 tag, written in hex, using a secret that it shares only with our webhook receiver. The framing is the same, with its own label.

> [!question] Fill blanks ① to ⑥
>
> 
>
```python
def receive_legacy(req, now):
    body = req.raw_body
    if len(body) > MAX_BODY:
        return reject("too_big")
    try:
        kid, msg_id, ts, tag = read_legacy_headers(req)  # strict; tag is 32 bytes
    except BadInput:
        return reject("bad_header")
    key = LEGACY_KEYS.get(kid)
    if ①______:
        return reject("bad_key")
    expected = hmac_sha256(key.secret, ②______)
    if not ③______:
        return reject("bad_tag")
    if ④______:
        return reject("stale")
    try:
        event = parse_event(body)
    except BadInput:
        return reject("bad_event")
    with db.transaction():
        if not db.insert_if_absent("seen", ⑤______, expires=now + RETENTION):
            return ok("duplicate")
        mark_order_paid(provider=⑥______, order_id=event.order_id)
    return ok("processed")
```

> [!check]- Answer & Why
>
> 1. `key is None or key.status != "accept"`. An unknown or revoked ID stops here, with no fallback to another key.
> 2. `signed_bytes(b"legacypay-webhook-v1", kid, msg_id, ts, body)`. The raw body and the metadata are all covered, and the separate label stops a tag made for one format from passing as another.
> 3. `constant_time_equal(expected, tag)`. `==` may stop at the first differing byte, so response time can reveal how much of a guess was right. Compare the 32 raw bytes.
> 4. `abs(now - int(ts)) > WINDOW`. This rejects messages that are too old *or* too far in the future.
> 5. `(key.sender, msg_id)`. Two providers may use the same ID. Do not include `kid`: a genuine retry signed after a key rotation would then look new and be processed twice.
> 6. `key.sender`. Identity comes from the key that checked the tag, not from the body.
>
> **What changed from Ed25519:** our receiver now holds a secret that can *create* valid tags. Anyone who steals it can forge LegacyPay messages, so give it to as few components as possible.

---

### Boundary Conditions & Failure Modes

#### Where tests cannot see

> [!question] Quick check  
> A teammate replaces `constant_time_equal(expected, tag)` with `expected == tag`. Which rejection test now fails?

> [!check]- Answer & Why  
> **None.** Both versions accept and reject exactly the same inputs. They differ in *how long* rejection takes, and ordinary tests are not a reliable way to measure that. Find this bug by reading the code.
>
> Ed25519 verification in our first receiver does not need this comparison step, because we never compute a secret expected value there.

#### Where memory must be long enough

> [!question] Quick check  
> Suppose a sender never retries and `WINDOW = 300`. What is the shortest safe time to remember an accepted ID?

> [!check]- Answer & Why  
> **600 seconds.** A message stamped 300 s ahead of your clock is accepted now. It stays acceptable until your clock is 300 s *past* its stamp, which is 600 s from now. The rule is that deduplication memory must outlive the time a message can still be accepted.
>
> With Acme's 72-hour re-signed retries, you must also cover the whole retry period, or a late retry runs the action again.

#### Where the procedure needs changes

| Situation | What breaks | What to do |
| --- | --- | --- |
| Several servers, or restarts | A set held in one server's memory misses duplicates | Use a shared, durable store that enforces unique IDs atomically |
| That store is down | You cannot tell whether a message is new | Refuse with a reply that makes the sender retry |
| The effect is an email or an outside API call | A database transaction cannot undo it | Record a pending task in the same transaction; a worker performs it later, tolerating repeats |
| Your web framework hands you only parsed JSON | The signed bytes are gone | Capture the raw body earlier; never rebuild it from the parsed object |
| The sender signs only the body | Header IDs and times can be rewritten by anyone | Trust an ID or time only if it is inside the signed body; otherwise enforce "this order is paid once" |
| The library raises on failure, or returns `False` | Misreading its contract lets forgeries through | Never swallow the error or ignore the result; prove it with a bad-signature test |
| The sender's signing key is stolen | Forgeries verify correctly | Revoke the key; no pipeline order can fix this |

A strong algorithm protects none of these cases by itself. Ed25519 with its full-size keys is useless if the code ignores the answer.

---

### Exit Check (Unassisted Problem & Transfer)

Work without looking back.

> [!question] Problem 1: Audit  
> This receiver's only test builds a body with `json.dumps`, computes the tag with the current secret, and passes. `KEYS` holds current and revoked keys for several providers.
>
> 
>
```python
SEEN = set()

def receive(req, now):
    h = req.headers
    msg_id, ts = h["X-Msg-Id"], int(h["X-Timestamp"])
    if msg_id in SEEN:
        return ok("duplicate")
    SEEN.add(msg_id)
    if abs(now - ts) > 300:
        return reject("stale")
    data = json.loads(req.raw_body)
    body = json.dumps(data).encode()
    key = KEYS.get(h["X-Key-Id"], KEYS[CURRENT_ID])
    expected = hmac_sha256(key.secret, body)
    if expected.hex() != h["X-Signature"]:
        return reject("bad_tag")
    mark_order_paid(provider=data["provider"], order_id=data["order_id"])
    return ok("processed")
```
>
> Find at least six defects. For each, give the family, the harm, the fix, and a test that exposes it (or say that no ordinary test will).

> [!check]- Answer & Why
>
| Defect and family | Harm | Fix | Exposing test |
| --- | --- | --- | --- |
| Tag computed over re-written JSON (bytes) | Genuine senders with different spacing fail, and what is checked differs from what arrived | MAC the raw body | Valid request with compact JSON must be accepted |
| ID and timestamp not covered by the tag (replay) | A captured request is replayed with a new ID and time | Frame them into the MAC input | Replay with both headers changed must fail |
| ID recorded before verification (replay, ordering) | A forgery uses up a real ID | Record only after verification | Forgery, then the real message with the same ID |
| Memory-only set, separate check and add, claim not tied to the effect (replay) | Restarts or parallel requests allow repeats; a crash loses events | Durable atomic claim in the same transaction as the effect | Replay after restart; concurrent duplicates; forced failure during the effect |
| `!=` on the tag (timing) | Response time may leak matching prefix length | Constant-time comparison of decoded bytes | No ordinary test; review the code |
| No key status check (key selection) | A stolen, revoked secret still works | Require `status == "accept"` | Tag made with a revoked key |
| Provider taken from the body (key selection, verify one and act on another) | One provider can sign events that act as another | Use `key.sender` | Provider A's key with a body naming provider B |
>
> **Also:** there is no body size cap, no label or audience binding, and missing headers crash the handler. The fallback to `CURRENT_ID` should be removed. By itself it does not allow forgery, since the current secret is still needed, but it silently accepts meaningless key IDs.
>
> **Bugs combine.** A genuine compact-JSON event fails the tag check *after* its ID was recorded. Its retry gets "duplicate" success, and the payment is silently lost.
>
> **Why the one test passed:** its fake sender formats JSON the same way the receiver rewrites it, and it never asks for a refusal.

> [!question] Problem 2: Transfer  
> A central service sends "open door 4" commands to 500 parcel lockers through a message queue. The queue may deliver a command twice. Lockers can be offline for days, have unreliable clocks, and can be physically broken into.
>
> Specify: (a) the primitive, (b) the signed fields, (c) the replay defense and when to record it, (d) key rotation and revocation, (e) four rejection tests.

> [!check]- Answer & Why  
> **(a) Ed25519.** Each locker holds only public keys, so breaking into one does not let an attacker forge commands. A fleet-wide HMAC secret would turn one broken locker into control of all of them.
>
> **(b)** Length-prefix a label (`locker-cmd-v1`), this locker's ID, the key ID, a command number and the command. The locker takes its own ID from local storage, so a command for locker 17 fails at locker 18.
>
> **(c)** The sender gives each locker a steadily increasing command number. The locker durably stores the highest accepted number and accepts only larger ones. This needs no clock and uses tiny storage. The cost is that commands arriving out of order are refused. A signed number does not expire, so an undelivered command could still work days later. If that is unacceptable, add a confirmation step or a trustworthy clock with an expiry time.
>
> Record the number **after verification but before opening the door**. A door cannot be part of a database transaction. If power fails between the two steps, the door stays shut and the user asks again, which is safer than opening it twice.
>
> **(d)** Lockers accept old and new public keys during an overlap, and new keys arrive through an authenticated update, for example one signed by a separate update key installed at the factory. Revocation removes the old key. An offline locker does not learn of it until it reconnects, so state that exposure in the design.
>
> **(e)** A command signed for another locker; a redelivery after a restart; a genuinely signed lower number; a command signed by a revoked key. Each must leave the door closed and the stored number unchanged. Include one valid control that opens it.
>
> The queue's encrypted connection is not a substitute: anyone able to put a message on the queue could otherwise open doors.

---

### Retention Anchors

**Decision triggers**

| When you see... | Ask... |
| --- | --- |
| A message that causes an action | Who signed it, and over exactly which bytes? |
| `json.dumps` or similar before verifying | Why are these not the received bytes? |
| A write before the verify step | Can a forger trigger it? |
| `==` on a tag | Is this comparison constant-time? |
| A key ID lookup | What happens for unknown or revoked IDs? |
| An identity read from the body | Does it match the owner of the verifying key? |
| A single passing test | Where are the refusals? |

**Invariants**

1. Unverified data may reject, but never accept, write or act.
2. The bytes you verify are the bytes you parse.
3. The request selects a row; your table decides the key, algorithm and sender.
4. The ID claim and its effect succeed or fail together.
5. Deduplication memory outlives message acceptability.
6. Every check has a test where it is the only reason to refuse, plus one accepted control.

**Common trap:** "The test is green, so the verifier works." A happy-path test shows only that the receiver can say yes.
