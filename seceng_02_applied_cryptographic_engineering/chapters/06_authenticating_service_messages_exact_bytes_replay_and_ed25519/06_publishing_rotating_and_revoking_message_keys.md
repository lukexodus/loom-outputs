## Publishing, Rotating, and Revoking Message Keys

### Advance Organizer

**Goal.** Plan a key change for a shared webhook secret and for an Ed25519 signing key, so that a planned change drops no genuine message and a stolen key is cut off.

**What you already have:**

- **Key states and cryptoperiods (ch05.it05):** a key moves from pre-active to active, then to a limited old-data-only state, then to destroyed (or to compromised), and a cryptoperiod limits how long you use it.
- **Ed25519 (ch06.it04):** the private key signs, and the receiver verifies the exact signed bytes against a public key and algorithm that it chose in advance.

**When this applies.** Use it whenever one machine checks messages that another machine signed or tagged, and the key will someday change. It will.

**The path.** Each step needs the one before it:

1. **Key ID lookup:** we need this first because a receiver holding two keys must know which to use.
2. **Authenticated public-key distribution:** how the second key safely gets there.
3. **Overlapping verification window:** when to switch and when to remove.
4. **Emergency revocation:** what changes when a key is stolen.

**About the claims here.** Outside facts are cited. Timing rules are derived from stated assumptions and marked **[Inference]**. All service names and numbers are invented examples.

> [!question] Entry Prediction  
> Both snippets are broken. What goes wrong in each?
>
> **Snippet A**, a deploy script:
>
> 
>
```python
# 02:00 - rotate both sides together
sender.signing_key  = NEW_PRIVATE_KEY
receiver.verify_key = NEW_PUBLIC_KEY
```
>
> **Snippet B**, a receiver:
>
> 
>
```python
# public keys are public, so fetch from wherever the sender says
key = http_get(req.headers["X-Key-URL"])
if not ed25519_verify(key, signed_bytes, signature):
    raise Reject
```

> [!check]- Answer & Why  
> **A:** "Together" does not exist across machines. A message signed with the old key at 01:59:59 can arrive after the receiver has changed, and it is rejected. Sender instances that have not yet updated keep signing with the old key.
>
> **B:** Anyone can make their own key pair, sign a fake message with their private key, and put *their* public key's address in the header. Verification succeeds. It proves only that the author holds the private key matching a key the author picked.

---

### Conceptual Why + Worked Example

**Scenario.** The `billing` service sends webhooks to the `orders` service. Billing signs with Ed25519. Orders runs several **instances** (identical running copies).

#### Step 1: Key ID lookup

**Picture it.** A front desk has several room keys, each with a numbered tag. The tag tells you which key to pick up. The tag itself opens nothing.

A **key ID** is a short public label sent with each message, naming the key that signed it. The receiver looks the label up in **its own table**:

| Key ID | Sender | Algorithm | Public key |
| --- | --- | --- | --- |
| `bill-2026-09` | billing | Ed25519 | (32 bytes) |
| `bill-2026-12` | billing | Ed25519 | (32 bytes) |

The key ID arrives from outside, so treat it as untrusted. In the JSON Web Signature standard, for example, the `kid` field is only a hint about which key was used. [learn.microsoft.com](https://learn.microsoft.com/dotnet/api/microsoft.identitymodel.jsonwebtokens.jsonwebtoken.kid?view=msal-web-dotnet-latest)

The rules, with reasons:

| Rule | Why |
| --- | --- |
| Unknown ID means reject | Failing closed stops a message from introducing its own key |
| The table fixes sender and algorithm | The message cannot choose how it is judged |
| The ID is inside the signed bytes | The label you acted on is the label the sender signed |
| An ID is never reused | Logs and cut-off records stay unambiguous |

#### The receiver, annotated

```python
# keys: filled ONLY from the source configured in Step 2
# blocked_ids: cut-off keys; saved so restarts and refreshes keep it

def verify(req):
    kid = req.headers["X-Key-Id"]
    msg_id = req.headers["X-Message-Id"]
    ts = req.headers["X-Timestamp"]

    if kid in blocked_ids:            # cut off stays cut off
        raise Reject
    if key_list_age() > MAX_AGE:      # too stale to trust: fail closed
        raise Reject
    entry = keys.get(kid)             # lookup in our own table
    if entry is None:
        raise Reject                  # never follow a URL from the message

    signed = frame(b"billing-webhook-v1", kid, msg_id, ts,
                   req.raw_body)      # length-prefixed fields, raw body
    sig = b64decode(req.headers["X-Signature"])
    if not ed25519_verify(entry.public_key, signed, sig):
        raise Reject

    check_window(ts)                              # freshness
    reserve_id_atomically(entry.sender, msg_id)   # sender, NOT key ID
    return entry.sender, req.raw_body
```

The last line matters during rotation. Duplicates are tracked per **sender and message ID**. If they were tracked per key ID, the same event signed under two keys would be processed twice.

> [!question] Checkpoint 1  
> For an HMAC secret, a developer uses the first 8 bytes of the secret as its key ID. What is wrong?

> [!check]- Answer & Why  
> The key ID travels in the open and lands in logs, so this publishes 8 bytes of the secret. A label should reveal nothing about a secret. Use a name such as `inv-2026-12` or a random value generated separately.

#### Step 2: Authenticated public-key distribution

**Picture it.** A phone number on a public notice board is not secret. But if anyone can replace the note, you may call a stranger.

A public key needs no secrecy. It **does** need proof of who it came from and that nobody changed it.

| Material | Keep secret? | Must be authentic and unaltered? |
| --- | --- | --- |
| Ed25519 public key | No | **Yes** |
| Ed25519 private key | **Yes** | **Yes** |
| Shared HMAC secret | **Yes** | **Yes** |

**Authenticated public-key distribution** means the receiver gets public keys only through a path it decided to trust *before* the message arrived.

| Acceptable path | Unacceptable path |
| --- | --- |
| Key written into receiver configuration through your reviewed deploy process | URL or key carried inside the message |
| Key list fetched over HTTPS from an address fixed in configuration | Address taken from a request header |
| Key copied from the sender's logged-in admin page | Key pasted from an email or chat nobody can check |

For the HTTPS row, we assume as a black box that a request to your configured domain returns what that domain actually served. Whoever can **edit** that list can add an accepted signer, so restrict and log write access.

HTTPS on the webhook delivery itself does not replace the signature. The encrypted pipe protects bytes in transit. It does not show the receiving code that billing authored them, since anyone who can reach your address can open a pipe to it.

In our scenario, orders refreshes billing's key list every 10 minutes and refuses to use a copy older than `MAX_AGE` = 60 minutes.

#### Step 3: The overlapping verification window

**Picture it.** When a building changes door codes, it enables the new code, tells everyone to use it, and only later disables the old one.

An **overlapping verification window** is a period when the receiver accepts both the old and new keys. The order is always:

**add new → switch signing → wait → remove old**

```mermaid
sequenceDiagram
    participant L as Key list
    participant S as Billing (signer)
    participant R as Orders (verifier)
    Note over L: 09.00 add new public key K2
    R->>L: refresh
    L-->>R: K1 and K2
    Note over R: by 10.00 every working instance has both
    S->>R: signed with K1, accepted
    Note over S: 10.15 to 10.45 instances switch to K2
    S->>R: signed with K2, accepted
    S->>R: delayed K1 message, still accepted
    Note over S: 10.45 destroy K1 private key
    Note over L,R: 11.30 remove K1 public key
```

Here K1 is `bill-2026-09` and K2 is `bill-2026-12`. There are two waits.

**Wait 1, before switching.** Let $P$ be the longest time until every working receiver has the new key.

$$
t_{\text{switch}} \ge t_{\text{publish}} + P
$$

**[Inference]** Here $P = 60$ minutes. Any instance whose list was fetched before 09:00 is too stale to accept anything after 10:00.

**Wait 2, before removing.** Let $W$ be the timestamp window and $s$ the most the sender's clock may run ahead.

$$
t_{\text{remove}} \ge t_{\text{last old signature}} + W + s
$$

**[Inference]** A fast sender clock makes a message look $s$ newer, so it stays acceptable that much longer.

#### The billing timeline

| Time | Action | Reason | K1 state |
| --- | --- | --- | --- |
| 09:00 | Publish K2 | Receivers learn it first. K2 is pre-active | Active |
| 10:15 | Start switching billing instances | 10:00 plus a chosen 15-minute margin | Active |
| 10:45 | Last instance switched; destroy K1 private key | Nothing needs to sign with it again | Verify-only |
| 11:30 | Remove K1 public key | Earliest is 10:45 + 5 + 1 = 10:51; the rest is margin | Removed |

Before removing, also check the logs: accepted messages per key ID should show none under K1 recently. The log confirms the calculation. It does not replace it, because a quiet sender may simply not have sent anything.

This is **read-old, write-new** from ch05.it06, applied as *verify-old, sign-new*. Short-lived messages need no backfill.

> [!question] Checkpoint 2  
> With $W = 10$ minutes, $s = 2$ minutes, and the last old signature at 16:50, what is the earliest removal time? Why is "16:50, when the switch finished" wrong?

> [!check]- Answer & Why  
> $16{:}50 + 10 + 2 = 17{:}02$. A message signed at 16:50 is still genuine and may still be on its way. Finishing the switch stops *new* old-key signatures, not *delivery* of existing ones.

#### Step 4: Emergency revocation

**Picture it.** If your house key is stolen, you do not leave the old lock working for another week.

**Emergency revocation** means every receiver stops accepting a key **now**, with no overlap.

|  | Planned rotation | Emergency revocation |
| --- | --- | --- |
| Trigger | Schedule or routine change | Key stolen or possibly exposed |
| Old key accepted during change? | Yes | **No** |
| Priority | Drop no genuine message | Stop forgeries |
| Genuine old-key messages in flight | Accepted | Rejected, then re-signed and resent |

A timestamp window does not help here. A thief holding the private key can sign a fresh message, or write any timestamp they like. A longer key would not help either: the thief has the whole key.

**Worked response.** At 14:00, weeks later, K2's private key is found in a debug log. A **standby key** K3 was published earlier, with its private half held separately in a KMS.

| # | Action | Reason |
| --- | --- | --- |
| 1 | Mark K2 compromised | Do not wait to prove someone used it |
| 2 | Push K2 into `blocked_ids` on every orders instance and remove it from the list | Cuts the thief off; confirm each instance applied it |
| 3 | Switch billing to K3 | Receivers already have it, so no publication wait |
| 4 | Re-sign and resend rejected messages with the **same message IDs** | Recovers genuine events without processing any twice |
| 5 | Compare messages accepted under K2 with billing's own send records | Finds forgeries from the whole possible exposure period |
| 6 | Publish a new standby key | You just used the spare |

Without a push, an instance could keep accepting K2 for up to `MAX_AGE`, which is 60 minutes here. Planned rotation can be slow. Your revocation delay should be a number you chose on purpose.

> [!question] Checkpoint 3  
> K2 is stolen and there is no standby. A teammate proposes: "Send the new public key in a message signed with K2, so receivers know it is really us." What is wrong?

> [!check]- Answer & Why  
> The thief can sign that same kind of message and introduce *their own* key. A signature from a stolen key no longer identifies you. Deliver the replacement through a path the thief does not control, such as your configuration deploy process. Revoke K2 even if messages pause until the new key arrives.

---

### Faded Example

Now a **shared webhook secret**. `inventory` sends HMAC-SHA256 webhooks to `warehouse`, and you run both.

**Key difference from Ed25519:** the new material is secret, so it must travel over a path that is private as well as authentic. Both sides hold it, so a leak from **either** side lets a thief forge.

**Facts:**

- Warehouse instances reload secrets at least every 15 minutes, or else stop accepting.
- The inventory instances switch one group at a time over 20 minutes.
- $W = 2$ hours, because retries resend identical signed messages for that long.
- $s = 2$ minutes.

| Step | Time | Action |
| --- | --- | --- |
| 1 (given) | 13:00 | Generate 32 secure random bytes as `inv-k2`; store in the secret manager; warehouse accepts `inv-k1` and `inv-k2` |
| 2 | **(A) ?** | Earliest time inventory may start signing with `inv-k2` |
| 3 (given) | 13:30 to 13:50 | Inventory instances switch |
| 4 | **(C) ?** | Earliest time warehouse may remove `inv-k1` |

```python
kid = req.headers["X-Key-Id"]
secret = ____________                    # (B1)
if secret is None:
    raise Reject
signed = frame(b"inventory-webhook-v1", kid, msg_id, ts, req.raw_body)
expected = hmac_sha256(secret, signed)
if ____________:                         # (B2)
    raise Reject
check_window(ts)
reserve_id_atomically(____________)      # (B3)
```

> [!question] Fill in A, B1, B2, B3, and C  
> Write each answer and one reason for it before opening.

> [!check]- Answer & Why  
> **A = 13:15.** By then every accepting warehouse instance has reloaded since 13:00 and holds `inv-k2`.
>
> **B1 = `accepted_secrets.get(kid)`.** The secret comes from your own table. A missing ID fails closed.
>
> **B2 = `not constant_time_equal(expected, tag)`**, where `tag` is the decoded tag from the request. An early-exit comparison leaks timing about how many leading bytes matched.
>
> **B3 = `"inventory", msg_id`.** Use the sender and message ID, so changing keys cannot turn one event into two.
>
> **C = 15:52.** $13{:}50 + 2{:}00 + 0{:}02$. The last `inv-k1` message could be signed at 13:50 and retried for hours. Add operating margin after this earliest time.

---

### Boundary Conditions & Failure Modes

#### Senders that attach several signatures

Some webhook systems sign with both keys instead of relying on a key ID. A receiver using the Standard Webhooks format can accept a request if any `v1` signature matches, which lets a sender rotate by signing with both secrets. An Ed25519 form also exists: one vendor's documentation describes a 30-day overlap in which deliveries carry two signatures. [hookdeck](https://hookdeck.com/changelog/standard-webhooks)[docs.ripple.com](https://docs.ripple.com/products/custody/operations-and-maintenance/events-and-webhooks/verify-webhook-signatures)

This helps when you do not control the receiver: it can change keys at any point during the double-signing period. It does **not** help against theft. A thief sends only the old-key signature, so the receiver must still remove the old key.

#### Where the procedure needs changes

| Situation | What breaks | What to do |
| --- | --- | --- |
| A provider swaps secrets instantly, with no overlap | You cannot install the new secret early | Plan a short failure period and confirm the provider will resend |
| Messages are queued and verified later | Queue delay is missing from the wait | Check freshness at arrival, or add maximum queue delay to the removal wait |
| Signed records are kept for years | Removing the public key makes old records unverifiable | Keep it verify-only, limited to records known to predate retirement |
| The signing key for stored records is stolen | Dates written inside records can be faked | Rely on evidence recorded independently of that key |
| Key list source is down longer than `MAX_AGE` | All verification stops | Accept this trade-off knowingly, alert early, and size `MAX_AGE` for it |
| Unknown key ID triggers an immediate refresh | Random IDs can flood the key source | Refresh only from the configured address, with a rate limit |
| Several senders share one receiver | Trying every key lets one sender's key vouch for another | Restrict lookup to the expected sender's keys |

Destroying *your* copy of a stolen private key does not stop the thief, who has another copy. Only receivers refusing it does.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: audit and repair  
> `shipping` sends Ed25519-signed messages to `store`.
>
> **Rotation plan:** at Tuesday 10:00, add public key `s2` to the list, switch all shipping instances to it, and remove `s1`.
>
> **Receiver:**
>
> 
>
```python
url  = req.headers.get("X-Key-List", CONFIGURED_URL)
keys = fetch(url)
key  = keys.get(kid) or list(keys.values())[0]
# ...signature and timestamp checks...
reserve_id_atomically(kid, msg_id)
```
>
> **Facts:** maximum list age is 30 minutes, the instance switch takes 10 minutes, $W = 5$ minutes, $s = 1$ minute.
>
> 1. Name every defect.
> 2. Give a corrected timeline starting Tuesday 10:00.
> 3. At 10:20 you learn that `s1` was stolen. What changes?

> [!check]- Answer & Why  
> **1. Defects**
>
> - The request can choose the key list, so an attacker can supply their own key and be accepted.
> - An unknown ID falls back to some other key instead of failing closed.
> - Duplicates are tracked by key ID, so one event signed under two keys can run twice.
> - Signing switches before receivers have `s2`, so genuine messages are rejected.
> - `s1` is removed while genuine `s1` messages are still in flight.
>
> **2. Timeline:** publish `s2` at 10:00. Start switching no earlier than 10:30. The last instance finishes by 10:40 if you start at 10:30. Destroy the `s1` private key then. Remove the `s1` public key no earlier than 10:46, plus margin.
>
> **3. Theft:** stop the overlap plan. Block and remove `s1` on every receiver at once, and push `s2` in the same update. Switch shipping as soon as receivers confirm. Resend rejected messages under `s2` with the same IDs, and check what was accepted under `s1` against shipping's records, starting from the earliest possible theft time.

> [!question] Problem 2: transfer to a new setting  
> Battery-powered door controllers accept signed "unlock" commands from your server. Each controller downloads the key list only **once a day**, and you cannot push to it.
>
> 1. How long must you wait after publishing a new key before signing with it?
> 2. If the signing key is stolen, how long might doors stay exposed?
> 3. Propose two design changes, and name one cost.

> [!check]- Answer & Why  
> **1.** At least the maximum age of a list a controller will still use. If controllers reject lists older than 24 hours, wait 24 hours plus margin. If they use old lists forever, **no finite wait is guaranteed**, which is a design defect.
>
> **2.** Up to that same 24 hours after you remove the key from the list, since a controller may have just downloaded it. With no age limit, an offline controller may stay exposed indefinitely.
>
> **3.** Any two of these:
>
> - Download more often and shorten the maximum age. This costs battery and makes network outages stop unlocking sooner.
> - Pre-install a standby public key, with its private half stored separately. This removes the publication wait for the replacement, but it does **not** by itself make controllers drop the stolen key.
> - Add an authenticated way to push revocations. This adds hardware or infrastructure.
>
> A door that fails closed also needs a safe physical fallback for people.

---

### Retention Anchors

**Decision triggers**

| When you see | Ask |
| --- | --- |
| One verification key and no key ID or multiple signatures | How will this rotate without rejecting messages? |
| A key or key address taken from the request | Who chose this key? |
| "Switch both sides at once" | What about delayed messages and instances not yet updated? |
| A cached key list | What is the maximum age, and so the revocation delay? |
| "The key leaked, start the rotation" | Why is this not immediate revocation? |

**Invariants**

- Planned: **add, switch, wait, remove.**
- Emergency: **block, replace, resend, review.**
- A key ID selects a key from your table. It proves nothing by itself.
- A public key may be seen by anyone but must be supplied only by a trusted path.
- Duplicate tracking survives key changes: use sender and message ID.

**Common error traps**

- Starting the removal timer when the switch begins instead of when the **last** old signature is made.
- Treating "public" as meaning "safe from any source".
- Keeping an overlap for a stolen key.
- Trusting a timestamp signed with a stolen key.
- Assuming a long key or an HTTPS connection fixes any of the above.
