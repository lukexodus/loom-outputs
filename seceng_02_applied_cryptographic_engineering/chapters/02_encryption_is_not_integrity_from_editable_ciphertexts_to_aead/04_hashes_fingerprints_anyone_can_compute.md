## Hashes: Fingerprints Anyone Can Compute

### Advance Organizer

In *Broken Snippet: Editing an Encrypted Amount*, you changed a ciphertext without knowing the key. Encryption hid the amount but did not protect it from editing.

A common first repair is to attach a **fingerprint** of the message and check it on arrival. This unit shows what such a fingerprint can and cannot do.

| Question | Tool | Covered here? |
| --- | --- | --- |
| Can an attacker read it? (confidentiality) | Encryption | Earlier |
| Are these the same bytes I expected? | Hash | **Yes** |
| Did a holder of a secret produce this? (authenticity) | Something that involves a secret | Next unit |

Two words to know first. A **digest** is the short fingerprint computed from some data. A **checksum** is any such value sent along with data so the receiver can check it.

> [!question] Entry Prediction  
> A shop receives order notifications as webhook callbacks over HTTPS. Each request carries the order in its body and the SHA-256 digest of that body in a header. The server rejects any mismatch. An attacker knows the callback URL and the message format, but holds no keys or passwords. Can they get a fake order accepted? Decide, and name what they would need.

> [!check]- Answer & Why  
> **Yes.** They need only the ability to compute SHA-256, which is public and takes no key. They write any order they like, compute its digest, and send both. The server's check passes because it asks only whether the body and the header agree with each other.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the broken snippet

The body uses JSON, a text format made of `"name": value` pairs.

```python
import hashlib, json

def handle_webhook(headers, raw_body):          # raw_body is bytes
    expected = hashlib.sha256(raw_body).hexdigest()
    if headers.get("X-Checksum") != expected:
        raise ValueError("integrity check failed")   # fails closed
    ship_order(json.loads(raw_body))
```

This looks careful. It checks before acting, and it fails closed. The flaw is in *what* it checks.

#### Worked example: edit, recompute, send

| Step | What the attacker does | Why it works |
| --- | --- | --- |
| 1 | Learns the format of a genuine request, for example from documentation or a leaked log | The format is not a secret |
| 2 | Changes the recipient and quantity | The body is ordinary bytes |
| 3 | Runs SHA-256 on the **new** body | The algorithm is public and keyless |
| 4 | Sends both over their own HTTPS connection | The URL accepts connections from clients |

These are real SHA-256 values (first 16 of 64 hex characters):

| Body | Digest |
| --- | --- |
| `{"order":"A1001","ship_to":"Alice","qty":1}` | `3b0de2b6a4585dae…` |
| `{"order":"A1001","ship_to":"Mallory","qty":50}` | `d5aa65bf7da86652…` |

The server computes `d5aa65bf…` from the forged body, finds `d5aa65bf…` in the header, and ships. The attacker did not break SHA-256. They **used it exactly as designed**.

#### Representational: what the check can see

```mermaid
flowchart LR
    S["Real sender"] -->|"body + SHA-256 of body"| R["Webhook handler"]
    A["Attacker with no secrets"] -->|"forged body + SHA-256 of forged body"| R
    R --> C{"Does the received body hash to the received checksum?"}
    C -->|"Yes, for both senders"| SHIP["Order shipped"]
    C -->|"No, for example accidental damage"| REJ["Request rejected"]
```

#### Abstract: the definition and the rule

A **cryptographic hash function** $H$ is a public function with these basic features:

- It takes input of practically any length and returns a fixed number of bits, $n$. SHA-256 has $n = 256$, which is 32 bytes or 64 hex characters.
- It has no key. The same input gives the same digest to everyone.
- A tiny input change gives an unrelated-looking digest. Changing only `"qty":1` to `"qty":2` turns `3b0de2b6…` into `b01d98ff…`.

It must also resist the attacks in the next section.

> **Invariant.** A digest check shows only that the data matches *that digest*. It detects deliberate tampering only if the expected digest arrives by a route the attacker **cannot write to**.

A hash does not remove the integrity problem. It shrinks it, from protecting a large file to protecting 32 bytes.

### First-Principles Mechanism & Misconceptions

#### The promises that make a hash "cryptographic"

Infinitely many possible inputs share a finite number of digests, so different inputs with equal digests **must exist**. Such a pair is a collision. Security means nobody can feasibly *find* what they need.

| Property | Attacker is given | Attacker must find | Best work for an ideal hash |
| --- | --- | --- | --- |
| **Preimage resistance** | A digest $d$ | Any input $x$ with $H(x) = d$ | About $2^n$ guesses |
| **Second-preimage resistance** (a stricter cousin) | A specific input $x$ | A different $x'$ with $H(x') = H(x)$ | About $2^n$ guesses |
| **Collision resistance** | Nothing fixed | Any two different inputs with equal digests | About $2^{n/2}$ hashes |

An *ideal* hash is one whose digests behave like random picks from all $2^n$ possibilities.

#### Why collisions are so much cheaper

**Preimage:** you have one fixed target. Each guess hits it with chance $1/2^n$, so you expect to need on the order of $2^n$ guesses.

**Collision:** there is no fixed target. Every new digest can match *any* earlier one.

1. Hash $q$ different messages.
2. These form $q(q-1)/2$ pairs, which is about $q^2/2$.
3. Each pair matches with chance $1/2^n$.
4. While the result is small, the collision chance is about pairs ÷ space:

$$
\text{chance} \approx \frac{q^2/2}{2^n}
$$

5. The chance becomes substantial when $q^2$ is about as large as $2^n$. Since $2^{n/2} \times 2^{n/2} = 2^n$, that happens at

$$
q \approx 2^{n/2}
$$

At exactly this $q$, the shortcut says one half. The shortcut is rough there (the true value is about 0.39), but the scale of the work is right.

#### Worked example: a toy 16-bit hash

Let `toy(x)` be the first 4 hex characters of SHA-256. There are $2^{16} = 65{,}536$ possible outputs. Running it on `order-1`, `order-2`, and so on gives:

| Goal | Prediction | Actual result |
| --- | --- | --- |
| Any collision | Around $2^8 = 256$ messages | `order-57` and `order-230` both give `b38e` (230 messages) |
| Match the digest of `order-1`, which is `0baf` | Around 65,536 tries | First match is `order-100587` |

"Around" matters: single runs land above or below the estimate.

Now scale up, assuming an illustrative one billion hashes per second on an ideal hash:

| Digest bits $n$ | Preimage work | Collision work | Time to do the collision work |
| --- | --- | --- | --- |
| 64 | $2^{64}$ | $2^{32}$ | About 4 seconds |
| 128 | $2^{128}$ | $2^{64}$ | About 585 years on one such machine, far less with thousands |
| 256 | $2^{256}$ | $2^{128}$ | About $10^{22}$ years |

#### Faded example: why collisions matter

An approval system shows a manager a request, records only its digest, and later executes any text with that digest. The attacker writes the request the manager will see. The system uses `toy`.

- **Step 1 (given):** Prepare $q$ harmless variants: `refund 10 to alice, ref 1`, `ref 2`, and so on.
- **Step 2 (given):** Prepare $q$ harmful variants: `refund 9000 to mallory, ref 1`, `ref 2`, and so on.

> [!question] Your steps  
> **Step 3:** How many harmless–harmful pairs are there, and roughly what $q$ makes a cross-match likely?  
> **Step 4:** Which property is the attacker defeating, and why is it not preimage resistance?

> [!check]- Answer & Why  
> **Step 3:** Every harmless variant can pair with every harmful one, giving $q^2$ pairs. A match becomes likely when $q^2$ is near 65,536, so $q$ is in the low hundreds (near 256). In a real run, 181 variants of each were enough: `refund 10 to alice, ref 181` and `refund 9000 to mallory, ref 13` both give `2a7b`.
>
> **Step 4:** **Collision resistance.** The attacker is free to choose *both* texts, so there is no fixed target. The manager approves the first, and the attacker later submits the second. With full SHA-256, the same method needs about $2^{128}$ variants, which is infeasible.

#### Misconception 1: "A SHA-256 checksum stops deliberate tampering"

> [!question] Predict  
> A teammate proposes switching the webhook to SHA-512, which has twice as many output bits. How much harder is the forgery now?

> [!check]- Answer & Why  
> **Not meaningfully harder.** The attacker still computes one hash of their own body. They are not searching for a preimage or a collision, so output length plays no part.

**Refute:** collision and preimage resistance limit attackers who must *match a digest they cannot replace*. Here the attacker replaces it.

**Repair:** ask who can produce a value the receiver will accept. If the answer is "anyone", it does not protect against an attacker. Either deliver the expected digest by a protected route or use a check that requires a secret. Do not improvise one by stirring a key into a hash, because this has traps. The next unit gives the proper construction.

Length also does not settle the hash choice itself. $2^{n/2}$ is a **ceiling** on collision security, not a guarantee. MD5 (128 bits) and SHA-1 (160 bits) have structural weaknesses that produce collisions far below that ceiling. MD5 collisions take seconds, and a public SHA-1 collision in 2017 took about $2^{63}$ work instead of $2^{80}$. Do not use either where collisions matter.

#### Misconception 2: "Hashing is a form of encryption"

> [!question] Predict  
> A database stores the SHA-256 of each user's 6-digit recovery code, and the design note says the codes are "encrypted". The database leaks. Can anyone decrypt them? Can the attacker learn them?

> [!check]- Answer & Why  
> There is **nothing to decrypt**: no key and no decryption function exist. The attacker can still learn the codes by hashing all $10^6$ possibilities and looking for matches. At one billion per second, that takes about a millisecond.

**Repair:** preimage resistance protects a secret only when the input is too unpredictable to guess. The $2^n$ figure describes searching blindly, not searching a list of a million candidates.

|  | Encryption | Hashing |
| --- | --- | --- |
| Key | Yes | No |
| Meant to be reversed | Yes, by the key holder | No |
| Output length | Grows with the input | Fixed |
| Purpose | Hide content | Fingerprint content |

#### Boundary conditions

- **HTTPS does not rescue the snippet.** Ordinary HTTPS protects bytes inside one connection. It does not show that the client is your real sender, since the attacker can open a properly encrypted connection of their own. It also stops protecting once the connection ends, for example after the data is saved to a queue.
- **Hashes see exact bytes.** Adding spaces after the colons and commas in the Alice order changes its digest from `3b0de2b6…` to `b6ad22d8…`. Hash the raw body, not a rebuilt copy.
- **Ambiguous joining survives hashing.** Account `12` with amount `345`, and account `123` with amount `45`, both join to `12345`. They have equal digests because the input bytes are identical. Use length-prefixed fields.

### Contrasting Cases

| Case | Who can change what | What the check achieves |
| --- | --- | --- |
| **A.** File comes from a mirror server; digest comes from the project's own HTTPS page | Attacker controls only the mirror | **Detects tampering.** The attacker would need a second preimage. |
| **B.** File and digest both come from the mirror | Attacker controls both | Detects accidents only. The attacker replaces both. |
| **C.** Users upload files that are stored and identified by their SHA-256 | Attacker chooses the files | **Relies on collision resistance**, so that two different files do not get one identity. |
| **D.** CRC32, a simple 32-bit checksum, guards against disk errors | No attacker assumed | Suitable for random damage. It is **not** a cryptographic hash, since matching values are easy to construct. |
| **Non-example.** Base64 of a file | Anyone | Not a hash: it is reversible and its length grows with the input. |

A and B run the same code. The difference is the **route the expected digest takes**.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why finding a collision takes about $2^{n/2}$ work while finding a preimage takes about $2^n$.

> [!check]- Answer & Why  
> A preimage search has one fixed target, so each guess adds one chance of $1/2^n$. A collision search accepts any match among all digests so far. $q$ digests form about $q^2/2$ pairs, so the chance grows with $q^2$ and becomes substantial when $q^2$ is near $2^n$, giving $q \approx 2^{n/2}$.

> [!question] 2. Discrimination  
> A deployment script downloads `app.bin` and checks it against a SHA-256 digest. Which version resists an attacker who controls the download server?  
> (a) The digest is downloaded from `app.bin.sha256` on the same server.  
> (b) The digest is written into the script, which was reviewed and which the attacker cannot edit.

> [!check]- Answer & Why  
> **(b).** The expected value arrives by a route the attacker cannot write to, so replacing the file requires a second preimage. In (a), the attacker replaces the file and recomputes the digest.

> [!question] 3. Novel transfer  
> A developer encrypts `body || SHA-256(body)` in counter mode, where `||` means "joined to". The receiver decrypts and checks the digest. The attacker knows the original `body` and can modify the ciphertext. Can they substitute a different body of the same length? Give the operation.

> [!check]- Answer & Why  
> **Yes.** Call the old body $m$, the new one $m'$, and the ciphertext $C$. The attacker can compute both digests, then sends
>
> $$
> C' = C \oplus \big( (m \oplus m') \,||\, (H(m) \oplus H(m')) \big)
> $$
>
> Counter mode XORs a keystream with the plaintext, so this decrypts to $m' \,||\, H(m')$ and the check passes. Encryption hid the digest, but its old value was **predictable** from the known body and its ciphertext was editable. No key was recovered and SHA-256 was not broken.

> [!question] 4. Spiral link: the birthday bound  
> A storage service identifies files by the first 64 bits of SHA-256. Attackers may upload any files. Roughly how much work produces two files with one identifier? Is "a preimage costs $2^{64}$, so we are safe" a sound argument?

> [!check]- Answer & Why  
> About $2^{32}$ hashes, roughly 4 seconds at one billion per second, ignoring storage and other overhead. The argument is **unsound**. It cites the fixed-target cost, while an uploader can choose both files and get the pair-counting advantage from *Collisions by Counting Pairs*. Truncating a digest reduces $n$. Keep the full 256 bits.

### Retention Anchors

**Primitives**

- **Hash:** public, keyless, any input to $n$ bits.
- **Preimage:** given a digest, find an input. About $2^n$.
- **Second preimage:** given an input, find a different match. About $2^n$.
- **Collision:** find any matching pair. About $2^{n/2}$ at most.

**Causal edges**

- Public and keyless → anyone can recompute a digest after editing.
- Many pairs → collisions arrive near the square root of the space.
- Predictable input → guessing defeats the secrecy you hoped the hash would give.
- Expected digest on a protected route → tampering with the data becomes detectable.

**Refuted**

- "A checksum stops attackers." Not if they can replace the checksum.
- "Hashing is encryption." There is no key and no decryption.
- "A longer digest fixes it." Length does not create a secret.
- "HTTPS proves who sent it." Ordinary HTTPS does not identify your webhook sender.
