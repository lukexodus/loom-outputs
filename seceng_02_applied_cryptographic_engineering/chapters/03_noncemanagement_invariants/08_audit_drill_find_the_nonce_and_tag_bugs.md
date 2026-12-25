## Audit Drill: Find the Nonce and Tag Bugs

### Advance Organizer

**Goal.** Given unfamiliar encryption code, you will do two things: describe the exact sequence of events that breaks it (the **failing execution**), and write the code that fixes it.

**When to use this.** Run this drill on any code that calls AEAD seal or open. An **audit** means reading code to find how it can fail, including failures that normal testing never triggers.

**What you already know**

- **Many Writers, One Key:** writers sharing a key need unique writer identities or random nonces, because independent counters collide.
- **Designs That Reduce Nonce Risk:** XChaCha20-Poly1305 makes random collisions far less likely, and AES-GCM-SIV limits the damage of a repeat.
- **IND-CCA:** the AEAD security promise covers an attacker who submits altered ciphertexts, but it holds only if nonces are unique under each key.

**Notation used in every snippet**

| Call | Meaning |
| --- | --- |
| `seal(key, nonce, plaintext, aad)` | Encrypts and returns ciphertext with its tag attached |
| `aead_open(key, nonce, ct, aad)` | Returns plaintext only if the tag verifies, otherwise raises `TagError` |
| `random_bytes(n)` | `n` bytes from the operating system's secure random generator |

> [!question] Entry Prediction  
> A developer says: "Record IDs are unique, so my nonces are unique."
>
> 
>
```python
def save_note(record_id, text):
    nonce = record_id.to_bytes(12, "big")   # the ID written as 12 bytes
    aad = encode(b"note", record_id)        # canonical, length-prefixed
    db.put(record_id, seal(KEY, nonce, text, aad))
```
>
> A user saves note 41 as `PAY 100`, then edits it to `PAY 900`. An attacker has copies of both stored ciphertexts. What can the attacker learn or do?

> [!check]- Answer & Why  
> Both saves use nonce 41 under the same key, so AES-GCM produces the **same keystream** and the **same tag mask**.
>
> - XOR of the two ciphertexts equals XOR of the two plaintexts. The bytes are zero everywhere except where `1` became `9`: `0x31 XOR 0x39 = 0x08`. The attacker sees exactly which byte changed and how.
> - The two tags share a mask, which exposes information about the authentication subkey and can allow forgeries.
>
> **Why the developer's argument fails:** record IDs are unique per *record*. The nonce must be unique per *seal call*. One record is sealed every time it is saved.
>
> The AAD does not help. It affects the tag, not the keystream.

---

### Conceptual Why + Worked Example

#### The rule being audited

Under one key, no two seal calls with different inputs may use the same nonce. "Different inputs" means a different plaintext **or** different AAD.

Code rarely says `nonce = the_same_value_again`. The repeat comes from where the nonce originates and what happens to that origin over time. Two ideas expose it.

**Nonce-source tracing** means starting at the seal call and following the nonce variable backwards, assignment by assignment, until you reach where its value is actually created.

**Key lifetime versus nonce-state lifetime** is a comparison between two durations:

- **Key lifetime:** the whole period in which anything, anywhere, can seal with this key.
- **Nonce state:** whatever prevents repeats, such as a counter or a stored version number. Its lifetime ends if it is lost, and its guarantee breaks if it is copied or moved backwards.

If the key outlives the nonce state, the key is still in use after the protection is gone.

```mermaid
flowchart TD
    S["Find a seal call"] --> T["Trace the nonce backwards to where it is created"]
    T --> M["Identify what prevents a repeat"]
    M --> Q{"While the key lives, can that protection be lost, copied, rewound or outgrown?"}
    Q -->|Yes| B["Write the failing execution, then fix the source"]
    Q -->|No| G["No reuse from this cause"]
```

#### What each origin tells you to ask

| Traced origin | Question that finds the bug |
| --- | --- |
| Constant | Is it sealed with more than once? |
| Counter in memory | What happens on restart, fork or a second server? |
| Counter in a database | Can it be restored from a backup? Are there two databases? |
| Random bytes | How many random **bits** reach the nonce? How many messages will all writers seal under this key? |
| Data (ID, version, time, hash) | Can two seal calls with different inputs see the same data? |

#### The six-step drill

1. **List** every seal and open call that uses the key.
2. **Trace** each nonce to its origin.
3. **Compare** key lifetime with nonce-state lifetime.
4. **Execute** the failure: name two seal calls that share a key and nonce. For random nonces, count the collision chance.
5. **Gate-check** each open: no path may use plaintext unless the tag verified.
6. **Fix** the source in code, and retire any key that may already have repeated a nonce.

Step 4 matters because it turns a suspicion into evidence. If you cannot describe the events, you do not yet know whether there is a bug.

---

#### Worked Example 1: Forked workers

Three terms first. A **process** is a running program with its own memory. **Fork** is an operating-system request that clones a running process, including every variable. A **worker** is one of those clones handling requests.

```python
import os

KEY = load_key()        # the same stored key, used for months
counter = 0

def seal_record(plaintext, aad):
    global counter
    counter += 1
    nonce = counter.to_bytes(12, "big")
    return nonce, seal(KEY, nonce, plaintext, aad)

def main():
    for i in range(4):
        if os.fork() == 0:        # true only inside the new clone
            serve_requests()      # calls seal_record
            os._exit(0)
```

**Step 1, list.** One seal call, in `seal_record`. Four workers run it.

**Step 2, trace.** `nonce` comes from `counter`, which is a variable in process memory that starts at 0. *Why trace:* `counter += 1` looks safe if you read only that function.

**Step 3, compare.** `KEY` lives for months. `counter` lives only as long as one process, and fork **copies** it.

**Step 4, execute.**

```mermaid
sequenceDiagram
    participant P as Parent
    participant A as Worker A
    participant B as Worker B
    P->>A: fork copies KEY and counter 0
    P->>B: fork copies KEY and counter 0
    A->>A: counter becomes 1, seals alice pays 500
    B->>B: counter becomes 1, seals bob pays 90
    Note over A,B: Same KEY and nonce 1, different plaintexts
```

*Why this is a break:* anyone holding both ciphertexts gets the XOR of the two payments and material for forgery. A restart is a second route to the same failure, because `counter` returns to 0.

**Step 6, fix.** Each worker reserves its own range of numbers from a shared store. **Atomic** means two callers can never receive the same range. **Durable** means the reservation is saved to disk before the call returns.

```python
BLOCK = 1000
next_n = 0
end_n = 0               # an empty range

def seal_record(plaintext, aad):
    global next_n, end_n
    if next_n == end_n:                       # nothing reserved, or used up
        next_n = store.atomic_add("counter:key7", BLOCK)  # returns old value
        end_n = next_n + BLOCK
    nonce = next_n.to_bytes(12, "big")
    next_n += 1
    return nonce, seal(KEY, nonce, plaintext, aad)

def main():
    global next_n, end_n
    for i in range(4):
        if os.fork() == 0:
            next_n = end_n = 0    # discard any range inherited from the parent
            serve_requests()
            os._exit(0)
```

*Why each part is there:*

- The shared store lives as long as the key, so a restart cannot rewind it.
- A crash wastes the rest of a range. Skipped numbers are harmless; repeated numbers are not.
- The reset after fork stops two clones from sharing one reserved range.
- This assumes each worker runs one request at a time. If it runs several at once, a lock must let only one through `seal_record` at a time.

A simpler alternative is `nonce = random_bytes(12)`, provided the total across all workers stays within the per-key budget of $2^{32}$ messages.

---

#### Worked Example 2: The ignored tag error

Some libraries decrypt in two stages: `update` returns plaintext, and `finalize` checks the tag **afterwards**.

```python
def handle_transfer(nonce, ct, tag, aad):
    dec = gcm_decryptor(KEY, nonce, aad)
    body = dec.update(ct)                 # plaintext, not yet verified
    try:
        dec.finalize(tag)                 # raises TagError on mismatch
    except TagError:
        log("tag mismatch")               # then carries on
    apply_transfer(parse(body))
```

**Gate check.** Follow the failure path: `TagError` is raised, caught and logged, and execution continues to `apply_transfer`. The tag is computed but controls nothing.

**Failing execution.**

1. The real plaintext is `amt=100;to=bob`, and the attacker knows this format.
2. The attacker changes one ciphertext byte: `ct[4] ^= 0x08`.
3. Counter-mode decryption turns `1` (`0x31`) into `9` (`0x39`).
4. `finalize` objects, the code logs it, and 900 is transferred.

No nonce was reused and the key is a strong one. Encryption alone did not protect the amount. Only **enforcing** the tag does.

**Fix.**

```python
def handle_transfer(nonce, ct, tag, aad):
    dec = gcm_decryptor(KEY, nonce, aad)
    body = dec.update(ct)
    try:
        dec.finalize(tag)
    except TagError:
        log("authentication failed")      # server log only, no plaintext
        raise RequestRejected()           # same generic error for every failure
    apply_transfer(parse(body))           # reached only after verification
```

Nothing may touch `body` before `finalize` succeeds, including parsing and logging. A one-call `aead_open` is safer because it never hands you unverified bytes. The single generic error carries over the padding oracle lesson: different responses to different failures give an attacker information.

---

### Faded Example

A team had only 4 spare bytes in its record header.

```python
def seal_event(plaintext, aad):
    short = random_bytes(4)
    nonce = short + bytes(8)              # bytes(8) is eight zero bytes
    return short + seal(KEY, nonce, plaintext, aad)
```

All writers together seal 200,000 events per day under one key, replaced yearly.

**Given (steps 1 to 3):** there is one seal call. The nonce traces to 4 random bytes plus constant zeros, so only 32 bits vary. No state prevents repeats; safety depends entirely on the message count staying small compared with the space.

> [!question] Complete steps 4 and 6
>
> 1. Using pairs $= n(n-1)/2$, estimate the collision situation after **one day**.
> 2. State the failing execution.
> 3. Rewrite `seal_event`, and say what to do about data already stored.

> [!check]- Answer & Why  
> **1. The count**
>
> $$
> \frac{200000 \times 199999}{2} \approx 2.0 \times 10^{10}
> $$
>
>
>
> $$
> \frac{2.0 \times 10^{10}}{2^{32}} \approx 4.7
> $$
>
> A result above 1 is not a probability; the small-chance shortcut no longer applies. It means you should expect several colliding pairs, and the chance of at least one is about 99%, on **day one**.
>
> **2. Failing execution:** two events draw the same 4 bytes. Both get the same 12-byte nonce under `KEY`. The stored prefixes show the attacker which two records collided.
>
> **3. Fix**
>
> 
>
```python
def seal_event(plaintext, aad):
    count_toward_budget("key7")     # all writers; rekey well before 2^32
    nonce = random_bytes(12)
    return nonce + seal(KEY, nonce, plaintext, aad)

def open_event(blob, aad):
    nonce, ct = blob[:12], blob[12:]
    return aead_open(KEY, nonce, ct, aad)    # TagError propagates
```
>
> The header format must grow to 12 bytes. A year is about $7.3 \times 10^7$ events, well inside $2^{32}$, giving a collision chance of roughly $3 \times 10^{-14}$.
>
> **Existing data:** create a new key, re-encrypt, and stop accepting the old key. Treat the old contents as possibly read or altered. A code change cannot take back ciphertexts an attacker has already copied.

---

### Boundary Conditions & Failure Modes

| Situation | What changes in the audit |
| --- | --- |
| Nonce arrives as a function parameter | Tracing is unfinished. Follow it into **every** caller. |
| Open reads the nonce from the message | This is normal. Uniqueness is the sealer's duty. |
| A retry resends the stored ciphertext bytes | No new seal call, so no new reuse. |
| A retry seals again with the same nonce | A bug if anything differs, even a timestamp inside the plaintext. |
| Random generator keeps its state in program memory | Fork or snapshot restore may duplicate that state. Use the operating system's generator. |
| Counter database restored from backup | The counter rewinds. Switch to a new key before sealing again. |
| Process ID used as writer identity | Process IDs are reused and can match across machines, so they are not unique writer identities. |
| AES-GCM-SIV in use | A repeat does far less damage, revealing matching inputs. Still keep nonces unique. |

**Limit of the drill:** a snippet cannot show everyone who holds a key. A test server loaded with a copy of the production key is a second writer. If holders are unknown, record that as an open finding, not a pass.

---

### Exit Check (Unassisted Problem & Transfer)

Work without looking back.

> [!question] Unassisted problem  
> Find every bug. For each, give a failing execution and a code fix.
>
> 
>
```python
def update_profile(user_id, new_text):
    row = db.get(user_id)
    version = row.version + 1
    nonce = user_id.to_bytes(8, "big") + version.to_bytes(4, "big")
    aad = encode(b"profile", user_id, version)
    blob = seal(KEY, nonce, new_text, aad)
    audit_service.send(blob)                  # copy leaves this server
    db.write_if_version(user_id, expected=row.version,
                        version=version, blob=blob)   # rejects stale writes

def read_profile(user_id):
    row = db.get(user_id)
    nonce = user_id.to_bytes(8, "big") + row.version.to_bytes(4, "big")
    aad = encode(b"profile", user_id, row.version)
    try:
        return aead_open(KEY, nonce, row.blob, aad)
    except TagError:
        return b""                            # show an empty profile
```

> [!check]- Answer & Why  
> **Bug 1: concurrent updates.** Requests A and B both read version 3. Both compute version 4 and seal different text with the same nonce. Both send their ciphertext to the audit service. The database then rejects one write, but that ciphertext has already left. *Why the version check is too late:* it protects the database row, not the nonce.
>
> **Bug 2: rewind.** The database is restored from version 7 to version 3. The next update seals new text as version 4, while the audit service still holds the old version 4. The key outlived the nonce state.
>
> **Bug 3: fail-open read.** An attacker corrupts `blob`. The function returns an empty profile as if it were genuine, and a later save can overwrite the real data with it.
>
> **Fix**
>
> 
>
```python
def update_profile(user_id, new_text):
    row = db.get(user_id)
    version = row.version + 1
    count_toward_budget("profile-key")
    nonce = random_bytes(12)
    aad = encode(b"profile", user_id, version)
    blob = seal(KEY, nonce, new_text, aad)
    db.write_if_version(user_id, expected=row.version,
                        version=version, nonce=nonce, blob=blob)
    audit_service.send(nonce + blob)      # only after the write succeeds

def read_profile(user_id):
    row = db.get(user_id)
    aad = encode(b"profile", user_id, row.version)
    try:
        return aead_open(KEY, row.nonce, row.blob, aad)
    except TagError:
        log("profile authentication failed")
        raise ProfileUnavailable()
```
>
> This assumes a rejected write raises an error, so the send is skipped. The random nonce is what fixes reuse; moving the send only keeps rejected updates out of the audit service. Version stays for detecting stale writes and binding context. Because nonces may already have repeated, move to a new key and re-encrypt.

> [!question] Transfer: a case you have not seen  
> "My nonce comes from the file's hash. It repeats only when the file is identical, so AES-GCM will just produce identical output."
>
> 
>
```python
def seal_attachment(file_bytes, owner_id):
    nonce = sha256(file_bytes)[:12]
    aad = encode(b"attachment", owner_id)
    return nonce, seal(KEY, nonce, file_bytes, aad)
```
>
> Is the developer right?

> [!check]- Answer & Why  
> **No.** Alice and Bob upload the same file. The nonce and ciphertext match, but the AAD differs, so the **tags differ under the same tag mask**.
>
> XORing the two tags cancels the mask and leaves a relationship involving only the authentication subkey and known data. That can let an attacker recover the subkey and forge messages under this key.
>
> The developer checked only the plaintext. A seal call's inputs include the AAD. The matching ciphertexts also reveal that both users hold the same file.
>
> **Fix:** use `nonce = random_bytes(12)` with a message budget, and replace the exposed key. If accidental repeats are a serious risk in this system, use AES-GCM-SIV with a random nonce. It takes the AAD into account when protecting each message.

---

### Retention Anchors

**Decision triggers**

| When you see | Do this |
| --- | --- |
| Any `seal` | Trace the nonce to its creation |
| `fork`, restart, replicas, restore | Ask whether nonce state is copied or rewound |
| ID, version, time or hash used as nonce | Find two different seal calls with the same value |
| Slicing or zero-padding of random bytes | Count the bits that actually vary |
| `except TagError` | Follow every path out of it |
| `update` before `finalize` | Check that nothing uses the bytes early |

**Invariants**

- Under one key, different seal inputs need different nonces.
- Nonce protection must last as long as the key and cover every holder.
- Unverified plaintext is never used.

**Error traps**

- "The ID is unique." Uniqueness per record is not uniqueness per seal.
- "The AAD differs, so reuse is fine." Different AAD makes a repeat harmful even with identical plaintext.
- "The nonce field is 12 bytes." Field length says nothing about how many bytes vary.
- "The database rejects the second write." The second ciphertext may already exist elsewhere.
- "I fixed the code." Keys that may have repeated a nonce still need replacing.
