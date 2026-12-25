## Broken Snippet: Verify One Thing, Act on Another

### Advance Organizer

**Goal.** Build a request whose *verified* bytes differ from the bytes the system *acts on*. Then write a verifier that closes that gap.

**Prerequisites in one line each**

- **Unambiguous framing** (ch00.it05): putting a length before each field means two different field lists can never produce the same byte string.
- **Timing-safe webhook check** (ch02.it06): compare tags in constant time, because an early-exit comparison leaks how much of a guess was right.

**When this procedure applies.** Any time a program checks a message authentication code (MAC) tag and then does something with the message. Examples are webhooks, service-to-service calls, queued jobs and downloaded update files.

**Terms used below**

| Term | Plain meaning |
| --- | --- |
| JSON | A text format for named values, such as `{"amount":50}` |
| Parse | Turn bytes into structured values inside a program |
| Serialize | Turn those values back into bytes |
| Raw body | The request body exactly as received, before any parsing |
| Metadata | Facts about the request outside the body: method, path, headers |

**Where this sits.** HTTPS (ch00.it06) protects the pipe to your server. It does not show that the program at the other end of the pipe is your real sender, because anyone can open an HTTPS connection to your webhook URL. Your tag check has to do that job.

---

### Entry Prediction

A payments provider sends your service a webhook. Both sides share a secret HMAC key. The handler checks the tag, then passes the request to a ledger worker run by another team.

```python
# webhook handler (BROKEN)
def handle(headers, raw_body: bytes):
    event = json.loads(raw_body)                                      # 1. parse
    rebuilt = json.dumps(event, separators=(",", ":")).encode()       # 2. re-serialize
    expected = hmac.new(KEY, rebuilt, hashlib.sha256).hexdigest()
    if not hmac.compare_digest(expected, headers["X-Tag"]):
        raise PermissionError("bad tag")
    apply_to_ledger(raw_body)                                         # 3. act on ORIGINAL bytes

# ledger worker: its JSON reader keeps the FIRST copy of a repeated name
def first_wins(pairs):
    obj = {}
    for name, value in pairs:          # every name/value pair, in order
        obj.setdefault(name, value)    # store only if the name is new
    return obj

def apply_to_ledger(raw_body: bytes):
    event = json.loads(raw_body, object_pairs_hook=first_wins)
    ledger.credit(event["account"], event["amount"])
```

The provider's genuine body is below, with a valid tag over exactly these bytes. The options `separators=(",", ":")` tell Python to write no spaces.

```json
{"account":"acct_7","action":"credit","amount":50}
```

> [!question] Entry Prediction  
> An attacker copied this body and its tag from a leaked debug log. They cannot read the key.
>
> 1. Can they get a **different** amount credited while keeping the same tag? How?
> 2. If the genuine provider started writing a space after each colon (and tagged those bytes), what would this handler do?

> [!check]- Answer & Why  
> **1. Yes.** They send this body with the old tag:
>
> 
>
```json
{"account":"acct_7","action":"credit","amount":5000,"amount":50}
```
>
> Python's default parser keeps the **last** copy of a repeated name, so the handler sees `50`. It rebuilds the genuine bytes, and the tag matches. The worker keeps the **first** copy and credits `5000`.
>
> **2. It rejects the genuine message.** The provider tagged bytes with spaces, but the handler tags a rebuilt version without them.
>
> The single cause of both failures: the handler checks bytes that **nobody sent**.

---

### Conceptual Why + Worked Example

#### Why meaning is not bytes

HMAC takes bytes as input. It knows nothing about JSON, amounts or accounts. A tag therefore vouches for one exact byte string.

The tempting belief is that **two JSON documents with the same meaning have the same bytes**. They do not. Each row below shows what Python's parse-then-serialize does in the broken handler.

| Received bytes | Rebuilt bytes |
| --- | --- |
| `{"amount": 50}` | `{"amount":50}` |
| `{"amount":5e1}` | `{"amount":50.0}` |
| `{"note":"Baño"}` | `{"note":"Ba\u00f1o"}` |
| `{"amount":5000,"amount":50}` | `{"amount":50}` |

This is **parse-and-reserialize mismatch**: the bytes produced by parsing and serializing again differ from the bytes received. It cuts both ways:

- **False accept:** different received bytes collapse into the same rebuilt bytes (last row).
- **False reject:** the genuine sender formats differently from your library (first three rows).

The JSON standard (RFC 8259) says names in an object *should* be unique, and that receiver behavior is unpredictable when they are not. So two correct-looking programs can read one document differently.

A longer HMAC key would not help. The attacker never touches the key.

#### Tracing the attack

```mermaid
flowchart TD
    subgraph Broken["Broken: one request, two readings"]
        R1["Raw body: amount 5000, then amount 50"]
        R1 --> P1["Handler parses: last copy wins"]
        P1 --> S1["Rebuilds bytes with amount 50"]
        S1 --> V1{"Tag matches rebuilt bytes?"}
        V1 -->|yes| F1["Forwards the ORIGINAL raw body"]
        F1 --> W1["Worker parses: first copy wins"]
        W1 --> A1["Credits 5000"]
    end
    subgraph Fixed["Repaired: one byte string, one reading"]
        R2["Raw body plus metadata"] --> V2{"Tag matches framed exact bytes?"}
        V2 -->|no| X2["Reject"]
        V2 -->|yes| P2["Parse once, strictly"]
        P2 --> A2["Act only on these parsed values"]
    end
```

#### The repair, step by step

**Step 1: Verify the raw body.** **Raw-body verification** means computing the tag over the received bytes, before any parser touches them. *Why:* one changed byte, including an inserted duplicate, now breaks the tag. It is the same discipline as verify-before-decrypt.

**Step 2: List every input that changes what happens.** Suppose the handler also reads the method, the path with its query string, and an `X-Account` header. *Why:* a tag over the body alone lets an attacker move a genuine body to another path or account. Protecting **only a few important values is not enough**; every value that steers a decision must be covered.

**Step 3: Frame the metadata with the body.** **Framed authenticated metadata** means each covered value gets a length prefix, and all of them go into the MAC input in a fixed order. *Why:* plain joining is ambiguous (`"ab" + "c"` equals `"a" + "bc"`).

The written specification that sender and verifier both follow:

| Order | Field | Source |
| --- | --- | --- |
| 1 | `ledger-webhook-v1` | Fixed domain-separation label |
| 2 | Method | Request line |
| 3 | Path and query | Request line, exactly as received |
| 4 | Account | `x-account` header |
| 5 | Content type | `content-type` header |
| 6 | Body | Raw bytes |

Each field is preceded by its length as 4 bytes, most significant byte first (called "big-endian").

**Step 4: Refuse repeated headers.** *Why:* two `X-Account` headers recreate the duplicate-name problem, one level up.

**Step 5: Compare in constant time, then parse once.** *Why:* nothing unverified reaches the parser.

**Step 6: Hand onward only verified values.** *Why:* if the ledger worker receives the values you parsed, it has no chance to read the bytes differently.

#### Annotated solution

```python
import hashlib, hmac, json

LABEL = b"ledger-webhook-v1"
# KEY: 32 random bytes from your secret store, shared with this one sender only

def frame(*fields: bytes) -> bytes:
    # length prefix on every field -> only one way to split the result
    return b"".join(len(f).to_bytes(4, "big") + f for f in fields)

def one(headers, name: bytes) -> bytes:
    # headers: list of (name, value) byte pairs, as received
    values = [v for n, v in headers if n.lower() == name]
    if len(values) != 1:                       # missing OR repeated: fail closed
        raise PermissionError("missing or repeated header")
    return values[0]

def no_duplicates(pairs):
    obj = dict(pairs)
    if len(obj) != len(pairs):                 # a name appeared twice
        raise ValueError("duplicate JSON name")
    return obj

def verify(method: bytes, target: bytes, headers, raw_body: bytes):
    account = one(headers, b"x-account")
    content_type = one(headers, b"content-type")
    try:
        received = bytes.fromhex(one(headers, b"x-tag").decode("ascii"))
    except ValueError:
        raise PermissionError("bad tag")

    message = frame(LABEL, method, target, account, content_type, raw_body)
    expected = hmac.new(KEY, message, hashlib.sha256).digest()
    if not hmac.compare_digest(expected, received):
        raise PermissionError("bad tag")

    # only now interpret the body, once, from the same bytes just verified
    event = json.loads(raw_body.decode("utf-8"), object_pairs_hook=no_duplicates)
    return method, target, account, event      # the caller uses ONLY these
```

The duplicate-name check is a second layer. An outsider can no longer add a duplicate, but a buggy sender that holds the key still could.

---

### Faded Example

An order service protects "the important fields":

```python
def handle(method, path, headers, raw_body):
    e = json.loads(raw_body)
    msg = (e["order_id"] + str(e["amount"])).encode()
    expected = hmac.new(KEY, msg, hashlib.sha256).hexdigest()
    if not hmac.compare_digest(expected, headers["X-Tag"]):
        raise PermissionError("bad tag")
    if headers["X-Action"] == "refund":
        refund(e["order_id"], e["amount"], e["currency"])
    else:
        capture(e["order_id"], e["amount"], e["currency"])
```

The genuine request has header `X-Action: capture` and this body:

```json
{"order_id":"A1","amount":2500,"currency":"PHP"}
```

> [!question] Faded Step A: forge it  
> Write a body and `X-Action` value that keep the same tag but change the order ID, amount, currency **and** action.

> [!check]- Answer & Why  
> Header `X-Action: refund`, body:
>
> 
>
```json
{"order_id":"A12","amount":500,"currency":"USD"}
```
>
> - `"A1" + "2500"` and `"A12" + "500"` are both `A12500`. Nothing marks where the ID ends.
> - `currency` and `X-Action` never entered the MAC, so they can be anything.

> [!question] Faded Step B: repair it  
> Fill in the three blanks.
>
> 
>
```python
def handle(method, path, headers, raw_body):
    action = one(headers, b"x-action")
    received = bytes.fromhex(one(headers, b"x-tag").decode("ascii"))
    message = frame(b"orders-webhook-v1", ______)            # blank 1
    expected = hmac.new(KEY, message, hashlib.sha256).digest()
    if not hmac.compare_digest(expected, received):
        raise PermissionError("bad tag")
    e = ______                                               # blank 2
    if action == b"refund":
        refund(e["order_id"], e["amount"], e["currency"])
    ______                                                   # blank 3: all other cases
```

> [!check]- Answer & Why  
> **Blank 1:** `method, path, action, raw_body`  
> The raw body covers order ID, amount and currency at once, with their names and boundaries. Method, path and action are the other inputs that steer behavior.
>
> **Blank 2:** `json.loads(raw_body.decode("utf-8"), object_pairs_hook=no_duplicates)`  
> Parse after verification, from the verified bytes, and reject repeated names.
>
> **Blank 3:**
>
> 
>
```python
elif action == b"capture":
    capture(e["order_id"], e["amount"], e["currency"])
else:
    raise PermissionError("unknown action")
```
>
> The original `else` treated every unknown value as a capture, which fails open.
>
> Here `path` means the path and query exactly as received. A malformed tag raises `ValueError`, which also stops the handler before any action.

---

### Boundary Conditions & Failure Modes

| Situation | What breaks | What to do |
| --- | --- | --- |
| The web framework gives you only a parsed body | The original bytes are gone | Capture raw bytes before any parsing layer. Never rebuild them |
| A gateway reformats JSON, decompresses, or rewrites the path | Genuine tags fail | Verify where the sender's bytes are still intact, or have the gateway pass them through unchanged |
| The gateway ends HTTPS and forwards to you | The HTTPS pipe stops at the gateway | Verify the tag at the component that acts |
| A third-party provider dictates what gets tagged | You cannot add fields to their tag | Follow their format exactly, and do not base decisions on values it leaves uncovered |
| The sender and verifier use different field orders or length widths | Every genuine message fails | Publish one written byte-level specification with test examples |
| A holder of the key sends ambiguous content | The tag passes | Parse strictly: reject repeated names, wrong types and unknown actions |

#### What about canonicalization?

**Canonicalization** means both sides convert a document to one agreed byte form before tagging (RFC 8785 defines one for JSON). It can be sound, but both sides must implement identical rules, and you must act **only** on the canonical bytes you verified. Calling your library's `dumps` is not a canonical standard. When you control the format, tagging the raw bytes is simpler and safer.

#### What a passing tag does not settle

It tells you that a holder of the key tagged these exact bytes and metadata. It does not by itself tell you that acting on them **now** is correct. The next unit takes up that gap.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: audit and specify  
> A user-management service receives this request:
>
> 
>
```plaintext
POST /v1/tenants/acme/users?dry_run=true
X-Role: viewer
Content-Encoding: gzip
X-Tag: <hex>
body: gzip-compressed JSON {"email":"ana@example.com"}
```
>
> `dry_run=true` means "check only, change nothing". The verifier computes HMAC over `path_without_query + decompressed_body`.
>
> (a) Give three changes an attacker can make that keep the tag valid.  
> (b) Write the repaired tag input and the order of operations.

> [!check]- Answer & Why  
> **(a)** Any three of:
>
> - Change `X-Role: viewer` to `X-Role: admin`. The header is uncovered.
> - Remove `?dry_run=true`, turning a rehearsal into a real change.
> - Change `POST` to another method, such as `DELETE`.
> - Recompress the body differently. The decompressed content matches, but any component that logs or forwards the compressed bytes sees something unverified.
>
> **(b)** Tag input:
>
> 
>
```python
frame(b"users-api-v1", method, path_and_query, role, content_encoding, raw_compressed_body)
```
>
> Order:
>
> 1. Require exactly one `X-Role`, `Content-Encoding` and `X-Tag`.
> 2. Build the frame from the bytes as received.
> 3. Compare in constant time; reject on failure.
> 4. Decompress with a maximum output size.
> 5. Parse once, rejecting repeated names.
> 6. Act using only the covered method, path, query, role and parsed body.
>
> **Why tag the compressed bytes:** they are what arrived, so the decompressor never runs on unauthenticated input. The tenant is covered because it is part of the path. The sender must be changed to build the same frame.

> [!question] Problem 2: transfer to a new setting  
> A deployment tool downloads an archive (one file holding many named files) and a tag. An archive may contain two entries with the same name.
>
> - The **verifier** finds the first entry named `config.yaml` and checks HMAC over its contents.
> - The **installer** then reopens the archive from a shared folder and unpacks everything, with later entries overwriting earlier ones.
>
> Find every way the verified bytes can differ from the installed bytes, and repair the design.

> [!check]- Answer & Why  
> **Gaps**
>
> 1. **Duplicate name:** append a second `config.yaml`. The first is verified, the last is installed.
> 2. **Uncovered files:** add or replace any other file, such as a startup script. None of them is in the MAC.
> 3. **Uncovered context:** an archive meant for the test environment can be handed to production.
> 4. **Second read:** someone with write access to the shared folder can swap the file between the check and the unpacking.
>
> **Repair**
>
> - Read the archive **once** into memory or a private location.
> - Verify HMAC over `frame(b"deploy-archive-v1", environment, archive_bytes)`, where `environment` comes from the installer's own configuration.
> - Unpack **that same copy**, only after the tag passes.
> - Still reject duplicate entry names and paths that escape the install folder, in case the build process is faulty.
>
> **Why:** this is the webhook bug without HTTP or JSON. Two readers, or two reads, disagreed about which bytes counted.

---

### Retention Anchors

**Core invariant:** *one byte string, one reading.* The bytes you verify are the bytes you interpret, and you act only on values that were covered.

**Decision triggers**

| When you see | Ask |
| --- | --- |
| `loads` followed by `dumps` near a MAC | Why not tag the bytes that arrived? |
| A tag input built from selected fields | Which values that steer behavior are missing? |
| Values joined with `+` before a MAC | Where does one field end? |
| Raw bytes forwarded after parsing | Could the next reader disagree? |
| A header read after verification | Was it in the MAC input? |
| A file checked, then opened again | Can it change in between? |

**Error traps**

- "Same meaning, so same bytes." Spacing, number spelling, character escapes and duplicates all change bytes.
- "The amount is covered, so we are safe." Method, path, account and action can redirect a genuine amount.
- "It arrived over HTTPS." That protects a connection, not the identity of your webhook sender.
- "The key is 256 bits." Key length cannot repair a check applied to the wrong bytes.

**The procedure:** capture raw bytes → list everything that steers behavior → frame it with a label → compare in constant time → parse once, strictly → act only on what was covered.
