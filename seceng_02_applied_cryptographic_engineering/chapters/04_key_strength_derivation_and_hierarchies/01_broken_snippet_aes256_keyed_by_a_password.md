## Broken Snippet: AES-256 Keyed by a Password

A service encrypts its database backup every night and uploads the file to online storage. An operator chose the backup password.

```python
import hashlib

def backup_key(password: str) -> bytes:
    return hashlib.sha256(password.encode("utf-8")).digest()  # 32 bytes = 256 bits

def encrypt_backup(password: str, backup_id: str, data: bytes) -> bytes:
    key = backup_key(password)
    nonce = secure_random_bytes(12)
    aad = encode_fields("backup-v1", backup_id)   # length-prefixed fields
    return nonce + aes_256_gcm_seal(key, nonce, data, aad)
```

The code uses AES-256-GCM, draws a fresh random nonce (one backup per night is far within the per-key message budget), and binds the backup's ID as associated data. Your audit question is **how hard this key is to find.**

### Advance Organizer

**Where you are:** Earlier units mostly treated "the key" as secret random bytes and asked whether it was *used* correctly. This chapter asks where the key *came from*.

**Three refreshers:**

- **Powers of two:** each extra unknown bit doubles the number of values a brute-force attacker may have to try.
- **Real keys:** a key must consist of bytes that nobody can predict, which is why we use a cryptographically secure random generator (CSPRNG).
- **AEAD:** `open` returns the plaintext only if the key, nonce, ciphertext, associated data and tag all match, and otherwise fails.

**Problem this unit solves:** A key can have the right length and type and still be easy to find. You will learn to measure that, and to describe the attack.

> [!question] Entry Prediction  
> An attacker copies one encrypted backup file and has your source code. They do **not** have the password, which is a capitalized word, a year and a symbol (the style of `Harbor2024!`). Which is true?
>
> - **A.** Recovery is infeasible, because the key is 256 bits.
> - **B.** Recovery is possible only by sending guesses to your service, which can block them.
> - **C.** Recovery is possible on the attacker's own computer, quickly.
>
> Commit to one. Also say how the attacker would know that a guess was right.

> [!check]- Answer & Why  
> **C.** The attacker can run your key function on a guess and try to open the copied file. A passing tag says the guess was right. Your service is never contacted, so it cannot block anything.
>
> **A** counts the length of the key, but the attacker guesses the *password*. **B** assumes that testing a guess needs your cooperation, and it does not.

### Concrete-to-Abstract Model

#### Concrete: shrink the password to a 4-digit PIN

| PIN | SHA-256(PIN), first 8 bytes in hexadecimal |
| --- | --- |
| `0000` | `9af15b336e6a9619…` |
| `0001` | `888b19a43b151683…` |
| `1234` | `03ac674216f3e15c…` |

Each full output is 256 bits long and looks random. But there are only 10,000 PINs. SHA-256 is **deterministic** (the same input always gives the same output), so these PINs can produce **at most 10,000 different keys**. An attacker lists all of them and never searches the rest of the 256-bit space.

#### Representational: where the keys can land

```mermaid
flowchart LR
    S["10,000 possible PINs"] -->|"SHA-256: public and deterministic"| R["At most 10,000 reachable keys"]
    R -->|"tiny subset of"| A["All 256-bit strings: 2^256"]
```

#### Abstract: entropy

**Entropy** is the effective size of the guessing problem, written as a power of two. If an attacker who knows *how the secret was chosen* needs a list of $G$ candidates to be sure of including it, then

$$
G = 2^{H} \qquad\Longleftrightarrow\qquad H = \log_2 G
$$

$H$ is the entropy in **bits**. Read $\log_2 G$ as "how many times must I double, starting from 1, to reach $G$?" For 10,000 PINs the answer is about 13.3, because $2^{13} = 8{,}192$ and $2^{14} = 16{,}384$.

This count is exact when every candidate is equally likely. For human choices it is an estimate, since attackers try popular candidates first and often finish sooner.

A **low-entropy secret** is one drawn from a set small enough for an attacker to work through: a PIN, a date, a phone number, or most passwords that people invent.

**Invariant.** For `key = SHA-256(secret)`:

$$
H(\text{key}) \le \min\big(H(\text{secret}),\ 256\big)
$$

A public, deterministic function cannot add unpredictability that its input did not have.

#### The attack: offline guessing

**Offline guessing** means testing guesses on the attacker's own machines, using copied data that reveals whether a guess is right.

```mermaid
flowchart TD
    G["Take the next password from the guess list"] --> H["key = SHA-256(guess)"]
    C["Copied file: nonce, ciphertext, tag. Known backup ID"] --> O
    H --> O["Run AES-256-GCM open on attacker's machine"]
    O -->|"tag rejected"| G
    O -->|"tag accepted"| W["Password found and backup decrypted"]
```

The opposite is **online guessing**, where each guess must be sent to your server, which can count, delay or refuse attempts. Offline, none of those defenses exist. With $R$ guesses per second:

$$
T_{\text{worst}} = \frac{G}{R} \qquad T_{\text{average}} \approx \frac{G}{2R}\ \text{(equally likely candidates)}
$$

### Worked → Faded Practice + Misconception Repair

#### Worked example: audit the backup key

**Assumption for this unit:** $R = 10^{10}$ guesses per second. A single high-end graphics card (a processor that runs many identical calculations at once) computes SHA-256 at roughly this order of magnitude. [Inference] The extra GCM check changes the exact rate, but not the conclusion.

**Step 1. State what the attacker knows.** The file, the code, and the habit of building passwords as word + year + symbol.  
*Why:* the algorithm is public. Only the password is secret.

**Step 2. Count the guess list.**

| Choice | Options (assumed) |
| --- | --- |
| Word | 20,000 |
| Capitalize first letter or not | 2 |
| Year, 1950–2049 | 100 |
| Symbol | 32 |

$$
G = 20{,}000 \times 2 \times 100 \times 32 = 1.28 \times 10^{8}
$$

*Why multiply:* every option of one choice can pair with every option of the others.

**Step 3. Convert to bits.** $2^{27} \approx 1.34 \times 10^8$, so $H \approx 27$ bits.  
*Why:* bits let you compare this secret directly with a random key.

**Step 4. Apply the invariant.** $H(\text{key}) \le \min(27, 256) = 27$ bits.  
*Why:* the key is 256 bits long, but only the listed passwords can have produced it.

**Step 5. Estimate the time.**

$$
T_{\text{worst}} = \frac{1.28 \times 10^{8}}{10^{10}} \approx 0.013 \text{ seconds}
$$

**Step 6. Compare with a random 128-bit key.**

|  | Password-derived key | Random 128-bit key |
| --- | --- | --- |
| Length | 256 bits | 128 bits |
| Effective strength | about 27 bits | 128 bits |
| Candidates | $1.28 \times 10^8$ | $3.4 \times 10^{38}$ |
| Worst-case time | 0.013 s | about $10^{21}$ years |

The **shorter** key is about $2^{101}$ times harder to find.

**Step 7. Write the finding.** "Anyone with a copy of a backup can guess the password offline. The AES key has about 27 bits of effective strength under this guessing model."

What if the attacker does not know the pattern? Suppose they try 1,000 patterns of this size before reaching yours. That adds about 10 bits ($2^{10} = 1{,}024$), giving about 37 bits and about 13 seconds. The verdict stands.

#### Faded step: your turn

> [!question] Faded Practice  
> A support tool encrypts exported customer records with `SHA-256(passphrase)`. The passphrase is **two words**, each picked at random from a 5,000-word list, followed by **two random digits**. The attacker knows this rule.
>
> 1. $G =$ ____ × ____ × ____ = ____
> 2. $H \approx$ ____ bits
> 3. $T_{\text{worst}}$ at $10^{10}$ guesses per second = ____
> 4. Is it acceptable?

> [!check]- Answer & Why
>
> 1. $G = 5{,}000 \times 5{,}000 \times 100 = 2.5 \times 10^9$. Each word is chosen independently, so the word count appears twice.
> 2. $H \approx 31$ bits, because $2^{31} \approx 2.1 \times 10^9$ and $2^{32} \approx 4.3 \times 10^9$.
> 3. $T_{\text{worst}} = 0.25$ seconds.
> 4. **No.** The passphrase may be long on screen, but the attacker counts choices, not characters.

#### Misconception repair

**Misconception 1: "Key length alone determines security."**

Length is a **ceiling** on strength, not a measurement of it. The same applies to the password itself. `Harbor2024!` has 11 characters. *If* each had been picked at random from 95 keyboard characters, there would be $95^{11} \approx 2^{72}$ candidates, about 18,000 years of work at our rate. Built from the pattern, it has about $2^{27}$. The string is identical in both cases; the **way it was chosen** differs. Entropy belongs to the choosing process, so you cannot read it off the string.

**Misconception 2: "Hashing a weak password turns it into a strong key."**

The output *looks* random, but the attacker computes the same public function. Hashing twice, switching to SHA-512 and keeping 32 bytes, or appending a fixed string from the source code leaves the guess list the same size.

Preimage resistance does not rescue you either. It says that an attacker cannot work backward from a hash to an unpredictable input. Here the attacker works **forward**, from likely inputs to their hashes.

**What is not broken:** AES-256, GCM and SHA-256. As with ECB, a sound primitive can sit inside an unsound construction. Removing the GCM tag would not help, because recognizable content such as a file header can also reveal a correct guess, and you would lose integrity.

#### Repair the snippet

The nightly job runs without a human typing anything, so it has no need for a password:

```python
# Generated ONCE with secure_random_bytes(32), then loaded on each run
key = load_backup_key()
```

The rest of `encrypt_backup` can stay. Re-encrypt the old backups that you control. This cannot protect copies an attacker **already took**: those remain open to offline guessing, and changing the password now does not alter them.

If a human truly must supply the secret, plain SHA-256 is not an adequate construction. The next unit takes up that case.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A reviewer says: "It is AES-**256**, and SHA-256 output is indistinguishable from random noise, so brute force is impossible." In three sentences or fewer, explain the error.

> [!check]- Answer & Why  
> The attacker does not search all 256-bit keys; they search likely passwords and hash each one. SHA-256 is public and deterministic, so the reachable keys are no more numerous than the possible passwords. A copied ciphertext with its tag lets the attacker test every candidate offline.
>
> A complete answer names all three links: **small input set → same public derivation → offline test**.

> [!question] 2. Novel application: webhook signing  
> A provider signs webhook callbacks with HMAC-SHA256. Each customer's signing secret is `SHA-256(company name + signup date)`. An attacker finds one logged request containing the raw body and signature. They have a list of 1,000,000 company names and know signup happened within a 5-year window (1,826 days). Assume $10^9$ guesses per second.
>
> Can they guess offline? What do they gain, and what is the fix?

> [!check]- Answer & Why  
> **Yes.** For each candidate, derive the secret, compute HMAC over the logged body, and compare with the logged signature. The signature plays the role that the GCM tag played.
>
> $G = 10^6 \times 1{,}826 \approx 1.8 \times 10^9 \approx 2^{31}$, so the worst case is about **1.8 seconds**.
>
> **Gain:** they can forge callbacks that pass verification, which breaks authenticity. Constant-time comparison and HTTPS do not help, since the attacker ends up holding the real secret.
>
> **Fix:** issue each customer 32 bytes from a CSPRNG, and stop accepting the old secret. Unlike the copied backup, replacing this secret does stop *future* forgeries.

> [!question] 3. Audit a 32-byte key  
> A service creates a 32-byte key from an ordinary random generator seeded with its startup time in whole seconds. An attacker knows which day it started and has one AEAD ciphertext made with the key. Estimate the effective strength.

> [!check]- Answer & Why  
> A day has 86,400 seconds, so $G = 86{,}400 \approx 2^{16.4}$. The whole list takes under 10 microseconds at $10^{10}$ guesses per second.
>
> **Why:** the seed is the only unknown, and a predictable generator turns each seed into exactly one key. No password appears anywhere, yet this is the same failure: a long key produced from a small set of possibilities.

### Retention Anchors

**Core primitives**

- **Entropy:** $H = \log_2 G$, where $G$ is the attacker's effective guess count.
- **Low-entropy secret:** drawn from a set small enough to work through.
- **Offline guessing:** testing candidates on the attacker's machines against copied evidence.

**Causal edges**

- Predictable choice → small guess list → few reachable keys, whatever their length.
- Public, deterministic derivation + ciphertext with tag (or message with MAC) → offline test.
- Offline test → your server's limits, lockouts and logs never come into play.

**Boundary conditions**

- SHA-256 of 32 CSPRNG bytes is still unpredictable. The failure here is the **weak input**.
- An entropy estimate is only as good as its guessing model. A cleverer attacker can make the true strength lower.
- A guesser who must go through your live server faces an online problem, but one leaked file or logged signature can turn it into an offline one.

**Audit question to carry forward:** *Who or what chose this secret, from how many possibilities, and what copied data would confirm a guess?*
