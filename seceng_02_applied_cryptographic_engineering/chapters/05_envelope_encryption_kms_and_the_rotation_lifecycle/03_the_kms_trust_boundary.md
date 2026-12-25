## The KMS Trust Boundary

### Advance Organizer

In envelope encryption, each record is sealed with a random **data encryption key (DEK)**, and that DEK is wrapped (encrypted) under a **key-encryption key (KEK)** and stored beside the ciphertext.

That leaves one question: **where does the KEK live, and who can make it unwrap things?** You have already seen the broken answer:

```python
# BROKEN: the master key sits next to the program that uses it
KEK = base64_decode(config_file["MASTER_KEY"])
```

Anyone who copies this file and the database can unwrap every DEK, on their own computer, for as long as they keep the copies. Nothing records that it happened.

The fix is to move the KEK somewhere the application cannot copy it from. Four terms first:

| Term | Plain meaning |
| --- | --- |
| **KMS** (key management service) | A separate service that holds keys and performs operations with them when asked |
| **HSM** (hardware security module) | A device built to keep keys from being extracted. A KMS may keep its keys inside one |
| **Credential** | A secret or token a program presents to show *which program is asking* |
| **Trust boundary** | A line between parts of a system, where breaking into one side does not automatically give control of the other |

Your app talks to the KMS the way programs talk to each other generally: it sends a request over HTTPS, which you can still treat as an encrypted pipe.

> [!question] Entry Prediction  
> The KEK now lives in a KMS, and no request can return it. An attacker takes full control of the running app server and can do anything the app can do. Which is true?
>
> 1. They can copy the KEK.
> 2. They cannot copy the KEK, but they can decrypt records.
> 3. They can do neither.
>
> Commit to one, and write a sentence saying why.

> [!check]- Answer & Why  
> **Option 2.** The KEK stays inside the KMS. But the app is *supposed* to be able to decrypt records, and the attacker can now do whatever the app does, including asking the KMS to unwrap DEKs. The rest of this unit works out how far that reaches.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the clerk behind the window

A clinic keeps patient files in locked boxes. Each box has its own small key (the DEK). Each small key is sealed in an envelope that only a clerk can open, using a master key (the KEK) that never leaves the clerk's room.

To read a file, you pass the envelope through a window. The clerk checks your badge, consults a list of who may ask for what, writes the request in a logbook, and hands back the small key.

A thief who steals your badge never touches the master key. The thief can still stand at the window and ask.

#### Representational: what lives where

```mermaid
flowchart LR
  subgraph APP["App server"]
    CRED["KMS credential"]
    MEM["Memory: plaintext DEKs and records"]
  end
  subgraph DB["Database"]
    ROWS["ciphertext, nonce, wrapped DEK"]
  end
  subgraph KMS["KMS: separate trust boundary"]
    POL["Access policy"]
    KEK["KEK, non-exportable"]
    LOG["Audit log"]
  end
  CRED -->|"request over HTTPS"| POL
  POL -->|"if allowed"| KEK
  POL -->|"records the call"| LOG
  KEK -->|"returns plaintext DEK"| MEM
  MEM <-->|"reads and writes rows"| ROWS
```

**Idea 1: a non-exportable KEK.** *Non-exportable* means the KMS offers no operation that returns the KEK's bytes. Wrapping and unwrapping happen inside the KMS (or its HSM).

**Idea 2: two requests.**

- **Generate data key:** the KMS makes a random DEK and returns it twice, once in plaintext and once wrapped. The app encrypts with the plaintext copy, stores the wrapped copy, and discards the plaintext one.
- **Unwrap** (many services call it *Decrypt*): the app sends a wrapped DEK and receives the plaintext DEK.

Your records never travel to the KMS. Only keys do. Note that the **plaintext DEK does enter the app's memory**.

**Idea 3: access policy and audit log.** The **policy** is the KMS's rule list: which caller may perform which operation on which key. The **audit log** is the KMS's record of calls: who asked, for what operation, on which KEK, when, and whether it was allowed.

#### Worked example: save and load

```python
def save_record(record_id, data):
    dek, wrapped_dek = kms.generate_data_key()            # KMS call
    nonce = random_bytes(12)                              # secure generator
    aad = encode_fields("patient_record", record_id)      # length-prefixed
    ciphertext = aead_seal(dek, nonce, data, aad)
    db.insert(record_id, wrapped_dek, nonce, ciphertext)  # no plaintext DEK

def load_record(record_id):
    row = db.get(record_id)
    dek = kms.unwrap(row.wrapped_dek)                     # KMS call
    aad = encode_fields("patient_record", record_id)
    return aead_open(dek, row.nonce, row.ciphertext, aad) # raises on tampering
```

Why each step is there:

1. **A fresh DEK per save** means one stolen DEK exposes one record.
2. **Only the wrapped DEK is stored**, so the database alone holds nothing that opens its own contents.
3. **The AAD names the record**, so a ciphertext moved to another row fails to open.
4. **KMS errors are not caught here**, so a refused or failed unwrap stops the read. That is failing closed.

#### The fourth idea: bounded data-key caching

The code above calls the KMS on every save and every load. That adds delay and cost, counts against the service's request limits, and stops all reads if the KMS is unreachable.

A **cache** is a temporary copy kept in memory so you need not ask again. A *data-key cache* keeps plaintext DEKs. **Bounded** means it has hard limits:

| Limit | What it controls |
| --- | --- |
| **Maximum age** | How long a DEK may be used from memory after it was obtained |
| **Maximum uses or records** | How much data one DEK covers |
| **Maximum entries** | How many DEKs sit in memory at once |

On the writing side, caching means **many records share one DEK**. Each still needs its own nonce, the key's message budget still applies, and one stolen DEK now opens all of those records.

**Worked numbers.** A service saves 50 records per second. Limits: age 60 seconds, 1,000 records per DEK.

1. In 60 seconds it would save $50 \times 60 = 3000$ records. That exceeds 1,000, so the **record limit** is reached first.
2. It is reached after $1000 \div 50 = 20$ seconds.
3. KMS calls fall from 3,000 per minute to 3 per minute.
4. One stolen DEK from this cache opens at most 1,000 records.

If traffic drops to 2 per second, 60 seconds produces only 120 records, so the **age limit** acts first. You need both limits because traffic changes.

#### Faded example: your turn

A payroll service saves 10 records per second. Limits: age 300 seconds, 200 records per DEK. A separate reading service caches at most 50 DEKs.

**Step 1 (done for you).** $10 \times 300 = 3000$, which exceeds 200, so the record limit acts first, after $200 \div 10 = 20$ seconds.

> [!question] Step 2  
> How many generate-data-key calls does the writer make per minute?

> [!check]- Answer & Why  
> **3.** One DEK lasts 20 seconds, and $60 \div 20 = 3$. The record limit sets the pace, so lengthening the maximum age would change nothing at this traffic level.

> [!question] Step 3  
> An attacker takes **one** snapshot of the reading service's memory and already has a database copy. What is the largest number of records the cached DEKs can open?

> [!check]- Answer & Why  
> **10,000.** At most 50 cached DEKs, each covering at most 200 records: $50 \times 200 = 10000$. This assumes the snapshot yielded only DEKs. If it also captured a working KMS credential, the attacker can ask for more.

> [!question] Step 4  
> Now the attacker stays on the reading server for a week. Does the 10,000 bound still hold?

> [!check]- Answer & Why  
> **No.** They can collect DEKs as they pass through the cache and can call unwrap with the app's credential. The bound describes what memory holds *at one instant*, not what passes through it over time.

#### Abstract: the invariant

$$
\text{Reading a record} = \text{its ciphertext } \textbf{AND } (\text{its plaintext DEK } \textbf{OR } \text{the ability to get it unwrapped})
$$

Apply that rule to each theft. The table assumes one non-exportable KEK, and an app identity that may unwrap everything under it.

| Attacker obtains | What they can read | Does the KMS log see it? |
| --- | --- | --- |
| Database copy only | No record contents. They do see lengths and any unencrypted columns | No |
| KMS credential only | No records, since they hold no ciphertext. They can make whatever calls the policy and network rules permit | Calls are logged |
| Credential **and** database copy | Every record, while the credential is accepted | Unwrap calls are logged |
| One memory snapshot **and** database copy | Records under the cached DEKs, plus any then in plaintext in memory. More if a credential was captured | Reading with cached DEKs: no |
| Live control of the app server | Everything the app can read, for as long as control lasts | KMS calls yes, cache reads no |
| *Old design:* config-file KEK and database copy | Every record in the copy, offline, with no way to cut it off | No |

### First-Principles Mechanism & Misconceptions

#### Why the boundary helps

The KMS turns **possessing a key** into **having permission to use a key**. Permission has three properties that a copied key lacks:

- It can be **narrowed**: this caller may generate, but not unwrap.
- It can be **withdrawn**: disable the credential, and new requests with it are refused.
- It can be **observed**: each request leaves a log entry outside the app server.

Withdrawal cannot take back what has already left. A DEK the attacker copied still opens its ciphertexts, and records they already decrypted stay disclosed.

#### Why the boundary does not save a compromised app

The KMS receives a request and a credential. It cannot see *why* the request was made. HTTPS protects the request on its way, but an attacker on your server is at one **end** of the pipe, where the pipe protects nothing from them.

> [!question] Predict  
> A colleague says: "Our KEK is 256 bits and lives in a KMS. Even if the app is hacked, the data is safe." What short program would you write to test that claim from the hacked server?

> [!check]- Refute, then Repair  
> **Refute.** The program is `load_record` in a loop:
>
> 
>
```python
# Runs on the hacked server, using the app's own credential
for record_id in db.all_record_ids():
    print(load_record(record_id))   # KMS allows it: this IS the app's identity
```
>
> The attacker never guesses a single bit of any key, so key length does not enter into it.
>
> **Repair.** A KMS protects the KEK from being **copied**. It does not protect data from whoever is allowed to **use** the KEK. To limit damage, grant each program only the operations it needs, alert on unusual unwrap volume, bound the cache, and disable a suspect credential quickly.

#### Boundary conditions

- **Encryption with a KMS does not prove who wrote a record.** An attacker who may generate data keys and write to the database can seal false contents under a fresh DEK, with the correct AAD, and the app will accept them. The authentication tag shows only that the sealer held that DEK.
- **Policy granularity matters.** If one KEK wraps every DEK, permission to unwrap covers every record. Separate KEKs for separate purposes or tenants reduce that blast radius.
- **Whoever can edit the policy is trusted.** An administrator who cannot unwrap today but can grant themselves permission is one step from reading data.
- **The log detects; it does not prevent.** It helps only if someone watches it and the compromised program cannot erase it. It does not see database theft or cache hits, and you should not assume it says *which record* each unwrap was for.
- **Cache age must count from when the DEK was obtained.** If each use resets the timer, a popular DEK never expires. Expired entries should also be removed from memory, not merely ignored.
- **Removing permission is delayed by caching.** An app may keep decrypting from its cache until entries expire.
- **"Discard the DEK" is limited.** Many programming languages cannot guarantee that the bytes are wiped from memory.

### Contrasting Cases

|  | **A. Records viewer, no cache** | **B. Intake service, bounded cache** | **C. Non-example: fetch the KEK at startup** |
| --- | --- | --- | --- |
| Design | Unwraps on every read | May only generate data keys. Reuses each for up to 1,000 records or 60 seconds | Downloads the master key from a secret store and keeps it while running |
| Keys in app memory | DEKs for requests in progress | The current DEK | **The KEK itself** |
| One memory snapshot and database copy | Records in progress, more if the credential is captured | Up to 1,000 records under that DEK | **Every record in the copy** |
| Can its credential unwrap old records? | Yes | **No** | Not needed: the attacker has the KEK |
| What the log shows | One entry per read | One entry per new DEK | One fetch at startup |

**A vs. B:** A gets more log detail at the price of more KMS calls. B shows that splitting permissions can matter more than caching: a hacked intake service sees new data passing through it, but its credential cannot open the archive.

**C** uses a managed service and still has no KMS trust boundary. The test is not "do we use a key service?" but **"do the KEK's bytes ever reach the app?"**

### Exit Check (Unassisted Production)

Answer without looking back or consulting references.

> [!question] 1. Mechanism recall  
> Explain in two or three sentences why a hacked app cannot leak the KEK but can leak the data.

> [!check]- Answer & Why  
> The KEK is non-exportable: it is used inside the KMS, and no operation returns it. The app holds a credential that lets it request unwrapping and receives plaintext DEKs, so whoever controls the app can obtain DEKs the same way and decrypt the ciphertexts the app can reach.

> [!question] 2. Discrimination  
> Which theft lets the attacker read records **right away**: (a) last night's database backup, (b) a KMS credential found in a public code repository, or (c) both together? Assume the credential may unwrap and is still accepted from the attacker's machine.

> [!check]- Answer & Why  
> **Only (c).** The backup has ciphertext but no usable DEK. The credential can request unwrapping but has nothing to decrypt. Together they satisfy both halves of the invariant. Neither (a) nor (b) is harmless: each is one more theft away from disclosure.

> [!question] 3. Novel transfer: audit this code  
> Find three distinct problems.
>
> 
>
```python
dek_cache = {}

def get_dek(wrapped_dek):
    if wrapped_dek not in dek_cache:
        try:
            dek_cache[wrapped_dek] = kms.unwrap(wrapped_dek)
        except KmsError:
            dek_cache[wrapped_dek] = unwrap_locally(BACKUP_KEK, wrapped_dek)
    return dek_cache[wrapped_dek]
```

> [!check]- Answer & Why
>
> 1. **The cache is unbounded.** It has no age, use, or size limit, so every DEK ever requested stays in memory while the process runs. One snapshot exposes all of them, and removing permission does not stop reads of those records.
> 2. **`BACKUP_KEK` recreates the master key on the app server.** If this line can ever succeed, a copy of the KEK exists outside the KMS, so the KEK is not truly non-exportable.
> 3. **It fails open.** If a refused request raises `KmsError`, then disabling the credential sends the code straight to the local key, bypassing the policy and leaving no successful unwrap in the log.
>
> **Repair:** delete the fallback, let KMS errors stop the read, and bound the cache by age, uses, and entries.

> [!question] 4. Novel transfer: design permissions  
> A city scholarship office has an **upload service** that accepts scanned ID documents from the public and a **review app** that staff use to read them. Which KMS operations does each need, and where is caching justified?

> [!check]- Answer & Why
>
> - **Upload service:** generate data key only. It faces the public, so it should not be able to unwrap stored documents.
> - **Review app:** unwrap only, assuming it never creates or edits encrypted content. If staff add encrypted notes, it also needs generate.
> - **Caching:** start with none and one DEK per document. Staff review is likely low in volume, so each unwrap costs little and leaves a log entry. Add a bounded cache only if measured delay or request limits require it.
>
> A hacked upload service still sees new uploads, and could create false ones if it can write them to the database. The split protects the confidentiality of the existing archive, not everything.

> [!question] 5. Spiral link  
> (a) The unwrap request uses HTTPS. Why does that not stop the attacker on your app server? (b) Compared with the master key in a config file, name two things that are now better and one that is not.

> [!check]- Answer & Why  
> **(a)** HTTPS protects data travelling between two ends. The attacker controls the app's end and sends properly encrypted, properly credentialed requests.
>
> **(b) Better** (any two): the KEK cannot be copied, permissions can be narrowed, access can be withdrawn, and unwrap calls are logged. **Not better:** an attacker with live control of the app can still read what the app can read.

### Retention Anchors

**Primitives**

- **Non-exportable KEK:** usable through requests, never handed out.
- **Generate data key:** returns a plaintext DEK and its wrapped copy.
- **Unwrap:** wrapped DEK in, plaintext DEK out.
- **Policy** limits who may ask. **Audit log** records who asked.
- **Bounded cache:** limits on age, use, and number of entries.

**Causal edges**

- KEK stays in the KMS → stealing app files no longer yields the master key.
- App may unwrap → whoever controls the app may unwrap.
- Ciphertext + (DEK or unwrap permission) → disclosure.
- More caching → fewer KMS calls, more data exposed per stolen DEK or snapshot, less log detail.
- Narrower permission → smaller blast radius.

**Refuted**

- ✗ "A KMS makes app compromise harmless." It protects the key from copying, not from use.
- ✗ "A 256-bit key means the data is safe." An attacker with permission never guesses the key.
- ✗ "HTTPS to the KMS proves the request is legitimate." It protects the pipe, not the intent at either end.

**Next:** designing the ciphertext envelope, meaning what exactly gets stored beside each record.
