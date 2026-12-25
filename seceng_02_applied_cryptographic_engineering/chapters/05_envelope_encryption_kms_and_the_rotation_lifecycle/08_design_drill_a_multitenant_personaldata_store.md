## Design Drill: A Multi-Tenant Personal-Data Store

### Advance Organizer

**Where this sits.** Chapter 5 of 9, unit 48 of 72. You have the separate parts: authenticated encryption, context binding, nonce budgets, key hierarchies, envelope encryption, and rotation. This drill assembles them into one written design.

**Prerequisite refreshers**

- **ch04.it06, Designing a Key Hierarchy:** keys form a tree in which each key derives or wraps the keys below it, so compromise spreads downward only.
- **ch05.it07, Compromise Response and Crypto-Shredding:** you cut off access, work out what was exposed, and re-protect it. Crypto-shredding makes data unreadable by destroying every copy of a key needed to open it.

**Terms used here.** A **multi-tenant** system serves many customer organizations (**tenants**) from shared software. A **data store** is wherever data is kept, such as a database. A **data subject** is the person the data describes.

**The problem.** A payroll service holds bank accounts for employees of many companies. The team's design document says, "All personal data is encrypted with AES-256-GCM." Here is the code.

```python
KEY = bytes.fromhex(os.environ["PII_KEY"])   # one 32-byte key for everything
nonce_counter = 0                            # lives only in memory

def save_field(db, tenant_id, employee_id, field, value):
    global nonce_counter
    nonce_counter += 1
    nonce = nonce_counter.to_bytes(12, "big")
    sealed = AESGCM(KEY).encrypt(nonce, value.encode(), None)   # None = no AAD
    db.write(tenant_id, employee_id, field, nonce + sealed)
```

> [!question] Entry Prediction  
> A database administrator who does **not** know `PII_KEY` copies the stored bytes of her own `bank_account` field over a coworker's `bank_account` field. Later the server restarts and saves one new field.
>
> 1. When payroll reads the coworker's field, does it get an error or a value?
> 2. What repeats after the restart?
> 3. Would a longer key change either answer?

> [!check]- Answer & Why
>
> 1. **A value: the administrator's account number.** The nonce travels with the ciphertext, the key is the same, and no AAD says whose record this is. The tag checks out, so the coworker's pay goes to her.
> 2. **Nonce 1.** The counter returns to zero, so the same (key, nonce) pair is used again. That reuses the keystream, leaks the XOR of the two plaintexts, and weakens forgery protection.
> 3. **No.** Neither failure involves guessing the key.

---

### Concrete-to-Abstract Model

#### Step 1: Name the attacker before the algorithm (ch01.it01)

| Attacker | What they can do | What answers them |
| --- | --- | --- |
| **Network attacker** | Read or alter traffic | HTTPS |
| **Copy thief** | Read a stolen database or backup | Encryption with keys kept elsewhere |
| **Database writer** (rogue admin or exploited bug) | Edit and move stored bytes | AEAD with context binding |
| **Intruder on the application server** | Do whatever the application is allowed to do | Narrow permissions, logs, alerts. These limit damage but cannot fully prevent it |

HTTPS answers only the first row. Its protection ends where the connection ends. It does not follow data into the database, and it cannot tell your application whether a stored value is the one the application wrote.

#### Step 2: Turn requirements into key boundaries

**New concept: requirement-to-key-hierarchy mapping.** Everything under one key is exposed together, becomes unreadable together when that key is destroyed, and shares one nonce budget. So read each requirement and ask what must be grouped or separated.

| Requirement sounds like | Question to ask | Design consequence |
| --- | --- | --- |
| "A stolen copy reveals nothing" | Where does the top key live? | A non-exportable KEK in a KMS |
| "One customer's incident stays with that customer" | What may be exposed together? | A separate KEK per tenant |
| "Erase this person, file, or account" | What must be destroyed alone? | Its own **random, wrapped** DEK |
| "This data is rewritten constantly" | How many encryptions share a key? | Narrower DEKs |
| "Two uses need different keys but share a lifetime" | Is separate destruction ever needed? | Derive both with HKDF |

The key distinction is **derive versus wrap**. An HKDF-derived key can be recomputed for as long as its parent and `info` exist, so you cannot destroy it alone. A random DEK exists only where you stored it (plus temporary caches), so removing every copy destroys it.

#### Step 3: See the hierarchy

```mermaid
flowchart TD
    subgraph KMS["KMS: KEK bytes never leave"]
        KA["KEK for tenant A"]
        KB["KEK for tenant B"]
    end
    KA -->|wraps| D1["DEK: tenant A, employee 17"]
    KA -->|wraps| D2["DEK: tenant A, employee 18"]
    KB -->|wraps| D3["DEK: tenant B, employee 17"]
    D1 -->|seals| F1["Bank account, national ID, address"]
    D2 -->|seals| F2["Fields of A/18"]
    D3 -->|seals| F3["Fields of B/17"]
```

Both tenants have an "employee 17". An identifier that is unique only inside a tenant must always be paired with the tenant in any context string.

#### Step 4: Write down each key's whole life

**New concept: written lifecycle specification.** This is a document that answers, for **every** key:

1. What is its one purpose?
2. Who creates it, and where does it live?
3. Who may use it, and how is that use logged?
4. What triggers rotation?
5. How does old data move to the new key, and how do you verify it?
6. What happens if it leaks?
7. When and how is it destroyed, and what else dies with it?

A blank answer means the design is unfinished.

```mermaid
flowchart LR
    P["pre-active"] -->|activate| A["active: seal and open"]
    A -->|rotate| O["decrypt-only: open"]
    A -->|exposure found| C["compromised: migration only"]
    O -->|exposure found| C
    O -->|nothing retained needs it| X["destroyed"]
    A -->|deliberate erasure| X
    O -->|deliberate erasure| X
    C -->|data re-protected| X
```

#### The invariant

> **Every ciphertext names its format and key. Every read rebuilds its context from trusted information. Every key has a stated purpose, user, trigger, and end.**

AEAD's security promise (ciphertext integrity, and secrecy even against chosen-ciphertext attacks) assumes a secret key and unique nonces. It says nothing about where the key lives, who may call it, or how it dies. Your design has to supply those.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: the payroll store

**Requirements**

- **R1:** A stolen database or backup reveals no bank account, national ID, or address.
- **R2:** A value altered, or moved to another record or field, is rejected.
- **R3:** Leaked key material from one employer exposes no other employer.
- **R4:** A departing employer's data is unreadable within 45 days, including in backups. Backups are **immutable** (cannot be edited) and kept for 1 year.
- **R5:** Keys rotate without downtime.
- **R6:** Investigators can tell which identity obtained which key.

*Stated assumption:* nobody needs to search by these encrypted values.

#### A. Map requirements to keys

| Choice | Why |
| --- | --- |
| One KEK per employer, non-exportable, in the KMS | R1: the database never holds it. R3: separation by tenant. R4: destroying one KEK reaches backups without editing them |
| One random DEK per employee | A leaked DEK exposes one person, and each key encrypts very little |
| Wrapped DEKs stored in a key table in the same database | Simple, and every backup restores with the keys it needs |

#### B. Define the envelope format

Each encrypted field is a versioned, self-describing byte string.

| Part | Size in bytes | Purpose |
| --- | --- | --- |
| Format version | 1 | Tells the reader how to parse |
| Algorithm code | 1 | Checked against an allow-list |
| DEK identifier | 16 | Says which key record to load |
| Nonce | 12 | Fresh random value for each encryption |
| Ciphertext | same as plaintext | The hidden value |
| Tag | 16 | Detects alteration |

The key table holds, for each DEK: identifier, tenant, employee, KEK version, wrapped DEK, and state.

#### C. Bind context in two places (ch02.it09)

`encode` below means the canonical, length-prefixed encoding, so that field boundaries cannot be confused.

- **Data AAD:** `encode("payroll.field.v1", version, algorithm, tenant_id, employee_id, field, dek_id)`
- **Wrap context:** `encode("payroll.dek.v1", tenant_id, employee_id, dek_id)`

`tenant_id` comes from the logged-in **session** (the server's record of who is signed in). `employee_id` and `field` come from what the code **intended to read**. If the reader copies them from the row it just fetched, an attacker can move the context along with the ciphertext.

Use internal identifiers only. Context strings can appear in logs, so never put a national ID or a name in them.

#### D. Audit the write and read paths

```python
def write_field(session, employee_id, field, value):
    tenant_id = session.tenant_id
    dek_id, dek = active_dek(tenant_id, employee_id)   # asks the KMS for a data key if none
    nonce = secure_random(12)                          # no counter to lose on restart
    aad = encode("payroll.field.v1", VERSION, ALG, tenant_id, employee_id, field, dek_id)
    sealed = aead_seal(dek, nonce, utf8(value), aad)
    db.write_field(tenant_id, employee_id, field,
                   envelope(VERSION, ALG, dek_id, nonce, sealed))

def read_field(session, employee_id, field):
    tenant_id = session.tenant_id
    env = parse_envelope(db.read_field(tenant_id, employee_id, field))  # rejects bad lengths
    if (env.version, env.alg) not in ALLOWED: fail()
    record = db.read_key(tenant_id, employee_id, env.dek_id)
    if record.state not in {"active", "decrypt-only"}: fail()
    dek = cache.get_or_unwrap(
        cache_key=(tenant_id, employee_id, env.dek_id),
        kek=kek_for(tenant_id),                        # chosen by session, not by the data
        wrapped=record.wrapped,
        context=encode("payroll.dek.v1", tenant_id, employee_id, env.dek_id))
    aad = encode("payroll.field.v1", env.version, env.alg,
                 tenant_id, employee_id, field, env.dek_id)
    return aead_open(dek, env.nonce, env.sealed, aad)  # any failure: fail closed
```

The caller sees one generic failure. The detailed reason goes to a protected log, which avoids giving an attacker distinct errors to probe.

The **cache** is bounded in size and keeps a plaintext DEK for at most 5 minutes. This reduces KMS calls, but a disabled key may remain usable for up to those 5 minutes.

#### E. Check the nonce budget (ch03.it05)

A generous estimate is 2,000 encryptions over one DEK's life. The number of pairs is $2000 \times 1999 / 2 = 1{,}999{,}000$. The collision chance is therefore about $1{,}999{,}000 / 2^{96}$, or roughly $2.5 \times 10^{-23}$. This is far inside the usual limit for random 96-bit GCM nonces, which is $2^{32}$ encryptions per key.

#### F. Set the access policy

| Identity | Allowed | Not allowed |
| --- | --- | --- |
| Application service | Generate and unwrap data keys; read and write the database | Disable or destroy KEKs; change policy |
| Rotation job | Re-wrap DEKs inside the KMS; update the key table | See plaintext DEKs or fields |
| Key administrator | Create, disable, schedule destruction | Unwrap |
| Database admin and backup job | Manage stored bytes | Any KMS key use |

The KMS logs every call with identity, KEK, and wrap context, in a log the application cannot edit. Alert on unusual unwrap volume. Require two people for policy changes and destruction, because someone who can edit the policy could grant themselves access.

#### G. Write the lifecycle specification

| Question | Tenant KEK | Employee DEK |
| --- | --- | --- |
| Purpose | Wrap that tenant's payroll DEKs | Seal one employee's personal fields |
| Rotation trigger | Yearly, or suspected exposure | Exposure, algorithm change, or nearing its budget |
| Procedure | New version becomes active, old becomes decrypt-only, re-wrap all DEKs | **Read-old, write-new**: new DEK for writes, backfill (rewrite) old fields |
| Verification | No live key record names the old version; test reads succeed | No live field names the old DEK |
| Compromise | Cut off the attacker, find what was unwrapped, re-encrypt that data | Mark compromised, re-encrypt that employee's fields |
| Destruction | Old version: only after the last backup needing it expires (1 year after re-wrap finishes) | After verified backfill; backups carry their own wrapped copy |

**Employer departure:** disable the KEK (reversible, stops new unwraps), let caches expire, delete live rows, then schedule destruction of all KEK versions. Many KMS products impose a waiting period. With a 30-day wait, the 45-day requirement is met.

#### H. State what the design does not stop

- An intruder controlling the application server can request whatever that service may unwrap, **across tenants**. Per-tenant KEKs alone do not stop this.
- A database writer can restore an **older genuine value** of the same field. Its context still matches.
- Ciphertext length, identifiers, and field names remain visible.
- Encryption is not permission checking. The application must still decide who may view which employee.

#### Faded step: your turn

> [!question] A new requirement breaks part of the design  
> **R7:** When one employee requests erasure, their fields must be unreadable within **30 days**, even though data backups are immutable and kept for **1 year**.
>
> Complete the repair:
>
> 1. Deleting the DEK record from the live key table is not enough because ______.
> 2. Destroying the tenant KEK is the wrong fix because ______.
> 3. The wrapped DEKs should instead live in ______, with backups kept for ______.
> 4. After restoring that location from a backup, you must ______.

> [!check]- Answer & Why
>
> 1. **The year-old data backups still contain the wrapped DEK, and the KEK can still unwrap it.** Anyone able to restore and unwrap can read the fields.
> 2. **It would erase every employee of that employer.** The destruction boundary is too wide.
> 3. **A separate key store, excluded from the 1-year backups, with backups kept for, say, 14 days.** Delete all of the employee's DEK records. Within 14 days the backup copies expire, and caches expire within minutes, so you are inside 30 days.
> 4. **Re-apply erasures.** Keep a separate list of erased internal identifiers, or a restore can bring deleted keys back.
>
> **Consequences to write into the specification:**
>
> - Losing the key store loses the data, so it needs live replicas (synchronized copies).
> - Damage discovered after 14 days cannot be repaired from key-store backups. You trade recovery time for erasability.
> - A retired DEK must now stay in the live key store, decrypt-only, while any data backup needs it (up to 1 year), unless erased or otherwise handled as compromised.

#### Misconception repair

| Claim | Why it fails | What to require instead |
| --- | --- | --- |
| "We use AES-256-GCM, so the design is done." | The opening code did, and still allowed swapping and nonce reuse | Keys, format, context, policy, lifecycle |
| "A longer key means a safer system." | Reading a key from server settings takes one access, not $2^{256}$ guesses | Protected key location and limited use |
| "Encrypted data cannot be tampered with." | Encryption without authentication is malleable (see below) | AEAD with context binding |
| "We use HTTPS, so data is authentic end to end." | HTTPS protects a connection, not what is later stored or moved | Protection applied to the data itself |

**Concrete tampering case.** Suppose an account number is stored with CBC and no MAC, and its first character is `1` (byte `0x31`). An attacker wants `9` (`0x39`). Since `0x31 XOR 0x39 = 0x08`, XORing the first IV byte with `0x08` changes that character on decryption. No key is needed.

---

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> Why can destroying a tenant's KEK make data in immutable backups unreadable, while "deleting" one employee's HKDF-derived key achieves nothing if the tenant root key survives?

> [!check]- Answer & Why  
> Backups hold ciphertext and **wrapped** DEKs. Each wrapped DEK can be opened only by the KEK, whose bytes stay in the KMS. Once every relevant KEK version is destroyed, the backup copies cannot be opened, and nothing in the backup needs editing. This assumes no plaintext DEKs or plaintext data were saved elsewhere.
>
> A derived key is a repeatable function of the root and `info`. Deleting one copy changes neither input, so it can be derived again.

> [!question] Design an unfamiliar store  
> A recruiting service serves many companies. For each job application it stores résumé files (up to 5 MB) and interviewer notes.
>
> - A stolen file store and database must reveal no content.
> - Content moved between companies, applications, or files must be rejected.
> - A candidate's erasure request to one company must take effect within 30 days. Files sit in an immutable store for 2 years.
> - A departing company's content must be unreadable within 45 days.
> - Notes autosave every 5 seconds while being edited.
> - A nightly job counts applications per company.
>
> On paper, specify: **keys, envelope format, AAD, access policy, rotation, compromise response, and deletion.** Then name what your design does not protect.

> [!check]- Answer & Why  
> **Keys.** One non-exportable KEK per company (tenant separation and departure). One random DEK per application (the erasure unit). Do not share a DEK across companies for the same candidate, since one company's erasure would affect another. Keep wrapped DEKs in a separate key store with 14-day backups.
>
> **Envelope.** Version, algorithm code, DEK identifier, nonce, ciphertext, tag, with AEAD for both files and notes. A 5 MB file fits comfortably in one GCM message.
>
> **AAD.** `encode("recruit.object.v1", version, algorithm, company_id, application_id, object_id, object_kind, dek_id)`, rebuilt from the session and the requested object. `object_id` stops two files within one application from being swapped. The wrap context carries a purpose label, company, application, and DEK identifier.
>
> **Access.** The application may generate and unwrap. The counting job gets **no** KMS permission, because counting needs no content. Database and storage administrators get none. Key administrators cannot unwrap. Log every key call and alert on unusual volume.
>
> **Nonce budget.** Eight hours of nonstop autosave is $28{,}800 / 5 = 5{,}760$ encryptions per note per day. A full year of that is about 2.1 million, far below $2^{32}$. Use random nonces, and recheck if many notes share one application's DEK.
>
> **Rotation.** Rotate KEKs yearly and re-wrap. Disable the old version after verification and once key-store backups naming it have expired, then destroy it. Change DEKs on exposure or algorithm change. Keep a retired DEK decrypt-only while any retained file needs it.
>
> **Compromise.** Cut off the stolen identity first, then use logs to scope the unwraps. Assume exposed DEKs are copied, and re-encrypt affected content under new ones. Old immutable files remain readable to anyone holding the leaked DEK and a copy of them. Destroying your copy of the key cannot recall theirs.
>
> **Deletion.** Erasure: delete every DEK for that company's application, let the 14-day backups and caches expire, and record the identifier for re-application after restores. Departure: disable the company KEK, then destroy all versions (a 30-day wait fits within 45).
>
> **Not protected.** Restoring an older version of the same note; an intruder using the application's permissions; file sizes and identifiers. Shredding also misses plaintext copies such as search indexes, exports, previews, and logs, so each needs its own deletion rule. File names should not contain candidate names.
>
> **Self-grade.** The design is incomplete if it shares one DEK across the whole company, leaves wrapped DEKs in long-lived backups, lets the reader take context from the stored record, or has no verification step for rotation.

---

### Retention Anchors

**Core parts**

- **KEK in a KMS:** wraps DEKs and never leaves.
- **Random DEK:** seals data, and its scope sets exposure, erasure, and nonce budget.
- **AEAD plus AAD:** detects alteration and wrong placement.
- **Envelope header:** names the format, algorithm, and key.
- **Lifecycle specification:** purpose, users, logs, triggers, migration, compromise, destruction.

**Causal chains**

- Requirement → what is exposed or destroyed together → key boundary.
- Shared DEK → larger blast radius and shared nonce budget.
- Derived key + surviving parent → key can be recreated.
- Wrapped DEK in an old backup + living KEK → data is still recoverable.
- Context copied from the stored record → the attacker controls the check.

**Boundary conditions**

- KEK re-wrap does not change a DEK, so it does not repair a leaked DEK.
- Destroy an old key only when no retained data still needs it, unless unreadability is the goal.
- Crypto-shredding reaches ciphertext, not plaintext copies.
- Context binding does not by itself stop an older value of the same field from being restored.
- A compromised application can use its own permissions. Plan to limit and detect that.
