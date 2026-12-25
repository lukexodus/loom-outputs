## Audit Drill: Derivation and Strength Bugs

[Inference] This label covers the whole unit. The code is invented for practice, the attack speeds are assumed round numbers, and the exploitability rankings are judgments based on those assumptions.

### Advance Organizer

**Goal.** Given code you have never seen, you will find weak key derivation, rank the bugs, and rewrite the code.

**Prerequisite refreshers:**

- **Slow, salted password hashing:** passwords are guessable, so you process them with Argon2id (a deliberately slow, memory-hungry function) and a random per-user salt.
- **Key hierarchy:** one random root key feeds HKDF, a fast derivation function, which makes a separate subkey for each distinct `info` label.

**When to use this procedure:** whenever code creates, derives, or uses a secret key.

**Three working terms:**

- An **audit** is reading code to find ways an attacker wins.
- A **seed** is the starting value of a predictable generator. The same seed always gives the same output.
- **Exploitability** means how little an attacker needs, and how much work they must do, to use a bug.

> [!question] Entry Prediction
>
> 
>
```python
key = sha256(password)                  # 32 bytes, so "AES-256"

def test_roundtrip():
    box = seal(key, b"hello")
    assert open_box(key, box) == b"hello"    # passes
```
>
> An attacker holds a sealed box. The password is on a list of 1,000,000 common passwords, and the attacker tries $10^9$ per second. How long do they need? Would the test fail if `key` were 32 zero bytes?

> [!check]- Answer & Why  
> They need at most $10^6 / 10^9 = 0.001$ seconds. The authentication tag tells them which guess is right.
>
> The test would still pass with an all-zero key. It checks only that sealing and opening **agree** on a key. It says nothing about whether anyone else can find that key.

---

### Conceptual Why + Worked Example

You need two new moves, then a ranking rule.

#### Move 1: Secret-origin tracing

Start at a key and walk **backward** until you reach the place where unpredictability first entered.

```python
seed = int(time.time())          # 3. origin: the clock
rng  = random.Random(seed)       # 2. fully decided by seed
key  = rng.randbytes(32)         # 1. start here
```

The key is 32 bytes long, which suggests $2^{256}$ possibilities. But an attacker who knows the day it was made has only 86,400 seconds to try, about $2^{16.4}$.

**Why this works:** every later step is a public, repeatable calculation. The attacker can run it too. Those steps cannot add guesses, so the key is only as strong as its origin, and never stronger than its length.

Python's own documentation says the `random` module's generators should not be used for security. [docs.python.org](https://docs.python.org/3/_sources/library/random.rst.txt)

> [!question] Checkpoint 1  
> `key = hkdf(sha256(b"2026-12-25"), None, b"files", 32)`  
> Where is the origin, and roughly how many guesses cover one year?

> [!check]- Answer & Why  
> The origin is the date string. One year needs about 365 guesses. SHA-256 and HKDF are public calculations, so stacking them adds no secrecy.

#### Move 2: Purpose-to-key mapping

A **purpose** is one job for one owner, such as "encrypt tenant 7's invoices". List every purpose and write down exactly what produces its key.

| Purpose | Key comes from |
| --- | --- |
| Encrypt tenant 7's invoices | ROOT + `("invoice", "t7")` |
| Encrypt tenant 8's invoices | ROOT + `("invoice", "t8")` |
| Sign tenant 7's download links | ROOT + `("invoice", "t7")` |

**Why this works:** HKDF is deterministic. The same input secret, salt, `info`, and length give the same bytes, whatever you name the variable.

> [!question] Checkpoint 2  
> Which rows above share a key, and what would fix it?

> [!check]- Answer & Why  
> Rows 1 and 3 share a key. The label names the data (`invoice`) but not the job. Use distinct job labels such as `invoice-aead` and `link-mac`, each with the tenant. Row 2 is already separate because its tenant field differs.

#### The ranking rule

| Tier | What the attacker needs |
| --- | --- |
| 1 | Only what the public or an ordinary user already gets, plus feasible work |
| 2 | A theft first (a file or database), then work |
| 3 | No attack path that you can show from this code |

Within a tier, put larger damage first. If damage is equal, put the easier attack first.

#### Worked example: a file service

A **session cookie** is a small note the server gives a logged-in browser. An HMAC tag lets the server check later that it wrote the note.

```python
# Requirement: each customer receives the webhook key to check our signatures.

def make_master():                        # ran once, at first launch
    random.seed(int(time.time()))
    return random.randbytes(32)

MASTER = load_master()                    # returns what make_master() produced

session_key = hkdf(MASTER, None, b"app-key", 32)
webhook_key = hkdf(MASTER, None, b"app-key", 32)

def sign_session(cookie_body):            # "this user is logged in"
    return hmac_sha256(session_key, cookie_body)

def sign_webhook(body):
    return hmac_sha256(webhook_key, body)

def seal_backup(user_id, password, data):
    key = sha256(password)
    nonce = csprng(12)
    return nonce + aead_seal(key, nonce, data, aad=b"backup")
```

The helpers are teaching names, not a real library. Assume they work correctly, and that `csprng(n)` returns `n` secure random bytes.

**Step 1: trace and map.**

```mermaid
flowchart LR
  C["Clock second<br/>guessable"] --> M["MASTER<br/>32 bytes"]
  M -->|"info = app-key"| K["One shared key"]
  K --> S["Session cookies"]
  K --> W["Webhook signatures"]
  W --> CU["Every customer<br/>holds this key"]
  P["Password<br/>guessable"] -->|"one SHA-256, no salt"| B["Backup key"]
```

**Step 2: state each attack and its cost.**

*Shared label, so one reused key.* Customers are given `webhook_key`, and it is byte-for-byte `session_key`. A customer can write a cookie body saying "I am admin" and tag it correctly. They need no guesses.

*Weak seed.* The attacker knows the launch year and has one cookie with its tag. They try each second, rebuild the key, and compare tags. That is at most 31,536,000 guesses. At an assumed 100,000 per second, it takes about 5 minutes.

*Fast password derivation.* The attacker must first steal a backup. A list of $10^8$ passwords at $10^9$ per second then takes 0.1 seconds. With no salt, equal passwords also give equal keys across users.

**Step 3: rank.**

| Rank | Finding | Tier | Reason |
| --- | --- | --- | --- |
| 1 | Shared session and webhook key | 1 | Zero guessing |
| 2 | Clock-seeded master | 1 | Minutes of guessing |
| 3 | SHA-256 of password | 2 | Needs a stolen backup |

[Inference] Ranks 1 and 2 cause the same damage here, because `MASTER` feeds only that one key, so the easier attack goes first. Both need urgent fixing.

**Step 4: rewrite, with a reason on each fix.** `encode(...)` length-prefixes every field, so field boundaries cannot blur.

```python
def make_master():
    return csprng(32)                      # origin: 256 unpredictable bits

MASTER = load_master()

session_key = hkdf(MASTER, None,           # one job, one label
                   encode(b"files", b"session-mac"), 32)

def webhook_key(customer_id):              # also separate per customer
    return hkdf(MASTER, None,
                encode(b"files", b"webhook-mac", customer_id), 32)

def backup_key(password, salt):            # slow and salted
    return argon2id(password, salt, t=3, p=4, mem_mib=64, length=32)

def sign_session(cookie_body):
    return hmac_sha256(session_key, cookie_body)

def sign_webhook(customer_id, body):
    return hmac_sha256(webhook_key(customer_id), body)

def seal_backup(user_id, password, data):
    salt = csprng(16)                      # public, saved with the output
    nonce = csprng(12)
    aad = encode(b"backup", user_id)       # context binding
    key = backup_key(password, salt)
    return salt + nonce + aead_seal(key, nonce, data, aad)
```

Why these details:

- The Argon2id settings (3 passes, 4 lanes, 64 MiB) are the second recommended option in RFC 9106, for when much less than 2 GiB of memory is available. The same RFC recommends a 16-byte salt for password hashing. [go.googlesource.com](https://go.googlesource.com/crypto/+/89f4e9bb5b38861a69b1b26890a6833138d35ace/argon2/argon2.go)[ietf](https://www.ietf.org/rfc/rfc9106.html)
- `salt=None` in the HKDF calls is **not** a finding once `MASTER` is random. HKDF's salt is optional, though a random one adds strength. [ietf](https://www.ietf.org/rfc/rfc5869.txt)
- The added `user_id` in the associated data comes from your nonce-and-tag audit, which you still run after this one.

---

### Faded Example

Now you fill the gaps. This is a new system with no stored data.

```python
ROOT = load_root()                       # already traced: 32 bytes from csprng

def device_key(serial):                  # authenticates a device's messages;
    return random.Random(serial).randbytes(32)   # serial is printed on its box

def export_key(passphrase):              # protects a config export file
    return hkdf(passphrase, b"fleet", b"export", 32)

def user_key(tenant_id, user_id):        # both IDs are chosen at signup
    return hkdf(ROOT, None, tenant_id + user_id, 32)

def offline_key(tenant_id, user_id):     # sent to the user's app to read notes
    return user_key(tenant_id, user_id)

def seal_note(tenant_id, user_id, note):
    nonce = csprng(12)
    aad = encode(b"note", tenant_id, user_id)
    return nonce + aead_seal(user_key(tenant_id, user_id), nonce, note, aad)

def api_token(tenant_id, user_id, claims):    # claims say what you may do
    return claims + hmac_sha256(user_key(tenant_id, user_id), claims)
```

> [!question] Fill the missing steps
>
> 1. `device_key`: the origin is ____, and the guesses needed are ____.
> 2. `export_key` uses HKDF and a salt. Is it sound? ____
> 3. Two different (tenant, user) pairs that get the same key: ____
> 4. What can an ordinary user do with their `offline_key`? ____
> 5. Rank your four findings: ____
> 6. Rewrite:
>
> 
>
```python
def device_key(serial):             return ____
def export_key(passphrase, salt):   return ____
def note_key(tenant_id, user_id):   return ____
def token_key(tenant_id, user_id):  return ____
```

> [!check]- Answer & Why
>
> 1. The origin is the serial number, which is printed in public. No guessing is needed: one calculation gives the key.
> 2. No. A passphrase chosen by a person is guessable. HKDF cannot amplify entropy and specifies no slowing step. The fixed salt is also shared by every export.
> 3. `("acme", "123")` and `("acme1", "23")` both join to `acme123`. An attacker who registers the second pair is handed the first pair's key.
> 4. The same key signs API tokens, so the user can tag any claims, including "role = admin".
> 5. [Inference] Admin token forging (ordinary account, broadest damage), then the device serial, then the ID collision (needs chosen IDs and knowledge of the victim's IDs), then the export (needs a stolen file and guessing). The middle two could reasonably swap.
> 6. The rewrite:
>
> 
>
```python
def device_key(serial):             # installed in the device at the factory
    return hkdf(ROOT, None, encode(b"fleet", b"device-mac", serial), 32)

def export_key(passphrase, salt):   # salt = csprng(16), saved with the file
    return argon2id(passphrase, salt, t=3, p=4, mem_mib=64, length=32)

def note_key(tenant_id, user_id):
    return hkdf(ROOT, None, encode(b"fleet", b"note-aead", tenant_id, user_id), 32)

def token_key(tenant_id, user_id):
    return hkdf(ROOT, None, encode(b"fleet", b"token-mac", tenant_id, user_id), 32)
```
>
> `offline_key` now returns only `note_key`, and `seal_note` uses it. `api_token` uses `token_key`, which never leaves the server.
>
> A serial is fine as public **context** in `info`. It fails only when it is the **secret** itself.

---

### Boundary Conditions & Failure Modes

| Situation | What it means for your audit |
| --- | --- |
| A key comes from a function you cannot read | Record the origin as **unverified**. Do not pass it. |
| Password is very weak | Argon2id slows guessing but adds no entropy. At an assumed 100 guesses per second, a 10,000-word list falls in 100 seconds. |
| Backup files are publicly downloadable | The password bug moves to tier 1. Rank depends on who can get what. |
| Traffic uses HTTPS | It protects bytes in transit. It does not take a shared key away from a customer who already has it. |
| Data is sealed with AEAD | A valid tag shows that someone knowing the key made it. If the key is guessable, that proves little. |
| Derivation passes | Nonce, context-binding, and comparison bugs may remain. Audit them separately. |
| Old code already ran | Fixing code does not protect data already leaked, and new derivation will not open old boxes. This drill assumes nothing was deployed. |

Tests can help with part of this. A test that two purposes get different keys catches shared labels. A predictable seed passes that same test, so you still have to trace origins by reading.

---

### Exit Check (Unassisted Problem & Transfer)

Work without scrolling up.

```python
# Not yet deployed. On this host, process numbers run from 1 to 32,768.

def setup():                              # ran once, at install
    return random.Random(os.getpid()).randbytes(32)

ROOT = load_root()                        # returns what setup() produced

link_key    = hkdf(ROOT, None, b"v1", 32)   # HMAC on emailed download links
invoice_key = hkdf(ROOT, None, b"v1", 32)   # AEAD for stored invoices

def recovery_key(pin):                    # 6 digits; protects a recovery file
    return argon2id(pin, b"acme-invoices", t=3, p=4, mem_mib=64, length=32)
```

> [!question] Problem 1: Unassisted  
> Trace, map, rank, and rewrite. Assume 100,000 seed guesses per second and 10 Argon2id guesses per second.

> [!check]- Answer & Why  
> **1st: process-number seed (tier 1).** There are 32,768 possible seeds, about 0.33 seconds of work. Anyone with one emailed link can test guesses against its tag. They can then forge links, and can open any invoice ciphertext they obtain.
>
> **2nd: PIN (tier 2).** $10^6 / 10 = 10^5$ seconds, about 28 hours, after stealing a recovery file. The salt is fixed, so that one run of work covers every installation using it. Slow hashing cannot rescue so small a set of guesses.
>
> **3rd: shared label (tier 3).** Link signing and invoice encryption use one key. This code shows no direct exploit, because the key is never handed out. It still breaks key separation.
>
> 
>
```python
def setup():
    return csprng(32)

link_key    = hkdf(ROOT, None, encode(b"inv", b"link-mac"), 32)
invoice_key = hkdf(ROOT, None, encode(b"inv", b"invoice-aead"), 32)

# Replace the PIN with a random code shown to the user once
recovery_code = csprng(16)
def recovery_key(code):
    return hkdf(code, None, encode(b"inv", b"recovery-aead"), 32)
```
>
> HKDF is correct for the new code because its origin is 128 random bits. Replacing the PIN changes the product, so say so in your review. A slower setting would not fix it.

> [!question] Problem 2: Transfer  
> A mobile team proposes `file_key = sha256(password + user_id + file_id)`. Files are encrypted on the phone, and the server must not be able to read them. The server sees both IDs and all ciphertext. The team says: "Every file has a unique 256-bit key, and all tests pass."
>
> What is wrong, and what derivation would you specify?

> [!check]- Answer & Why  
> **Unique is not the same as unpredictable.** Every input except the password is visible to the server, so it can guess passwords at fast-hash speed. There is no random salt, and `user_id + file_id` has ambiguous boundaries.
>
> **Specify two layers:**
>
> 
>
```python
# user_salt = csprng(16), made once per user; the server may store it
user_root = argon2id(password, user_salt, t=3, p=4, mem_mib=64, length=32)
file_key  = hkdf(user_root, None, encode(b"vault", b"file-aead", file_id), 32)
```
>
> Argon2id makes each password guess expensive. HKDF then makes per-file keys cheaply, so the slow step runs once per unlock instead of once per file.
>
> **Remaining limit:** the server can still guess offline, only more slowly. A weak password remains the weak point.

---

### Retention Anchors

| When you see | Ask |
| --- | --- |
| `random`, a time, a process number, a serial | Where is the origin, and how many guesses? |
| A hash or HKDF applied to a password | Where is the slow, salted step? |
| Two identical `info` values, or `a + b` | Do two purposes get the same bytes? |
| One key in two functions | What can a holder of one use do with the other? |
| A key leaving the server | Who holds it, and what else does it open? |

**Invariants**

- A key is no stronger than the guesses needed to rebuild it from its origin.
- Each job for each owner gets its own key.
- Public values can go in `salt` or `info`. They can never be the secret.

**Error traps**

- "It is AES-256." Length is a ceiling, not a measure of strength.
- "The tests pass." Agreement between two functions is not secrecy.
- "It uses HKDF." HKDF separates keys but does not slow password guessing.
