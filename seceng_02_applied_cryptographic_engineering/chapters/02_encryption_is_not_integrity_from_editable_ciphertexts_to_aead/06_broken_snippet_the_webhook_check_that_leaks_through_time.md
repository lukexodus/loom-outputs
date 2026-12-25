## Broken Snippet: The Webhook Check That Leaks Through Time

[Inference] This whole unit carries an inference label, because it includes some marked judgments, toy examples and simulated numbers.

```python
import hmac, hashlib

def same_bytes(a, b):
    if len(a) != len(b):
        return False
    for i in range(len(a)):
        if a[i] != b[i]:
            return False          # leaves at the FIRST wrong byte
    return True

def handle_webhook(secret, raw_body, received_tag):
    expected = hmac.new(secret, raw_body, hashlib.sha256).digest()   # 32 bytes
    if not same_bytes(received_tag, expected):
        raise PermissionError("bad tag")
    process(raw_body)             # e.g. "mark this order as paid"
```

It uses HMAC, keeps the key secret, fails closed, and accepts only the right tag. It can still give an attacker a way to **discover** the right tag one byte at a time.

### Advance Organizer

**Goal.** Explain that attack, count its cost, fix it, and say why production code should use a vetted comparison (one written for this job and reviewed by others).

**What you need first:**

- **Byte functions:** a loop can visit two byte strings position by position and return a result.
- **Webhook:** another system sends your server a request, and anyone who can reach the address can send one too.
- **HMAC:** the same key and body always give the same tag, and only key holders can compute it.
- **XOR:** `x ^ y` is zero exactly when `x` equals `y`.

**One small new tool: OR on bits.** Written `|` in Python, it gives a 1 wherever *either* input has a 1.

```
  00000000        00000100
| 00000100      | 00000000
= 00000100      = 00000100   ← once a 1 is in, OR with more values never removes it
```

**When this procedure applies.** Use it whenever your code compares a secret, or a value computed from a secret, with something a requester sent: MAC tags, API keys, password-reset codes.

> [!question] Entry Prediction  
> A tag is 32 bytes, so there are $2^{256}$ possible tags. The attacker can send as many requests as they like and has a *perfect* stopwatch on `same_bytes`. Roughly how many different tags must they try to find the correct one?

> [!check]- Answer & Why  
> At most $32 \times 256 = 8192$. The running time reveals how many leading bytes were right, so each byte can be solved separately. The costs of the 32 bytes **add** instead of **multiplying**.

---

### Conceptual Why + Worked Example

#### Step 1: Watch the loop on a tiny tag

Pretend the correct tag is only 4 bytes: `7A 10 C3 5E`.

| Guess | Where the loop stops | Byte checks |
| --- | --- | --- |
| `00 00 00 00` | byte 1 wrong | 1 |
| `7A 00 00 00` | byte 2 wrong | 2 |
| `7A 10 00 00` | byte 3 wrong | 3 |

Every reply says "bad tag", but the **amount of work** differs.

- An **early-exit comparison** is one that stops as soon as it knows the answer. Here, that means stopping at the first mismatch.
- A **timing side channel** is information that leaks through *how long* something takes, not through what it says.

This is the pattern of the padding oracle: the server answers a small question about your guess, over and over. There the clue could be a distinct error or a timing gap. Here the clue is "how far did the loop get?"

```mermaid
flowchart TD
    A["Loop stops at the first wrong byte"] --> B["Running time depends on how many leading bytes are right"]
    B --> C["Attacker tries values for the next byte and times each"]
    C --> D["The slower value is the correct one"]
    D --> E["Keep it and move to the next position"]
    E -->|"until 32 bytes are known"| C
```

#### Step 2: Run the attack

The attacker picks a body they want accepted, such as "order A17 is paid", and keeps it **unchanged**.

1. **Byte 1:** try `00` to `FF` in the first position. Only `7A` produces 2 checks. *Why:* a correct byte lets the loop reach the next one.
2. **Byte 2:** keep `7A` and vary the second position. Only `10` produces 3 checks.
3. **Byte 3:** keep `7A 10`. Only `C3` produces 4 checks.
4. **Last byte:** no stopwatch is needed. Try values until the server **accepts**.

*Why does the target stay still?* The body and key do not change, so the server recomputes the same expected tag every time.

The attacker never learns the key. They learn the valid tag **for that one body**, which is enough to forge that one message.

#### Step 3: Count the cost

|  | Guess the whole tag at once | Use the timing clue |
| --- | --- | --- |
| 4-byte toy | $256^4 = 2^{32}$ | $4 \times 256 = 1024$ |
| Real 32-byte tag | $256^{32} = 2^{256}$ | $32 \times 256 = 8192 = 2^{13}$ |

These are maximum counts of different candidate tags. With a noisy clock, each candidate must be timed many times.

A longer key would not help, because this attack never searches for the key. HTTPS does not help either: the attacker is the client at one end of the encrypted pipe.

> [!question] Checkpoint 1  
> The attacker has recovered the tag for "order A17 is paid". Can they now reuse that work to forge "order B99 is paid"?

> [!check]- Answer & Why  
> No. A different body has a different expected tag, so they must run the attack again. The leak reveals the tag being compared, not the HMAC key.

---

### Misconception 1: "Network noise makes this impossible"

A real request passes through networks and a busy server, so timings wobble. One measurement tells the attacker very little. **Many** measurements can tell much more.

Here is a computer **simulation**, not a real network. A wrong byte takes 50,000 ns (nanoseconds, billionths of a second) on average, and a right byte takes 50,010 ns. Each request has random noise of typically about 1,000 ns, which is 100 times the signal.

| Timings averaged per guess | Wrong-byte average | Right-byte average | Measured gap | Typical error in the gap |
| --- | --- | --- | --- | --- |
| 100 | 49,984.7 | 50,014.2 | 29.6 | about 141 |
| 10,000 | 49,996.2 | 50,018.1 | 21.9 | about 14 |
| 1,000,000 | 50,002.6 | 50,009.5 | 6.8 | about 1.4 |

All values are in ns, and gaps were calculated before rounding. The true gap is 10. With 100 or 10,000 samples, the error is bigger than the gap, so those results cannot be trusted. With a million, the signal stands well clear of the noise.

The rule for independent random noise like this: **4 times as many samples cuts the error in half.**

In this simulation, a million (about $2^{20}$) samples for each of $2^{13}$ candidates is $2^{33}$, or about 8 billion requests. That is expensive, but nowhere near $2^{256}$.

#### What real measurements show

- A 2009 study reported that filtering out noise let attackers measure timing differences of 15 to 100 microseconds across the Internet, and around 100 ns on a local network. A microsecond is 1,000 ns. [math.utah.edu](https://ftp.math.utah.edu/pub/tex/bib/idx/tissec/12/3/17-17.html)
- A 2020 study compared the *order* in which replies to simultaneous requests came back. Over the Internet, it detected differences as small as 100ns on servers that handled those requests in the way the method needs. [lirias.kuleuven.be](https://lirias.kuleuven.be/3095733)

[Inference] A single byte check may take much less than the differences reported above, so these studies do not prove that every early-exit comparison can be exploited remotely. Noise raises the attacker's cost, but it is not a protection you can rely on.

### Misconception 2: "A random delay closes the leak"

Suppose you add a random wait of 0 to 1 millisecond (1,000,000 ns).

- Wrong guesses gain 500,000 ns **on average**.
- Right guesses gain the same amount on average.
- The 10 ns gap between their averages is still there.

A random delay is only more noise. With the simulation's numbers, it would require roughly 80,000 times as many samples. That is a large extra cost, but the secret still affects the timing. Remove the cause instead.

> [!question] Checkpoint 2  
> The typical noise doubles. About how many times as many samples are needed for the same reliability?

> [!check]- Answer & Why  
> Four times. Doubling the noise doubles the error, and it takes 4 times the samples to halve the error again.

---

### The Fix: Do the Same Work Every Time

A **constant-time comparison** is one whose running time does not depend on the *contents* of the secret. It does not mean "instant", or the same duration for every input length.

```python
def constant_time_equals(a, b):
    if len(a) != len(b):          # SHA-256 tag length (32) is public knowledge
        return False
    diff = 0                      # "no difference seen yet"
    for i in range(len(a)):       # visit every position, always
        diff |= a[i] ^ b[i]       # XOR finds a difference; OR remembers it
    return diff == 0              # decide only after the loop
```

For the toy tag `7A 10 C3 5E`:

| Guess | `diff` after each byte (hex) | Checks | Result |
| --- | --- | --- | --- |
| `00 10 C3 5E` | 7A, 7A, 7A, 7A | 4 | reject |
| `7A 10 C3 5F` | 00, 00, 00, 01 | 4 | reject |

An early mistake and a late mistake now cause the same number of checks, so the loop no longer says how far you got.

#### In production, call the vetted function

```python
if not hmac.compare_digest(received_tag, expected):
    raise PermissionError("bad tag")
```

Python's documentation says `compare_digest` is designed to resist timing analysis by not stopping early based on content. It also advises using it rather than `==` when checking a digest supplied from outside. [chromium.googlesource.com](https://chromium.googlesource.com/external/github.com/python/cpython/+/9a235416c19edb3ab6fd2808a8917f5831e5a5ba/Doc/library/hmac.rst)[chromium.googlesource.com](https://chromium.googlesource.com/external/github.com/python/cpython/+/fdec4df45ab69fc25019565992d95b26b4e37523/Doc/library/hmac.rst)

The loop above teaches the idea. [Inference] It should not be your production defence, because Python does not promise that each of those operations takes identical time. In other languages, the compiler (the tool that turns source code into machine instructions) may rewrite a careful loop.

---

### Faded Example

The tag now arrives as hexadecimal text in a header. Fill in the five blanks.

```python
def verify(secret, raw_body, header_hex):
    try:
        received = bytes.fromhex(header_hex)
    except ValueError:
        return False                       # bad input: fail closed
    expected = hmac.new(secret, raw_body, hashlib.sha256).digest()
    if len(received) != ____:              # (1)
        return False
    diff = ____                            # (2)
    for i in range(len(expected)):
        diff = diff ____ (received[i] ____ expected[i])   # (3) (4)
    return ____                            # (5)
```

> [!question] Faded Step  
> Fill blanks (1) to (5). Then say which single library line could replace everything from the length check to the end.

> [!check]- Answer & Why
>
> 1. `len(expected)`, which is 32. The required length comes from *your* side, never from the requester.
> 2. `0`, meaning no difference has been seen.
> 3. `|`, so a recorded difference cannot disappear.
> 4. `^`, which is nonzero exactly when the two bytes differ.
> 5. `diff == 0`, decided only after every byte has been visited.
>
> Library line: `return hmac.compare_digest(received, expected)`.

---

### Boundary Conditions & Failure Modes

| Mistake or limit | What goes wrong | What to do |
| --- | --- | --- |
| `diff ^= a[i] ^ b[i]` | Two equal differences cancel, so a wrong tag can pass | Accumulate with `|` |
| `if diff: return False` inside the loop | The early exit is back | Return after the loop |
| Comparing only `expected[:len(received)]` | An **empty** tag matches | Require the full, fixed length |
| Comparing hex strings with `==` | Still no constant-time promise | Use `compare_digest` |
| Logging or returning the expected tag | The answer is handed out directly | Never reveal it |

**About `==`.** [Inference] A language's built-in equality may check several bytes per step, so it may not leak as neatly as our toy loop. The count of $32 \times 256$ assumes a byte-by-byte early exit. A messier leak is still not a safety promise.

**About length.** `compare_digest` can still reveal something about input lengths and types when lengths differ, though not the values. An HMAC-SHA256 tag length is already public. [chromium.googlesource.com](https://chromium.googlesource.com/external/github.com/python/cpython/+/9a235416c19edb3ab6fd2808a8917f5831e5a5ba/Doc/library/hmac.rst)

**What this fix does not cover.** It protects the comparison only. It does not help if the key is stolen, or if someone sends an old, genuine request again. Limiting how many requests a client may send raises attack cost but leaves the leak in place.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem: audit this service-to-service check
>
> 
>
```python
def check_call(key, body, tag):
    good = hmac.new(key, body, hashlib.sha256).digest()[:16]   # 16-byte tag
    time.sleep(random.random() / 1000)                         # "anti-timing"
    for x, y in zip(tag, good):     # zip stops at the end of the SHORTER input
        if x != y:
            return False
    return True
```
>
> Find every flaw. Give the guessing cost with and without the timing clue. Write the fix.

> [!check]- Answer & Why  
> **Flaw 1, the most urgent: no length check.** With `tag = b""`, the loop runs zero times and the function returns `True`. Anyone can forge any body with no guessing or timing.
>
> **Flaw 2: early exit.** It creates a timing side channel. Guessing a full 16-byte tag means up to $2^{128}$ candidates. With the clue, it is at most $16 \times 256 = 4096$ candidates, each possibly timed many times.
>
> **Flaw 3: the random sleep.** It adds noise but does not remove the dependence on the secret.
>
> 
>
```python
def check_call(key, body, tag):
    good = hmac.new(key, body, hashlib.sha256).digest()[:16]
    return hmac.compare_digest(tag, good)   # wrong lengths are rejected too
```

> [!question] Transfer: a leak with no byte loop in sight  
> A server receives a sender ID, a large body and a tag. For an **unknown** ID, it rejects immediately. For a **known** ID, it loads that sender's key, computes HMAC over the body, calls `compare_digest`, and rejects a bad tag with the same message. What can an attacker learn, and how would you reduce it?

> [!check]- Answer & Why  
> They can learn **which sender IDs exist**. Known IDs cause extra HMAC work, and a larger body makes that work take longer. The safe tag comparison cannot hide differences that happen *around* it.
>
> To reduce the leak, do the HMAC and comparison for unknown IDs too, using a random dummy key, then always reject them with the same message. [Inference] This removes the largest difference, but looking up known and unknown IDs may still take different amounts of time, so measure it.

You are ready to move on if you can explain without looking why the costs **add** rather than **multiply**, and apply that to the transfer case.

---

### Retention Anchors

**Decision trigger:** "Requester input is being compared with a secret or secret-derived value." Reach for `hmac.compare_digest` or your platform's vetted equivalent.

**Invariants (things that must always be true):**

- The expected length is fixed by your code.
- How long the comparison takes does not depend on where the bytes differ.
- Bad or malformed input is rejected.

**The one-line derivation:** early exit reveals the matching prefix (the correct bytes at the front), so solve one byte at a time: $2^{256}$ becomes at most $32 \times 256$ timed candidates.

**Error traps:**

- "The network is too noisy." Repeated measurements can recover signals from noise.
- "We added a random delay." The secret still affects the average.
- "We use a 256-bit key." Key length does not repair a leaky check.
- "We wrote our own constant-time loop." Call the vetted one.

**Next:** you now have a sound way to check a tag. The next unit asks how to combine a cipher with a MAC, and why the order matters.
