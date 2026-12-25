## Binding Context with Associated Data

### Advance Organizer

**Goal.** Make a sealed value open only in the place it was sealed for. You will choose the associated data (AAD), turn it into bytes, and audit code that gets this wrong.

**Refreshers.**

- *Unambiguous framing* (ch00.it05): putting a length before each field stops different lists of fields from producing the same bytes.
- *AEAD* (ch02.it08): `seal` encrypts the plaintext and produces a tag over the ciphertext and AAD, and `open` returns plaintext only if the key, nonce, ciphertext, tag and AAD all match.

**When this applies.** Use it whenever one key seals many values that are stored or sent where someone else could move them: database cells, files, cookies, queue messages.

**Terms used below.**

- A database *table* is a grid. A *row* (or record) describes one thing, such as one user. A *column* (or field) is one kind of value, such as a bank account.
- A *tenant* is one customer organisation that shares your application and database with other customers.

> [!question] Entry Prediction  
> A payroll application stores each employee's bank account like this. `aead_seal` and `aead_open` stand for AES-GCM or ChaCha20-Poly1305.
>
> 
>
```python
def save_account(user_id, account):
    nonce = fresh_nonce()              # public, never repeats
    sealed = aead_seal(KEY, nonce, account.encode(), aad=b"")
    db.update(user_id, nonce=nonce, sealed=sealed)

def load_account(user_id):
    row = db.get(user_id)
    return aead_open(KEY, row.nonce, row.sealed, aad=b"")
```
>
> Mallory can edit the database but does not have `KEY`. She copies `nonce` and `sealed` from her own row into Alice's row. What does `load_account(alice_id)` do on payday?
>
> 1. Raises a tag error
> 2. Returns random-looking bytes
> 3. Returns Mallory's account number

> [!check]- Answer & Why  
> **3.** Nothing that was sealed has changed. The key, nonce, ciphertext, tag and (empty) AAD are exactly the ones used when Mallory's value was saved, so the tag verifies. Alice's salary goes to Mallory.
>
> The reverse copy is also dangerous. If Mallory copies Alice's `nonce` and `sealed` into Mallory's own row and opens her profile page, the application decrypts Alice's account number and shows it to her.

### Conceptual Why + Worked Example

#### Why the tag does not notice the move

This attack is **ciphertext swapping between records**: moving a complete, valid sealed value to a place it was not made for.

A valid tag shows that a key holder sealed *this ciphertext with this AAD under this nonce*. It says nothing about which row the bytes are sitting in.

Recall the ECB snippet (ch01.it05), where independent blocks could be cut and pasted. AEAD detects cutting *inside* a sealed message. The whole sealed message, however, is still a piece that can be pasted elsewhere.

The repair is **context binding**: describe where the value belongs, and pass that description as AAD. AAD is not encrypted and is not part of `seal`'s output. The reader must rebuild it, and any difference makes `open` fail.

#### Step 1: Choose the context

| Bind this | Why: the swap it stops |
| --- | --- |
| Tenant | Company A's value placed in company B's data |
| Record ID | Mallory's value placed in Alice's row |
| Field name | A secret column copied into a column that is displayed to more people |
| Format label such as `aad-v1` | Bytes made under one layout or purpose being read as another |

Choose values that the reader already knows and that stay the same for as long as the sealed value lives.

#### Step 2: Encode it canonically

AAD is a single byte string, so the context must be converted to bytes. Gluing text together fails:

| Tenant | Record | Field | Glued result |
| --- | --- | --- | --- |
| `acme` | `123` | `bank_account` | `acme123bank_account` |
| `acme1` | `23` | `bank_account` | `acme123bank_account` |

If Mallory can register a tenant named `acme1`, she gets a record whose AAD equals a victim's.

**Canonical AAD encoding** means a fixed rule with two properties:

- The same context always gives the same bytes, so honest reads succeed.
- Different contexts always give different bytes, so swaps fail.

```python
def lp(data: bytes) -> bytes:
    # 2-byte length, big-endian (most significant byte first), then the data.
    # to_bytes raises an error above 65535, so this fails closed.
    return len(data).to_bytes(2, "big") + data

def build_aad(tenant_id: str, user_id: int, field: str) -> bytes:
    parts = [
        b"aad-v1",                        # fixes which fields follow, in what order
        tenant_id.encode("utf-8"),        # one fixed text encoding
        str(user_id).encode("ascii"),     # one number form: no leading zeros
        field.encode("utf-8"),
    ]
    return b"".join(lp(p) for p in parts) # every part is framed
```

For tenant `acme`, user `123`, field `bank_account`, the result is 33 bytes (hexadecimal):

```text
00 06  61 61 64 2d 76 31                      "aad-v1"
00 04  61 63 6d 65                            "acme"
00 03  31 32 33                               "123"
00 0c  62 61 6e 6b 5f 61 63 63 6f 75 6e 74    "bank_account"
```

The colliding pair now differs: `acme` starts with `00 04`, while `acme1` starts with `00 05`.

Use IDs issued by your server where possible. Text typed by users can look identical on screen yet have different bytes. Avoid general-purpose formats such as JSON unless key order, spacing and character escaping are all fixed.

#### Step 3: Rebuild the AAD from what you are asking for

```python
def save_account(session, user_id: int, account: str):
    authorize(session, user_id)           # may this caller touch this user?
    aad = build_aad(session.tenant_id, user_id, "bank_account")
    nonce = fresh_nonce()
    sealed = aead_seal(KEY, nonce, account.encode("utf-8"), aad)
    db.update(session.tenant_id, user_id, nonce=nonce, sealed=sealed)

def load_account(session, user_id: int) -> str:
    authorize(session, user_id)
    row = db.get(session.tenant_id, user_id)
    aad = build_aad(session.tenant_id, user_id, "bank_account")
    plain = aead_open(KEY, row.nonce, row.sealed, aad)   # raises on mismatch
    return plain.decode("utf-8")
```

The reasoning behind each source:

- `session.tenant_id` was established by the server at login.
- `user_id` is the record the caller intends to read, and `authorize` checks that intent.
- `"bank_account"` is a constant in the code.
- Only `nonce` and `sealed` come from the stored row.

The AAD states what you asked for. The tag checks whether storage handed you that.

#### Step 4: Replay the attack

```mermaid
flowchart LR
    subgraph DB["Database: attacker can edit"]
        M["Row 456, Mallory<br/>nonce_M, sealed_M"]
        A["Row 123, Alice<br/>now holds nonce_M, sealed_M"]
    end
    M -- "attacker copies" --> A
    R["Server's intent<br/>acme, 123, bank_account"] --> B["build_aad"]
    A --> O["aead_open"]
    B -- "AAD says 123" --> O
    O --> X["Tag was made with 456<br/>Error: release nothing"]
```

| Change made in storage | AAD at `open` | AAD at `seal` | Result |
| --- | --- | --- | --- |
| Mallory's value into Alice's row | acme, 123, bank_account | acme, 456, bank_account | Error |
| Alice's value into Mallory's row | acme, 456, bank_account | acme, 123, bank_account | Error |
| Value from another tenant's user 123 | acme, 123, bank_account | globex, 123, bank_account | Error |
| Alice's *older* bank account restored | acme, 123, bank_account | acme, 123, bank_account | **Opens** |

The last row is a limit of this technique, covered under Boundary Conditions.

### Faded Example

A clinic system seals two columns per patient, `diagnosis` and `note`. Receptionists may read notes but not diagnoses. The `note` code follows the same pattern as this code:

```python
def save_diagnosis(session, patient_id, text):
    aad = (session.clinic_id + str(patient_id)).encode()
    nonce = fresh_nonce()
    db.update(session.clinic_id, patient_id, diag_nonce=nonce,
              diag_sealed=aead_seal(KEY, nonce, text.encode(), aad),
              diag_aad=aad)

def load_diagnosis(session, patient_id):
    row = db.get(session.clinic_id, patient_id)
    return aead_open(KEY, row.diag_nonce, row.diag_sealed, row.diag_aad)
```

> [!question] Complete the repair  
> Fill blanks 1 to 4, then answer 5 and 6.
>
> 
>
```python
def load_diagnosis(session, patient_id: int):
    authorize_diagnosis(session, patient_id)
    row = db.get(session.clinic_id, patient_id)
    aad = b"".join(lp(p) for p in [
        b"aad-v1",
        ________,   # 1: which organisation?
        ________,   # 2: which record?
        ________,   # 3: which field?
    ])
    return aead_open(KEY, row.diag_nonce, row.diag_sealed, ________)  # 4
```
>
> 5. What should happen to the `diag_aad` column?
> 6. In the original code, what can someone with database write access do to show a receptionist a diagnosis?

> [!check]- Answer & Why
>
> 1. `session.clinic_id.encode("utf-8")`, taken from the verified login.
> 2. `str(patient_id).encode("ascii")`, which gives one byte form per integer.
> 3. `b"diagnosis"`, a constant. The note functions use `b"note"`.
> 4. `aad`, the value you just rebuilt.
> 5. Remove it. A stored AAD travels with the ciphertext: copy nonce, sealed value and AAD together and `open` accepts all three.
> 6. Copy `diag_nonce`, `diag_sealed` and `diag_aad` into the three `note` columns. The original AAD names no field, and it is read from storage anyway. After the repair, the note reader expects `note`, the tag was made with `diagnosis`, and `open` fails.
>
> `save_diagnosis` must build the same bytes as the reader, so both should call one shared function. Existing rows must be re-sealed once under the new AAD. That migration cannot tell whether a value had already been swapped before it ran.

### Boundary Conditions & Failure Modes

#### Older valid values still open

> [!question] Predict  
> Alice's sealed `role` field once held `admin`. She is demoted to `viewer`. An attacker saved the old nonce and sealed bytes, and now writes them back. The AAD binds tenant, user and field. What happens?

> [!check]- Answer & Why  
> `open` succeeds and returns `admin`. The old value was sealed for exactly this tenant, user and field. Context binding answers **where** a value belongs, not **whether it is the latest one**.

Restoring an old value is called **rollback**. To detect it, bind a version number *and* get the expected number from somewhere the attacker cannot rewrite:

```python
version = trusted_versions.get(tenant_id, user_id, "role")  # separately protected
aad = b"".join(lp(p) for p in [
    b"aad-v2", tenant_id.encode("utf-8"), str(user_id).encode("ascii"),
    b"role", str(version).encode("ascii"),
])
```

If the version sits in the same row, the attacker restores it along with the old bytes, and `open` succeeds again. When writing, advance the trusted version first and then write the row. A failure between the two steps then causes an error instead of leaving the old value accepted.

#### Other ways it breaks

| Failure | Consequence or remedy |
| --- | --- |
| AAD includes something that changes, such as an email address | Honest reads fail after the change. Bind a permanent ID. |
| The database assigns the record ID only after insertion | Obtain the ID before sealing. Do not seal with a placeholder. |
| A deleted record's ID is given to a new record | The old value opens for the new owner. Never reuse IDs. |
| A record legitimately moves to another tenant | Open under the old context, then seal under the new one with a fresh nonce. |
| On failure, code retries with empty AAD | Unbound values can be swapped in again. Fail closed. |
| The application lets Mallory request Alice's record | It builds Alice's correct AAD and opens it. AAD does not replace authorization. |
| The attacker has the key or controls the application | They can seal or open anything. AAD gives no protection. |

HTTPS does not help with any of these swaps. It protects bytes while they travel through the pipe, while this attacker edits them where they are stored.

### Exit Check (Unassisted Problem & Transfer)

Work both problems before opening the answers.

> [!question] Problem 1: audit and repair  
> A payments service stores one sealed signing secret per merchant webhook endpoint. `merchant_id` and `endpoint_id` are text, and `merchant_id` comes from the verified login. Merchants choose their own `merchant_id` at signup. The requirement says a replaced, leaked secret must never become active again.
>
> 
>
```python
def load_secret(merchant_id, endpoint_id):
    row = db.get(endpoint_id)
    aad = (row.merchant_id + row.endpoint_id).encode()
    try:
        return aead_open(KEY, row.nonce, row.sealed, aad)
    except TagError:
        return aead_open(KEY, row.nonce, row.sealed, b"")  # old rows
```
>
> Find every composition bug, give the harm each allows, and write the corrected reader.

> [!check]- Answer & Why
>
| Bug | Harm |
| --- | --- |
| AAD comes from the row, and the caller's `merchant_id` is never used | Mallory names Alice's `endpoint_id` and receives Alice's secret. The check only shows that the row agrees with itself. |
| Glued fields | Merchant `acme1` with endpoint `23` matches `acme` with endpoint `123`. |
| No field or purpose label | Another column sealed under the same key with the same AAD can be moved here. |
| Empty-AAD fallback | Any unbound old value can be pasted into any endpoint row. |
| No trusted version | The leaked secret can be restored by copying back its old bytes. |
>
> 
>
```python
def load_secret(merchant_id: str, endpoint_id: str) -> bytes:
    row = db.get(merchant_id, endpoint_id)        # lookup limited to this merchant
    version = trusted_versions.get(merchant_id, endpoint_id, "webhook_secret")
    aad = b"".join(lp(p) for p in [
        b"whsec-v1",
        merchant_id.encode("utf-8"),
        endpoint_id.encode("utf-8"),
        b"webhook_secret",
        str(version).encode("ascii"),
    ])
    return aead_open(KEY, row.nonce, row.sealed, aad)  # no fallback
```
>
> The writer must use the same encoding. Re-seal old rows in a one-time migration, then remove every path that accepts empty AAD. Replace any secret whose history you cannot trust.

> [!question] Problem 2: transfer to a new setting  
> A file service splits each large file into chunks, seals each chunk separately with a fresh nonce, and puts them in storage that an attacker can edit. The attacker may reorder chunks, move them between files or tenants, drop the last chunks, or restore an older copy of a file.
>
> Specify the AAD and the reader's checks.

> [!check]- Answer & Why  
> **AAD**, each part length-prefixed: `chunk-v1`, tenant ID, file ID, file version, chunk index, total chunk count. Numbers are decimal text without leading zeros.
>
> **Reader:**
>
> - Take the tenant and file ID from the authorized request, and the expected version from a trusted store.
> - Reject a total below 1. Otherwise a total of 0 would skip every check and produce an "intact" empty file.
> - Use the loop counter as the index, for every index from 0 to total − 1.
> - If any chunk is missing or fails, reject the whole file. Do not treat partial output as complete.
>
> **Why:** the file ID stops moves between files, the index stops reordering, and the total exposes dropped chunks. Even if an attacker lowers a stored total from 5 to 3, chunk 0 was sealed with 5, so opening it with 3 fails. The trusted version stops an older, internally consistent copy from being accepted. None of this stops deletion of the whole file, but the reader reports an error.

### Retention Anchors

**Decision trigger.** Ask: "If someone copied this sealed value somewhere else, would `open` still succeed?" If so, something is missing from the AAD.

**Invariants.**

- A valid tag authenticates what was sealed, not where you found it.
- Bind tenant, record, field and format label.
- Rebuild AAD from the caller's authorized intent and from constants, never from a stored copy of the AAD.
- Frame every part, and use one encoding function for both sealing and opening.
- Freshness needs a version from a source the attacker cannot roll back.

**Error traps.**

- "We use AEAD, so rows cannot be tampered with."
- "The AAD has all the right values," while they are glued together or read from the row being checked.
- "AAD stops replays of old values."
- "A fallback for old rows is harmless."
