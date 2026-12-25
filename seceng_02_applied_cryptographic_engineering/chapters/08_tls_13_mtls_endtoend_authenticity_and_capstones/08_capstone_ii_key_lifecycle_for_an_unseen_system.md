## Capstone II: Key Lifecycle for an Unseen System

### Advance Organizer

**Where you are.** In Capstone I you turned a requirement into a construction. In this unit you make that construction survivable: keys get replaced, leak, expire, and must sometimes be destroyed.

**What you already have**

- **Compromise response and crypto-shredding:** contain, work out what was exposed, replace keys, and destroy a key when its ciphertext must become unreadable.
- **Message-key publishing:** distribute a new public key before using it, overlap with the old one, and remove a stolen one immediately.
- **Private CA:** an offline root vouches for an intermediate, which issues short-lived certificates automatically.
- **Capstone I:** requirement first, then threats, then construction.

**Problem solved.** An engineer on call at 3 a.m., who did not design your system, must be able to answer "this key leaked, what now?" from a page you wrote earlier.

This unit adds two tools:

| New term | Plain meaning |
| --- | --- |
| **Key inventory** | A table with one row for every key, recording where it comes from, what it covers, who can use it, its states, how to replace it, and what to do if it leaks |
| **Rotation and compromise runbook** | A written, ordered procedure for replacing a key, where each step has a check that must pass before the next |

---

> [!question] Entry Prediction  
> A service encrypts every stored document with one 32-byte AES-GCM key read from an environment variable. Stored records contain only `nonce + ciphertext`. The team says, "The cryptography works. We'll add key management next quarter."
>
> Next quarter the key leaks. They put a new key in the variable and restart. **Predict:** what happens to old documents, and what happens to the attacker's ability to read copies already stolen?

> [!check]- Answer & Why  
> **Old documents stop opening.** Each one needs the old key, and nothing in a record says which key made it. The new key fails the tag check.
>
> **The attacker loses nothing.** Stolen ciphertext still opens with the stolen old key. Changing your variable cannot reach their copy.
>
> **Why it matters:** replacing a key needs things built into the *stored data* (a key identifier) and the *code* (the ability to read old and write new). Those are design decisions, and data written without them has to be migrated later.

---

### Concrete-to-Abstract Model

#### The shipped system

**PayslipVault** is an invented service used throughout this unit. Employers (tenants) upload payslips, a payment provider sends "invoice paid" webhooks, and the service calls an internal payroll service. Its tests all pass.

```python
MASTER_KEY = bytes.fromhex(os.environ["APP_KEY"])  # 32 bytes, never changed
counter = Counter(start=0)                         # held in memory

def store_payslip(doc_id, pdf):
    nonce = counter.next()                                      # (1)
    db.put(doc_id, nonce + aes_gcm_seal(MASTER_KEY, nonce, pdf, aad=b""))

def read_note(doc_id):
    blob = db.get(doc_id + ":note")                             # (2)
    try:
        return unpad(aes_cbc_decrypt(MASTER_KEY, blob[:16], blob[16:]))
    except PaddingError:
        return http_error(400, "bad padding")

def on_webhook(headers, raw_body):
    good = hmac_sha256(MASTER_KEY, raw_body)                    # (3)
    if headers["X-Signature"] == good.hex():
        mark_paid(raw_body)

def call_payroll(url, data):
    return http_post(url, data, verify_server_cert=False)       # (4)
```

#### What is broken

| Line | Failure | Repair | What an inventory would reveal |
| --- | --- | --- | --- |
| (1) | The counter restarts at 0, and every server instance has its own 0, so nonces repeat under one key. Empty AAD also lets ciphertexts be swapped between records. | Fresh data key per write; bind record context | The key outlives the nonce counter |
| (2) | CBC has no tag. Edits go undetected, and the distinct error creates a padding oracle. | AEAD; one generic failure | One key serves two algorithms |
| (3) | `==` can stop at the first mismatch and leak timing. There is no replay defense. | Constant-time compare; timestamp and message ID | **The payment provider holds the key that decrypts every payslip** |
| (4) | Any interceptor can impersonate payroll. | Validate the chain and expected name; use mTLS | Nobody chose or recorded a trust anchor |

The inventory does not catch everything. The timing leak and replay gap are code bugs that must be fixed in code.

#### Why the nonce line is fatal

AES-GCM encrypts by XORing plaintext with a keystream $S$ determined by the key and nonce. Repeat both and $S$ repeats:

$$
C_1 \oplus C_2 = (P_1 \oplus S) \oplus (P_2 \oplus S) = P_1 \oplus P_2
$$

The key cancels out of the result. Reuse also exposes the material protecting the tags, which enables forgeries. The invariant is that **no (key, nonce) pair is ever used twice**, across restarts, restores, and all machines.

#### From snippets to guarantees

A correctly used **AEAD** promises two things:

- **Secrecy against chosen ciphertexts (IND-CCA).** An attacker picks two equal-length messages and receives the encryption of one. Even after asking you to decrypt *other* ciphertexts, they cannot tell which one it was.
- **Ciphertext integrity.** They cannot produce any new ciphertext that your `open` accepts.

Both promises have conditions: the key stays secret, nonces never repeat, and you supply the right context. **The inventory records who keeps the key conditions true, and the runbook says what to do when one fails.**

#### Deriving the key hierarchy

Ask of each proposed key: *if this leaks or must be destroyed, what should be affected, and what must not be?*

1. Payslips, webhooks, and connections have different purposes and holders, so they get **separate keys**.
2. An employer who leaves must become unreadable without affecting others, so each tenant gets its own **KEK** (key-encryption key), non-exportable inside a KMS (key management service).
3. One exposed data key should reveal one document, and nonce budgets should never accumulate, so each write gets a fresh **DEK** (data encryption key), wrapped by the tenant KEK.

Why not derive tenant keys from one root with HKDF? Anyone holding the root can recompute them, so you could not destroy one tenant's key while keeping the root. **Crypto-shredding needs independently generated keys.**

```mermaid
flowchart TD
    subgraph KMS["KMS: KEKs never leave"]
        KA["Tenant A KEK v3"]
        KB["Tenant B KEK v1"]
    end
    subgraph DB["Database: safe to store"]
        WA1["Wrapped DEK 1 + ciphertext 1"]
        WA2["Wrapped DEK 2 + ciphertext 2"]
        WB1["Wrapped DEK 3 + ciphertext 3"]
    end
    KA -->|wraps| WA1
    KA -->|wraps| WA2
    KB -->|wraps| WB1
    APP["App identity: may request unwrap, logged"] --> KMS
```

Read the arrows as blast radius: destroying Tenant A's KEK reaches documents 1 and 2, never 3. Note the app identity at the bottom. An attacker who steals it can *use* KEKs without ever extracting them.

#### The states each key version moves through

```mermaid
stateDiagram-v2
    [*] --> PreActive
    PreActive --> Active: readers ready
    Active --> DecryptOnly: successor takes over writes
    Active --> Compromised: suspected misuse
    DecryptOnly --> Compromised: suspected misuse
    DecryptOnly --> Destroyed: nothing still needs it
    Compromised --> Destroyed: recovery verified
```

For signing and MAC keys, read "decrypt-only" as **verify-only**. A **cryptoperiod** is how long a version may stay active.

> **Invariant:** no key becomes active until its inventory row is complete, every artifact it protects can be traced to it, and both its exits (planned rotation and compromise) are written and tested.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example A: the tenant KEK

**Step 1: find every secret.** Trace each cryptographic call back to where its key comes from, then list each *purpose*. One variable serving three purposes becomes three rows.

**Step 2: fill the row.**

| Field | Entry | Reason |
| --- | --- | --- |
| Origin | Generated inside the KMS | No human or file ever holds it |
| Scope | One tenant; wraps DEKs only | Limits damage and permits shredding |
| Holder | KMS; the app may request wrap and unwrap | Access can be withdrawn and is logged |
| States | Versioned; active for 1 year (our chosen limit), then decrypt-only | Old records stay readable |
| Rotation | Re-wrap DEKs | Payslip ciphertext need not change |
| Compromise | Contain, scope from logs, re-encrypt exposed records | Re-wrapping alone leaves exposed DEKs valid |

**Step 3: make the data support the row.** Each record stores a header with format version, algorithm ID, tenant ID, KEK version, wrapped DEK, and nonce.

- The **data AAD** binds stable facts in length-prefixed form: format, algorithm, tenant, document ID, document version, and field.
- The data AAD **excludes** the KEK version and wrapped DEK bytes. Re-wrapping changes those, so including them would break every data tag.
- The **wrap context** binds tenant, document ID, and version, and is logged with each unwrap.

**Step 4: write the planned rotation runbook (v3 to v4).** This example manages KEK versions explicitly. Some KMS products rotate internally under one key name without re-wrapping your stored DEKs, so check what yours does.

| Do | Proceed only when |
| --- | --- |
| 1. Create v4 (pre-active) | A test wrap and unwrap succeed under the app's identity |
| 2. Deploy readers that accept v3 and v4 | Every instance is upgraded |
| 3. Make v4 active; v3 decrypt-only | Logs show no new wraps under v3 |
| 4. Re-wrap in resumable batches, never overwriting a newer record | Zero live records name v3 |
| 5. Disable v3, observe, then destroy | No v3 unwraps in the observation window, **and** no backup you may need to restore depends on v3 |

**Step 5: write the compromise runbook** (the app's credential was stolen).

1. **Contain:** revoke the credential and issue a new one through a path the attacker cannot use.
2. **Scope:** list unwrap requests since the earliest possible theft. If logs cannot show which records were touched, assume all that the credential could reach.
3. **Replace:** activate new KEK versions. Mark old ones compromised, usable only by a restricted recovery job.
4. **Repair:** re-encrypt exposed records under **new DEKs**, and re-wrap the rest.
5. **Report:** tell affected tenants. Anything already read stays read.
6. **Close:** verify, then destroy old versions once no needed data depends on them.

**Tenant departure** is a third procedure. Destroy all of that tenant's KEK versions, after checking any waiting period your KMS imposes and letting cached DEKs expire. This does nothing to plaintext exports, search indexes, or copies the tenant's users downloaded.

#### Worked example B: the download-token signing key

PayslipVault issues Ed25519-signed download tokens. They last 15 minutes, verifiers cache public keys for at most 10 minutes, and clocks may differ by 1 minute.

The private key is generated in a KMS that supports Ed25519. It is scoped to one issuer and purpose, the token service alone may request signatures, and verifiers hold only public keys.

| Time | Action | Causal reason |
| --- | --- | --- |
| 10:00 | Publish the new public key | Verifiers must know it before seeing its signatures |
| 10:10 or later | Switch every signer to the new key ID | All caches have refreshed |
| 10:26 or later | Remove the old public key | The last old token (10:10) expires at 10:25, plus 1 minute |

If the switch happens late, the removal time moves with it. Measure from the **last old signature**.

**If the key is stolen, skip the overlap.** Stop signing with it, remove its public key, force verifiers to refresh, and switch to a new key, published through the authenticated channel. Test that a token signed by the old key is now rejected. Legitimate users must request new tokens. That disruption is the price of revocation.

#### Faded step: the webhook secret

> [!question] Complete this row and its two runbooks  
> **Given:** the payment provider generates a random 32-byte secret. It is shared by that provider and your webhook handler only, for one environment. The provider can sign with two secrets during a changeover, and signs a length-prefixed combination of message ID, timestamp, and raw body.
>
> **Write:** (a) its states, (b) ordered rotation steps with a check for each, (c) the response if it leaks, and (d) the order of checks in the handler.

> [!check]- Answer & Why  
> **(a) States:** pre-active (stored by receiver, not yet used by provider), active, verify-only, destroyed. Compromised is the emergency branch.
>
> **(b) Planned rotation**
>
> 1. Obtain the new secret and store it in a secret manager. *Check:* every handler instance has loaded it.
> 2. Accept both old and new. *Check:* a test event under each verifies.
> 3. Provider switches to the new secret. *Check:* real events verify with the new one.
> 4. After the provider's maximum retry delay, stop accepting the old one. *Check:* no recent events needed it, and an old-secret test is rejected. (If retries are re-signed with the current secret, the wait can be shorter.)
>
> **(c) Leak:** have the provider issue a new secret and reject the old one **immediately**, even if some events must be resent. Then compare every "paid" mark since the possible theft against the provider's own records, because the thief could forge valid events.
>
> **(d) Handler**
>
> 
>
```python
def on_webhook(headers, raw_body):
    msg_id, ts = headers["X-Msg-Id"], headers["X-Timestamp"]
    signed = length_prefixed(msg_id, ts, raw_body)
    tag = bytes.fromhex(headers["X-Signature"])
    if not any(constant_time_equal(hmac_sha256(s, signed), tag)
               for s in accepted_secrets()):
        raise Reject
    if abs(now() - int(ts)) > 300:
        raise Reject
    with db.transaction():          # record ID and effect together
        if seen_ids.insert_if_absent(msg_id):
            mark_paid(raw_body)     # parse only after verification
```
>
> **Why:** authenticate first so that untrusted input cannot change state. The timestamp limits how old a replay can be, and the ID stops repeats inside that window. One transaction prevents a crash from recording the ID but losing the payment. Missing or malformed headers raise an error, so nothing is marked paid.

#### The remaining rows

| Key | Origin and holder | Scope and states | Planned rotation | On compromise |
| --- | --- | --- | --- | --- |
| Document DEK | KMS data-key request; plaintext briefly in app memory, wrapped copy in record | One write; encrypts once, then decrypt-only | A new write or re-encryption gets a new DEK | Re-encrypt that record; report disclosure |
| Service TLS key (each side of mTLS) | Generated on the workload; only the certificate request leaves | One workload identity; 24-hour certificate (our choice) | Automatic renewal with a new key; alert on failure | Replace workload under a new identity, remove the old one from the allow-list, stop issuing, revoke |
| Private CA keys | Root offline; intermediate in an HSM (hardware security module) | Certificate issuing only; versioned by certificate validity | Trust the new root alongside the old, reissue, then remove the old | Withdraw trust in the affected CA and reissue everything under it |

#### Closing line (4): what "verify the certificate" means

A certificate is a signed claim that a public key belongs to a name. Each check closes one way that claim can mislead you.

| Check | Question it answers |
| --- | --- |
| Signatures chain to *your chosen* root | Did an authority I trust vouch for this? |
| Validity period | Is the claim current? |
| CA flag, path length, key usage | Was each signer allowed to issue, and is this certificate allowed this role? |
| Subject Alternative Name | Is this the party *I meant* to reach? |
| Revocation policy | Has it been withdrawn, and what if status is unavailable? |
| Handshake signature | Does the peer hold the private key now? |

In mTLS, the server also validates the client's certificate, then checks whether that identity is **authorized** for the requested operation. A valid identity is not automatically a permitted one.

#### Misconception repair: "We can add key management after shipping"

PayslipVault shows why the retrofit is a migration and not an add-on:

- **Records have no key ID.** For CBC notes, even trying each key is unreliable, because without a tag a wrong key can produce output that passes the padding check.
- **The key is already with the provider.** New code does not take it back.
- **Old nonce reuse cannot be undone.** Copies of those ciphertexts keep leaking their relationship.
- **No logs exist from the past.** You cannot scope a theft using records nobody collected.

So the identifier, context binding, access logging, and both runbooks belong in the design before the first real record.

Three related beliefs fail on the same system:

| Belief | Counterexample | Correct rule |
| --- | --- | --- |
| "Encrypted means unaltered" | An attacker can edit CBC IV bits to make chosen changes to the first plaintext block | Integrity needs a tag, MAC, or signature, checked before use |
| "256-bit keys make it secure" | A $2^{256}$ search space is irrelevant when the provider already holds the key and nonces repeat | Strength also depends on origin, holders, usage, and lifetime |
| "It arrived over HTTPS, so it is authentic" | Anyone can open HTTPS to your webhook URL. A proxy may also end TLS and forward the request onward. | TLS protects one connection; the message needs its own MAC or signature to prove its source across hops |

Now apply the method to your Capstone I design: one row per key, including keys held by vendors and certificate authorities, and then both runbooks for each.

---

### Exit Check (Production & Transfer)

> [!question] An unseen system  
> 5,000 field sensors report water levels. Each report passes through a third-party gateway that ends the TLS connection and forwards it to your server. Your server logs when each report arrives and stores it encrypted. A designer proposes one Ed25519 signing key copied to every sensor, saying, "Ed25519 is strong, and TLS protects the trip."
>
> On Tuesday at 14:00, one sensor is reported stolen. It was last seen safe on Monday at 09:00.
>
> 1. **Explain** why the proposal fails, giving the causal chain.
> 2. **Write** the inventory row for your replacement sensor signing key.
> 3. **Write** the compromise steps for the stolen sensor. Which reports do you distrust, and by whose clock?

> [!check]- Answer & Why  
> **1. Why it fails.** One shared key means extracting it from any sensor lets the thief sign as all 5,000. Recovery requires replacing the key on the whole fleet. Signature strength does not help when the private key is physically taken. TLS ends at the gateway, so it cannot prove to your server which sensor produced a report.
>
> **2. Row**
>
| Field | Entry |
| --- | --- |
| Origin | Generated on each sensor, in protected hardware if available |
| Scope | One sensor, signing its reports only |
| Holder | Private key on that sensor; public key in your registry, enrolled through an authenticated process |
| Signed content | Purpose label, sensor ID, key ID, sequence number, time, reading |
| States | Pre-active, active, verify-only, compromised, destroyed (private key erased, public key retired) |
| Planned rotation | Yearly (a chosen limit): enroll new public key, switch sensor, confirm new signatures, retire the old after the maximum offline delay |
| Compromise | Block that key ID; review its reports; enroll a fresh key on replacement hardware |
>
> **3. Compromise steps**
>
> 1. Mark that sensor's key compromised and reject new reports under it. Test the rejection.
> 2. Flag every report under it that **your server received after Monday 09:00** as untrusted. Do not rely on the signed time: the thief holds the key and can backdate it.
> 3. Keep the flagged data for investigation, and recompute any alerts or decisions that used it.
> 4. Install a replacement with a newly generated key. Never copy the old one.
> 5. Record what remains uncertain, including whether theft occurred earlier than the last sighting.
>
> **Why the other 4,999 continue:** each has its own key, so the theft stays within one row.
>
> **What this design still does not guarantee:** a signature shows that the key holder produced a report, not that the water level is true. A tampered sensor can sign false readings. Signing also gives no secrecy from the gateway; hiding readings from it would need encryption from sensor to server as well.

---

### Retention Anchors

**Core primitives**

- **Inventory row:** purpose, origin, scope, holder, states, rotation, compromise.
- **Runbook:** ordered actions, each with a check that permits the next.
- **Envelope encryption:** a KMS-held KEK wraps a fresh DEK; the DEK seals the data with bound context.

**Causal edges**

- Key ID in the data → old keys can be found → rotation is possible.
- Separate keys per purpose and tenant → smaller blast radius.
- Re-wrap → new KEK protection, **same DEK**. Exposed DEK → re-encrypt.
- Independent tenant KEK → can be destroyed → crypto-shredding.
- Publish, switch, wait out the last signature, remove → planned rotation without rejected tokens.
- Stolen key → no courtesy overlap.

**Boundary conditions**

- Rotation protects the future. It does not recover data already stolen.
- A non-exportable key can still be **misused** through stolen access.
- Crypto-shredding does not erase plaintext copies.
- A backup is only restorable while the keys it depends on exist.
- TLS authenticates a connection's endpoints, not a message's whole journey.

**Next:** Capstone III, where you audit a flawed composition unaided.
