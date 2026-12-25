## Capstone III: Unaided Composition Audit

### Advance Organizer

**Goal.** You receive a system you have never seen. You state what it must guarantee, choose a construction from standard primitives, give every key a lifecycle, and audit the code. For each bug you produce an **attack**, a **root cause**, and **repaired code**.

**Terms used here**

- **Service:** one program that does one job and talks to others over a network.
- **Codebase:** all the source code of the system.
- **Audit:** a deliberate search for ways the system fails to keep its promises.
- **Finding:** one failure you can describe and demonstrate.
- **Planted bug:** a flaw put into an exercise on purpose.
- **Proxy:** a middle program that receives requests and passes them on.
- **Exploit:** the concrete steps an attacker performs to gain something.

**Prerequisites, in one sentence each**

- **Nonce and tag bugs (ch03.it08):** trace where every nonce comes from, whether the tag is verified, and what the associated data (AAD) binds.
- **Derivation and strength bugs (ch04.it07):** strength depends on how many guesses the secret's *origin* allows, not on its length in bytes.
- **Certificate validation (ch07.it08):** a peer is authenticated only when chain, validity period, usage, and expected name are all checked.
- **Key lifecycle (ch08.it08):** every key needs a purpose, a home, states, rotation triggers, and a compromise plan.

**When this applies.** Use it for design reviews, code reviews, and incident follow-ups where standard cryptography is combined across stored data and network calls.

> [!question] Entry Prediction  
> This code stores landlords' bank account numbers. It uses a reputable library, AES-256-GCM, and a key of 32 random bytes.
>
> 
>
```python
KEY = bytes.fromhex(os.environ["VAULT_KEY"])   # 32 random bytes
counter = 0

def save_account(landlord_id, account_number):
    global counter
    counter += 1
    nonce = counter.to_bytes(12, "big")
    db[landlord_id] = nonce + AESGCM(KEY).encrypt(
        nonce, account_number.encode(), None)
```
>
> Predict: (1) What happens to nonces after a restart? (2) Can someone who can edit the database, but does not have the key, redirect a victim's rent to their own account?

> [!check]- Answer & Why
>
> 1. **Nonces repeat.** `counter` lives in memory and restarts at 0, while the key survives. The first save after every restart uses nonce 1 again. A counter must last at least as long as its key.
> 2. **Yes.** The attacker copies their own stored value into the victim's row. It is a genuine ciphertext under the right key, so the tag verifies. Nothing ties it to a landlord, because the AAD is `None`.
>
> The algorithm, library, and key length are all fine. Both failures are in how the parts were put together.

---

### Conceptual Why + Worked Example

#### Why audit in layers

A **layered audit pass** means reading the same system four times, asking one kind of question each time.

| Layer | Question for this pass | Typical finding |
| --- | --- | --- |
| 1. **Primitive** | Is each building block suitable and used within its contract? | Unauthenticated CBC, `hash(key‖message)`, predictable random generator |
| 2. **Composition** | Are the blocks joined so the promise survives? | Missing AAD, decrypt before verify, early-exit comparison |
| 3. **Key** | Where does each secret come from, live, and end? Who keeps nonce state? | Reused nonce, shared key, no rotation |
| 4. **Protocol** | Who is talking, is the message fresh, and is identity preserved across hops? | Replay, `verify=False`, trusted header |

The reason for separate passes is attention. If you read line by line asking "is anything wrong?", a familiar line such as `AESGCM(KEY).encrypt(...)` looks safe and you move on. Four narrow questions make you visit that line four times.

Some bugs touch two layers. Record each one once, under the layer where its repair lives.

#### Why every finding has three parts

- **Attack:** shows the problem is real. Without one, you have a suspicion.
- **Root cause:** names the broken rule, so you can find the same bug elsewhere.
- **Repaired code:** closes it. Then you *replay the attack* against the repair and confirm it fails.

#### Step 0: map the flows and state the promises

The system is **RentPay**. A bank sends a webhook saying rent arrived. `intake` checks it and tells `payout` to pay the landlord. `payout` asks `vault` for the landlord's account number.

```mermaid
flowchart LR
    BANK["Bank"] -->|"webhook over HTTPS (A1, A2)"| IN["intake"]
    IN -->|"TLS (B)"| PX["proxy"]
    PX -->|"identity header (C)"| PAY["payout"]
    PAY -->|"asks for account"| V["vault"]
    V <-->|"encrypted records (D1, D2, D3)"| DB[("database")]
```

| Data | Promise it needs |
| --- | --- |
| Webhook | From the bank, unaltered, acted on once |
| Payment instruction | From `intake` only, unaltered, private, acted on once |
| Stored account number | Private, unaltered, belongs to *this* landlord |

Writing promises first matters because some bugs are *missing* code. You cannot spot an absent replay check by staring at the lines that exist.

#### The code under audit

`save_account` from your prediction is **Snippet D**. The others follow.

```python
# Snippet A: intake, reachable from the internet
def handle_webhook(headers, raw_body):
    expected = hmac.new(WEBHOOK_SECRET, raw_body, hashlib.sha256).hexdigest()
    if headers["X-Signature"] != expected:
        raise Unauthorized()
    call_payout(json.loads(raw_body))

# Snippet B: intake calling payout
def call_payout(event):
    requests.post("https://payout.internal/pay", json=event, verify=False,
                  headers={"X-Client-Identity": "intake"})  # "until certs work"

# Snippet C: payout, listening on every network interface, port 8080
def pay(request):
    if request.headers.get("X-Client-Identity") != "intake":
        raise Forbidden()
    send_money(request.json)
```

**Deployment fact:** the proxy passes on any headers the client sent. It adds `X-Client-Identity` only if the client presented a certificate.

#### Pass 1: primitive

HMAC-SHA-256, AES-256-GCM, TLS from a standard library, and a random 32-byte key are all suitable choices. **This pass finds nothing.** Keep going: a clean first pass says very little about the system.

#### Pass 2: composition

**A1: early-exit comparison.**

- *Attack:* the attacker picks a fake event, submits guessed signatures, and times the rejections to learn the correct tag one character at a time.
- *Root cause:* `!=` may stop at the first difference, so its running time can depend on the secret tag.
- *Note:* the HMAC is computed over the raw body, which is correct. Keep that.

**D2: no context binding.**

- *Attack:* someone with database write access copies their record into another landlord's row. The next payout goes to the attacker.
- *Root cause:* the tag proves "sealed under this key", not "sealed for this row".

#### Pass 3: key and nonce state

**D1: nonce reuse after restart.**

- *Attack:* the attacker registers as a landlord, so they know one plaintext: their own account number. They obtain a database backup and find a record sharing their nonce.
- AES-GCM encrypts by XORing the plaintext with a keystream $S$ determined by key and nonce:

$$
C_v = P_v \oplus S,\quad C_a = P_a \oplus S \;\Rightarrow\; P_v = C_v \oplus C_a \oplus P_a
$$

- Here $v$ is the victim and $a$ the attacker; $C$ excludes the tag. The key is never needed. Nonce reuse also exposes enough to forge tags.
- *Root cause:* volatile counter, long-lived key. Running two copies of `vault` collides too.

**D3: no lifecycle.**

- *Attack:* none by itself. If `VAULT_KEY` leaks, though, it opens every record ever written, and replacing it is hard.
- *Root cause:* one key encrypts data directly, and records carry no version or key identifier.

#### Pass 4: protocol

**A2: replay.**

- *Attack:* resend one captured, valid webhook ten times and ten payouts happen. An honest bank retry also pays twice.
- *Root cause:* a valid tag proves origin, not freshness.

**B: certificate check disabled.**

- *Attack:* someone on the network path presents any certificate, reads the instruction, changes the amount, and forwards it.
- *Root cause:* `verify=False` removes endpoint authentication. The link is encrypted, possibly to the attacker.

**C: spoofable identity.**

- *Attack:* from any compromised internal machine, send `X-Client-Identity: intake` with any payment.
- *Root cause:* `payout` treats a caller-written string as proof of identity.

#### Repairs

**Intake (A1, A2).** Assume the bank's webhook specification signs the timestamp, message ID, and body as length-prefixed fields, produced here by `frame(...)`.

```python
def handle_webhook(headers, raw_body):
    ts, msg_id = headers["X-Timestamp"], headers["X-Message-Id"]
    signed = frame(ts.encode(), msg_id.encode(), raw_body)
    expected = hmac.new(WEBHOOK_SECRET, signed, hashlib.sha256).digest()
    try:
        received = bytes.fromhex(headers["X-Signature"])
    except ValueError:
        raise Unauthorized()
    if not hmac.compare_digest(received, expected):       # A1
        raise Unauthorized()
    if abs(time.time() - int(ts)) > 300:                  # A2: freshness
        raise Unauthorized()
    # msg_id is a UNIQUE column: check and record in one atomic step
    jobs.insert_if_new(msg_id, raw_body)                  # A2: once only
    return "accepted"      # a worker reads jobs and calls payout, with retries
```

Recording a job, instead of calling `payout` directly, means a crash cannot mark a message "seen" and then lose the payment.

**The call and the receiver (B, C).**

```python
def call_payout(job):
    requests.post("https://payout.internal/pay", data=job.raw_body,
        headers={"X-Job-Id": job.msg_id},
        verify="/etc/pki/internal-ca.pem",                  # B
        cert=("/etc/pki/intake.crt", "/etc/pki/intake.key"),  # C
        timeout=5).raise_for_status()

def pay(request):          # now listens on 127.0.0.1 only, behind the proxy
    if request.headers.get("X-Client-Identity") != "intake.rentpay.internal":
        raise Forbidden()
    # one atomic step: unique job ID and payment order stored together
    payments.insert_if_new(request.headers["X-Job-Id"], request.body)
```

```text
# proxy rules (illustrative, not a real product's syntax)
require_client_certificate: yes
trusted_client_ca:          internal-ca.pem
remove_request_header:      X-Client-Identity
set_request_header:         X-Client-Identity = name from verified certificate
forward_to:                 127.0.0.1:8080
```

**Vault (D1, D2, D3).** Use envelope encryption. A key management service (KMS) holds a non-exportable key-encryption key (KEK). Each save gets a fresh data key (DEK), so each DEK encrypts exactly one message and no counter is needed.

```python
def account_aad(kek_id, landlord_id):
    return frame(b"v2", b"AES-256-GCM", kek_id.encode(),
                 b"landlord.account", landlord_id.encode())

def save_account(landlord_id, account_number):
    aad = account_aad("vault-kek", landlord_id)
    dek, wrapped = kms.generate_data_key("vault-kek", context=aad)
    nonce = os.urandom(12)
    ct = AESGCM(dek).encrypt(nonce, account_number.encode(), aad)
    db[landlord_id] = Record(2, "vault-kek", wrapped, nonce, ct)

def open_account(landlord_id):          # expected ID comes from the caller
    r = db[landlord_id]
    if r.version != 2 or r.kek_id not in ALLOWED_KEKS:
        raise Rejected()
    aad = account_aad(r.kek_id, landlord_id)
    dek = kms.unwrap(r.kek_id, r.wrapped, context=aad)
    return AESGCM(dek).decrypt(r.nonce, r.ct, aad).decode()
```

**Fixing code does not fix damaged data.**

- Treat `VAULT_KEY` as compromised.
- Old records may already have been swapped. Re-confirm account numbers through an independent channel *before* re-sealing them, or the migration will bind the wrong number to the right landlord.
- Migrate read-old, write-new, verify the backfill, then delete the old read path.
- Already-leaked backups stay exposed.

#### Lifecycle for the repaired system

The periods below are example choices, not universal standards.

| Key | Home | Rotate | If compromised |
| --- | --- | --- | --- |
| `vault-kek` | KMS, usable only by `vault`, logged | Yearly version; re-wrap DEKs | Stop use, review audit log, re-encrypt under new DEKs and KEK |
| DEKs | Wrapped beside each record | New on each save | Re-encrypt affected record |
| Webhook secret | Secret manager | 90 days, short two-secret overlap | Replace with bank, review accepted jobs |
| `intake` certificate key | `intake` host | Automated, short-lived | Revoke, reissue, review payments |
| Internal CA key | Offline or hardware module | Planned, with trust-bundle overlap | Replace trust anchor, reissue all certificates |

#### Exploit-based severity ranking

**Exploit-based severity ranking** orders findings by what an attacker can actually do. Ask two questions: *what access is needed?* and *what is gained?* Easy access plus large damage goes first. How alarming the code looks does not count.

| Rank | Finding | Attacker needs | Attacker gains |
| --- | --- | --- | --- |
| 1 | C: trusted header | Reach port 8080 internally | Any payment, any amount |
| 2 | A2: replay | One valid webhook (or just a retry) | Duplicate payouts |
| 3 | D2: record swap | Database write | Redirected rent |
| 4 | B: `verify=False` | Position on the network path | Read and rewrite instructions |
| 5 | D1: nonce reuse | Database copy, one known plaintext | Account numbers; forgery |
| 6 | A1: timing | Internet access and very precise measurement | Forged webhooks |
| 7 | D3: no lifecycle | A separate key leak | Larger damage, slower recovery |

A1 would be catastrophic if exploited, but it ranks low because measuring such tiny differences over a network is hard. [Inference] It still gets fixed, since the repair is one line.

Ranking is a judgment. Another auditor might swap ranks 3 and 4 for a network that is easy to intercept. What matters is that each position has a written reason.

#### From examples to the general rules

A sound AEAD (authenticated encryption with associated data) makes two promises, **provided no (key, nonce) pair repeats**:

- **IND-CCA** (indistinguishability under chosen-ciphertext attack): an attacker picks two equal-length messages and receives the encryption of one. Even while asking to decrypt *other* ciphertexts, they cannot tell which one it was much better than by coin flip.
- **Ciphertext integrity:** the attacker cannot create any new ciphertext, nonce, and AAD combination that opens successfully.

D1 broke the condition, so both promises were lost. D2 broke neither promise: moving an unchanged record creates nothing new. Binding it to a landlord was *your* job.

The repaired vault has this shape:

```mermaid
sequenceDiagram
    participant V as vault
    participant K as KMS
    participant D as database
    Note over V,D: Write
    V->>K: new data key, with context
    K-->>V: DEK and wrapped DEK
    V->>V: seal with DEK, context as AAD
    V->>D: header, wrapped DEK, nonce, ciphertext
    Note over V,D: Read
    D-->>V: stored record
    V->>K: unwrap, with context rebuilt from the request
    K-->>V: DEK
    V->>V: open, verify tag, then use
```

Three beliefs this system disproves:

| Belief | Counterexample here |
| --- | --- |
| "It's encrypted, so it can't be tampered with." | Encryption alone promises no integrity. Even a tagged record could be moved (D2). |
| "256-bit keys make it safe." | A 512-bit secret would repair **none** of the seven findings. |
| "We use TLS, so the message is authentic end to end." | TLS protects one connection between its two endpoints. The proxy ends it, and `payout` sees only what is passed on. |

---

### Faded Example

**LabLink** is a patient portal. Its endpoint for incoming lab results is reachable from the internet. Patient IDs have four digits.

```python
# F1: download tickets given to logged-in patients
def make_ticket(patient_id):
    iv = os.urandom(16)
    data = pkcs7_pad(f"patient={patient_id};doc=labs".encode())
    return iv + cbc_encrypt(KEY, iv, data)

def read_ticket(ticket):
    return parse(pkcs7_unpad(cbc_decrypt(KEY, ticket[:16], ticket[16:])))

# F2: portal sends records to the hospital
ctx = ssl.create_default_context()
ctx.check_hostname = False          # "names didn't match in staging"
conn = ctx.wrap_socket(sock, server_hostname="records.hospital.example")

# F3: portal accepts results from the lab
def accept_result(msg):
    key_bytes = http_get(msg["header"]["key_url"])
    public_key = Ed25519PublicKey.from_public_bytes(key_bytes)
    public_key.verify(msg["signature"], msg["body"])
    store(json.loads(msg["body"]))
```

#### F1: fully worked

- **Layer:** primitive (CBC used with no authentication).
- **Attack:** patient 1041 wants patient 1042's results. In `patient=1041`, the final `1` is byte 11 of the first block, counting from 0. CBC XORs the IV into that block after decryption. So XOR IV byte 11 with $\texttt{0x31} \oplus \texttt{0x32} = \texttt{0x03}$, and the ticket now reads `patient=1042`.
- **Root cause:** CBC is malleable. Encryption hid the ID but did not protect it.
- **Repair:** use AEAD with a new key, a purpose label, and an expiry. Also require the ticket's patient to match the logged-in patient.

```python
TICKET_AAD = frame(b"lablink/ticket/v2", b"portal")

def make_ticket(patient_id):
    body = frame(patient_id.encode(), str(int(time.time()) + 300).encode())
    nonce = os.urandom(12)          # rotate TICKET_KEY within its message budget
    return nonce + AESGCM(TICKET_KEY).encrypt(nonce, body, TICKET_AAD)

def read_ticket(ticket, session_patient_id):
    body = AESGCM(TICKET_KEY).decrypt(ticket[:12], ticket[12:], TICKET_AAD)
    patient_id, expires = unframe(body)
    if time.time() > int(expires) or patient_id.decode() != session_patient_id:
        raise Rejected()
    return session_patient_id
```

#### F2 and F3: your turn

> [!question] Fill in the blanks  
> **F2.** Attack: someone on the network path presents a valid, publicly trusted certificate for *their own* domain, and the portal accepts it.
>
> - Layer: ______
> - Root cause: ______
> - Repaired code: ______
>
> **F3.**
>
> - Layer: ______
> - Attack: ______
> - Root cause: ______
> - Repaired code: ______
>
> **Ranking.** Order F1, F2, F3 and give the access and gain for each.

> [!check]- Answer & Why  
> **F2**
>
> - *Layer:* protocol.
> - *Root cause:* the chain is still checked, but the name is not. "Signed by a trusted CA" answers "is this a real certificate?", not "is this the hospital?"
> - *Repair:* delete the override, and fix the staging certificate so its Subject Alternative Name matches.
>
> 
>
```python
ctx = ssl.create_default_context()    # checks chain and name
conn = ctx.wrap_socket(sock, server_hostname="records.hospital.example")
```
>
> **F3**
>
> - *Layer:* protocol (key distribution).
> - *Attack:* the attacker generates a key pair, hosts the public key, signs a false result, and puts their URL in the header. Verification succeeds.
> - *Root cause:* the message chose the key that judges it. The signature proves only that the sender holds *some* private key. There is also no purpose, audience, or replay check.
> - *Repair:* pin trusted keys and sign the context. The lab's signing code must change to match.
>
> 
>
```python
def accept_result(msg):
    h = msg["header"]
    public_key = TRUSTED_LAB_KEYS.get(h["kid"])   # distributed in advance
    if public_key is None:
        raise Rejected()
    signed = frame(b"lablink/result/v1", b"portal", h["kid"].encode(),
                   h["msg_id"].encode(), msg["body"])
    public_key.verify(msg["signature"], signed)   # raises on failure
    results.insert_if_new(h["msg_id"], msg["body"])
```
>
> **Ranking**
>
> 1. **F3:** needs only internet access; gains the power to forge medical results.
> 2. **F1:** needs one patient account; can read other patients' results.
> 3. **F2:** needs a network position plus a certificate; reads and alters records in transit.
>
> Putting F1 first is defensible if mass disclosure is judged the greater harm. State that reasoning. F2 ranks last because it needs the most access.

---

### Boundary Conditions & Failure Modes

| Limit of the procedure | What goes wrong | What to do |
| --- | --- | --- |
| Deployment is invisible in code | A header check looks safe, but the port is open | Ask for proxy and network settings; mark unproven claims "unverified", not "passed" |
| Missing code | No line exists to flag replay or revocation | Audit from the promise table too |
| A trusted service is compromised | A stolen `intake` key can order payments despite mTLS | State the non-guarantee; require end-to-end signatures or approval limits |
| Database rollback | An older valid record for the *same* landlord still opens | Keep a current version number somewhere the writer cannot change, and bind it |
| Same-machine attacker | A process beside `payout` can connect to 127.0.0.1 | State it; restrict who can run on that host |
| Tests pass | Timing leaks and nonce reuse rarely fail functional tests | Trace comparisons and nonce sources by reading; test rejection paths |
| Deployment changes | An old ranking becomes wrong | Re-rank when exposure or trust changes |
| Novel cryptography or custom protocol | These four passes cannot establish its security | Escalate to a specialist, or replace it with a standard construction |

An audit that finds nothing means "I found nothing with these questions and this evidence". It is not proof of safety.

---

### Exit Check (Unassisted Problem & Transfer)

Close your notes. Do not consult library documentation or cheat sheets. Write your full answer before opening the key.

> [!question] Unassisted problem: cold-chain readings  
> Refrigerated trucks send temperature readings through a **message broker** (another company's server that stores and forwards messages) to your warehouse.
>
> **Requirements**
>
> - R1: the broker must not read readings.
> - R2: you must show an outside inspector that a stored reading came from a particular truck and was not altered.
> - R3: trucks may be offline for 3 days, then upload a backlog.
> - R4: keep each customer's data up to 7 years, but erase it on request.
>
> **Existing code.** Each truck runs `random.seed(truck_id)` at boot.
>
> 
>
```python
SHARED_KEY = hashlib.sha256(b"truck-fleet-2024").digest()   # all trucks

def send(truck_id, reading):
    nonce = random.randbytes(12)
    ct = AESGCM(SHARED_KEY).encrypt(nonce, json.dumps(reading).encode(), None)
    tls_post(BROKER, {"truck": truck_id, "blob": nonce + ct})

def receive(msg):
    blob = msg["blob"]
    body = AESGCM(SHARED_KEY).decrypt(blob[:12], blob[12:], None)
    store(msg["truck"], json.loads(body))
```
>
> **Deliver:** (a) the construction, (b) a key lifecycle, (c) findings with attack, root cause, repair, and ranking, (d) what your design does not guarantee.

> [!check]- Answer & Why  
> **(a) Construction**
>
> 
>
```python
# truck
record = frame(b"coldchain/reading/v1", b"warehouse", truck_id, sign_kid,
               seq, taken_at, reading)
sig = signing_key.sign(record)                       # Ed25519
aad = frame(b"coldchain/transport/v1", truck_id, enc_kid)
nonce = os.urandom(24)
blob = xchacha_seal(truck_enc_key, nonce, frame(record, sig), aad)
send_over_mtls(truck_id, enc_kid, nonce, blob)

# warehouse, in this order; any failure stops processing
# 1. look up the key by (truck_id, enc_kid) from the header
# 2. rebuild aad and open the blob
# 3. require signed truck_id == header truck_id, and check label and audience
# 4. verify the signature with the key registered to that truck
# 5. atomically insert (truck_id, seq) under a unique constraint
# 6. store record and signature under envelope encryption, per-customer KEK
```
>
> - **Signature, not HMAC (R2):** the warehouse holds any HMAC key, so it could have invented the reading. It cannot sign without the truck's private key.
> - **Both AEAD and mTLS (R1):** mTLS ends at the broker; AEAD continues to the warehouse.
> - **No 5-minute freshness window (R3):** it would discard genuine backlog. Use permanent sequence-number deduplication and flag implausible times. The truck must durably reserve sequence ranges, so a restart does not reuse them.
> - **Random 24-byte nonce:** restarts need no nonce counter, given a secure random generator.
> - **Per-customer KEK (R4):** destroying it makes that customer's records and backups unreadable. Purge cached DEKs and any plaintext copies too.
>
> **(b) Lifecycle** (periods are example choices)
>
| Key | Home and rotation | If compromised |
| --- | --- | --- |
| Truck signing key | Generated on the truck, never leaves; public key enrolled over an authenticated channel; yearly. Retain old public keys 7 years | Revoke the ID; mark readings since suspected theft as untrusted |
| Truck encryption key | Random, one per truck; on truck, and wrapped by a KMS KEK at warehouse; 90 days, old one decrypt-only past the longest backlog | Replace; assume exposed traffic was read |
| Truck mTLS key | On truck; certificate outlives the offline gap, renewed automatically | Revoke at broker |
| Customer KEK | KMS; yearly version with re-wrap; destroy on erasure | Restrict access, review log, re-encrypt |
>
> **(c) Findings, ranked**
>
| Rank | Finding (layer) | Attack | Root cause | Repair |
| --- | --- | --- | --- | --- |
| 1 | Guessable key (key) | Broker guesses strings, hashes each, and tests against one tag; reads and forges everything | Fast unsalted hash of a low-entropy string | Random per-truck keys |
| 2 | No replay check (protocol) | Broker resends a cold reading to fill a dropped warm period | No unique message identity | Signed `seq`, atomic dedup |
| 3 | Truck ID unauthenticated (composition) | Broker relabels one truck's reading as another's | ID outside the tag | Bind it in signature and AAD |
| 4 | Predictable nonces (primitive) | Same sequence after each reboot; XOR of ciphertexts leaks XOR of readings; forgery | Seeded non-cryptographic generator | `os.urandom` |
| 5 | Fleet-wide key (key) | Extract it from one truck; impersonate all | No blast-radius limit | Per-truck keys |
>
> Separately, **R2 is unmet by design**: a shared symmetric key cannot show which truck wrote a reading.
>
> Arithmetic for rank 1: if there are $10^8$ plausible strings and the attacker tries $10^9$ per second, the search takes at most $0.1$ s. The 256-bit key length is irrelevant. These figures are illustrative.
>
> **(d) Non-guarantees:** a signature does not show the sensor told the truth. A stolen truck can sign false readings. The broker can still delay or drop messages (watch for sequence gaps), and it sees message sizes and timing. After erasure, you can no longer prove anything about the erased readings.

> [!question] Transfer: a case with no conversation  
> A device downloads software updates from a third-party mirror (a copy server). It fetches `update.bin` and `update.sha256` over verified HTTPS, and installs if the hash matches. A colleague says: "SHA-256 plus HTTPS. Done." Run the four passes and redesign it.

> [!check]- Answer & Why
>
> - **Primitive:** SHA-256 is fine for detecting change against a *trusted* value.
> - **Composition:** the file and its hash come from the same untrusted place. A mirror replaces both. Anyone can compute a hash, so it proves no authorship.
> - **Key:** there is no key at all, so nothing identifies the vendor.
> - **Protocol:** HTTPS authenticates the mirror, not the vendor. An old, genuine but vulnerable release can also be served again.
>
> **Redesign:** the vendor signs, with Ed25519, a manifest holding a purpose label, device model, version, file hash, and expiry. The private key stays offline or in a hardware security module. The device pins the public key, with a planned second key for rotation. It verifies the signature first, then model and expiry, requires a version newer than the installed one, checks the file hash, and only then installs. Any failure means no installation.
>
> **Remaining limits:** a mirror can withhold updates until the signed expiry reveals staleness, the expiry check needs a trustworthy clock, and theft of the signing key defeats the scheme until devices are moved to a new one.

---

### Retention Anchors

**Order of work:** promises → four passes (primitive, composition, key, protocol) → attack, cause, repair → replay the attack → rank → state non-guarantees.

| When you see | Ask |
| --- | --- |
| `encrypt(...)` | Where does the nonce come from, and does its state live as long as the key? |
| AAD of `None` | Can this ciphertext be moved somewhere else? |
| CBC or other unauthenticated mode | What happens if I flip one bit? |
| `==` or `!=` on a tag | Is the comparison constant-time? |
| A valid tag or signature | Fresh? For this purpose and audience? Who chose the key? |
| `verify=False`, `check_hostname=False`, custom trust callback | Who could now impersonate the peer? |
| An identity header | Who is able to write it? |
| A secret made from a string | How many guesses does its origin allow? |
| A proxy or broker | Which promises end at this hop? |

**Invariants**

- One (key, nonce) pair, one message.
- Verify before you act on anything.
- The receiver chooses the trusted key, expected name, and expected context.
- Every key has a purpose, a home, an end, and a compromise plan.

**Error traps**

- "Standard library and 256-bit key, so probably safe." Those settle part of pass 1 only.
- Stopping at the first serious bug. Planted and real bugs are interleaved.
- Ranking by how frightening the code looks instead of by attack.
- Fixing the code and forgetting the data already exposed or altered.
- Calling an unchecked deployment assumption a pass.
