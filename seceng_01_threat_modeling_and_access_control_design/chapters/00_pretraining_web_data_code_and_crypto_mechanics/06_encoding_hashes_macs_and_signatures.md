## Encoding, Hashes, MACs, and Signatures

*SecEng 01 · Chapter 0, Unit 6 of 75. All keys here are throwaway demo values.*

### Advance Organizer

In **Reading an HTTP Exchange over TLS** you saw that TLS protects bytes while they travel between the two ends of one connection. At each end they are readable again.

Real systems pass values much further than one connection. A login string goes from a browser to one service, then to another, and may be copied into a log file. For any such value, this unit asks four questions:

| Question | Meaning |
| --- | --- |
| **Read** | Who can find out what it says? |
| **Create** | Who can make a new one that passes the check? |
| **Verify** | Who can run the check? |
| **Alter undetected** | Who can change it without the checker noticing? |

Four mechanisms answer these differently: **base64url encoding**, **cryptographic hashes**, **message authentication codes**, and **public-key signatures**.

Some words you need first:

- A **byte** is a number from 0 to 255, stored as 8 **bits** (0s and 1s). Text and files are sequences of bytes.
- A **key** is a value fed into a calculation to control its result. A **secret** key is one that only chosen parties hold.
- A **token** is a string a program sends to support a request, such as "I am the build robot".

> [!question] Entry Prediction  
> An automated build program, `ci-bot`, sends this request. (CI means "continuous integration": software that builds and tests code automatically.)
>
> 
>
```http
GET /api/reports/42 HTTP/1.1
Host: api.example.test
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJjaS1ib3QiLCJyb2xlIjoidmlld2VyIiwiZXhwIjoxNzk4MTYwNDAwfQ.D6LGY-_8CLKxGl2UsTbt20ZxHjb49KcpPDdaCLsX8-8
```
>
> You find this line in a log. You hold no keys. Can you (a) learn what role `ci-bot` has, and (b) change that role to `admin` and have the server accept it?

> [!check]- Answer & Why  
> **(a) Yes. (b) No, provided the server checks the token correctly.** The middle section is only *encoded*, so anyone can turn it back into text. The last section depends on a secret key, so changing the middle makes the two stop matching.
>
> Note a third thing you *can* do: resend the token exactly as it is. `Bearer` means whoever carries it is accepted.

---

### Intuition to Formalism (Concreteness Fading)

#### The concrete object

The token above is a **JWT** (JSON Web Token): three pieces joined by dots.

| Piece | Decoded content | Job |
| --- | --- | --- |
| Header | `{"alg":"HS256","typ":"JWT"}` | Names the method used for the third piece |
| Payload | `{"sub":"ci-bot","role":"viewer","exp":1798160400}` | The facts being sent |
| Third piece | 32 bytes that are not readable text | The evidence that lets a server detect changes |

Each field in the payload is called a **claim**. `sub` ("subject") is who the token is about. `exp` is the expiry time, counted in seconds since 1 January 1970.

#### Mechanism 1: Base64url encoding

HTTP headers and web addresses handle only some characters safely. **Base64url** rewrites any bytes using 64 safe characters. It needs **no key**, and anyone can reverse it.

**Encryption** is different: it scrambles data so that only someone holding the right key can recover it.

**Worked example: encode `Man`.**

| Step | Result | Why |
| --- | --- | --- |
| 1. Write each letter as its byte | 77, 97, 110 | Computers store text as numbers |
| 2. Write the bytes as bits | `01001101 01100001 01101110` | 3 bytes give 24 bits |
| 3. Regroup into sixes | `010011 010110 000101 101110` | 6 bits can hold exactly 64 values |
| 4. Read each group as a number | 19, 22, 5, 46 | Each is a position in the alphabet |
| 5. Look up each position | `TWFu` | 0–25 are A–Z, 26–51 are a–z, 52–61 are 0–9, 62 is `-`, 63 is `_` |

Nothing secret entered any step, so anyone can run the steps backwards.

> [!question] Faded example: encode `Ma`  
> The bytes are `01001101 01100001`. Regroup into sixes, adding 0s to fill the last group. What are the characters?

> [!check]- Answer & Why  
> `010011 010110 000100` gives 19, 22, 4, which is `TWE`. Two 0s were added to complete the third group. Ordinary base64 would write `TWE=`, using `=` as filler. Tokens leave the filler off.

The "url" in the name refers to positions 62 and 63. Ordinary base64 uses `+` and `/`, which have special meanings in web addresses.

#### Mechanism 2: Cryptographic hash

A **cryptographic hash** turns input of any length into a fixed-length fingerprint called a **digest**. It uses **no key**. A common one, SHA-256, always produces 256 bits, written as 64 characters from `0-9a-f`.

```text
"pay 100 to alice" → 416fa307f298795c6e0f4207223db089ba261ffba92e3da04bfdd1fdbcb2d19d
"pay 900 to alice" → 7fd7d6456a11940ffb336672189adf1aedf8c6f94c642314f2a778c2aee01061
```

One changed character gives an unrelated digest. A secure hash also has these properties:

- The same input always gives the same digest.
- There is no practical way to work backwards from a digest to an unknown, unpredictable input.
- There is no practical way to find two inputs with the same digest.

**Worked example: storing a program's API key.** An **API key** is a long secret string a program sends to identify itself. The server generates a long random one, shows it to the owner once, and stores only its digest:

```sql
SELECT service_name FROM api_keys WHERE key_sha256 = ?;
```

1. A request arrives with a key.
2. The server hashes it.
3. It looks up that digest with the parameterized query above.
4. Someone who copies the table gets digests, which the server will not accept as keys, because it would hash them again.

> [!question] A file and its digest  
> A download page offers `tool.zip` and prints its SHA-256 beside it. Someone breaks into that web server. Does the digest reveal a swapped file?

> [!check]- Answer & Why  
> **No.** They replace the file, compute the new file's digest (no key needed), and replace the printed digest too. A hash detects changes only if the digest you compare against comes from somewhere the changer cannot write.

#### Mechanism 3: Message authentication code (MAC)

A **MAC** is a short value, often called a **tag**, computed from a message **and a secret key**. The sender and checker hold the same key. A standard method is HMAC-SHA256, which JWT headers call `HS256`.

$$
t = \mathrm{HMAC}(K, m) \qquad \text{accept if } \mathrm{HMAC}(K, m_{\text{received}}) = t_{\text{received}}
$$

Here $K$ is the shared key, $m$ the message, and $t$ the tag. For a JWT, $m$ is the text `header.payload` exactly as received.

**Worked example: the server's check.**

```python
import base64, hashlib, hmac

K = b"demo-key-do-not-use-0123456789ab"

def b64url(raw):
    return base64.urlsafe_b64encode(raw).rstrip(b"=").decode()

def tag_is_valid(token):
    header, payload, tag = token.split(".")
    message = f"{header}.{payload}".encode()
    expected = b64url(hmac.new(K, message, hashlib.sha256).digest())
    return hmac.compare_digest(expected, tag)
```

| Line | Why |
| --- | --- |
| `split(".")` | Separates what was protected from the evidence |
| `hmac.new(K, ...)` | **Recomputes** the tag the sender should have produced |
| `compare_digest` | Compares without letting response timing hint at how much of a guess was right |

The code always uses HMAC-SHA256. It does not let the header choose, because whoever built the token wrote that header, and nothing has been checked yet.

A complete server also checks `exp` after the tag passes, and answers `401` (not accepted as identified) if either check fails.

> [!question] Look at line 4 of the function body  
> The server computes `expected` itself. What else could a program holding `K` use that same line for?

> [!check]- Answer & Why  
> To create a valid tag for **any** message it likes. Checking a MAC and making a MAC are the same calculation. Keep this in mind for the misconceptions below.

#### Mechanism 4: Public-key signature

A **public-key signature** uses two mathematically linked keys:

- The **private key** creates signatures and is kept secret.
- The **public key** checks signatures and can be given to anyone. It cannot practically be used to work out the private key.

$$
s = \mathrm{Sign}(k_{\text{private}}, m) \qquad \mathrm{Verify}(k_{\text{public}}, m, s) \rightarrow \text{yes or no}
$$

The verifier does not recompute $s$. It runs a different calculation that only answers yes or no. Common JWT names are `Ed25519`, `ES256` and `RS256`.

Here is the same payload signed with Ed25519:

```text
eyJhbGciOiJFZDI1NTE5IiwidHlwIjoiSldUIn0
.eyJzdWIiOiJjaS1ib3QiLCJyb2xlIjoidmlld2VyIiwiZXhwIjoxNzk4MTYwNDAwfQ
.IYMY648AViRcGa5CLYucPT2FXkIRjuwXtXSlzxe74MLvF23UW968-ldBb4s01-Ut5Z1Mqo6-5FoYSgjhmT1oAQ
```

(Line breaks added for reading.) The payload piece is identical to the earlier one. A signature hides nothing.

> [!question] Faded example: you hold only the public key  
> Predict the result of each: (1) verify the token as shown; (2) change `viewer` to `admin`, keep the old signature; (3) produce a new signature for the `admin` payload.

> [!check]- Answer & Why  
> (1) **Yes.** The message and signature match this public key. (2) **No.** The signature was made over the old bytes. (3) **You cannot.** Creating needs the private key. This third result is where signatures differ from MACs.

#### The abstract rule

| Mechanism | Read the content | Create a passing value | Verify | Alter undetected |
| --- | --- | --- | --- | --- |
| Base64url | Anyone | Anyone | No check exists | Anyone |
| Hash sent with the data | Anyone | Anyone | Anyone | Anyone who can replace both |
| MAC | Anyone who sees it | Any key holder | Key holders | **Any key holder** |
| Signature | Anyone who sees it | Private key holder | Anyone with the public key | Private key holder only |
| *Encryption, for contrast* | *Decryption key holders* | *Depends on the method* | *Depends on the method* | *Secrecy alone does not promise detection* |

**The rule:** first list who holds each key. What a party *can* compute with its keys matters, not what its code is *meant* to do.

---

### First-Principles Mechanism & Misconceptions

#### Why the key placement decides everything

===MERMAID_DIAGRAM=== below shows the same three services under two designs. A **login service** is the one that checks passwords and hands out tokens. When another company runs it, it is called an **identity provider** (IdP).

```mermaid
flowchart TB
    subgraph M["MAC: three copies of one secret K"]
        A1["Login service<br/>holds K<br/>create and verify"]
        R1["Reports API<br/>holds K<br/>create and verify"]
        B1["Billing API<br/>holds K<br/>create and verify"]
        A1 -->|"token and tag"| R1
        A1 -->|"token and tag"| B1
        R1 -.->|"can forge a token Billing accepts"| B1
    end
    subgraph S["Signature: one private key"]
        A2["Login service<br/>private key<br/>create"]
        R2["Reports API<br/>public key<br/>verify only"]
        B2["Billing API<br/>public key<br/>verify only"]
        A2 -->|"token and signature"| R2
        A2 -->|"token and signature"| B2
    end
```

The **blast radius** of a stolen key is everything its thief can then do. With a shared `K`, breaking into the least protected service reaches every service that accepts `K`.

#### Misconception 1: "Unreadable-looking base64 is encrypted"

> [!question] Predict  
> A token's payload is `eyJzdWIiOiJ1XzgxIiwiZW1haWwiOiJtZWlAZXhhbXBsZS50ZXN0In0`. A support worker can see logs but has no keys. Is the user's email address hidden from them?

> [!check]- Answer & Why  
> **Refute:** It is not hidden. Decoding gives `{"sub":"u_81","email":"mei@example.test"}`.
>
> **Why it feels true:** people cannot read it at a glance.
>
> **Repair:** ask "which key is needed to reverse this?" For base64url the answer is none. Leave private facts out of the token, or encrypt them. A tag or signature will not hide them.

#### Misconception 2: "A service that can only verify a MAC cannot forge one"

> [!question] Predict  
> The Reports API code only ever *checks* tags. Someone takes control of that server. Can they get an `admin` token accepted by the Billing API, which uses the same `K`?

> [!check]- Answer & Why  
> **Refute:** Yes. They read `K` and compute a tag over an `admin` payload. This one really does pass `tag_is_valid`:
>
> 
>
```text
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJjaS1ib3QiLCJyb2xlIjoiYWRtaW4iLCJleHAiOjE3OTgxNjA0MDB9.lhduuUy4OgNP2E6X5lagqorGfnQFVAgWhdk1XPIwJH8
```
>
> **Why it feels true:** "verify only" describes the code the team wrote. Someone in control of the server can run other code.
>
> **Repair:** if a checker must not be able to create, give it a public key and use signatures.

#### What a passing check does *not* tell you

A valid tag or signature says that a key holder produced these bytes and they have not changed. It leaves three questions open:

1. **Is this allowed?** Proving who sent a request (*authentication*) is separate from deciding what they may do (*authorization*). `ci-bot` with a valid token may still have no right to report 42. The server must check that itself.
2. **Is the sender the original holder?** A copied bearer token passes. A short expiry limits how long the copy works. This is also why a key that a service or AI agent keeps for years is risky: every copy stays useful until someone cancels it.
3. **Has it been cancelled?** The signature still passes after a user logs out or a program is shut off. To stop a token before `exp`, a server must keep some record of what is cancelled and consult it.

Two boundary conditions also matter. A verifier must obtain the public key from the genuine login service, set up in advance; a key supplied by the token's sender proves nothing about who they are. And all four guarantees fail if the secret or private key leaks.

For the rest of this course, "we use signed tokens" is only a starting fact. The analysis asks what each party can actually do with what it holds.

---

### Contrasting Cases

**Case A: a payment company notifies your server.** This is a **webhook**: an HTTP request another company's server sends to yours when something happens.

```http
POST /webhooks/payments HTTP/1.1
X-Signature: sha256=<HMAC of the body>
```

**Case B: a login service serves many APIs.** It signs tokens with its private key, and each API checks them with the public key.

**Case C: a deploy program calls with an API key.** The server hashes the key and looks up the digest.

**Non-example: an identity header.**

```http
X-User: eyJyb2xlIjoiYWRtaW4ifQ
```

This is just `{"role":"admin"}`. There is no key and no check.

| Case | Mechanism | Why it fits or fails | Limit to remember |
| --- | --- | --- | --- |
| A | MAC | Two parties share one secret | You can create the same tag, so it does not prove to an outsider that the payment company sent it |
| B | Signature | Many checkers, one creator | A copied token still passes until it expires |
| C | Hash | The server only needs to recognise an unpredictable key | The key itself can be copied and reused |
| Non-example | Encoding only | Anyone can write any role | Looking scrambled protects nothing |

Watch the names. Case A's header says "Signature" but holds a MAC. JWT documents also call the third piece a signature when `alg` is `HS256`. Check **which keys exist**, not what the field is called.

A hash also fails for guessable inputs. A 4-digit PIN has only 10,000 possibilities, so someone with the digest can hash them all. Passwords need a deliberately slow, randomised method built for them, such as Argon2id.

---

### Exit Check (Unassisted Production)

Answer each before opening it, without scrolling up.

> [!question] 1. Recall  
> For a MAC and for a signature, say who can read, create, verify, and alter undetected.

> [!check]- Answer & Why  
> **MAC:** anyone who sees the message can read it; key holders can create, verify, and alter undetected. **Signature:** anyone who sees it can read; only the private key holder can create or alter undetected; anyone with the public key can verify. The difference is that a MAC gives checkers the power to create.

> [!question] 2. Discrimination  
> A log contains `Authorization: Basic Y2ktYm90OmV4YW1wbGU=`. A teammate says, "It's safe, the password is scrambled." Which mechanism is this, and what can a log reader do?

> [!check]- Answer & Why  
> It is base64 encoding (the ordinary variety). It decodes to `ci-bot:example`, so a log reader learns the name and password and can log in as `ci-bot`. TLS protected it on the way, but not in the log.

> [!question] 3. Novel transfer  
> A company has a login service, an AI agent service that sends mail for users, a mail API, and a billing API. All four hold one HMAC key. A user approves the agent to read mail only, and the token says:
>
> 
>
```json
{"sub":"u_81","email":"mei@example.test","scope":"mail.read","exp":1798160400}
```
>
> `scope` lists what the user approved. Someone takes control of the agent service. What can they do, what would you change, and what stays unsolved?

> [!check]- Answer & Why  
> **What they can do:** read the key and create tokens for *any* user with *any* `scope`, including `mail.send`, and have the mail and billing APIs accept them. The user's approval of read-only access limits nothing, because the agent service can write its own approval.
>
> **Change:** only the login service holds a private key; the others get the public key. Remove `email` if the checkers do not need it. Give each token a short life and a claim naming which API it is for (`aud`, "audience"), and have each API check it.
>
> **Unsolved:** the intruder can still use tokens that users legitimately send to the agent service, within their scope and lifetime. Each API must still check `scope` and whether this user may touch this record. Stopping a token early needs a record of cancellations.

> [!question] 4. Spiral link: TLS  
> A request travels over TLS and carries a signed token. The receiving server writes all headers to a log. Say what TLS protected, what the signature protects, and what neither prevents.

> [!check]- Answer & Why  
> **TLS** kept the bytes unreadable and tamper-evident between the two ends of that connection. **The signature** lets any later checker detect changes to the header and payload, wherever the token travels. **Neither** stops a log reader from reading the payload or resending the whole token. Keep tokens out of logs.

---

### Retention Anchors

**Primitives**

- **Base64url:** a reversible rewriting with no key.
- **Hash:** a fixed-length fingerprint with no key.
- **MAC:** a tag made and checked with the same secret key.
- **Signature:** made with a private key, checked with a public key.

**Causal edges**

- No key needed to reverse → anyone can read.
- No key needed to compute → anyone can recompute after altering.
- Checking means recomputing with $K$ → every MAC checker can forge.
- Checking uses only the public key → checkers cannot create.
- Token is accepted from whoever carries it → a copy works until it expires or is cancelled.

**Refuted**

- ✗ "It looks scrambled, so it is encrypted."
- ✗ "That service only verifies the MAC, so it cannot forge."
- ✗ "The signature passed, so the request is allowed."

**Next:** ch00.it07, a notation for drawing the steps of a protocol.
