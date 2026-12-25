## Real Keys: Bytes Nobody Can Predict

### Advance Organizer

**Where you are.** Chapter 1 is about ways secrecy breaks. In *Broken Snippet: The Home-Made XOR Cipher* (ch01.it02), the lock itself was weak: a repeating key let known plaintext give the key away. In this unit the lock is flawless and the **key** is the weak part.

**One refresher.** From *Powers of Two and Brute-Force Cost* (ch00.it07): $n$ unknown bits give $2^n$ possibilities, and worst-case search time is possibilities divided by guess rate.

**Problem solved.** Every protection later in this course assumes the attacker cannot guess your key. You will learn to check that assumption in real code, then make it true.

**The production snippet.** A file service locks each uploaded file with a fresh 32-byte key.

```python
import random, time

def new_file_key():
    random.seed(int(time.time()))
    key = bytearray()
    for position in range(32):
        key.append(random.randrange(256))
    return bytes(key)
```

Three terms before you read it:

- A **random number generator** is a function that hands out a sequence of numbers.
- A **seed** is the starting number you give such a generator.
- `time.time()` returns the number of seconds since 1 January 1970 (UTC, the world reference clock). This is called **Unix time**. `int(...)` keeps only the whole seconds.

> [!question] Entry Prediction  
> An attacker has the source code and a copy of one locked file. The file's public details show it was uploaded on 3 March 2026 (UTC), and its key was made at that moment. At most, about how many keys must the attacker try?
>
> - A) $2^{256}$, because the key is 32 bytes
> - B) $2^{255}$, because on average they find it halfway
> - C) 86,400
> - D) Impossible to say, because the key bytes look random

> [!check]- Answer & Why  
> **C.** The only thing that varies from one call to the next is the seed, a whole number of seconds. One day holds $24 \times 60 \times 60 = 86{,}400$ seconds. So this code could have produced at most 86,400 different keys that day.
>
> A and B count every 32-byte string, but the code cannot produce almost any of them. D confuses how the bytes *look* with how they were *made*.

---

### Concrete-to-Abstract Model

#### Concrete: a generator you can run by hand

Here is a toy generator. It keeps one number in memory, called its **state**. To produce the next output, it computes:

$$
\text{new state} = (5 \times \text{state} + 3) \bmod 16
$$

Start with seed 7:

| Step | Calculation | Output |
| --- | --- | --- |
| 1 | $(5 \times 7 + 3) = 38$, remainder 6 | 6 |
| 2 | $(5 \times 6 + 3) = 33$, remainder 1 | 1 |
| 3 | $(5 \times 1 + 3) = 8$, remainder 8 | 8 |
| 4 | $(5 \times 8 + 3) = 43$, remainder 11 | 11 |

The sequence 6, 1, 8, 11 looks jumbled. Yet anyone who knows the rule and the seed 7 gets exactly the same four numbers. There are only 16 possible seeds, so there are only 16 possible sequences, whether you ask for 4 numbers or 4,000.

This is a **predictable seeded generator**: same code and same seed give the same output. Python's `random` module uses a much larger rule, but it replays in the same way.

#### Representational: where the key's variety comes from

```mermaid
flowchart TD
    subgraph BROKEN["Broken: seeded from the clock"]
        T["Upload day is known"] --> S["Seed: one of 86,400 integers"]
        S --> G["Public generator code: same seed, same output"]
        G --> K["32-byte key: at most 86,400 possible values"]
    end
    subgraph SOUND["Sound: operating system secure source"]
        H["Unpredictable hardware events, such as timing noise"] --> R["OS secure generator with hidden state"]
        R --> K2["32-byte key: 2^256 possible values"]
    end
```

#### Abstract: the invariant

A **secret key** is a string of bytes picked so that every possible value of that length is equally likely, and then kept hidden. It is not a word, a date, or anything computed from facts an attacker can learn.

> **Invariant.** When public code computes a key from a starting value, the number of possible keys is **never larger** than the number of starting values the attacker cannot rule out. Making the output longer adds nothing.

A **cryptographically secure random generator** (often shortened to **CSPRNG**) is a generator built so that:

1. **Its starting state cannot be guessed.** The operating system (OS) gathers it from physical events that an outsider cannot observe or reproduce.
2. **Its output does not give away the rest.** Seeing many of its bytes gives no practical way to work out other bytes, past or future.

"Practical" matters: this rests on long public study of the designs, not on a proof that prediction is impossible.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: shrink the search space, then fix it

**Step 1. List everything that feeds the generator.**  
The only input is `int(time.time())`.  
*Why:* after seeding, the generator follows fixed rules. Whatever is not in the seed cannot add variety.

**Step 2. Ask what the attacker knows about that input.**  
They know the upload day.  
*Why:* the code is public, and timestamps are rarely secret. They show up in file details, logs, and web responses.

**Step 3. Count the candidates.**  
One day gives 86,400 seeds. Now find the powers of two on either side:

$$
2^{16} = 65{,}536 < 86{,}400 \le 2^{17} = 131{,}072
$$

*Why:* this turns the count into bits you can compare. The key is 256 bits **long** but only about **17 bits strong**.

**Step 4. Price the search.**  
Assume 1,000,000 guesses per second. Then $86{,}400 \div 1{,}000{,}000 = 0.0864$ seconds at worst.  
*Why:* a bit count means little until it becomes attacker time.

**Step 5. Prove it, as an auditor testing your own system.**  
Treat `unlock` as a perfect black box (you see what goes in and out, not the inside). The right key returns the file, and a wrong key raises `WrongKey`.

```python
def key_from_seed(seed):
    random.seed(seed)
    key = bytearray()
    for position in range(32):
        key.append(random.randrange(256))
    return bytes(key)

def recover_key(locked_file, day_start):
    # day_start = Unix time at 00:00:00 on the upload day
    for seed in range(day_start, day_start + 86_400):
        candidate = key_from_seed(seed)
        try:
            unlock(candidate, locked_file)
            return candidate
        except WrongKey:
            pass                      # try the next second
    raise LookupError("seed is not in this day")
```

*Why it works:* the loop never attacks the lock. It replays key creation.

**Step 6. Repair the source of the key.**

```python
import secrets

def new_file_key():
    return secrets.token_bytes(32)
```

*Why:* `secrets` draws from the OS secure generator. There is no seed for you to choose badly. If the OS source raises an error, let the error stop the operation (fail closed).

**Step 7. Deal with the consequences.**

- A secure key **cannot be rebuilt** from the upload time. The service must store it somewhere protected (how to do that comes later in the course).
- Fixing the code does **not** strengthen old keys. Files locked with them need new keys, and a copy the attacker already took stays exposed.

The same job in other environments:

| Environment | Secure call for 32 bytes |
| --- | --- |
| Python | `secrets.token_bytes(32)` or `os.urandom(32)` |
| Node.js | `crypto.randomBytes(32)` |
| Web browser | `crypto.getRandomValues(new Uint8Array(32))` |

#### Faded step 1: "We'll use microseconds"

> [!question] Complete the estimate  
> A developer changes the seed to `int(time.time() * 1_000_000)`, which counts millionths of a second. The attacker knows the creation time to within 10 seconds.
>
> 1. Number of candidate seeds: ____
> 2. It lies between $2^{\_\_}$ and $2^{\_\_}$
> 3. Worst-case time at 1,000,000 guesses per second: ____

> [!check]- Answer & Why
>
> 1. $10 \times 1{,}000{,}000 = 10{,}000{,}000$
> 2. Between $2^{23} = 8{,}388{,}608$ and $2^{24} = 16{,}777{,}216$
> 3. 10 seconds
>
> A finer clock adds only a few bits. The seed is still a fact about **when** something happened, and the attacker can narrow that down. A coarser real clock would leave even fewer candidates.

#### Faded step 2: a service-authentication secret

> [!question] Fill the blanks  
> A payment provider and your server need a shared secret for authenticating webhook callbacks. It must hold 32 secure random bytes, written as text.
>
> 
>
```python
import base64
import ________

def new_webhook_secret():
    raw = ________.________(________)
    return base64.b64encode(raw).decode("ascii")
```

> [!check]- Answer & Why
>
> 
>
```python
import base64
import secrets

def new_webhook_secret():
    raw = secrets.token_bytes(32)
    return base64.b64encode(raw).decode("ascii")
```
>
> The secrecy comes entirely from `token_bytes`. Base64 is a keyless encoding: it turns the 32 bytes into 44 text characters and adds no strength. Anyone can reverse it.

#### Misconception repair 1: "A 256-bit key is 256 bits strong however it was made"

All four rows below produce a key that is exactly 256 bits long.

| How the 32 bytes were made | Candidates to try | Strength, about |
| --- | --- | --- |
| `secrets.token_bytes(32)` | $2^{256}$ | 256 bits |
| Seeded with microseconds, known within 10 s | 10,000,000 | 24 bits |
| Seeded with seconds, day known | 86,400 | 17 bits |
| One secure random byte, repeated 32 times | 256 | 8 bits |

**Repair:** length sets the **ceiling**. The way the key was made sets the **actual** strength.

#### Misconception repair 2: "It looks random, so it is unpredictable"

These are real outputs of `key_from_seed` (Python 3.13) for seeds one second apart:

```
seed 1772496100 → 2c363eea6db552b60a047bb4bdcd547277a581e7f0bafc009b981f1774279fc6
seed 1772496101 → e57e078fd6ee5294e3d55213541d263807e5e2ee521cd337138ae1b9a4310f11
seed 1772496100 → 2c363eea6db552b60a047bb4bdcd547277a581e7f0bafc009b981f1774279fc6
```

The first two look unrelated. The third repeats the first exactly. You cannot see predictability by staring at output; you have to **read the code that made it**.

**A subtler trap.** Calling `random.seed()` with no argument seeds from the OS, so clock guessing no longer works. It is still unsafe for keys, because it meets only the first of the two secure-generator requirements. Python's generator (called the Mersenne Twister) lets someone who sees 624 consecutive raw 32-bit outputs reconstruct its state and predict what follows. Python's own documentation says not to use `random` for security.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A colleague says: "I printed 1,000 of our keys. They are all different, all 256 bits, and they look completely random. They are fine." Why does this evidence not settle the question? What would?

> [!check]- Answer & Why  
> A seeded generator can produce 1,000 different, jumbled-looking keys while every one of them comes from a small, guessable set of seeds. Looks, length, and difference describe the **output**. Strength depends on **how many possibilities the attacker must consider**, which is set by the source.
>
> The evidence needed is in the code: trace each key back to its source, and confirm it is the OS secure generator with no weak fallback or replacement along the way.

> [!question] 2. Audit an unfamiliar service  
> This code creates a service's API secret (the value a client presents to prove who it is) once, at startup.
>
> 
>
```python
import base64, os, random, time

def new_api_secret():
    random.seed(os.getpid() + int(time.time()))
    raw = random.randbytes(32)
    return base64.b64encode(raw).decode("ascii")
```
>
> `os.getpid()` is the **process ID**, a number the OS gives each running program. `random.randbytes(32)` returns 32 bytes from the seeded generator. The attacker knows the code, knows the service started within a particular hour, and knows process IDs here run from 1 to 32,767. They can test guesses offline.
>
> - (a) How many different secrets are possible?
> - (b) Server A starts at second $t$ with process ID 501. Server B starts at second $t+1$ with process ID 500. What happens?
> - (c) Write the repair.

> [!check]- Answer & Why  
> **(a)** It is tempting to multiply $3{,}600 \times 32{,}767 = 117{,}961{,}200$. But the generator never sees the two numbers separately, only their **sum**. Many pairs give the same sum. The smallest sum is the hour's first second plus 1, and the largest is its last second plus 32,767. That makes $3{,}599 + 32{,}766 + 1 = 36{,}366$ distinct seeds, about **16 bits**, since $2^{15} < 36{,}366 \le 2^{16}$.
>
> **(b)** Both seeds equal $t + 501$, so both servers create the **same secret**. This is a collision, and whoever steals one server's secret can pose as a client of the other.
>
> **(c)**
>
> 
>
```python
import base64, secrets

def new_api_secret():
    raw = secrets.token_bytes(32)
    return base64.b64encode(raw).decode("ascii")
```
>
> Mixing more guessable facts into the seed is not a repair. Replace the source.

> [!question] 3. Review the patch  
> A teammate submits this "reliability improvement" after fixing the service:
>
> 
>
```python
try:
    key = secrets.token_bytes(32)
except Exception:
    key = random.randbytes(32)
```
>
> Do you approve it? And is deploying the fixed generator enough on its own?

> [!check]- Answer & Why  
> **Reject it.** When the secure source fails, the code silently switches to a predictable one and carries on. The result is still 32 bytes, so nothing downstream notices. Fail closed: let the error stop key creation and alert someone.
>
> **Deploying is not enough.** Secrets already issued by the old code are still guessable. Issue new ones, move clients to them, and stop accepting the old ones.

---

### Retention Anchors

**Core primitives**

- **Secret key:** hidden random bytes, with every value of that length equally likely.
- **Seeded generator:** same code and same seed give the same output.
- **Cryptographically secure random generator:** unguessable starting state, and output that does not reveal other output.
- **In Python:** `secrets.token_bytes(32)`.

**Causal edges**

- Guessable seed → few possible keys → attacker replays key creation → secrecy lost, however good the lock is.
- Same seed in two places → same key in two places.
- Longer output from the same seed → no extra strength.

**Audit routine**

1. Trace the key back to its source.
2. If it is seeded, count the **distinct** seeds the attacker cannot rule out.
3. Convert the count to bits and time.
4. Replace the source, remove fallbacks, and replace the exposed keys.

**Boundary conditions**

- A secure generator does not help if the key is later logged, leaked, or committed to a code repository.
- An attacker who can read the machine's memory can read the key, however it was made.
- A strong key gives no guarantee that the cryptography using it is put together correctly.
