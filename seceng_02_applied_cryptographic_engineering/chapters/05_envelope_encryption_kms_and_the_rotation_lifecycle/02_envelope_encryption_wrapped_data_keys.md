## Envelope Encryption: Wrapped Data Keys

### Advance Organizer

**Goal.** Write encrypt and decrypt flows that give every object its own fresh key and store a locked copy of that key next to the ciphertext.

**What you already have:**

- **AEAD (ch02.it08):** `seal` takes a key, nonce, plaintext and associated data, and `open` returns the plaintext only if all of them check out.
- **The master key in the config file (ch05.it01):** one long-lived key that encrypts everything directly is a single, static, high-value secret.

**When this procedure applies:** you store many separate objects (documents, records, uploads, backups), and someone might copy that storage.

**Three new terms:**

| Term | Plain meaning |
| --- | --- |
| **Data encryption key (DEK)** | A random key that encrypts one object's data |
| **Key-encryption key (KEK)** | A key whose only job is to encrypt other keys |
| **Key wrapping** | Encrypting a key with another key; the output is a **wrapped DEK** |

The whole pattern (DEK encrypts data, KEK wraps DEK) is called **envelope encryption**.

> [!question] Entry Prediction  
> A developer replaces the single config-file key with a fresh key per record:
>
> 
>
```python
# BROKEN
def save(db, record_id, plaintext):
    key = os.urandom(32)          # fresh for every record
    nonce = os.urandom(12)
    ct = AESGCM(key).encrypt(nonce, plaintext, record_id)
    db.insert(record_id, key=key, nonce=nonce, ct=ct)
```
>
> A thief copies the entire database.
>
> 1. How many records can they read?
> 2. Suppose the `key` column is instead encrypted under a second key that is **not** in the database. The encrypted copy still sits in the same row. Now how many can they read?

> [!check]- Answer & Why
>
> 1. **All of them.** Each row holds a lock and its key. The keys are 256 bits long, but the thief doesn't need to guess any of them. Key length says nothing about protection if the key is handed over.
> 2. **None, provided the second key stays secret.** The thief now holds encrypted keys. To open one they need the second key, which the copy doesn't contain. What matters is whether a **usable** key sits beside the data, not whether some bytes derived from a key do.

### Conceptual Why + Worked Example

#### Two keys, two jobs

|  | DEK | KEK |
| --- | --- | --- |
| Encrypts | One object's data | DEKs only |
| How many | One per object write | Few |
| Created by | Secure random generator | Secure random generator, or derived from a root with HKDF |
| Stored | Only in wrapped form, with its ciphertext | Never with the data |

Each part earns its place:

- **Fresh DEK per object:** a leaked DEK exposes one object, and each DEK encrypts only once, so its nonce budget starts from zero every time.
- **Separate KEK:** the long-lived key never touches your actual data. This is key separation.
- **Wrapping with AEAD:** a DEK is just 32 bytes of plaintext. Sealing it gives secrecy, and the tag means an altered wrapped DEK is rejected.

#### "Isn't that encrypting twice?"

No. The data is encrypted **once**, under the DEK. The second operation encrypts only the 32-byte DEK.

For a 10,000,000-byte file, envelope encryption processes 10,000,000 + 32 = **10,000,032 bytes**. Encrypting the data twice would process 20,000,000 bytes.

#### The picture

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 332" role="img" font-family="sans-serif" font-size="13" text-anchor="middle">  
<title>Envelope encryption: where each value lives (svg_diagram)</title>  
<rect x="0" y="0" width="720" height="332" fill="`#ffffff`" />  
<text x="360" y="22" font-weight="bold" fill="`#111827`">Where each value lives (svg_diagram)</text>  
<rect x="12" y="40" width="170" height="280" fill="none" stroke="`#b45309`" stroke-dasharray="6 4" />  
<rect x="222" y="40" width="222" height="280" fill="none" stroke="`#4b5563`" stroke-dasharray="6 4" />  
<rect x="506" y="40" width="202" height="280" fill="none" stroke="`#047857`" stroke-width="2" />  
<text x="97" y="62" fill="`#92400e`">Outside the database</text>  
<text x="333" y="62" fill="`#374151`">App memory, one request</text>  
<text x="607" y="62" fill="`#065f46`">Database (thief can copy)</text>  
<rect x="32" y="80" width="130" height="56" fill="`#fef3c7`" stroke="`#b45309`" />  
<text x="97" y="104" fill="`#111827`">KEK</text>  
<text x="97" y="123" fill="`#111827`">32 bytes</text>  
<rect x="268" y="80" width="130" height="56" fill="`#dbeafe`" stroke="`#1d4ed8`" />  
<text x="333" y="104" fill="`#111827`">fresh DEK</text>  
<text x="333" y="123" fill="`#111827`">32 random bytes</text>  
<rect x="268" y="232" width="130" height="56" fill="`#f3f4f6`" stroke="`#4b5563`" />  
<text x="333" y="265" fill="`#111827`">plaintext P</text>  
<rect x="522" y="80" width="170" height="56" fill="`#d1fae5`" stroke="`#047857`" />  
<text x="607" y="104" fill="`#111827`">wrapped_dek (48 B)</text>  
<text x="607" y="123" fill="`#111827`">wrap_nonce (12 B)</text>  
<rect x="522" y="232" width="170" height="56" fill="`#d1fae5`" stroke="`#047857`" />  
<text x="607" y="256" fill="`#111827`">data_ct (len P + 16 B)</text>  
<text x="607" y="275" fill="`#111827`">data_nonce (12 B)</text>  
<line x1="162" y1="108" x2="266" y2="108" stroke="`#374151`" stroke-width="1.5" marker-end="url(#arr42)" />  
<text x="202" y="100" fill="`#111827`">wraps</text>  
<line x1="398" y1="108" x2="520" y2="108" stroke="`#374151`" stroke-width="1.5" marker-end="url(#arr42)" />  
<text x="475" y="100" fill="`#111827`">store</text>  
<line x1="333" y1="136" x2="333" y2="230" stroke="`#374151`" stroke-width="1.5" marker-end="url(#arr42)" />  
<text x="370" y="188" fill="`#111827`">encrypts</text>  
<line x1="398" y1="260" x2="520" y2="260" stroke="`#374151`" stroke-width="1.5" marker-end="url(#arr42)" />  
<text x="475" y="252" fill="`#111827`">store</text>  
</svg>

In symbols, with $P$ the plaintext, $A$ the associated data, $n_d, n_w$ the two nonces and $L$ a fixed purpose label:

$$
C = \text{Seal}(DEK,\ n_d,\ P,\ A) \qquad W = \text{Seal}(KEK,\ n_w,\ DEK,\ L)
$$

Store $(n_w, W, n_d, C)$. Never store $DEK$ or $KEK$ with them.

#### Worked example: encrypt and decrypt

The code is Python using the `cryptography` package. [Unverified] It was not executed while writing this unit.

```python
import os
from cryptography.hazmat.primitives.ciphers.aead import AESGCM

def encode(*fields: bytes) -> bytes:
    # 4-byte length before each field, so field boundaries cannot shift
    return b"".join(len(f).to_bytes(4, "big") + f for f in fields)

WRAP_LABEL = b"records/dek-wrap"     # says what this ciphertext is for

def encrypt_object(kek, tenant, record_id, plaintext):
    # 1. Name the place this data belongs, so it cannot be moved elsewhere
    aad = encode(b"records/object", tenant, record_id)

    # 2. New random DEK on every write, never loaded or reused
    dek = os.urandom(32)

    # 3. Encrypt the data once, under the DEK
    data_nonce = os.urandom(12)
    data_ct = AESGCM(dek).encrypt(data_nonce, plaintext, aad)

    # 4. Wrap the DEK. The KEK is reused across objects, so this
    #    nonce must be fresh each time
    wrap_nonce = os.urandom(12)
    wrapped_dek = AESGCM(kek).encrypt(wrap_nonce, dek, WRAP_LABEL)

    # 5. Return only values that are safe to store: no dek, no kek
    return {"wrap_nonce": wrap_nonce, "wrapped_dek": wrapped_dek,
            "data_nonce": data_nonce, "data_ct": data_ct}

def decrypt_object(kek, tenant, record_id, row):
    # A. Rebuild the context from what the caller is authorised to read,
    #    not from values copied out of the stored row
    aad = encode(b"records/object", tenant, record_id)

    # B. Unwrap: fails on a wrong KEK or an altered wrapped DEK
    dek = AESGCM(kek).decrypt(row["wrap_nonce"], row["wrapped_dek"], WRAP_LABEL)

    # C. Open: fails on altered data or data moved from another record
    return AESGCM(dek).decrypt(row["data_nonce"], row["data_ct"], aad)
```

Both `decrypt` calls raise `InvalidTag` on failure. Let it stop the request, and show the outside caller one generic error. Returning partial or unchecked output would break fail-closed control flow.

**Storage cost per object:** 12 + 48 bytes for the wrapped DEK, plus 12 + 16 bytes of data nonce and tag, for **88 bytes** of overhead.

#### Connecting to your key hierarchy (ch04.it06)

The KEK can itself be a branch of an HKDF tree, for example one per tenant, with `info = encode(b"records/kek", tenant)`. The DEK below it is different in kind:

|  | HKDF-derived subkey | Wrapped DEK |
| --- | --- | --- |
| Comes from | Parent key + `info` | Random generator |
| Recovered by | Recomputing it | Unwrapping the stored copy |
| Stored per object | Nothing beyond the inputs to `info` | 60 bytes |
| If the parent leaks | Attacker can derive it | Attacker can unwrap it from a stolen row |

### Faded Example

> [!question] Fill blanks ① to ⑦  
> A payroll system stores one payslip PDF per employee per month.
>
> 
>
```python
def seal_payslip(kek, employee_id, month, pdf):
    aad = encode(b"payroll/slip", employee_id, month)
    dek = ①
    data_nonce = os.urandom(12)
    data_ct = AESGCM(②).encrypt(data_nonce, pdf, aad)
    wrap_nonce = os.urandom(12)
    wrapped_dek = AESGCM(③).encrypt(wrap_nonce, ④, b"payroll/dek-wrap")
    return ⑤

def open_payslip(kek, employee_id, month, row):
    aad = ⑥
    dek = ⑦
    return AESGCM(dek).decrypt(row["data_nonce"], row["data_ct"], aad)
```
>
> Then: HR corrects a payslip. Which values from the old row may the new write reuse?

> [!check]- Answer & Why
>
> 1. `os.urandom(32)`: a fresh random key, so one leak exposes one payslip version.
> 2. `dek`: data goes under the DEK. Using `kek` here would bring back the single-master-key design.
> 3. `kek`: the only thing the KEK ever encrypts is a key.
> 4. `dek`: what gets wrapped is the key, not the PDF or `data_ct`. Wrapping `data_ct` would be the double encryption you don't want.
> 5. `{"wrap_nonce": wrap_nonce, "wrapped_dek": wrapped_dek, "data_nonce": data_nonce, "data_ct": data_ct}`: all four are needed to decrypt, and none is a usable secret without the KEK.
> 6. `encode(b"payroll/slip", employee_id, month)`: it must match byte for byte, or `open` fails.
> 7. `AESGCM(kek).decrypt(row["wrap_nonce"], row["wrapped_dek"], b"payroll/dek-wrap")`: the label must match the one used to wrap.
>
> **Correction write:** reuse **nothing**. Call `seal_payslip` again, which makes a new DEK and new nonces. There is then no question of whether an old (key, nonce) pair might repeat.

### Boundary Conditions & Failure Modes

| Situation | What happens | Rule |
| --- | --- | --- |
| KEK sits in the same database or backup as the rows | Thief unwraps every DEK | Keep the KEK out of anything that travels with the data |
| One DEK generated at startup and shared | Back to a static key with a large blast radius | Generate the DEK inside the encrypt function |
| Plaintext DEK logged, saved to a column or written to a temp file | That object is exposed | The DEK stays in memory for the operation only |
| DEK wrapped with an unauthenticated mode | Alterations to the wrapped key go undetected at the unwrap step | Wrap with AEAD |
| Very many wraps under one KEK | Random-nonce collision risk grows | Track the per-key budget |

**The nonce budget moves; it doesn't vanish.** Each DEK encrypts once, but the KEK performs one wrap per object write. For AES-GCM with random 96-bit nonces, NIST SP 800-38D caps a key at $2^{32}$ encryptions, about 4.29 billion. Per-tenant KEKs split that count. An extended-nonce AEAD (XChaCha20-Poly1305) for wrapping gives far more room.

**What envelope encryption does not protect against:**

- **A compromised application.** Code running as your app can use the KEK, so it can unwrap whatever it can read. The protection is against someone who gets the storage **without** the KEK.
- **A stolen KEK plus stolen rows.** Every DEK wrapped under that KEK can be recovered.
- **Rollback.** Someone with write access can put back an **older complete row for the same record**. It was genuine once and its context still matches, so it verifies. Detecting this needs a separate freshness check.

This unit passes `kek` in as a value. Deciding who gets to hold it is the next problem.

### Exit Check (Unassisted Problem & Transfer)

Answer both without scrolling up.

> [!question] Unassisted problem: audit and rewrite  
> A mail archive stores messages for many mailboxes. Find every flaw, state what an attacker gains from each, then write correct `archive` and `read` flows.
>
> 
>
```python
DEK = os.urandom(32)                     # at program start

def archive(db, mail_id, body):
    nonce = bytes(12)                    # "fine, we use envelope encryption"
    ct = AESGCM(DEK).encrypt(nonce, body, None)
    kek = db.get_setting("kek")
    w_nonce = os.urandom(12)
    wrapped = AESGCM(kek).encrypt(w_nonce, DEK, b"mail/dek-wrap")
    db.insert(mail_id, nonce=nonce, ct=ct, w_nonce=w_nonce, wrapped=wrapped)
```

> [!check]- Answer & Why  
> **Flaws:**
>
> 1. **One DEK for every message** in a process run. One leaked DEK exposes all of them.
> 2. **All-zero nonce under that shared DEK.** This is (key, nonce) reuse: XORing two ciphertext bodies gives the XOR of the plaintexts, and tag forgery becomes possible. Wrapping the DEK does nothing to repair this.
> 3. **KEK stored in the database.** A database thief unwraps every DEK.
> 4. **No associated data.** An attacker with write access can move `ct`, `nonce`, `wrapped` and `w_nonce` into another mail's row, even in another mailbox, and it decrypts cleanly. Authentic does not mean "in the right place".
>
> **Rewrite** (`kek` is supplied from outside the database):
>
> 
>
```python
def archive(db, kek, mailbox_id, mail_id, body):
    aad = encode(b"mail/body", mailbox_id, mail_id)
    dek = os.urandom(32)
    nonce = os.urandom(12)
    ct = AESGCM(dek).encrypt(nonce, body, aad)
    w_nonce = os.urandom(12)
    wrapped = AESGCM(kek).encrypt(w_nonce, dek, b"mail/dek-wrap")
    db.insert(mail_id, nonce=nonce, ct=ct, w_nonce=w_nonce, wrapped=wrapped)

def read(db, kek, mailbox_id, mail_id):
    row = db.get(mail_id)
    aad = encode(b"mail/body", mailbox_id, mail_id)
    dek = AESGCM(kek).decrypt(row["w_nonce"], row["wrapped"], b"mail/dek-wrap")
    return AESGCM(dek).decrypt(row["nonce"], row["ct"], aad)
```
>
> `mailbox_id` must come from the authorised request. `encode` keeps the two identifiers from running together.

> [!question] Transfer: one file, two readers  
> A 200 MB case scan must be readable by Legal and by Audit. Each department has its own KEK, and neither may receive the other's. You may not store two copies of the 200 MB ciphertext. What do you generate, encrypt and store?

> [!check]- Answer & Why  
> Generate **one DEK**. Encrypt the scan **once**, with associated data naming the case file (not a department, since both share this ciphertext). Then wrap that same DEK **twice**:
>
> - `wrapped_for_legal = Seal(KEK_legal, nonce_1, DEK, label)`
> - `wrapped_for_audit = Seal(KEK_audit, nonce_2, DEK, label)`
>
> Store one `data_nonce` and `data_ct`, plus two (wrap nonce, wrapped DEK) pairs. The second reader costs 60 bytes instead of another 200 MB.
>
> **Why it works:** access to the data is access to the DEK, and each department has its own way to recover it. **The trade-off:** a leak of either KEK, together with the stored values, exposes this scan.

### Retention Anchors

**Decision triggers**

- Many objects stored at rest, with one key doing all the work → give each object a DEK and put a KEK above it.
- Several readers for one large object → one ciphertext, several wrapped DEKs.

**Invariants**

- A new DEK is created on every encrypt.
- The DEK encrypts data. The KEK encrypts only DEKs.
- Only the wrapped DEK is stored.
- The KEK never travels with the data.
- Data is bound to its context through associated data.
- Every wrap uses a fresh nonce under the KEK.

**Error traps**

- "A wrapped key beside the data is a leaked key." It isn't: without the KEK it is ciphertext.
- "Envelope means encrypting twice." The data is encrypted once; the small key is what gets the second operation.
- "It's 256-bit, so it's safe." Not if the thief's copy includes a usable key.
- "Envelope encryption fixes nonce handling." A shared DEK with a fixed nonce is still catastrophic.
