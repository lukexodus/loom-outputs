## Key Lifecycle States and Cryptoperiods

### Advance Organizer

You already have two facts that this unit joins together:

- **Many Writers, One Key (ch03.it04):** every server using a key draws from the same nonce space and the same message budget.
- **Designing the Ciphertext Envelope (ch05.it04):** each stored record has a header with a **key ID**, so a reader knows which key opens it.

The key ID lets old and new keys exist side by side. This unit adds the rules for what each key may do. For any key, you should be able to answer three questions:

| Question | Name for the answer |
| --- | --- |
| What stage is it in? | **State** |
| What may it do right now? | **Permitted operations** |
| What event moves it onward? | **Trigger** |

> [!question] Entry Prediction  
> Records are sealed under key `K1`, and each header says `K1`. You create `K2`, point all new writes at it, and delete `K1` the same afternoon. What happens to the existing records? Which key *should* still be allowed to encrypt, and which should still be allowed to decrypt?

> [!check]- Answer & Why  
> Every record with `K1` in its header becomes permanently unreadable, because creating `K2` changes nothing about data already sealed. Only `K2` should encrypt. Both should decrypt. "May encrypt" and "may decrypt" are separate permissions, and this unit is built on that split.

### Chunked Structure & Dual Coding

#### 1. Two broken production snippets

**Broken A: the eager cleanup job**

```python
def rotate():
    old_id = config.current_key_id
    new_id = kms.create_key()
    config.current_key_id = new_id
    kms.destroy_key(old_id)        # "old keys are a liability"
```

This has two failures:

- **Old data is lost.** Records under `old_id` can no longer be opened.
- **The new key is used too soon.** Another server may read a record under `new_id` before it has permission to use that key.

**Broken B: the immortal key**

```python
KEY = load_key("orders-v1")        # years old, "it never leaked"

def save(record, aad):
    nonce = random_bytes(12)
    return seal(KEY, nonce, record, aad)
```

No single line is wrong. The bug is what's missing: nothing counts uses, checks a state, or ever ends this key's service.

#### 2. The five states

First, two plain verbs. **Protect** means applying a key to new data. **Process** means using it on data that was already protected.

| Key type | Protect | Process |
| --- | --- | --- |
| Data encryption key (DEK) | seal | open |
| Key-encryption key (KEK) | wrap | unwrap |
| HMAC key | compute a new tag | verify a tag |

| State | Protect? | Process? | What it means | Moves on when |
| --- | --- | --- | --- | --- |
| **pre-active** | No | No | Exists, not yet in service | Every system that needs it is ready |
| **active** | **Yes** | **Yes** | In full service | A rotation trigger fires, or it is exposed |
| **decrypt-only** | No | **Yes** | Retired from new work, still trusted for old data | Nothing depends on it any more, or it is exposed |
| **compromised** | No | Controlled recovery only | An attacker has, or may have, what they need to misuse it | Recovery is finished |
| **destroyed** | No | No | All copies of the key material are gone | Never (final state) |

(svg_diagram) is not needed here; the arrows are the point:

```mermaid
stateDiagram-v2
    direction LR
    state "pre-active" as Pre
    state "active" as Act
    state "decrypt-only" as Dec
    state "compromised" as Comp
    state "destroyed" as Dead
    [*] --> Pre : generate
    Pre --> Act : all users ready
    Act --> Dec : rotation trigger
    Dec --> Dead : nothing depends on it
    Pre --> Comp : exposure
    Act --> Comp : exposure
    Dec --> Comp : exposure
    Comp --> Dead : recovery finished
    Pre --> Dead : abandoned unused
```

No arrow leads back to **active**. A retired key does not return to service.

Products and standards use different names, so map each one by asking what it permits. NIST (the US standards body) covers key states in SP 800-57 Part 1. Revision 5 calls decrypt-only "deactivated" and also defines a temporary "suspended" state. A draft of Revision 6 was published for comment in December 2025. [csrc.nist.gov](https://csrc.nist.gov/Projects/Key-Management/key-management-guidelines)

#### 3. Enforce the state in code

A state written only in a wiki stops nothing. Check it before every operation, and fail closed.

```python
ALLOWED = {
    "pre-active":   set(),
    "active":       {"protect", "process"},
    "decrypt-only": {"process"},
    "compromised":  set(),     # recovery uses a separate, audited path
    "destroyed":    set(),
}

def require(key_id, operation):
    state = key_registry.state_of(key_id)   # unknown ID raises
    if operation not in ALLOWED.get(state, set()):
        raise KeyStateError(key_id, state, operation)
```

The key registry is the trusted list of key IDs and their states. A key ID read from a header is untrusted input, so an unknown ID must be an error.

#### 4. Cryptoperiod and rotation triggers

A **cryptoperiod** is the span of time a key is authorized for use. It has two parts:

```
|<---- may protect ---->|
K1:  pre  |======== active =======|------ decrypt-only ------|  destroyed
|<------------------ may process ----------------->|

K2:                     pre-active |======== active ========|--- decrypt-only ---
```

**Rotation** means a successor takes over protecting new data. It does **not** mean the old key disappears.

| Trigger | Example | Old key goes to |
| --- | --- | --- |
| **Time** | The planned protect period ends | decrypt-only |
| **Volume** | The message budget is nearly used up, or a counter nears its limit | decrypt-only |
| **Change** | An algorithm is being phased out, or a team or system changes | decrypt-only |
| **Exposure** | The key appears in a log, repository or stolen backup | **compromised** |

Whichever trigger fires **first** wins.

A person leaving needs judgment. If they could copy the raw key, treat it as possible exposure. If the key never leaves the KMS, removing their access may be enough, after you check the audit log.

**"It never leaked" does not cancel rotation:**

- The volume budget runs out whether or not anyone attacks.
- You usually cannot prove that a key never leaked.
- The longer a key protects new data, the more one leak exposes (its blast radius).
- A longer key does not help with volume. AES-256-GCM has the same 96-bit nonce as AES-128-GCM, so random nonces give both the same budget.

#### 5. Worked Example: choosing a cryptoperiod

**Requirement:** 40 servers share one AES-256-GCM data key. Each seals 50 records per second with random 96-bit nonces. Company policy says "rotate yearly."

**Step 1: Find the volume limit.** The accepted limit for random 96-bit nonces is $2^{32}$ seals per key, which keeps the chance of a repeated nonce below $2^{-32}$.  
*Why:* a repeated nonce under one key breaks both secrecy and forgery protection.

**Step 2: Count all writers together.**

$$
40 \times 50 = 2{,}000 \text{ seals per second}
$$

$$
\frac{2^{32}}{2{,}000 \times 86{,}400} \approx 24.9 \text{ days}
$$

*Why:* the budget belongs to the key, not to a server. Counting one server alone gives about 994 days, which is wrong by a factor of 40.

**Step 3: Compare triggers.** Volume (24.9 days) fires long before time (365 days). The yearly policy is unsafe here.

**Step 4: Leave a margin.** Choose 14 days, which is about 2.4 billion seals or 56% of the budget. Also alarm on the actual seal count.  
*Why:* traffic spikes can use up a calendar-based margin early.

**Step 5: Prepare `K2` as pre-active.** Distribute it and permissions, and confirm every reader is ready.  
*Why:* readers must be able to open `K2` records from the moment the first one is written.

**Step 6: Switch.** `K2` becomes active and `K1` becomes decrypt-only. A server with a stale setting now gets `KeyStateError` when it tries to seal with `K1`. It should refresh and use `K2`.

**Step 7: Define the exit for `K1`.** Destroy it only when no live record or retained backup depends on it. Keep its ID, dates and state history for audit.

#### 6. Faded Example: rotating a webhook secret

A sender computes HMAC tags with secret `S1`, and your receiver verifies them. The sender retries failed deliveries for up to 24 hours, reusing the original tag. You are doing a **routine** rotation to `S2`.

> [!question] Fill the blanks
>
> 1. `S2` has been generated and is being installed on both sides. Its state is ______.
> 2. Before the sender computes any tag with `S2`, the receiver must be able to ______.
> 3. After the sender switches, `S1` is in state ______ and permits only ______.
> 4. `S1` can be destroyed when ______.

> [!check]- Answer & Why
>
> 1. **pre-active.** Having a key is different from being allowed to use it.
> 2. **Verify with `S2`.** So the receiver is confirmed ready, `S2` is activated, and only then does the sender switch. Otherwise genuine webhooks are rejected.
> 3. **decrypt-only** (here, "verify-only"), permitting **verification of existing tags**. Your receiver must never compute new tags with it.
> 4. **The 24-hour retry window has passed** since the sender's last use of `S1`, with a margin for delayed processing. No stored data needs `S1`, so its old-key period is days, where an archive's could be years.

### Discriminative Contrast

| Confusable pair | What they share | What separates them |
| --- | --- | --- |
| **decrypt-only** vs **compromised** | No new protection | Decrypt-only is still trusted. With a compromised key, a valid tag no longer proves who made the data. |
| **decrypt-only** vs **destroyed** | Both look "retired" | Decrypt-only still reads old data. Destroyed cannot, ever. |
| **pre-active** vs **active** | The key exists in both | Only an active key may be used. |
| **Cryptoperiod** vs **data retention** | Both are time spans | Cryptoperiod limits key use. Retention says how long data must stay readable. |

Two limits are worth stating plainly:

- **Rotation is not cleanup.** After switching to `K2`, data sealed under `K1` is still under `K1`. If `K1` leaks later, that data is still exposed.
- **Exposure gets no grace period.** In the webhook example, a leaked `S1` stops being accepted at once, even if some genuine retries then fail. Accepting it would also accept the attacker's forgeries.

### Exit Check (Retrieval & Discrimination)

> [!question] 1. The KEK that would not retire  
> You moved `KEK-1` to decrypt-only. An hour later, *new* records still carry `KEK-1` in their headers. The KMS correctly refuses new wrap requests under `KEK-1`. What is happening, and what is the fix?

> [!check]- Answer & Why  
> A server is reusing a **cached DEK** that was wrapped under `KEK-1` before the switch. Sealing with a cached DEK needs no new wrap request, so the KMS never gets a chance to refuse. Check the KEK's state on the protect path even on a cache hit, evict encryption-side cache entries on rotation, and keep cache lifetime and use counts bounded. Cached DEKs for **opening** old records may remain within their bounds, because processing is still allowed.

> [!question] 2. The restored snapshot  
> A restored virtual machine reset a nonce counter, and you confirm that AES-GCM nonces were reused under `K5`. Should `K5` be decrypt-only or compromised? Why?

> [!check]- Answer & Why  
> **Compromised.** Nonce reuse in GCM can reveal the per-key authentication subkey, which lets an attacker forge records that pass tag verification. Decrypt-only would keep trusting those tags. A successor takes over new writes, and any reading under `K5` goes through controlled recovery, with its results treated as possibly forged.

> [!question] 3. The tidy-up request  
> "`K1` has been decrypt-only for 90 days. Destroy it to reduce risk." What must be true before you agree?

> [!check]- Answer & Why  
> No live record, retained backup or other stored item may still depend on `K1`. Verify this from stored key IDs and usage logs. Ninety days passing proves nothing about dependence, and destruction cannot be undone.

> [!question] 4. "It's AES-256 and it never leaked"  
> One key does 20 million random-nonce seals per day. A colleague says no rotation is needed. Give the decisive reply with a number.

> [!check]- Answer & Why  
> $2^{32} / 20{,}000{,}000 \approx 215$ days. The key reaches its nonce budget in about seven months, so it must stop protecting new data before then. Key length does not change the 96-bit nonce space, and the absence of a leak does not stop the count.

> [!question] 5. State it cold  
> For a decrypt-only KEK, give its permitted operation, one forbidden operation, and both events that can move it onward.

> [!check]- Answer & Why  
> It **may unwrap** existing DEKs and **may not wrap** new ones. It moves to **destroyed** when nothing depends on it, or to **compromised** if exposed. It never returns to active.

### Retention Anchors

- **State → operations → next trigger.** Say all three for every key.
- **Active:** protect and process. **Decrypt-only:** process only.
- **Rotate ≠ delete.** Rotation changes who protects new data.
- **Never leaked ≠ never rotate.** Time, volume and change still apply.
- **Decrypt-only = retired but trusted.** **Compromised = trust lost.**
- **Ready readers first, then switch writers.**
- **One key, one budget,** summed over all writers.
- **Destroy last,** after proving nothing depends on the key.
