## Agreeing on a Secret in Public

### Advance Organizer

**Goal.** By the end, you can compute a small key exchange by hand, explain why both sides get the same number, show how an attacker splits it into two exchanges, and say what forward secrecy does and does not protect.

**Refreshers.**

- **Remainders (ch00.it02):** `x mod p` is the remainder after dividing `x` by `p`. XOR-based encryption is reversible, but both sides must already hold the same key.
- **Brute force (ch00.it07):** an $n$-bit secret chosen at random has $2^n$ possibilities.
- **`verify=False` (ch07.it01):** the connection was still encrypted, but the client never checked who was at the other end.

**When this procedure applies.** Two machines need a fresh shared key, and everything they send can be seen by others. The key can then feed HKDF and an AEAD.

---

### Entry Prediction

A team built its own "encrypted channel" between a billing service and a ledger service. The helper names are pseudocode.

```python
# Both services run this. BROKEN.
def handshake(sock):
    my_private = x25519_generate()        # fresh secret for each connection
    sock.send(x25519_public(my_private))  # 32 public bytes, sent in the clear
    their_public = sock.recv_exact(32)    # whatever 32 bytes arrive
    shared = x25519(my_private, their_public)
    return hkdf(ikm=shared, salt=b"", info=b"billing-ledger v1", length=32)
```

`X25519` is a standard function that lets two sides compute the same secret by exchanging only public values. You will see how below.

> [!question] Predict  
> The shared secret never crosses the network. An attacker controls a router between the two services and can **read, drop, and replace** bytes. Can the attacker read the billing messages?

> [!check]- Answer & Why  
> **Yes.** An attacker who only *listens* cannot work out the key. An attacker who can *replace* bytes sends its own public value to each service. Each service then agrees on a key **with the attacker**.
>
> The bug is in the line that receives `their_public`: nothing establishes who sent it.

---

### Conceptual Why + Worked Example

#### Step 1: The toy exchange

This is **Diffie-Hellman** (DH), a method for agreeing on a secret over a public channel. The toy version uses two public numbers:

- $p = 23$, the **modulus**: every result is reduced to its remainder mod 23. It is a prime, meaning only 1 and itself divide it.
- $g = 5$, the **base**: the number both sides raise to a power.

Alice picks a private number $a = 6$. Bob picks a private number $b = 5$. Neither ever sends it.

**Why reduce after every multiplication?** The final remainder is the same either way, and the numbers stay small enough to do by hand.

| Who | Computes | Running remainders mod 23 | Result |
| --- | --- | --- | --- |
| Alice | $A = 5^6$ | 5, 2, 10, 4, 20, 8 | $A = 8$ (sent) |
| Bob | $B = 5^5$ | 5, 2, 10, 4, 20 | $B = 20$ (sent) |
| Alice | $s = B^a = 20^6$ | 20, 9, 19, 12, 10, 16 | $s = 16$ |
| Bob | $s = A^b = 8^5$ | 8, 18, 6, 2, 16 | $s = 16$ |

To read a row, take the second entry for Alice's first line: $5 \times 5 = 25$, and $25 \bmod 23 = 2$.

```mermaid
sequenceDiagram
    participant Al as Alice keeps a = 6
    participant Bo as Bob keeps b = 5
    Note over Al,Bo: Everyone knows p = 23 and g = 5
    Al->>Bo: A = 8
    Bo->>Al: B = 20
    Note over Al: 20^6 mod 23 = 16
    Note over Bo: 8^5 mod 23 = 16
```

#### Step 2: Why both sides get 16

Count how many copies of 5 are being multiplied together.

- Alice raises Bob's value (5 copies of 5) to the power 6. That is **6 groups of 5 copies**, or 30 copies.
- Bob raises Alice's value (6 copies of 5) to the power 5. That is **5 groups of 6 copies**, or 30 copies.

Same base, same number of copies, same remainder. In general:

$$
B^a = (g^b)^a = g^{ab} = (g^a)^b = A^b \pmod p
$$

Each side supplies one exponent from its private memory and receives the other one already "baked into" the public value.

#### Step 3: Why a listener is stuck

A listener sees $p = 23$, $g = 5$, $A = 8$, and $B = 20$.

Multiplying the public values does not work. $8 \times 20 = 160$, and $160 \bmod 23 = 22$, not 16. Multiplying $A$ by $B$ *adds* the exponents ($g^{a+b}$), while the secret needs them *multiplied* ($g^{ab}$).

The obvious route is to find $a$ by trying exponents until $5^a \bmod 23 = 8$. With 23 as the modulus that takes seconds. With properly chosen large parameters, no efficient classical method is known. This is an assumption that has held up under long study, not a mathematical proof.

**X25519** has the same shape, using a different kind of arithmetic (on an *elliptic curve*, whose details you do not need here):

| Toy DH | X25519 |
| --- | --- |
| private number $a$ | 32 secure random bytes |
| public value $g^a$ | 32-byte public key |
| shared $g^{ab}$ | 32-byte shared secret, then **HKDF** |

**Key length alone does not measure security.** X25519's 32-byte keys give about 128-bit security. The integer version above needs a modulus of about 3072 bits for a comparable level. Neither size helps if the random generator is predictable or the peer is an impostor.

#### Step 4: Interception, two separate exchanges

Mallory sits in the middle, picks her own private number $m = 7$, and computes $M = 5^7 \bmod 23 = 17$. She holds back $A$ and $B$ and delivers $M$ to both sides.

```mermaid
sequenceDiagram
    participant Al as Alice a = 6
    participant Ma as Mallory m = 7
    participant Bo as Bob b = 5
    Al->>Ma: A = 8
    Ma->>Bo: M = 17 posing as Alice
    Bo->>Ma: B = 20
    Ma->>Al: M = 17 posing as Bob
    Note over Al,Ma: Exchange 1 secret is 12
    Note over Ma,Bo: Exchange 2 secret is 21
```

| Exchange | Victim computes | Mallory computes | Secret |
| --- | --- | --- | --- |
| Alice ↔ Mallory | $17^6 \bmod 23$ | $8^7 \bmod 23$ | **12** |
| Mallory ↔ Bob | $17^5 \bmod 23$ | $20^7 \bmod 23$ | **21** |

Now Alice seals a message under a key derived from 12. Mallory opens it, reads or changes it, and seals it again under a key derived from 21. **Bob's AEAD tag verifies.**

This refutes two tempting beliefs:

- **"Diffie-Hellman authenticates the other side."** It does not. It gives you a secret shared with *whoever supplied the public value*.
- **"It is encrypted with AEAD, so nobody changed it."** A valid tag shows that the sealer held the key. It does not say who that was.

HKDF cannot repair this, because Mallory can run HKDF too. It is the `verify=False` failure again: encryption without a checked identity.

#### Step 5: Put authentication where the gap is

The client needs proof that the server's public value came from the server. Here the server signs with a long-term **Ed25519** key, and the client already holds the matching public key.

```python
# Client side. SERVER_SIGN_PUB ships with the client; it never comes from this socket.
eph = x25519_generate()
client_pub = x25519_public(eph)
sock.send(client_pub)
server_pub = sock.recv_exact(32)
signature  = sock.recv_exact(64)

# frame() length-prefixes each field and concatenates them
signed = frame(b"billing-ledger v1 server-auth", client_pub, server_pub)
if not ed25519_verify(SERVER_SIGN_PUB, signed, signature):
    raise SecurityError("server not authenticated")   # fail closed

shared = x25519(eph, server_pub)
c2s_key = hkdf(shared, salt=b"", info=frame(b"c2s", client_pub, server_pub), length=32)
s2c_key = hkdf(shared, salt=b"", info=frame(b"s2c", client_pub, server_pub), length=32)
erase(eph, shared)
```

| Choice | Why |
| --- | --- |
| Trusted key obtained in advance | A key sent by Mallory would only prove that Mallory is Mallory |
| Signature covers **both** public values | An old signature cannot be replayed against the client's new value |
| Purpose label | The signature cannot be reused for another job |
| Two direction keys | Each side can count nonces from 0 without repeating a (key, nonce) pair |

This authenticates **only the server**. The server still does not know who the client is. The sketch shows where authentication belongs; in production, use TLS 1.3 and do not ship your own protocol.

#### Step 6: Ephemeral keys and forward secrecy

Suppose both services instead load one AES key from a config file. An attacker records traffic all year and steals the file in December. Every recorded message opens.

An **ephemeral** key is created for one session and destroyed afterwards. In the code above:

- The X25519 keys are ephemeral (the server creates a fresh one too).
- The Ed25519 key is long-term, but it only **signs**. It is not an input to the shared secret.

So stealing the signing key later does not reveal old session keys. This property is **forward secrecy**: past sessions stay confidential after a later theft of long-term keys, provided the ephemeral secrets and session keys are really gone.

---

### Faded Example

> [!question] Complete the interception  
> Public: $p = 23$, $g = 5$. Alice has $a = 3$, Bob has $b = 10$, and Mallory has $m = 8$.
>
> 1. Alice's public value: $5^3 = 125$, and $125 \bmod 23 = 10$. So $A = 10$.
> 2. Bob's public value: $B = $ ____
> 3. Mallory's public value: $M = $ ____
> 4. Alice receives ____ and computes ____ . Mallory matches it by computing ____ .
> 5. Bob receives ____ and computes ____ . Mallory matches it by computing ____ .
> 6. Which arithmetic check could Alice run to detect Mallory?

> [!check]- Answer & Why  
> 2. $B = 5^{10} \bmod 23 = 9$.  
> 3. $M = 5^8 \bmod 23 = 16$.  
> 4. Alice receives $M = 16$ and computes $16^3 \bmod 23 = 2$. Mallory computes $A^m = 10^8 \bmod 23 = 2$.  
> 5. Bob receives $M = 16$ and computes $16^{10} \bmod 23 = 13$. Mallory computes $B^m = 9^8 \bmod 23 = 13$.  
> 6. **None.** 16 is a perfectly valid public value, and Alice's arithmetic is correct. Detection needs information Mallory cannot forge, such as a signature checked against an already trusted key.
>
> **Why Mallory matches each side:** each of her two exchanges is an ordinary, honest-looking DH exchange. She is a real participant in both.

---

### Boundary Conditions & Failure Modes

| Failure | What goes wrong | Response |
| --- | --- | --- |
| Unauthenticated public values | Interception | Verify against a trusted identity before using the key |
| Predictable random generator | Attacker reproduces the private value | Use a cryptographically secure generator |
| "Ephemeral" key cached for days | One theft opens every session that used it | Generate per session, then destroy |
| Session keys logged or dumped | Recordings open without breaking DH | Keep secrets out of logs and crash dumps |
| Raw shared secret used as the AEAD key | The output has mathematical structure and no context binding | Run it through HKDF with labels |
| One key for both directions, both counters start at 0 | Nonce reuse | Derive one key per direction |
| All-zero X25519 output | A malformed peer value forced a known result | Reject and abort |

**Erasure is harder than it looks.** Some language runtimes copy values in memory, so `erase()` may not remove every copy. Prefer a maintained protocol library that manages these secrets.

#### What forward secrecy does not cover

**A compromised endpoint.** Malware on the server can read plaintext before encryption or after decryption, and can copy live session keys. Forward secrecy gives that session no protection.

| Attacker's situation | Exposed? |
| --- | --- |
| Recorded an old session, later stole the signing key | No, if session secrets were destroyed |
| Controls an endpoint during a session | **Yes** |
| Holds the stolen signing key and intercepts a *new* connection | **Yes**, by impersonating the server while clients still trust that key |
| Reads messages the server saved to disk | **Yes**, if the attacker can read or decrypt that storage |

It also assumes the key-agreement math holds. A sufficiently large quantum computer would break X25519, including recorded sessions, so some deployments now combine it with a quantum-resistant method.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Compute it  
> Use $p = 19$ and $g = 2$, with $a = 7$ and $b = 5$.
>
> 1. Find $A$, $B$, and the honest shared secret from **both** sides.
> 2. Mallory uses $m = 4$. Find the secret on each side of her.

> [!check]- Answer & Why  
> **Honest exchange**
>
> - $A = 2^7 \bmod 19 = 14$
> - $B = 2^5 \bmod 19 = 13$
> - Alice: $13^7 \bmod 19 = 10$
> - Bob: $14^5 \bmod 19 = 10$
>
> Both equal 2 multiplied by itself 35 times, reduced mod 19.
>
> **Interception:** $M = 2^4 \bmod 19 = 16$
>
> - Alice side: $16^7 \bmod 19 = 17$, and Mallory gets $14^4 \bmod 19 = 17$.
> - Bob side: $16^5 \bmod 19 = 4$, and Mallory gets $13^4 \bmod 19 = 4$.
>
> Alice and Bob no longer share a secret with each other. They only appear to, because Mallory re-encrypts everything between them.

> [!question] Problem 2: A design review  
> A mobile app ships with the server's long-term **X25519** public key built in. For each session the app creates an ephemeral X25519 key, and both sides compute the secret from that ephemeral key and the server's long-term key. The team claims: "The server is authenticated, and we have forward secrecy."
>
> 1. Judge each claim.
> 2. Specify a fix.
> 3. After your fix, malware runs on the server during week 3 and steals everything in memory, including the signing key. It is removed before week 4. The attacker recorded all traffic for weeks 1–4. What is at risk?

> [!check]- Answer & Why  
> **1. Authentication: holds for the server.** Only the holder of the matching long-term private key can compute the same secret, provided the app's built-in key is genuine. Mallory's substitute cannot help her, because the app ignores keys received from the network. The server proves itself once it successfully uses the derived key.
>
> **Forward secrecy: false.** Each recording contains the app's ephemeral public key. Whoever later steals the server's long-term private key can combine the two and recompute every past session key. The app discarding its own private key does not help, because the server's side is enough.
>
> **2. Fix:** the server also generates a fresh X25519 key per session and signs both ephemeral public values, with a purpose label, using a long-term Ed25519 key. The app trusts that Ed25519 public key in advance and verifies before using the secret. Derive separate direction keys with HKDF and destroy the session secrets. Keep signing and key agreement on separate keys (key separation).
>
> **3. At risk:**
>
> - Weeks 1–2: recordings stay protected, assuming those sessions had ended and their secrets were destroyed.
> - Week 3, and any session still open then: exposed, because the malware was inside the endpoint.
> - Week 4: passive recordings stay protected if the machine is truly clean. However, the attacker can still **impersonate the server** with the stolen signing key. Replace that key and get apps to stop trusting it. Removing the malware does not do this.

---

### Retention Anchors

**Decision triggers**

- "These two machines need a fresh shared key": use an ephemeral key exchange, normally inside TLS 1.3.
- "We receive a public key from the network": ask **what proves whose it is**.
- "Old recordings must survive a later key theft": ask whether any **long-term** key is an input to the shared secret.

**Invariants**

- Private values never travel. Only public values do.
- $(g^b)^a = (g^a)^b$, which is why both sides agree.
- Authenticate first, then trust the derived key.
- Shared secret → HKDF → one AEAD key per direction.

**Error traps**

| Trap | Correction |
| --- | --- |
| "The secret was never sent, so we're safe" | An active attacker makes their own secret with each side |
| "DH tells me who I'm talking to" | It needs a signature or another trusted identity check |
| "Forward secrecy survives a hacked server" | It protects *past* recordings, not what the attacker can see from inside |
| "Fresh keys on one side are enough" | A stolen long-term key-agreement key on the other side reopens recordings |
| "Bigger keys would fix it" | Size does not repair missing authentication or bad randomness |
