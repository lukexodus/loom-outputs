## Broken Snippet: One Key for Everything

An invoicing service is used by many small businesses. Each business is a **tenant**: one customer sharing your system with other customers, who must stay walled off from them. Each tenant has its own account with a payment company (the **provider**), which sends your server a webhook when an invoice is paid.

```python
APP_KEY = load_secret("APP_KEY")     # 32 bytes from a secure random generator

# Job 1: encrypt customer records, for every tenant (AES-256-GCM)
def save_record(tenant_id, record_id, plaintext):
    nonce = random_bytes(12)
    aad = encode([tenant_id, record_id])          # length-prefixed fields
    return nonce + aead_seal(APP_KEY, nonce, plaintext, aad)

# Job 2: check "invoice paid" webhooks, for every tenant
def handle_webhook(raw_body, tag):
    expected = hmac_sha256(APP_KEY, raw_body)
    if not constant_time_equal(expected, tag):
        raise Rejected()
    apply_payment(raw_body)

# Setup guide shown to every tenant:
# "Paste this value (APP_KEY) into your provider dashboard so it can sign webhooks."
```

The key is strong, nonces are random, context is bound, and the tag check runs in constant time. The system is still badly broken.

---

### Advance Organizer

The last few units asked whether an attacker can **guess** a secret. This unit asks a different question: **what happens when a key is used in many places, or gets out?** It decides how many keys a design needs. The next unit, on HKDF, takes up how to produce keys.

Three refreshers:

- **Composition order:** encrypt first, MAC the ciphertext, verify before decrypting, and use separate encryption and MAC keys.
- **Associated data (AAD):** this is unencrypted context covered by the authentication tag, so opening with different context fails.
- **Nonce budget:** with random 96-bit nonces, one key should seal at most about $2^{32}$ messages, which keeps the chance of any nonce repeating below $2^{-32}$.

> [!question] Entry Prediction  
> Mallory is a paying customer (tenant B). She followed the setup guide, so she has seen `APP_KEY`. Later she also obtains a leaked copy of your database. What can she do?
>
> 1. Forge webhooks for her own account only.
> 2. Forge webhooks for any tenant, but read no records.
> 3. Forge webhooks for any tenant **and** read every tenant's records.
> 4. Neither, because nonces are random and AAD names the tenant.

> [!check]- Answer & Why  
> **Option 3.** HMAC uses the same secret to make and to check a tag, so Mallory can make tags your server accepts for any body. The same bytes are the decryption key. Each nonce is stored in front of its ciphertext, and the AAD is built from IDs that are not secret. Random nonces and AAD do their own jobs correctly, but neither one hides anything from a person who holds the key.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: trace what fails

**Failure 1: the wrong people get power.** The webhook job *requires* sharing a key with an outside party. Because that key also encrypts records, every tenant received the power to decrypt every other tenant's ciphertexts. A tenant who can also write to the database can forge records, because an AEAD tag only shows that *some key holder* made the ciphertext.

**Failure 2: one leak reaches everything.** Suppose nobody is malicious, but one tenant's provider account is broken into. The thief gets `APP_KEY`, and with it every job for every tenant.

**Failure 3: everyone shares one budget.** The nonce limit is counted **per key**, not per tenant. Take 4,096 ($2^{12}$) tenants, each saving $2^{21}$ records (about 2 million). Use pairs $\approx n^2/2$, and chance $\approx$ pairs $\div 2^{96}$.

| Design | Messages per key | Chance of a nonce repeat |
| --- | --- | --- |
| One shared key | $2^{33}$ | $2^{65}/2^{96} = 2^{-31}$, over budget |
| One key per tenant | $2^{21}$ | $2^{-55}$ per key, about $2^{-43}$ across all 4,096 keys |

The traffic is identical, yet the separated design has a chance of a repeat 4,096 times smaller.

**Failure 4: jobs interfere with each other.** Suppose a second program is added that also seals data with `APP_KEY`, using a counter nonce starting at 0, while the first program does the same. Each counter is correct on its own. Together they use the same (key, nonce) pair twice, which causes keystream reuse and enables forgery under AES-GCM.

#### Representational: draw what each key reaches

```mermaid
flowchart LR
    subgraph ONE["Broken: one key"]
        K(["APP_KEY leaks"])
        K --> A1["A: records"]
        K --> A2["A: webhooks"]
        K --> B1["B: records"]
        K --> B2["B: webhooks"]
    end
    subgraph SEP["Separated: B's webhook key leaks"]
        K1(["Key: A records"]) --> C1["A: records (safe)"]
        K2(["Key: A webhooks"]) --> C2["A: webhooks (safe)"]
        K3(["Key: B records"]) --> C3["B: records (safe)"]
        K4(["Key: B webhooks LEAKS"]) --> C4["B: webhooks (exposed)"]
    end
```

#### Abstract: name the ideas

- **Cross-purpose reuse:** one key does two different jobs (here, encrypting records and checking webhooks).
- **Cross-tenant reuse:** one key serves two parties who should be walled off from each other.
- **Blast radius:** everything an attacker can read or forge, and whose it is, if one particular key leaks.
- **Key separation:** each job, for each tenant, gets its own **independent** key. Independent means generated separately, so knowing one tells you nothing about another.

> **Invariant:** one key, one job, one tenant. Only those who must do that job for that tenant may hold it.

With $J$ jobs and $T$ tenants, you need $J \times T$ keys. In exchange, one leaked key exposes one cell of the grid instead of all $J \times T$ cells.

---

### First-Principles Mechanism & Misconceptions

#### Why it works

A key is a **capability**: holding the bytes *is* the permission. The algorithm cannot tell who is using them or what you meant them for. So every use you attach to a key is handed to every holder of that key, and to every thief.

#### Worked Example: list the keys that should exist

The invoicing service has three tenants (A, B, C) and three jobs: encrypting records, checking webhooks, and sealing the token inside "unsubscribe" email links.

| Step | Action | Why |
| --- | --- | --- |
| 1 | List every job that uses a key: records, webhooks, unsubscribe tokens. | A job you fail to list will quietly borrow an existing key. |
| 2 | List who must be walled off: A, B, C. | These are the boundaries a leak must not cross. |
| 3 | Make one key per combination: $3 \times 3 = 9$. | Each key then has exactly one meaning. |
| 4 | Write down each key's holders. | A's webhook key is held by your server and A's provider account. A's record key is held by your server only. |
| 5 | Write down each blast radius. | A's webhook key leaking lets a thief forge A's payment notices. It reads no records and touches no other tenant. |

The repaired code chooses a key by job and tenant:

```python
def save_record(tenant_id, record_id, plaintext):
    key = lookup_key("records", tenant_id)
    nonce = random_bytes(12)
    aad = encode(["records", tenant_id, record_id])
    return nonce + aead_seal(key, nonce, plaintext, aad)

def handle_webhook(url_tenant_id, raw_body, tag):   # each tenant has its own URL
    key = lookup_key("webhook", url_tenant_id)
    if not constant_time_equal(hmac_sha256(key, raw_body), tag):
        raise Rejected()
    apply_payment(url_tenant_id, raw_body)          # same tenant that chose the key
```

`apply_payment` must change only the invoices of the tenant passed to it. The setup guide now shows each tenant only that tenant's webhook key.

#### Misconception: "Reusing a strong key is harmless"

**Predict.** A server seals a user ID into two things with the same 256-bit key: the link in an unsubscribe email, and the **session cookie** (the value a browser sends back to prove who is logged in). The key never leaks. Is there a problem?

```python
unsubscribe_token = nonce1 + aead_seal(APP_KEY, nonce1, user_id, b"")
session_cookie    = nonce2 + aead_seal(APP_KEY, nonce2, user_id, b"")
```

> [!question] Commit before opening  
> Someone forwards you their newsletter, unsubscribe link included. What could you try?

> [!check]- Answer & Why  
> **Refute:** paste the token from the link in as your session cookie. The server opens it, the tag verifies, out comes their user ID, and you are logged in as them. You guessed nothing, stole no key, and broke no algorithm. The server simply cannot tell the two kinds of sealed value apart.
>
> **Repair:** use separate keys for the two jobs. Also put the job's name in the AAD, as a second check.

Strength answers only "can someone guess this key?" A 256-bit key that does five jobs is as hard to guess as before, and exposes five jobs when it leaks.

#### Boundary conditions

- **Many messages under one key is normal.** One tenant's record key sealing many records is the same job for the same tenant. Stay within the nonce budget.
- **AAD and separate keys do different work.** AAD makes *your honest code* reject a swapped ciphertext. It does nothing to restrain someone holding the key, who can supply any AAD.
- **Separation is not break-in protection.** If an attacker takes over a server that can fetch all nine keys, all nine are exposed. The smaller blast radius applies to leaks of *some* keys.
- **Environments count as walls too.** Your test system (often called *staging*) and your live system need different keys, or a leak from testing reaches real customers.
- **HTTPS does not replace the webhook key.** It protects the connection, but anyone can open an HTTPS connection to your public address. The HMAC tag is what shows the sender holds the expected secret.
- **Precision about algorithms.** I know of no practical attack that arises *only* from giving the same bytes to AES-GCM and HMAC-SHA-256. That is no safety proof, and the harms above happen regardless.

---

### Contrasting Cases

| Case | Reuse type | What fails | Fix |
| --- | --- | --- | --- |
| One AEAD key for unsubscribe tokens and session cookies | Cross-purpose | A value from one job is accepted by the other | Separate keys, plus job name in AAD |
| One record key for all tenants, tenant ID in AAD | Cross-tenant | Swaps are rejected, but one leak exposes everyone and the nonce budget is pooled | One key per tenant, keep the AAD |
| One webhook key for two different providers | Cross-party | Either provider can forge the other's messages | One key per provider |
| **Non-example:** one tenant's record key seals 10,000 records with random nonces | None | Nothing from separation; this is within budget | Keep as is |
| **Non-example:** two copies of one program do the same job with one key, each with a unique writer ID in its nonce | None | Nothing, provided the writer IDs never collide | Keep as is |

#### Faded Example

A clinic system serves two clinics, North and South. It encrypts uploaded files, checks result notices sent by each clinic's own lab (using HMAC), and seals tokens for file download links.

> [!question] Complete the key list  
> Two rows are done. Add the rest, with holders and blast radius.
>
| Key | Holders | If it leaks |
| --- | --- | --- |
| North files | Clinic system | North's file ciphertexts become readable and forgeable |
| North lab notices | Clinic system, North's lab | North's result notices can be forged |
| ? | ? | ? |

> [!check]- Answer & Why  
> There are $3 \times 2 = 6$ keys, so four rows are missing.
>
| Key | Holders | If it leaks |
| --- | --- | --- |
| North download tokens | Clinic system | North download links can be forged |
| South files | Clinic system | South's file ciphertexts become readable and forgeable |
| South lab notices | Clinic system, South's lab | South's result notices can be forged |
| South download tokens | Clinic system | South download links can be forged |
>
> A lab holds only its own clinic's notice key, because that is all its job needs. Download tokens get their own keys so that no other sealed value can pass as a link.

---

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Name four distinct things that can go wrong when one key encrypts data, checks webhooks, and serves every tenant.

> [!check]- Answer & Why
>
> 1. An outside party who needs the key for one job gains the others.
> 2. One leak exposes all jobs and tenants.
> 3. All traffic draws on one nonce budget.
> 4. Jobs interfere: values are accepted in the wrong place, or separate nonce counters repeat.
>
> The common cause is that the key carries every use to every holder.

> [!question] 2. Discrimination  
> Which of these are harmful reuse?  
> (a) One key for both staging and live data.  
> (b) One tenant's record key used for a million records with random nonces.  
> (c) One key to encrypt backups and to check an outside partner's webhooks.

> [!check]- Answer & Why  
> **(a) and (c).** In (a), a leak from testing reaches live data. In (c), the partner can open backup ciphertexts it obtains. (b) is one job for one tenant, and a million is about $2^{20}$, far below $2^{32}$. The number of uses alone is not the problem when it stays within budget.

> [!question] 3. Novel transfer  
> 500 smart door locks share one HMAC key with a server. The server sends tagged commands such as `unlock front`. A lock replies with a tagged report in the same format, `unlock front`, meaning "done". Give the blast radius of opening up one lock and extracting its key, find a second flaw that needs no extraction, and list the keys that should exist.

> [!check]- Answer & Why  
> **Blast radius:** the attacker can forge commands to all 500 locks and reports from all of them.
>
> **Second flaw:** a captured report can be sent back to the lock as a command, and its tag verifies. This is called *reflection*, and it is cross-purpose reuse.
>
> **Keys:** a command key and a report key for each lock, $2 \times 500 = 1{,}000$ keys. Each lock holds only its own two. Here each lock is a separate wall, just as a tenant is. The server holds all 1,000, so a server break-in is still total.

> [!question] 4. Audit  
> Each tenant has a separate webhook key. Find the bug.
>
> 
>
```python
def handle_webhook(url_tenant_id, raw_body, tag):
    key = lookup_key("webhook", url_tenant_id)
    if not constant_time_equal(hmac_sha256(key, raw_body), tag):
        raise Rejected()
    event = parse(raw_body)
    mark_paid(event["tenant_id"], event["invoice_id"])
```

> [!check]- Answer & Why  
> The URL chooses the key, but the body chooses whose invoice changes. Tenant B signs a body naming tenant A with B's own key and sends it to B's URL. The tag is valid, and A's invoice is marked paid.
>
> **Fix:** call `mark_paid(url_tenant_id, ...)`, require that the invoice belongs to that tenant, and reject a body that names a different one. Separate keys help only if the code keeps the action inside the boundary of the key that verified it.

> [!question] 5. Spiral link: budget and context  
> 256 tenants each seal $2^{26}$ messages with random nonces. Compare one shared key with one key per tenant. Then say whether putting the tenant ID in the AAD changes the shared-key result.

> [!check]- Answer & Why  
> **Shared:** $n = 2^{34}$, pairs $\approx 2^{67}$, chance $\approx 2^{-29}$. This is over the $2^{-32}$ budget.
>
> **Separate:** each key has pairs $\approx 2^{51}$ and chance $\approx 2^{-45}$. Across 256 keys that is about $2^{-37}$.
>
> **AAD changes nothing here.** A nonce repeat depends on the (key, nonce) pair, and different AAD does not give a different keystream. Likewise, the separate encryption and MAC keys you used for Encrypt-then-MAC were one case of today's rule: one key, one job.

---

### Retention Anchors

**Primitives**

- **Key separation:** one independent key per job per walled-off party.
- **Blast radius:** what one leaked key lets an attacker read or forge, and whose.
- **Reuse to hunt for:** across jobs, tenants, partners, devices, directions, and environments.

**Causal edges**

- Shared HMAC key → the other party can create tags, not only check them.
- That key also encrypts → that party can decrypt.
- One key for many tenants → one leak reaches all, and one nonce budget is pooled.
- One key for many jobs → a value from one job may be accepted by another.
- Separate keys, but the action ignores which key verified → the wall is bypassed.

**Refuted**

- "A strong key is safe to reuse." Strength resists guessing, not misuse or leaks.
- "AAD makes separate keys unnecessary." AAD does not restrain a key holder or enlarge a nonce budget.
- "A valid AEAD tag proves *our server* wrote it." It shows only that a key holder did.

**Audit question to carry forward:** *If these exact key bytes leaked, what could be read or forged, and for whom?*
