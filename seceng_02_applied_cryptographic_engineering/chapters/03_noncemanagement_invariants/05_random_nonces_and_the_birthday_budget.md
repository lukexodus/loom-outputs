## Random Nonces and the Birthday Budget

### Advance Organizer

**Goal.** Given a traffic forecast, you will decide whether random nonces are safe for one encryption key, and when to replace that key.

**What you already have**

- **Birthday bound:** when a collision is unlikely, its chance is about the number of *pairs* divided by the number of possible values.
- **Two messages, one AES-GCM nonce:** repeating a nonce under one key reuses the keystream, which leaks the XOR of the plaintexts and can let an attacker forge messages.

**When this applies.** Use it whenever code calls AEAD seal (authenticated encryption) with a **random 96-bit nonce**. This is the *random nonce strategy*: draw 12 fresh bytes from a cryptographically secure random generator for every seal, with no counter and no coordination between servers.

This code runs on 40 servers. Each server seals about 50 records per second.

```python
KEY = load_key("records-key")        # same key on all 40 servers, never replaced

def save(record_id, plaintext):
    nonce = secure_random(12)        # 12 bytes = 96 bits
    aad = encode_context(record_id)
    sealed = aead_seal(KEY, nonce, plaintext, aad)
    db.put(record_id, nonce + sealed)
```

> [!question] Entry Prediction  
> A reviewer says: "96 bits gives about $7.9 \times 10^{28}$ nonces. Each server makes only 1.6 billion per year. This is safe forever." Where does the argument fail?

> [!check]- Answer & Why  
> It fails twice.
>
> 1. **A large space still needs a limit.** A collision can happen between *any two* messages, and the number of pairs grows with the square of the message count.
> 2. **The limit belongs to the key, not the server.** A nonce from server 3 can collide with one from server 27, because both use the same key. The relevant count is about 63 billion per year, not 1.6 billion.
>
> The yearly collision chance is about 108 times higher than the usual ceiling. The worked example below shows the arithmetic.

### Conceptual Why + Worked Example

#### Small tools for large numbers

| Tool | Meaning |
| --- | --- |
| $2^{10}, 2^{20}, 2^{30}$ | about a thousand, a million, a billion |
| $2^{-32}$ | $1 / 2^{32}$, about 1 chance in 4.3 billion |
| $2^a \times 2^b = 2^{a+b}$ | multiplying adds exponents |
| $2^a / 2^b = 2^{a-b}$ | dividing subtracts exponents |
| $(2^a)^2 = 2^{2a}$ | squaring doubles the exponent |
| $2^{0.5} \approx 1.41$ | the number that gives 2 when squared |

#### Why pairs set the limit

Start small. Four messages A, B, C, D make six pairs: AB, AC, AD, BC, BD, CD. Each pair is one opportunity for two nonces to match.

With $q$ messages under one key:

1. The number of pairs is $q(q-1)/2$, which is about $q^2/2$ for large $q$.
2. Each pair of random 96-bit nonces matches with chance $1/2^{96}$.
3. While the total is small, add up the chances:

$$
p \approx \frac{q^2}{2} \times \frac{1}{2^{96}} = \frac{q^2}{2^{97}}
$$

Here $p$ is the chance that at least one nonce repeats.

#### Turning the formula around

**Accepted collision risk** is the largest $p$ you are willing to tolerate for one key. It is a decision you write down, not something the cipher gives you. NIST's GCM standard sets the ceiling: the chance of one key ever meeting a repeated nonce on different data must not exceed $2^{-32}$. [nvlpubs.nist.gov](https://nvlpubs.nist.gov/nistpubs/legacy/sp/nistspecialpublication800-38d.pdf)

Set $p = 2^{-32}$ and solve for $q$:

$$
\frac{q^2}{2^{97}} = 2^{-32} \;\Rightarrow\; q^2 = 2^{65} \;\Rightarrow\; q = 2^{32.5}
$$

Round down to $2^{32}$. This is the **per-key message budget**: the most seals you allow under one key. In the standard, you get no more than $2^{32}$ random-nonce encryptions for each key, with every instance using that key counted together. NIST is revising the document, and as of mid-2026 no draft text existed, so check the current edition when you design. [mail-archive](http://www.mail-archive.com/dm-devel@lists.linux.dev/msg09562.html)[cyanofabric](https://www.cyanofabric.com/blog/never-reuse-a-nonce-nist-revisits-gcm/)

The same collision arithmetic applies to ChaCha20-Poly1305 with random 96-bit nonces.

#### How risk grows

| Seals under one key ($q$) | Collision chance ($p$) | Verdict at $2^{-32}$ ceiling |
| --- | --- | --- |
| $2^{20}$ (1 million) | $2^{-57}$ | within |
| $2^{32}$ (4.3 billion) | $2^{-33}$ | within |
| $2^{32.5}$ (6.1 billion) | $2^{-32}$ | at the ceiling |
| $2^{36}$ (69 billion) | $2^{-25}$ | 128 times over |
| $2^{40}$ (1.1 trillion) | $2^{-17}$ | far over |

Doubling the traffic **quadruples** the risk. This gives a quick method: let $r = q / 2^{32}$, then $p \approx r^2 \times 2^{-33}$.

#### Who shares the budget

```mermaid
flowchart LR
    A["Server 1<br/>50 seals per second"] --> K
    B["Server 2<br/>50 seals per second"] --> K
    C["Servers 3 to 40<br/>50 seals per second each"] --> K
    K["ONE key<br/>ONE budget"] --> Q["q = 2,000 seals per second"]
    Q --> P["Any two seals can collide,<br/>including seals from different servers"]
```

#### Worked example: fixing the 40-server system

**Requirement:** patient records, 40 servers at 50 seals per second each, collision risk per key at most $2^{-32}$.

**Step 1. Find everything that uses the key.** All 40 servers do.  
*Why:* the pairs are formed across the whole key. Also include batch jobs, retries, and record updates. Every seal call draws a new nonce, so every call counts.

**Step 2. Total the rate.** $40 \times 50 = 2{,}000$ seals per second.  
*Why:* one budget is drained by the combined traffic.

**Step 3. Test the current plan.** One year is 31,536,000 seconds, so $q \approx 6.3 \times 10^{10}$. Then $r \approx 14.7$ and $p \approx 14.7^2 \times 2^{-33} \approx 2.5 \times 10^{-8}$.  
*Why:* the ceiling $2^{-32}$ is about $2.3 \times 10^{-10}$. The plan is about 108 times over.

**Step 4. Find how long one budget lasts.** $2^{32} / 2{,}000 \approx 2.15$ million seconds, about **24.9 days**.  
*Why:* this is the longest a key may stay in use at this rate.

**Step 5. Choose a rotation period with headroom.** Use 14 days, which gives $q \approx 2.4 \times 10^9$.  
*Why:* traffic spikes and growth must not push you past the budget before the calendar does.

**Step 6. Enforce the count in code.** A calendar is based on a forecast, and forecasts can be wrong.

```python
LIMIT = 2**32
BLOCK = 1_000_000
allowance = 0                      # assume one thread per process

def save(record_id, plaintext):
    global allowance, key_id, key
    if allowance == 0:
        # Shared, durable store. Raises an error if it cannot record the reservation.
        key_id, key = reserve_seals(BLOCK, LIMIT)
        allowance = BLOCK
    allowance -= 1
    nonce = secure_random(12)
    aad = encode_context(record_id)
    sealed = aead_seal(key, nonce, plaintext, aad)
    db.put(record_id, key_id + nonce + sealed)   # key_id has a fixed length
```

`reserve_seals` adds a block to the current key's count in one indivisible step, so two servers cannot both claim the same room. If the block would exceed `LIMIT`, or the key is 14 days old, it switches to a new random key.

*Why this works:*

- Reserving **before** use means a crash wastes allowance and never under-counts.
- `key_id` tells readers which key opens each record. Keep old keys for decryption only, for as long as their records exist.
- If the reservation fails, nothing is encrypted. This is fail-closed control flow.

This resembles durably reserved counter ranges, but the reservation controls only *how many* seals happen. The nonces stay random.

One detail matters for stricter requirements. The $2^{-32}$ ceiling is **per key**. A year of 14-day keys uses 27 keys (the last one only briefly), and their small risks add up. If a requirement states a risk for the whole system's life, add the per-key risks and compare that total.

### Faded Example

**Requirement:** 12 workers share one AES-256-GCM key to seal audit entries. Each worker seals 300 entries per second. The key is replaced every 90 days (7,776,000 seconds). The risk ceiling is $2^{-32}$ per key.

> [!question] Fill in the missing steps
>
> - **Step 1, users of the key:** all 12 workers.
> - **Step 2, total rate:** ______
> - **Step 3, $q$ per key, $r = q/2^{32}$, and $p$:** ______
> - **Step 4, longest safe period:** ______
> - **Step 5, your rotation period, and why:** ______
> - **Step 6, what enforces it:** ______

> [!check]- Answer & Why
>
> - **Step 2:** $12 \times 300 = 3{,}600$ per second. Workers share the key, so their rates add.
> - **Step 3:** $q = 3{,}600 \times 7{,}776{,}000 \approx 2.8 \times 10^{10}$. Then $r \approx 6.5$ and $p \approx 6.5^2 \times 2^{-33} \approx 4.9 \times 10^{-9}$, about 21 times over the ceiling.
> - **Step 4:** $2^{32} / 3{,}600 \approx 1.19$ million seconds, about 13.8 days.
> - **Step 5:** 7 days is a sound choice. It gives $q \approx 2.2 \times 10^9$, about half the budget, leaving room for traffic to nearly double.
> - **Step 6:** a durable shared seal count that forces a new key at the limit, with the 7-day calendar as a second trigger.
>
> AES-256 changes nothing here. A longer key makes guessing the key harder, but the nonce is still 96 bits.

### Boundary Conditions & Failure Modes

The formula $p \approx q^2/2^{97}$ is only as good as its assumptions.

| What breaks | Why | What to do |
| --- | --- | --- |
| Nonces come from a predictable seeded generator | Two processes with the same seed produce the same sequence | Use the cryptographically secure generator, as for keys |
| A cloned or restored machine replays generator state or an in-memory allowance | Nonces can repeat, or seals go uncounted | Ensure the generator is reseeded and allowances are discarded after a restore |
| Only 8 of the 12 bytes are random, the rest fixed | The space shrinks to $2^{64}$, and the budget at $2^{-32}$ falls to about $2^{16.5}$ (92,000 seals) | Fill all 12 bytes randomly |
| The seal count lives only in memory | Each restart resets it to zero | Record reservations durably |
| Staging or a second region holds the same key | Their seals form pairs with yours | Count them, or give them their own independent random keys |
| $p$ is no longer small | Adding pair chances overstates the true value | You are already far outside any acceptable design |
| Required rotation is impractically frequent | The traffic is too large for this strategy | Use counter nonces with a fixed writer field and durable state |

A counter design has no random collision chance, but it brings back the restart and snapshot-restore hazards you studied earlier. Nonce collisions are also not the only per-key limit: a cipher or protocol can impose tighter ones, for example on total data volume.

Nonces are public. An attacker who stores your ciphertexts can simply search them for a repeat. The authentication tag does not prevent the damage, because the repeat breaks the assumption the tag relies on.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem  
> A messaging backend runs 200 servers. Each seals 25 messages per second using ChaCha20-Poly1305, random 96-bit nonces, and one shared key replaced yearly. The ceiling is $2^{-32}$ per key. A teammate says each server stays under $2^{32}$ per year, so the design passes. Audit the claim and propose a rotation period.

> [!check]- Answer & Why
>
> - **Flaw:** the budget was applied per server. All 200 servers share one key.
> - **Traffic:** $200 \times 25 = 5{,}000$ per second, so $q \approx 1.58 \times 10^{11}$ per year.
> - **Risk:** $r \approx 36.7$, so $p \approx 36.7^2 \times 2^{-33} \approx 1.6 \times 10^{-7}$. This is far above $2.3 \times 10^{-10}$.
> - **Budget duration:** $2^{32} / 5{,}000$ is about 9.9 days.
> - **Fix:** replace the key every 7 days ($q \approx 3.0 \times 10^9$), and also enforce a durable seal count. The margin here is about 40%, so the count matters. A 3 or 4 day period gives more headroom.

> [!question] Transfer: a stricter service-token requirement  
> A login service seals 100 service tokens per second with AES-256-GCM and random 96-bit nonces. A nightly job also seals 5 million stored items per day under the **same key**. The requirement is a collision risk of at most $2^{-40}$ per key. A lead says AES-256 allows a much larger budget. Find the budget and a rotation period.

> [!check]- Answer & Why
>
> - **Key length:** irrelevant to this budget. The collision space is set by the 96-bit nonce.
> - **New budget:** $q^2/2^{97} = 2^{-40}$ gives $q^2 = 2^{57}$, so $q = 2^{28.5} \approx 380$ million. Rounding down for margin gives $2^{28} \approx 268$ million. The familiar $2^{32}$ only suits the $2^{-32}$ ceiling.
> - **Traffic:** tokens are $100 \times 86{,}400 = 8.64$ million per day. Adding the job gives 13.64 million per day.
> - **Duration:** $2^{28}$ lasts about 19.7 days.
> - **Fix:** replace the key every 14 days ($q \approx 191$ million), with a durable count shared by both the service and the job.
> - **Why the job counts:** it draws nonces for the same key, so its nonces can collide with token nonces.

### Retention Anchors

**Decision triggers**

- You see `secure_random(12)` beside a seal call: ask **how many seals this key will ever perform**.
- You see one key loaded by many machines: add all their traffic.
- You see no seal count and no rotation: report it as a defect, even though each line looks correct.

**Invariants**

- $p \approx q^2/2^{97}$, where $q$ counts every seal under one key.
- At a $2^{-32}$ ceiling, budget $2^{32}$ seals per key.
- Maximum rotation period = budget ÷ total seal rate. Choose something shorter.

**Error traps**

| Trap | Correction |
| --- | --- |
| "96 bits never needs a limit" | Pairs grow with $q^2$ |
| "Each server has its own budget" | The budget belongs to the key |
| "AES-256 buys more messages" | The nonce is still 96 bits |
| "Count stored records" | Count seal calls, including updates and retries |
| "Past $2^{32}$, a collision is certain" | Risk rises gradually, but you have left your accepted margin |
