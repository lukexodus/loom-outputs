## Slow, Salted Password Hashing

### Advance Organizer

**Goal.** You will write a `store` function and a `verify` function for passwords, and calculate how your settings change an attacker's time.

**What you need from earlier:**

- A hash is a fingerprint anyone can compute, so anyone can also hash a guess and compare.
- Hashing a password into a 256-bit AES key does not give 256 bits of strength, because the attacker guesses the password, not the key.

**When this procedure applies:** your server must later check a secret that a human chose, and it never needs that secret back.

**The situation to design for:** someone copies your whole user table (a "database leak"). They can now guess offline, on their own hardware, with no login limit to stop them.

### Start With the Broken Code

This signup and login code looks reasonable and runs without errors.

```python
# BROKEN
def store(password):
    return sha256(password.encode("utf-8")).hexdigest()

def verify(password, stored):
    return store(password) == stored
```

The leaked table (values shortened and made up):

| user | stored |
| --- | --- |
| ana | `9f2c…41ab` |
| ben | `9f2c…41ab` |
| admin | `c07e…9d13` |

> [!question] Entry Prediction  
> The table holds 1,000,000 users. The attacker has a list of $10^{10}$ likely passwords and hardware that computes $10^{10}$ SHA-256 hashes per second (a round, assumed figure).
>
> 1. What does the attacker learn before guessing anything?
> 2. Roughly how long does it take to try the whole list against **all** users?
> 3. The developer adds one random value, the same for every user, into the hash. What changes?

> [!check]- Answer & Why
>
> 1. Ana and Ben have the **same password**. Equal inputs give equal hashes.
> 2. About **1 second**. Each guess is hashed once, then looked up against every row at once. Lookup costs almost nothing next to hashing.
> 3. Tables of hashes computed **before** the leak stop working. Ana and Ben still match, and one pass still covers all users, so it is still about 1 second once the attacker has the value.
>
> SHA-256 is not broken here. Its preimage resistance does not help when the input is guessable, because the attacker works forward from guesses.

### Conceptual Why + Worked Example

The broken code has two separate problems, and each needs its own fix.

#### Fix 1: a per-user salt

A **salt** is random bytes generated fresh for each password record and mixed into that record's hash. A **record** is what you store for one user.

Now Ana and Ben store different values even with identical passwords. The attacker can no longer hash a guess once and check everyone. Each guess must be recomputed with each user's salt.

**The salt does not need to be secret.** `verify` needs it, so it sits in the record beside the hash, and a leak exposes both. That is fine: the salt's job is to make every record a separate puzzle, and it still does that when the attacker can read it.

#### Why the salt alone is not enough

|  | Unsalted SHA-256 | Salted SHA-256 |
| --- | --- | --- |
| Try the list against **one** user | 1 s | **still 1 s** |
| Try the list against **all** $10^6$ users | 1 s | $10^6$ s ≈ 11.6 days |

The salt multiplies the cost of attacking everyone. It adds **nothing** to the cost of attacking one chosen person, such as `admin`. So "fast hash plus salt" is still broken.

#### Fix 2: a tunable work factor

A **work factor** is a setting that makes each hash computation deliberately expensive, and that you can raise later. You pay it once per login. The attacker pays it once per guess.

$$
\text{attack time} = \frac{\text{guesses per user} \times \text{users}}{\text{guesses per second}}
$$

If each guess costs $k$ times more, guesses per second is divided by $k$, so attack time is multiplied by $k$. This links back to powers of two: **each doubling of cost buys about the same time as one extra bit of password strength**. A factor of $10^6 \approx 2^{20}$ is worth about 20 bits.

#### Fix 3: make each guess need memory

Repeating SHA-256 many times adds computation but needs almost no memory. A **GPU** (graphics processor) has thousands of small workers, so it can run thousands of such guesses side by side.

A **memory-hard** function forces each guess to fill and reread a large block of memory. The attacker can then run only as many guesses at once as fit in memory. For a graphics card with 24 GiB (1 GiB = 1,024 MiB; 1 MiB ≈ one million bytes):

| Memory per guess | Most guesses in progress at once |
| --- | --- |
| 19 MiB | 1,293 |
| 64 MiB | 384 |
| 2 GiB | 12 |

**Argon2id** is the standard memory-hard password hash. It has three settings:

- `m` is the memory used, counted in KiB (1 MiB = 1,024 KiB).
- `t` is the number of passes over that memory.
- `p` is the number of lanes the memory is split into so they can be worked in parallel.

The "id" means it is a blend of two designs: one limits timing-style leaks, and the other resists GPU shortcuts.

The [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) gives a minimum of 19 MiB of memory, 2 passes, and 1 lane. That is a floor, not a target. The Argon2 standard (RFC 9106) suggests 64 MiB, 3 passes and 4 lanes for memory-limited settings. [cheatsheetseries.owasp.org](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)

#### The complete implementation

```mermaid
flowchart TD
    P1["Signup password"] --> A1["Argon2id"]
    S["Fresh random salt"] --> A1
    C["Current cost m, t, p"] --> A1
    A1 -->|hash| R[("Record: salt, m, t, p, hash")]
    S --> R
    C --> R
    P2["Login password"] --> A2["Argon2id"]
    R -->|"its own salt and cost"| A2
    A2 --> Q{"Constant-time equal?"}
    R -->|"stored hash"| Q
    Q -->|yes| OK["Accept"]
    Q -->|no| NO["Reject"]
```

```python
import secrets, hmac
from argon2.low_level import hash_secret_raw, Type   # argon2-cffi library

CURRENT = {"m": 19456, "t": 2, "p": 1}        # 19456 KiB = 19 MiB

def argon2id(password, salt, cost):
    return hash_secret_raw(
        secret=password.encode("utf-8"),       # text to bytes
        salt=salt,
        time_cost=cost["t"],
        memory_cost=cost["m"],
        parallelism=cost["p"],
        hash_len=32,                           # 32-byte result
        type=Type.ID,                          # the "id" variant
    )

def store(password):
    salt = secrets.token_bytes(16)             # (1) new for EVERY record
    return {
        "alg": "argon2id", "v": 19,            # (2) which function and version
        **CURRENT,                             # (3) copies m, t, p into the record
        "salt": salt,                          # (4) stored in the clear
        "hash": argon2id(password, salt, CURRENT),
    }                                          # the password itself is never saved

def verify(password, record):
    if record["alg"] != "argon2id" or record["v"] != 19:
        raise ValueError("unknown record format")          # (5) fail closed
    candidate = argon2id(password, record["salt"], record) # (6) record's settings
    return hmac.compare_digest(candidate, record["hash"])  # (7) constant time
```

| Line | Why it matters |
| --- | --- |
| (1) | A secure random salt cannot be predicted, so no table can be built in advance. It is generated again on every password change. |
| (2), (3) | The record describes how it was made, so you can change the defaults later. |
| (6) | Using `CURRENT` here would lock out every older user the day you raised a setting. |
| (7) | Same lesson as the webhook check: `==` can stop at the first difference and leak through timing. |

#### Worked calculation: what the settings buy

Use the same $10^{10}$-password list. The speeds below are **assumed round numbers for arithmetic, not benchmarks**.

| Scheme | Guesses/s | One user | All $10^6$ users |
| --- | --- | --- | --- |
| SHA-256, no salt | $10^{10}$ | 1 s | 1 s |
| SHA-256, salted | $10^{10}$ | 1 s | 11.6 days |
| Salted, repeated to cost $10^6$ times more | $10^4$ | 11.6 days | about 31,700 years |
| Argon2id, 19 MiB, `t=2` | $10^3$ | 116 days | about 317,000 years |

For the last row and one user: $10^{10} \div 10^3 = 10^7$ seconds, and $10^7 \div 86{,}400 \approx 116$ days. These are times to exhaust the list. A password that is on the list is found, on average, about halfway through.

**Choosing real settings:**

1. Start at the floor or above.
2. Time one hash on your production server, then raise `m` (and then `t`) as far as your login delay allows. OWASP's rule of thumb is that one hash should take under a second. [cheatsheetseries.owasp.org](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)
3. Multiply memory by peak simultaneous logins. At 19 MiB, 100 logins at once need 1,900 MiB.

### Faded Example

This version stores each record as one text string. The `$` separator is safe here because Base64 never produces `$`, so the fields cannot run into each other.

> [!question] Fill blanks (1) to (5), then do the arithmetic
>
> 
>
```python
import base64
CURRENT = {"m": 38912, "t": 2, "p": 1}      # memory raised to 38 MiB

def b64(data):
    return base64.b64encode(data).decode("ascii")

def store(password):
    salt = ____(1)____
    h = argon2id(password, salt, CURRENT)
    return "$".join(["argon2id", "19", str(CURRENT["m"]),
                     str(CURRENT["t"]), str(CURRENT["p"]), b64(salt), b64(h)])

def verify(password, text):
    alg, v, m, t, p, salt64, hash64 = text.split("$")
    if alg != "argon2id" or v != "19":
        raise ValueError("unknown record format")
    cost = ____(2)____
    candidate = argon2id(password, base64.b64decode(salt64), cost)
    return ____(3)____

def cost_of(text):
    f = text.split("$")
    return {"m": int(f[2]), "t": int(f[3]), "p": int(f[4])}

def login(user, password, db):          # assume the user exists
    if not verify(password, db[user]):
        return False
    if ____(4)____:
        db[user] = ____(5)____
    return True
```
>
> **Arithmetic.** Assume attacker speed is inversely proportional to `m × t`, and was $10^3$ guesses/s at 19 MiB.
>
> - (a) How long now to run $10^{10}$ guesses against one user?
> - (b) How much memory do 200 simultaneous logins need?

> [!check]- Answer & Why
>
> 1. `secrets.token_bytes(16)`. It must be fresh and unpredictable for each record.
> 2. `{"m": int(m), "t": int(t), "p": int(p)}`. These are the settings this hash was **made** with.
> 3. `hmac.compare_digest(candidate, base64.b64decode(hash64))`. Compare bytes with bytes, in constant time.
> 4. `cost_of(db[user]) != CURRENT`. This finds records made with old settings.
> 5. `store(password)`. Login is the moment your server has the password, so it can rehash it. This also creates a new salt.
>
> The upgrade happens only **after** successful verification. Otherwise a wrong password could overwrite the real one.
>
> (a) Memory doubled, so speed halves to about 500 guesses/s. The time is $2 \times 10^7$ s ≈ **231 days**, which is one extra "bit".
>
> (b) $200 \times 38 = 7{,}600$ MiB, about **7.4 GiB**. Your own server pays for the setting too.
>
> Users who have not logged in since the change still have 19 MiB records.

### Boundary Conditions & Failure Modes

#### Where slow hashing is not enough

Even with Argon2id, trying just the single most common password against all $10^6$ users takes $10^6 \div 10^3 = 1{,}000$ seconds, about 17 minutes. Slow hashing raises the price per guess. It cannot rescue a password that is guessed first.

So also reject known common passwords at signup, limit attempts on the login form, and offer a second proof of identity (such as a code from a phone).

#### Implementation traps

| Trap | What goes wrong | Fix |
| --- | --- | --- |
| Salt is the username, a counter, or from a seeded generator | The attacker can predict it and compute in advance | Secure random generator, 16 bytes |
| Unknown username returns immediately | Response time reveals which accounts exist | Run `verify` on a fixed dummy record, then reject |
| Unlimited input size or unlimited parallel logins | Attackers exhaust your CPU or memory | Cap input size generously (for example 1,024 bytes) and limit hashes running at once |
| `m`, `t`, `p` from the record used unchecked | A corrupted record demands enormous memory | Reject values above a sane maximum |
| Password appears in logs | Hashing the stored copy no longer matters | Never log request bodies containing passwords |
| "We use HTTPS, so we're fine" | HTTPS protects the trip to the server, not the stored table | Hash on the server regardless |

#### Other systems you will meet

- **Libraries.** In production, prefer the library's high-level password hasher. It handles the salt and writes a standard string such as `$argon2id$v=19$m=19456,t=2,p=1$<salt>$<hash>`, which carries the same fields you stored by hand.
- **bcrypt** is an older slow hash. OWASP keeps it for legacy systems, with a work factor of at least 10 and a 72-byte password limit. [cheatsheetseries.owasp.org](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)
- **An existing SHA-256 table** need not wait for logins. Feed each old digest into Argon2id with a new salt, mark the record with its own format name, and replace it with a direct hash at the next login. Such layering can be easier to crack than a direct hash, so treat it as temporary. [cheatsheetseries.owasp.org](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)
- **The password-keyed AES snippet** from the previous unit improves the same way: derive the key with Argon2id and keep the salt and cost beside the ciphertext. A weak password is still weak.

### Exit Check (Unassisted Problem & Transfer)

Work both without scrolling up.

> [!question] Problem 1: audit and repair
>
> 
>
```python
SALT = b"long-random-app-salt-KEEP-SECRET"   # loaded once from config

def store(pw):
    return sha256(SALT + pw.encode()).digest()

def verify(pw, stored):
    return store(pw) == stored
```
>
> The author says: "The salt is secret and the hash is 256 bits, so this is safe."
>
> 1. List the defects.
> 2. There are 500,000 users, a list of $10^9$ passwords, and a leak that includes `SALT`. Find the time to test everyone at $10^{10}$ guesses/s.
> 3. After your fix (Argon2id, $10^3$ guesses/s), find the time for one user and for all users.
> 4. Write the new `store` and `verify` from memory.

> [!check]- Answer & Why  
> **Defects**
>
> - One salt is shared by all users, so equal passwords look equal and one pass attacks everyone.
> - SHA-256 is fast and needs almost no memory.
> - The record has no algorithm or cost settings, so upgrading is hard.
> - `==` is not constant time. This is harder to exploit than in the webhook case, but the fix costs nothing.
>
> Keeping the value secret does not make it a per-user salt, and the design fails once config leaks. The 256-bit size is irrelevant because the attacker guesses passwords.
>
> **Current time:** $10^9 \div 10^{10} = 0.1$ s for everyone.
>
> **Fixed, one user:** $10^9 \div 10^3 = 10^6$ s ≈ 11.6 days.
>
> **Fixed, all users:** $5 \times 10^5 \times 10^6 = 5 \times 10^{11}$ s ≈ 15,800 years.
>
> **Code checklist**
>
> - `store` makes a new 16-byte secure random salt.
> - It hashes with Argon2id at current settings (at least 19 MiB, `t=2`, `p=1`).
> - It saves the algorithm, version, `m`, `t`, `p`, salt and hash.
> - `verify` rejects unknown formats.
> - It recomputes using the **record's** salt and settings.
> - It compares in constant time.

> [!question] Problem 2: a new situation  
> A service has two kinds of credential. Its database may leak.
>
> - **A.** Staff unlock a kiosk account with a 6-digit PIN, stored with Argon2id ($10^3$ guesses/s).
> - **B.** Partner programs authenticate with an API key of 32 bytes from a secure random generator. They send thousands of requests per second.
>
> Is Argon2id enough for A? Should B use it?

> [!check]- Answer & Why  
> **A: No.** There are only $10^6$ PINs, so one user's PIN falls in at most $1{,}000$ s, about 17 minutes. Making the hash 10 times slower gives under 3 hours. The guess space is the problem. Require longer secrets if offline guessing matters, and limit live attempts. Still store PINs salted and slow, but do not claim that protects a leaked table.
>
> **B: No, a single SHA-256 is enough.** The key space is $2^{256} \approx 10^{77}$, so even at $10^{10}$ guesses/s the search is hopeless. There is no guessable list and no two keys will be equal. Argon2id on every request would burn memory and time for no practical gain. Store the hash rather than the key, so a leaked table does not hand out working keys.
>
> The deciding question is **how many guesses the secret really takes**, not what it is called or how long the hash output is.

### Retention Anchors

**Decision triggers**

- A human chose the secret and you only need to check it: use Argon2id.
- A secure random generator made a 32-byte secret: a fast hash is fine.
- You must recover the original value: hashing is the wrong tool.

**Invariants**

- There is one fresh random salt per record.
- The record holds the algorithm, version, cost, salt and hash.
- `verify` uses the record's settings, and `store` uses the current ones.
- Comparison is constant time.

**Error traps**

- "The salt must be secret." It must be unique and unpredictable in advance, not hidden.
- "Salted SHA-256 is fine." One targeted user is as cheap to attack as before.
- "256-bit output means 256-bit security." Strength is limited by the guesses needed to find the password.
- "Argon2id fixes weak passwords." It only makes each guess cost more.

**One sentence to keep:** the salt stops the attacker sharing work between users, the work factor raises the price of every guess, and memory-hardness limits how many guesses run at once.
