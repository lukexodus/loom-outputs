## Hashes, MACs, and key derivation

### Advance Organizer

Chapter 12 assembles the toolbox that a secure connection is built from. The previous unit gave you **authenticated encryption (AEAD)**: one shared key that both hides data and detects tampering, as long as no nonce repeats. This unit opens the toolbox and shows three parts that sit underneath it and beside it. You will also use these parts later, in the secure-connection setup (the *handshake*), which starts in the next units.

You also need one idea from clock arithmetic (ch00.it10): some operations are easy forward and infeasible to reverse. Hashing has that same one-way flavor, but it is a different kind of one-way, and the difference is the heart of this unit.

Two problems drive everything here:

1. **Tampering detection.** Someone on the path can change bytes. How can a receiver tell?
2. **Key supply.** Setup produces *one* shared secret, but a safe connection needs *several* keys. Where do the others come from?

The three new ideas, in order:

| Idea | One-line job |
| --- | --- |
| **Hash** | Turn any amount of data into a short fixed-size fingerprint |
| **MAC / HMAC** | A fingerprint that only people holding a key can produce |
| **Key derivation** | Expand one secret into several independent keys |

### Entry Prediction

> [!question] Entry Prediction  
> Alice sends Bob the message `PAY 10 TO BOB` and, to protect it, appends its SHA-256 fingerprint (a public, keyless function: anyone can compute it). Mallory sits on the path and can alter any bytes in transit. Bob recomputes the fingerprint of what he receives and checks that it matches the one attached.  
> Can Mallory change the payment without Bob noticing? Commit to yes or no, with one sentence of reasoning, before reading on.
>
> > [!check]- Answer & Why  
> > **Yes, Mallory succeeds.** She changes the message to `PAY 99 TO MAL`, computes the SHA-256 of the new message herself (the function is public and needs no secret), and replaces the attached fingerprint. Bob's check passes, because the fingerprint matches the message he received. A keyless fingerprint only shows that the message and fingerprint agree with each other. It says nothing about who produced them. This is the same weakness you saw with the IPv4 header checksum in ch05: anyone who changes the data can recompute the check.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the checksum next to a download

Download pages often print a long hex string beside the file. You download the file, run one command, and compare:

```bash
printf 'hello' | sha256sum
# 2cf24dba5fb0a30e26e83b2ac5b9e29e1b161e5c1fa7425e73043362938b9824  -
```

`printf` is used because `echo` adds a trailing LF byte, which changes the input and therefore the output:

```bash
echo hello | sha256sum
# 5891b5b522d5df086d0ff0b110fbd9d21bb4fc7163af34d08286a2e846f6be03  -
```

The input bytes are `68 65 6c 6c 6f` in the first case and `68 65 6c 6c 6f 0a` in the second. That is framing (ch00) showing up again: one extra delimiter byte gives a completely different fingerprint.

#### Representational: inputs and outputs side by side

All outputs below are SHA-256, which always produces 256 bits = 32 bytes = 64 hex digits.

| Input | Input size | SHA-256 output (hex) |
| --- | --- | --- |
| *(empty)* | 0 bytes | `e3b0c442 98fc1c14 9afbf4c8 996fb924 27ae41e4 649b934c a495991b 7852b855` |
| `abc` | 3 bytes | `ba7816bf 8f01cfea 414140de 5dae2223 b00361a3 96177a9c b410ff61 f20015ad` |
| `hello` | 5 bytes | `2cf24dba 5fb0a30e 26e83b2a c5b9e29e 1b161e5c 1fa7425e 73043362 938b9824` |
| `Hello` | 5 bytes | `185f8db3 2271fe25 f561a6fc 938b2e26 4306ec30 4eda5180 07d17648 26381969` |
| one million zero bytes | 1,000,000 bytes | `d29751f2 649b32ff 572b5e0a 9f541ea6 60a50f94 ff0beedf b0b692b9 24cc8025` |

Look at three things:

- **Fixed size.** Zero bytes in, one million bytes in: the output is always 32 bytes.
- **Deterministic.** The same input always gives the same output. That is what lets two parties compare.
- **Violent sensitivity.** `hello` and `Hello` differ in exactly one bit (`0x68` vs `0x48`, a XOR of `0x20`). Yet 125 of the 256 output bits differ, roughly half. This is called the **avalanche effect**: a tiny change in input scrambles the whole output, so you cannot "nudge" an output toward a target.

#### Abstract: what a hash function promises

A **cryptographic hash function** $H$ maps any byte string to a fixed-size **fingerprint** (also called a *digest*). It promises two hard problems:

- **Preimage resistance:** given a fingerprint $y$, it is infeasible to find *any* input $x$ with $H(x) = y$. For a 256-bit hash this takes about $2^{256}$ guesses.
- **Collision resistance:** it is infeasible to find *two different* inputs $x \ne x'$ with $H(x) = H(x')$. This is easier than a preimage because the attacker may choose both inputs freely, but it still takes about $2^{128}$ work.

Collisions *exist*: infinitely many inputs share only $2^{256}$ outputs, so some inputs must share an output. The promise is that nobody can *find* one. Old hashes (MD5, SHA-1) have had practical collisions demonstrated, so they are no longer trusted for security. SHA-256 and SHA-3 are current choices.

### First-Principles Mechanism & Misconceptions

#### Why a hash cannot be "decrypted"

Encryption is a *reversible* mixing: with the key, you get the original back (recall $a \oplus k \oplus k = a$). A hash is deliberately **lossy**. A 1-million-byte input and a 5-byte input both collapse into 32 bytes, so the information needed to rebuild the input is simply not in the output. No key exists that could restore it, because there is no key in the function at all.

One caution about "infeasible to reverse": the $2^{256}$ guess count assumes the input is unpredictable. If the input is something guessable (`hello`, a four-digit PIN), an attacker does not reverse the hash. They guess candidates, hash each one, and look for a match. A hash hides nothing about low-variety inputs.

#### What the hash lacks, and what a key fixes

A hash function is a *public algorithm*. Everyone, including Mallory, can run it. That is why the Entry Prediction failed: nothing separates Alice's ability to compute a fingerprint from Mallory's.

A **MAC (message authentication code)** removes that symmetry. The sender and receiver share a secret key $K$. The **tag** is a function of both the key and the message, so only key-holders can produce a valid tag.

The standard construction is **HMAC** (*hash-based MAC*):

$$
\text{HMAC}(K, m) = H\big((K \oplus \text{opad}) \,\|\, H((K \oplus \text{ipad}) \,\|\, m)\big)
$$

Here `ipad` and `opad` are two fixed constant byte patterns, $\|$ means concatenation, and $\oplus$ is the XOR you already know. The two nested hashes are deliberate. The naive tag $H(K \,\|\, m)$ turns out to be unsafe for some hash designs, and HMAC's nesting avoids that problem.

The receiver checks a message by **recomputing** the tag with the shared key and comparing. A match shows two things at once: the bytes are unchanged (**integrity**), and the sender held the key (**origin**, in a limited sense described below).

```mermaid
flowchart LR
  subgraph Sender
    M1["message m"] --> T1["HMAC(K, m)"]
    K1["key K"] --> T1
  end
  T1 -->|"m + tag, crosses the network"| R
  subgraph Receiver
    R["received m' + tag'"] --> T2["recompute HMAC(K, m')"]
    K2["same key K"] --> T2
    T2 --> C{"equals tag'?"}
  end
  C -->|"yes"| OK["accept: unchanged and from a key holder"]
  C -->|"no"| BAD["reject: altered or forged"]
```

### Worked Example 1: Mallory versus a MAC

Alice and Bob share the key `demo-key`. Alice sends `PAY 10 TO BOB` with its HMAC-SHA256 tag.

**Step 1. Alice computes the tag.**  
`HMAC(demo-key, "PAY 10 TO BOB")` = `3be3f873 0bae5e35 5f5cb267 d55f4846 54f4e844 e563c7dd 4de8536a 6fa178b5`  
*Why:* the tag mixes the key into the hashed bytes, so it is a function of something Mallory lacks.

**Step 2. Mallory edits the message.** She changes it to `PAY 99 TO MAL`. She now needs a valid tag for this new message.  
*Why this is hard:* the valid tag is `ab9ea783 dee17b47 89fb7df8 fb9c34fd 4f495178 8c198b64 a70b77a6 9cec6c78`. Without `demo-key` she cannot compute it, and the avalanche effect means the old tag gives her no hint toward the new one.

**Step 3. Mallory tries the keyless route.** She computes plain SHA-256 of her message: `b208e9dd bd123556 8bf56971 94aa3d50 ...`  
*Why it fails:* this is a different value from the HMAC tag above. A tag from a keyless hash does not match what Bob's recomputation will produce.

**Step 4. Bob verifies.** He recomputes `HMAC(demo-key, "PAY 99 TO MAL")`, gets `ab9ea783…`, sees it differs from whatever tag Mallory attached, and rejects.  
*Why:* Bob's recomputation uses the key, so it always produces the true tag for the bytes he actually received.

Guessing the tag is hopeless too: a 256-bit tag has $2^{256}$ possibilities.

### Misconceptions: Predict, Refute, Repair

> [!question] Misconception 1: "If the hash matches, the data came from the person I expect."  
> **Predict:** A software site's download link and its published fingerprint are served from the same web server over a path Mallory controls. Bob checks that they match. What did the match prove about who made the file?
>
> > [!check]- Answer & Why  
> > **Refute:** It proved *nothing* about who made the file. Mallory swaps in her file and publishes its fingerprint beside it, so the pair is self-consistent. A bare hash proves only "these bytes produce this fingerprint."  
> > **Repair:** A hash detects *accidental* corruption and helps with integrity only when the fingerprint travels by a channel the attacker cannot alter. To bind data to a party, you need a secret (a MAC) or, later in this chapter, a stronger tool for identity. Hashes carry no authenticity.

> [!question] Misconception 2: "Hashing is just encryption; with the right key you can get the original back."  
> **Predict:** Bob holds `2cf24dba…9824` and the full source code of SHA-256. Is there any key he could plug in to recover the input?
>
> > [!check]- Answer & Why  
> > **Refute:** No. SHA-256 takes no key, and its output is 32 bytes no matter how large the input was, so the information to rebuild the input has been discarded. Encryption is a reversible contract (ciphertext plus key gives plaintext). Hashing is a one-way contract.  
> > **Repair:** Think of encryption as a locked box and a hash as a fingerprint. A fingerprint identifies a person but cannot rebuild them. The only "reversal" is guess-and-check on a small input space, which is not decryption.

### Worked Example 2: Replay and the missing counter

A MAC proves a message is unchanged and came from a key holder, but not that it is *fresh*. Suppose Alice sends `PAY 10 TO BOB` with a valid tag on Monday. Mallory records both. On Tuesday she resends the identical pair.

**Step 1. Bob's check.** The bytes are unchanged and the tag matches the key, so Bob accepts.  
*Why:* nothing about the message says "Monday." A valid pair is valid every time it appears.

**Step 2. The repair: put a counter inside the MACed bytes.** Alice sends `7|PAY 10 TO BOB`, then `8|PAY 10 TO BOB` for the next payment, with different tags:

- `7|PAY 10 TO BOB` → `11c326df 5ec1cf13 a011e234 63903b67 ...`
- `8|PAY 10 TO BOB` → `db0a52dd 0425498b 8a2a279e 558720de ...`

*Why:* changing one character gives an unrelated tag, and Mallory cannot rewrite `7` into `8` without the key.

**Step 3. Bob keeps the last counter he accepted.** If `7` arrives again, he rejects it as old.  
*Why:* this is the same idea as TCP sequence numbers: a number that only moves forward lets the receiver tell new data from a replay.

> [!question] Faded Example  
> Bob has accepted counter `8`. Mallory replays the recorded `7|PAY 10 TO BOB` with its genuine tag. (a) Does the tag verify? (b) Does Bob accept? (c) Mallory instead edits the counter to `9|PAY 10 TO BOB` and keeps the old tag. What does Bob's recomputation do?
>
> > [!check]- Answer & Why  
> > (a) **Yes, the tag verifies.** It is a genuine tag for exactly those bytes. (b) **Bob rejects it anyway.** The counter `7` is not greater than `8`, so it is a replay, and rejection comes from Bob's counter check, not from the MAC. (c) The tag was computed over `7|…`. Bob recomputes over `9|…`, gets a different value, and the tag fails. The MAC protects the counter along with the message, and the counter rule protects against replays. You need both.

### Key Derivation: One Secret, Several Keys

#### Why one key is not enough

Suppose the setup produced one shared secret $S$, and both sides use it for AEAD in both directions. Each side numbers its messages with a nonce: 0, 1, 2, … Now the client's message 0 and the server's message 0 both use the pair (key $S$, nonce 0). Recall ch12.it02: reusing a (key, nonce) pair is catastrophic, because two messages protected with the same keystream leak the XOR of their plaintexts.

The fix is to give each direction its own key. Beyond nonce reuse, separate keys also keep a mistake or leak in one role from automatically breaking the others. A MAC has a related issue: if both directions share a key, Mallory can record a tag from client to server and *reflect* it back at the client, who accepts it because it verifies under the same key.

#### Key derivation (the mechanism)

A **key derivation function (KDF)** turns one secret plus a short, public **label** into a new key. Different labels give different, independent-looking keys. A simple KDF is just HMAC, with the secret as the key and the label as the message:

$$
\text{key}_{\text{label}} = \text{HMAC}(S,\ \text{label} \,\|\, \texttt{0x01})
$$

Take $S$ = the 32 bytes `00 01 02 … 1f`:

| Label | Derived key (first 16 hex digits of 64) |
| --- | --- |
| `c2s key` (client to server) | `165d506315da1dae…` |
| `s2c key` (server to client) | `d0dab4c28fcff6a0…` |

You can reproduce this with `printf 'c2s key\x01' | openssl dgst -sha256 -mac HMAC -macopt hexkey:000102…1f`. The standard design, **HKDF**, does exactly this in its "expand" step (the trailing `0x01` is its block counter), after a first "extract" step that cleans up the raw secret into uniform bytes.

```mermaid
flowchart TD
  S["one shared secret S"] --> D1["HMAC(S, 'c2s key' + 0x01)"]
  S --> D2["HMAC(S, 's2c key' + 0x01)"]
  D1 --> K1["client-to-server key"]
  D2 --> K2["server-to-client key"]
  K1 --> E1["protects only client messages"]
  K2 --> E2["protects only server messages"]
```

Properties to rely on, and one to not rely on:

- Each derived key looks random, and knowing one does not reveal $S$ or the sibling (HMAC is one-way).
- Labels are public. Security comes from $S$, not from hiding labels.
- **A KDF does not create secrecy.** If $S$ is guessable, every derived key is guessable.

> [!question] Faded Example  
> Server and client derive keys with labels `c2s key` and `s2c key`. A buggy client library accidentally derives *both* directions with the label `c2s key`. (a) What does that mean for the two derived keys? (b) If both directions number nonces from 0, what happens to the first server message?
>
> > [!check]- Answer & Why  
> > (a) The same secret and the same label go through the same deterministic function, so both directions get the **identical key**. (b) The server's message 0 uses the same (key, nonce 0) as the client's message 0: nonce reuse, which leaks the XOR of the two plaintexts. Separate labels are what turn "one secret" into two independent keys.

### Contrasting Cases

| Tool | Needs a secret? | Detects accidents | Detects an active attacker's edits | Hides content | Proves a key holder made it |
| --- | --- | --- | --- | --- | --- |
| IPv4 header checksum / CRC (ch02, ch05) | No | Yes | **No** (attacker recomputes) | No | No |
| Bare SHA-256 | No | Yes | **No** (attacker recomputes) | No | No |
| HMAC-SHA256 | Yes (shared key) | Yes | **Yes** | No | Yes (among the key holders) |
| XOR/stream encryption with no MAC *(non-example)* | Yes | Not reliably | **No**: flipping a ciphertext bit flips the same plaintext bit | Yes | No |
| AEAD (it02) | Yes | Yes | Yes | Yes | Yes |

Three situations, three tools:

- **File mirror.** The fingerprint is posted over a separate, trusted channel. A **bare hash** is enough, because Mallory cannot alter *both* channels.
- **Webhook.** A service and an app share a secret and send small messages. An **HMAC tag** (with a counter or timestamp inside) is enough, since nothing needs hiding.
- **A long-lived two-way connection.** Both secrecy and tamper detection, in two directions. **AEAD with one derived key per direction.**

One caveat on "proves a key holder made it": with a shared key, *either* party could have made the tag. HMAC proves the sender was one of the two key holders, and the reflection problem means you must not let the receiver's own tags come back as input.

### Spiral Link: ch05.it02

Your ch05 notes on TTL and the header checksum show that every router *changes* the TTL and recomputes the header checksum. That is intentional: the packet is meant to be modified per hop, and the receiver's check still passes. Two consequences connect to today's tools:

- An end-to-end MAC can cover only bytes that stay put (the payload). If it covered TTL, the first router would break it.
- A checksum survives legitimate rewriting because anyone can recompute it, so attackers can too. An HMAC tag cannot be recomputed without the key.

### Exit Check (Unassisted Production)

> [!question] Mechanism recall  
> In your own words: why does an HMAC tag convince the receiver that the message is unaltered, when a bare hash cannot?
>
> > [!check]- Answer & Why  
> > The receiver recomputes the tag using the shared key and compares. Producing a matching tag for *altered* bytes requires the key, which Mallory lacks, and the avalanche effect gives her no way to adjust an old tag. A bare hash is computable by anyone, so Mallory changes the data and simply recomputes the fingerprint.

> [!question] Discrimination  
> Classify each claim as true or false, and say what is wrong with the false ones: (a) "SHA-256 of a file proves who published it." (b) "A hash lets me hide a message from eavesdroppers." (c) "Knowing the HMAC key, anyone can invert the HMAC to recover the message." (d) "Deriving more keys from $S$ makes the connection safer even if $S$ was guessed."
>
> > [!check]- Answer & Why  
> > All four are **false**. (a) The hash is public, so anyone can publish a matching pair. (b) A hash is not reversible, but it does not hide guessable inputs and nobody can use it to deliver a message. (c) HMAC is lossy like a hash: even the key cannot recover the message. (d) A KDF cannot add secrecy: derived keys are only as unpredictable as $S$.

> [!question] Novel transfer  
> A sensor sends readings to a server with `reading|HMAC(K, reading)` and nothing else. An attacker records an old tag-valid reading of `temp=20` and replays it during a fire. What is missing, and what is the minimal fix?
>
> > [!check]- Answer & Why  
> > A **freshness** guarantee. The MAC proves integrity and origin, not recency, so a recorded valid pair keeps verifying. Include a counter or timestamp inside the MACed bytes and have the server reject values that are old or reused. This is the same pattern as TCP sequence numbers.

> [!question] Key derivation transfer  
> A client and server hold secret $S$. You must protect traffic in both directions with a MAC. Explain why deriving `HMAC(S, "c2s mac")` and `HMAC(S, "s2c mac")` beats using $S$ directly in both directions, and name the attack that the single-key design allows.
>
> > [!check]- Answer & Why  
> > With one shared key, a tag made for a client-to-server message verifies just as well in the other direction, so Mallory can **reflect** the client's own tag back at it and have it accepted. With two derived keys, a client-to-server tag fails to verify on the server-to-client key. The same split also avoids nonce reuse when both sides count from zero.

> [!question] Spiral link (ch05.it02)  
> An on-path attacker edits a TCP payload and recomputes the TCP checksum and the IPv4 header checksum. Does the receiver's network stack notice? Then: why can an end-to-end HMAC protect the payload but not include the TTL?
>
> > [!check]- Answer & Why  
> > The checksums are keyless, so recomputing them makes the packet look valid and nothing is noticed. An HMAC over the payload would fail, since the attacker lacks the key. The TTL is excluded because routers must decrement it on every hop, which would invalidate any end-to-end tag that covered it. This is the "changes per hop vs end-to-end invariants" split from ch05.

### Retention Anchors

- **Hash:** any bytes in, fixed-size fingerprint out; public, keyless, deterministic; avalanche (one flipped bit scrambles about half the output).
- **Promises:** preimage resistance (cannot find an input for a given output) and collision resistance (cannot find two inputs with the same output). **Does not promise:** secrecy, authenticity, reversibility.
- **MAC/HMAC:** tag = function(key, message). Verification means recomputing and comparing. Gives integrity plus "a key holder made this." Needs a counter inside for freshness.
- **Why a key:** a public function can be recomputed by Mallory; a keyed one cannot.
- **Key derivation:** secret + public label → independent key. Does not create entropy.
- **Why separate keys per direction:** avoids (key, nonce) reuse and reflection.
- **Refuted:** "bare hash proves the sender"; "hashing is encryption you can undo with a key."
- **Spiral:** checksums survive per-hop mutation because anyone can recompute them; a keyed tag cannot be recomputed by anyone without the key.
