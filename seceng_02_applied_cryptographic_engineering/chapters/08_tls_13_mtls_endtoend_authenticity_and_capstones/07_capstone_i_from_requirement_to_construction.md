## Capstone I: From Requirement to Construction

### Advance Organizer

**Where you are.** This is unit 70 of 72. You already have the parts. This unit gives you the **order of decisions** for turning a vague request such as "keep bank details safe" into a design that someone can build and check.

**Prerequisite refreshers**

- **The AEAD guarantee (ch03.it07):** while each (key, nonce) pair is used only once, an attacker who can probe encryption and decryption learns nothing about contents beyond length and cannot create a new ciphertext that opens.
- **Multi-tenant data store (ch05.it08):** encrypt data under data keys, wrap those keys with a key held in a key management service (KMS), and bind each ciphertext to its owner.
- **Webhook receiver (ch06.it07):** verify the raw bytes in constant time, then reject stale or repeated messages.
- **Authenticity through the middle (ch08.it06):** TLS protects one connection, so a message crossing intermediaries needs its own protection.

**Spiral links**

| Earlier unit | What it contributes today |
| --- | --- |
| ch01.it01: Name the Attacker Before the Algorithm | The attacker is written before any tool is picked |
| ch02.it08: AEAD, One Contract | Secrecy and integrity for readers who share a key |
| ch04.it04: HKDF, Extract then Expand | Separate keys for separate purposes |
| ch05.it02: Envelope Encryption | A manageable lifecycle for stored data |
| ch06.it04: Using Ed25519 Correctly | Verifiers that cannot forge |

> [!question] Entry Prediction  
> A billing service signs a JSON payment body with Ed25519. It sends it over TLS 1.3 with mutual TLS (mTLS, where both ends show certificates) to a **gateway**, a server that receives requests and forwards them. The gateway forwards it over a second mTLS connection to the payout service, which verifies the signature.
>
> Every tool here is strong. **Name one harmful thing that an attacker who controls the gateway can still do, and say why.**

> [!check]- Answer & Why  
> The attacker can **replay** the signed body and cause a second payout. The attacker can also send it to a different operation that accepts the same body shape, or hold it and deliver it later.
>
> **Why:** the signature says only "the holder of this private key signed exactly these bytes." It says nothing about how many times, where, or when the bytes may be acted on. mTLS authenticates the gateway as the caller on the second connection, and the gateway is the attacker.

### Concrete-to-Abstract Model

#### Four broken snippets

**A. Reused AES-GCM nonce**

```python
NONCE = bytes(12)                      # twelve zero bytes, every time

def save(record):
    return aes_gcm_seal(KEY, NONCE, record, aad=b"")
```

Two records share one keystream, so XORing the ciphertexts reveals the XOR of the plaintexts. Reuse also lets an attacker forge messages. The empty associated data (AAD) lets ciphertexts be swapped between records.

**B. Unauthenticated CBC**

```python
def load(blob):
    iv, ct = blob[:16], blob[16:]
    return cbc_decrypt(ENC_KEY, iv, ct)    # reports "bad padding"
```

Editing the initialization vector (IV) flips chosen plaintext bits. The distinct padding error gives a padding oracle, which recovers plaintext byte by byte.

**C. Webhook with a timing leak**

```python
def handle(headers, raw_body):
    expected = hex(hmac_sha256(KEY, raw_body))
    if headers["X-Signature"] == expected:
        process(raw_body)
```

An early-exit `==` can leak how much of a guessed tag was correct. Even with that fixed, a captured valid request can be replayed.

**D. Misconfigured certificate (X.509) check**

```python
def trust(chain, expected_name):
    if chain[0].issuer_name == "Acme Internal CA":
        return ACCEPT
    return REJECT
```

The issuer name is only text, and anyone can write it into a certificate. No signature is checked, and `expected_name` is ignored.

#### From bugs to guarantees

| Snippet | Hidden assumption | Question nobody asked |
| --- | --- | --- |
| A | "Encrypting is enough" | What must be true every time this key is used? |
| B | "Unreadable means unchangeable" | What if the attacker edits the input? |
| C | "A valid tag means a new, genuine request" | What if the attacker measures or repeats? |
| D | "A familiar name means a genuine identity" | What exactly proves who this is? |

Now the abstract statement. **AEAD** (authenticated encryption with associated data) makes two promises against an attacker who chooses inputs and submits altered ciphertexts:

1. **Confidentiality (IND-CCA):** the attacker cannot tell which of two equal-length messages was encrypted.
2. **Ciphertext integrity:** the attacker cannot produce a new ciphertext that opens.

Both rest on a condition you must supply: **never repeat a (key, nonce) pair**. Snippet A breaks the condition. Snippet B uses a tool that never made the second promise.

#### The threat-model-first decision procedure

A **threat model** is a written statement of what must not happen and what the attacker can do. The **threat-model-first decision procedure** writes that statement before naming any algorithm, then works through five headings:

1. **Goals:** testable sentences about what must not happen.
2. **Attacker:** what they can read, change, send, or steal.
3. **Primitives and keys:** a tool for each threat, plus who holds each key and how it changes.
4. **Formats and checks:** the exact bytes, what is authenticated, and the order of rejection.
5. **Limits:** what the design does **not** protect.

Heading 5 holds **explicit non-guarantees**. Write each one in this form:

> An attacker who **[can do this]** can still **[cause this]**.

"Not secure against every attack" tells a reader nothing. "An attacker who can write to the database can still restore an older record" tells them what to watch or fix.

```mermaid
flowchart TD
    R["Requirement in product words"] --> G["1. Goals"]
    G --> A["2. Attacker capabilities"]
    A --> Q{"For each goal and capability:<br/>will a standard tool stop it here?"}
    Q -- "yes" --> P["3. Primitive and key"]
    P --> F["4. Format and check order"]
    F --> T{"Tamper, swap, replay, restart:<br/>still safe?"}
    T -- "no" --> P
    T -- "yes" --> C["Threat closed by a named check"]
    Q -- "no, or out of scope" --> L["5. Written non-guarantee"]
```

**Invariant:** every goal-and-capability pair ends in a named check or a written non-guarantee. Nothing is left silent.

#### Choosing tools under heading 3

| Need | Reach for | It does **not** give you |
| --- | --- | --- |
| Key holders read data and detect changes | AEAD | Replay or rollback protection, hidden length, proof of *which* holder wrote it |
| Two parties sharing a secret check origin | HMAC | Secrecy; either party can forge |
| Verifiers must not be able to forge | Ed25519 | Secrecy, freshness, permission |
| Several keys from one strong secret | HKDF with distinct `info` labels | Extra entropy (guessing resistance) |
| Store passwords | Argon2id with per-user salt | Safety for very weak passwords |
| Manage keys for stored data | Envelope encryption | Safety from a program allowed to unwrap keys |
| Protect a live connection | TLS 1.3, or mTLS for both identities | Protection beyond that hop, authorization |

### Worked -> Faded Practice + Misconception Repair

#### Worked example: salary redirection

**Requirement:** "Employees' bank account numbers must be safe, and nobody should be able to redirect someone's salary."

The system serves many **tenants** (customer companies sharing one system). A `portal` service accepts an employee's change. It sends the change through a gateway to a `vault` service, which stores account numbers in a database.

#### Step 1: Goals

- **G1:** only `portal`, `vault`, and authorised readers learn account numbers.
- **G2:** a stored number is accepted only for the tenant, employee, and field it was written for.
- **G3:** `vault` changes a number only when the request was created by `portal`.
- **G4:** each change applies at most once, and only shortly after it was issued.

**Why:** "safe" cannot be tested. Each sentence above can be attacked, so each can be checked.

#### Step 2: Attacker

- **A1:** reads a database backup.
- **A2:** writes to the database.
- **A3:** controls the gateway, so can read, edit, replay, and redirect requests.
- **A4:** reads and edits network traffic between services.

Out of scope: taking over the `portal` or `vault` programs. This must reappear under Limits.

**Why:** A3 and A4 differ. TLS stops A4. It does nothing against A3, because the gateway is where TLS ends (**TLS termination**).

#### Step 3: Primitives and keys

| Threat | Choice | Causal reason |
| --- | --- | --- |
| G1, G3 against A4 | mTLS on both connections | Protects and authenticates each hop |
| G1, G3 against A3 | XChaCha20-Poly1305 from `portal` to `vault` | The gateway lacks the key, so it cannot read the number or alter the request |
| G4 against A3 | Authenticated message ID and time | AEAD alone accepts the same valid bytes repeatedly |
| G1 against A1 | Envelope encryption | A backup holds only ciphertext and wrapped keys |
| G2 against A2 | AAD naming tenant, employee, field | A moved ciphertext fails to open |

**Should we add Ed25519?** Not for these goals. Only `portal` and `vault` hold the shared key. `vault` gains nothing by forging a request to itself, because it can already change its own database. If a third service had to verify changes without being able to create them, that new goal would call for a signature.

**Why XChaCha20-Poly1305:** many copies of `portal` can choose random 24-byte nonces without coordinating. With $n = 2^{40}$ messages there are $n(n-1)/2 \approx 2^{79}$ pairs, so the collision chance is about $2^{79} / 2^{192} = 2^{-113}$.

**Deriving the key hierarchy.** Start from one question per key: *what single job does it do?*

```mermaid
flowchart TD
    KEK["Tenant KEK, stays inside the KMS"] -- "wraps" --> DEK["Fresh data key per write"]
    DEK -- "AES-256-GCM" --> S["Account number at rest"]
    ROOT["Random portal-vault root secret"] -- "HKDF: bank-change, portal to vault, v1" --> TK["Transit key"]
    TK -- "XChaCha20-Poly1305" --> M["Account number in transit"]
    CA["Private root CA"] --> ICA["Intermediate CA"]
    ICA --> SC["Short-lived service certificates"]
```

- One **key-encryption key (KEK)** per tenant limits how far a key problem spreads.
- A fresh **data encryption key (DEK)** encrypts exactly once, so its (key, nonce) pair cannot repeat. If someone later caches and reuses DEKs, this argument ends and you need a nonce strategy and a message budget.
- The HKDF label names purpose and direction, so a future reply channel gets a different key.
- A **certificate authority (CA)** key signs certificates and never encrypts data.

#### Step 4: Formats and checks

Here `lp(x)` means "the length of `x`, then `x`." This removes concatenation ambiguity.

```text
REQUEST
header   = lp("bank-change") lp("v1") lp(key_id) lp(tenant) lp(employee)
           lp("account_number") lp(message_id) lp(issued_at)
message  = lp(header) lp(nonce) lp(ciphertext_and_tag)
AAD      = header, exactly as received

STORED RECORD
record       = lp(version) lp(alg) lp(kek_id) lp(wrapped_dek)
               lp(nonce) lp(ciphertext_and_tag)
data AAD     = lp("vault/bank-record") lp(version) lp(alg)
               lp(tenant) lp(employee) lp("account_number")
wrap context = lp("vault/dek") lp(tenant) lp(employee)
```

Two decisions carry the design:

- On a read, `tenant` and `employee` come from **what the caller asked for and is allowed to see**, not from the stored record. Otherwise a moved record could describe itself as belonging there.
- `kek_id` stays out of the data AAD, so re-wrapping a DEK does not force re-encrypting the data. The reader accepts only KEK IDs belonging to that tenant.

**Certificate checks: how `vault` decides who is calling**

| Check | If removed, this gets in |
| --- | --- |
| Signatures chain to our trusted private root | A self-made certificate |
| Every certificate is within its validity period | An expired certificate with a leaked key |
| Issuers are marked as CAs, path length respected | An ordinary service minting new identities |
| Extended key usage allows client authentication | A certificate issued for another job |
| Subject Alternative Name equals the expected gateway identity | Any other service in the company |
| TLS proof of private-key possession and Finished check | Someone who copied the public certificate |
| Authorization: this identity may call this operation | Any authenticated caller doing anything |

Let the TLS library perform the standard checks. Do not replace them with a trust callback like snippet D. A header such as `X-Caller: portal` added along the way proves nothing.

**Request processing order**

1. Accept the mTLS connection only from the gateway.
2. Parse lengths strictly; allow only known versions and key IDs.
3. Open the AEAD. On failure, reject with one generic error.
4. Check the operation matches this endpoint and `issued_at` is within 5 minutes either way.
5. In one database **transaction** (all changes happen or none do), record the unused message ID and store the new encrypted number. A duplicate ID aborts both.

**Why this order:** nothing changes state until the bytes are authentic. Act only on values from the authenticated header. Keep message IDs at least 10 minutes, the whole period during which a message could pass the time check.

**Lifecycle**

- **Transit key:** teach `vault` the new key ID, switch `portal`, wait out the message window, then remove the old key.
- **Tenant KEK:** write under the new version, re-wrap old DEKs, verify none remain, make the old version decrypt-only, then destroy it. Destroying it also makes backups that depend on it unreadable.
- **Suspected KEK misuse:** if DEKs may have been exposed, re-wrapping is not enough. Re-encrypt under new DEKs. Already-copied plaintext stays disclosed.
- **Certificates:** issue and renew automatically with short lifetimes. Rotate roots with an overlapping trust bundle.

#### Step 5: Limits

- An attacker who controls `portal` can still redirect salaries with perfectly valid requests.
- An attacker who controls `vault`, or holds its unwrap permission and records, can still read numbers. Access policy and audit logs limit and reveal this.
- An attacker who writes to the database can still delete a record or restore an **older valid one** for the same employee (rollback).
- An attacker who controls the gateway can still drop or delay requests, reorder them within the time window, and see tenant, employee, timing, and length.
- An attacker who steals a service certificate's private key can still use it until it expires or is revoked and rejected.

#### Faded step: the bank calls back

> [!question] Complete headings 3, 4, and 5  
> An external bank sends "transfer failed" callbacks to your payroll service. The bank supports only a shared secret.
>
> **Goals:** act only on callbacks from the bank, and apply each once.  
> **Attacker:** can send requests to your public URL and has captured an old genuine callback.
>
> Write the primitive and key, the format and check order, and two non-guarantees.

> [!check]- Answer & Why  
> **Primitive and key:** HMAC-SHA-256 with a random secret used only for this bank and direction, delivered and stored securely, with a key ID so old and new secrets can overlap during rotation. TLS protects the connection.
>
> **Format:** the tag covers a length-prefixed encoding of purpose, version, key ID, timestamp, message ID, and the **raw body**. The bank's documented format must provide this. If it omits a field, do not pretend that field is authenticated.
>
> **Order:** look up an allowed key ID, compute the tag over received bytes, compare in constant time, check the time window, then record the message ID and apply the effect atomically. Parse the body only after the tag passes.
>
> **Non-guarantees (any two):**
>
> - An attacker who steals the shared secret can still forge callbacks.
> - A tag cannot prove to a third party that the bank sent it, because you could have created it too.
> - A network attacker can still delay or drop callbacks.
>
> **Why not Ed25519:** the bank does not support it. A design has to work with what the other side can actually do, and the weaker property gets written down.

#### Misconception repair: "Picking the strongest-sounding primitives is the design"

```python
nonce = sha512(employee_id)[:12]                 # "unique per employee"
ct = aes256_gcm_seal(MASTER_KEY, nonce, account, aad=b"")
return nonce + ct
```

AES-256, GCM, and SHA-512 all sound excellent. Yet:

- An employee's second change **reuses the nonce** under the same key.
- Empty AAD plus a stored nonce lets one employee's record be **copied to another**.
- One master key puts every tenant in the same **blast radius** (the data affected by one key's loss).

The security comes from how the parts are **joined**: inputs, context, keys, and checks.

| Tempting belief | Counterexample | Replace it with |
| --- | --- | --- |
| "A longer key makes it secure" | AES-256 with a repeated nonce still leaks; a 256-bit key from a guessable seed is guessable | Check key randomness and every usage condition |
| "Encrypted data cannot be altered" | Snippet B flips bits without the key | Require authenticated encryption and reject before use |
| "TLS authenticates the request end to end" | The gateway in the Entry Prediction | Protect and bind the message itself when intermediaries are untrusted |

A 128-bit key already takes about ten trillion years to search at $10^{18}$ guesses per second. Attackers on these systems go around the key.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A teammate says: "We moved from AES-128-GCM to AES-256-GCM and added mTLS to every connection, so a gateway can no longer replay our requests." Explain why neither change helps.

> [!check]- Answer & Why  
> AES-256 changes the work needed to guess a key. A replay guesses nothing: it resends bytes that are already valid. mTLS authenticates the two ends of one connection, and the gateway legitimately holds one end.
>
> The fix is an authenticated message ID and timestamp, checked by the final receiver, with atomic deduplication.

> [!question] 2. Design from memory  
> A factory's `controller` sends `start`, `stop`, and `set-speed` commands to 500 machine agents through a **message broker** (a server that holds messages and passes them on).
>
> "Only the controller may command machines, and an old command must never run again. Commands are not secret."
>
> Without looking back, write all five headings, including key changes.

> [!check]- Answer & Why  
> **1. Goals:** a machine runs only commands the controller issued for that machine; each runs at most once; stale or out-of-order commands are rejected.
>
> **2. Attacker:** controls the broker; reads and edits traffic; has taken over one of the 500 agents; holds old commands.
>
> **3. Primitives and keys:** Ed25519, with the private key held only by the controller and public keys pinned in agents. A shared HMAC key would let one stolen agent command all the others. mTLS protects connections to the broker, with a rule limiting who may publish.
>
> **4. Format and checks:** sign a length-prefixed encoding of purpose, version, key ID, machine ID, command, arguments, sequence number, issue time, and expiry. The agent looks up a pinned key, verifies the received bytes, checks its own machine ID and the time, and requires a sequence number higher than the stored one. It durably and atomically records the number before acting.
>
> **Key changes:** distribute the new public key through an authenticated channel, accept both, switch the signer, then remove the old one. Emergency revocation must use an authority that does not depend on the stolen key.
>
> **5. Limits:**
>
> - A broker attacker can still drop or delay commands, **including `stop`**, so physical safety cannot depend on this channel.
> - An attacker who controls the controller can still issue valid commands.
> - A broker operator can still read commands.
> - A crash after recording but before acting can lose a command. This is the price of choosing "at most once."
> - A restored old agent image can lose its sequence state. Short expiry narrows the window but does not close it for recent commands.
> - A wrong agent clock can accept stale commands or reject good ones.

> [!question] 3. Audit the implementation  
> This agent code was written for the factory. Find at least four flaws. For each, give the attacker's move and the fix.
>
> 
>
```python
def on_message(raw):
    msg = json_parse(raw)
    key = msg["public_key"]
    body = json_serialize(msg["command"])
    if not ed25519_verify(key, msg["sig"], body):
        raise Error("rejected")
    if msg["issued_at"] > now() - 300:
        run(msg["command"])
```

> [!check]- Answer & Why
>
| Flaw | Attacker's move | Fix |
| --- | --- | --- |
| Public key comes from the message | Signs with their own key and attaches it | Select a pinned key by allowed key ID |
| Verifies re-serialized bytes | Exploits differences between what was checked and what was received | Verify the exact received bytes, then parse |
| `issued_at` is unsigned | Puts a fresh time on an old command | Sign the time |
| Machine ID, purpose, and version are not required in the signed data | Redirects a command to another machine or use | Sign them and compare with expected values |
| No replay state | Resends within the time window | Durable, atomic sequence check |
| No upper bound on time | Uses a far-future time that stays "fresh" | Allow only a small clock difference and enforce expiry |
>
> **Why:** the Ed25519 function can be perfectly correct while the program trusts the wrong key, checks the wrong bytes, or acts on unsigned fields. These are **composition bugs**: faults in how sound parts are connected.

### Retention Anchors

**Write from memory:** Goals → Attacker → Primitives and keys → Formats and checks → Limits.

**Core primitives**

- AEAD: secrecy plus integrity for shared-key holders.
- HMAC: shared-key authentication. Ed25519: verification without forging power.
- HKDF: separate keys from a strong secret. Envelope encryption: data keys wrapped by a protected key.
- TLS/mTLS: protected connections, with authorization decided separately.

**Causal edges**

- Repeated (key, nonce) → leaked relationships and possible forgery.
- Missing context binding → valid data accepted in the wrong place.
- Valid tag or signature without freshness state → replay.
- Certificate without an expected-identity check → wrong peer accepted.
- Intermediary ends TLS → message needs its own end-to-end protection.

**Boundary conditions**

- A guarantee holds only for the named attacker and only while its conditions hold.
- Compromised endpoints can misuse whatever keys and permissions they have.
- Cryptography can reveal that a message was altered. It cannot force a message to arrive.
- Every unclosed threat gets an explicit sentence under Limits.
