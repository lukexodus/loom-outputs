## Broken Snippet: verify=False

A payroll job sends payment instructions to an internal server. One day it started failing with `SSLError: CERTIFICATE_VERIFY_FAILED`, and someone "fixed" it:

```python
import requests

API = "https://payroll.internal.example/v1/payouts"
TOKEN = load_secret("PAYROLL_API_TOKEN")

def send_payout(employee_id, amount_cents):
    response = requests.post(
        API,
        json={"employee_id": employee_id, "amount_cents": amount_cents},
        headers={"Authorization": f"Bearer {TOKEN}"},
        verify=False,   # "Internal network, and it's still HTTPS"
        timeout=10,
    )
    response.raise_for_status()
    return response.json()
```

The error disappeared, payments went through, and the address still says `https`.

A **bearer token** is a secret string that grants access to whoever holds it. A **certificate**, for now, is a black box: a package of evidence the server sends to show which public key is its own. `verify=False` tells the client to stop checking that evidence. The library prints an `InsecureRequestWarning`, but the request is sent anyway.

### Advance Organizer

**Where you are.** Each tool you have built so far assumed the right key was already in the right hands.

| Tool | What it gives you | What it assumed |
| --- | --- | --- |
| AEAD | Secrecy and tamper detection | Only the intended parties hold the key |
| HMAC | Proof a key holder made the message | The same |
| Ed25519 signature | Proof the private-key holder signed it | You have the **right** public key |

This chapter attacks that last assumption: **whose public key is this?**

**Two quick refreshers.**

- In *Programs Talking*, a client sends a request (headers plus body) to a server over HTTPS, and a webhook reverses the roles by having a remote service call you.
- In *Signatures*, only the private-key holder can sign, while anyone with the public key can verify.

**Three words needed to open the HTTPS black box one notch.**

- **TLS** is the protocol that makes HTTPS an encrypted pipe.
- The **handshake** is the setup conversation at the start of a TLS connection.
- A **session key** is a temporary secret key, created by the handshake, that protects the traffic with AEAD.

> [!question] Entry Prediction  
> An attacker has taken over another machine on the same private network. It can redirect, read, alter and send network traffic. It **cannot** break AES-GCM and has never seen the payroll server's private key.
>
> Against the snippet above, what is the worst it can do?
>
> - **A.** Record unreadable ciphertext only.
> - **B.** Block payments, but not read them.
> - **C.** Read the token and the payments, and change them.
>
> Commit to one answer and one sentence of reasoning.

> [!check]- Answer & Why  
> **C.** The attacker does not need to break the encryption. It offers the job its **own** public key, and the job accepts it without checking. The job then builds a perfectly good encrypted connection **to the attacker**.
>
> If you chose A, you pictured an attacker who only listens. This one can also answer.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one contract, then one payment

The real handshake has several steps. This unit relies on only one promise about it, treated as a black box:

> **Handshake contract (simplified):** if the client uses public key $pk$, the resulting session key is shared between the client and **whoever holds the private key matching $pk$**.

The contract says nothing about that holder's name. Anyone can generate a key pair, including an attacker.

| Symbol | Meaning |
| --- | --- |
| $pk_S, sk_S$ | The real server's public and private keys |
| $pk_M, sk_M$ | The interceptor's own public and private keys |
| $K_1$ | Session key between the job and the interceptor |
| $K_2$ | Session key between the interceptor and the server |

**Worked example: tracing the attack**

| Step | What happens | Why it works |
| --- | --- | --- |
| 1 | The compromised machine gives a false answer to the lookup that turns `payroll.internal.example` into a network address. | The name in your code is only a name. Something on the network decides where the bytes go. |
| 2 | The job connects to the interceptor, which offers $pk_M$. | A public key is just bytes. Nothing about looking at it says "payroll". |
| 3 | The job accepts $pk_M$. | `verify=False` removed the only check. |
| 4 | The job and interceptor share $K_1$. | The interceptor holds $sk_M$, so the contract is satisfied. |
| 5 | The interceptor connects to the real server and shares $K_2$. | To the server, it looks like an ordinary client. |
| 6 | The job sends the token and "pay E-1042", sealed with $K_1$. | The interceptor has $K_1$, so it opens the message. |
| 7 | It changes the recipient to E-6666 and seals the result with $K_2$. | The server receives a valid AEAD tag and a valid token. |
| 8 | It edits the reply back to "paid E-1042". | The job's logs look normal. |

#### Representational: two pipes, not one

```mermaid
sequenceDiagram
    participant C as Payroll job (verify=False)
    participant M as Interceptor
    participant S as Real payroll server
    C->>M: Start handshake (steered here by a false address)
    M-->>C: Here is public key pk_M
    Note over C: No check, so pk_M is accepted
    Note over C,M: Session key K1
    M->>S: Start a second handshake
    S-->>M: Here is public key pk_S
    Note over M,S: Session key K2
    C->>M: Sealed with K1 [token, pay E-1042]
    Note over M: Open, read, edit
    M->>S: Sealed with K2 [token, pay E-6666]
    S-->>M: Sealed with K2 [paid E-6666]
    M-->>C: Sealed with K1 [paid E-1042]
```

You wrote one `post` call and imagined one pipe. There are **two** pipes, each correctly encrypted, with readable plaintext where they meet.

This is **man-in-the-middle interception**: an attacker sits on the path, poses as the server to the client and as a client to the server, and relays between them. The move that makes it work is **public-key substitution**: the attacker's public key takes the place of the real one.

#### Abstract: the invariant

> **A secure channel is only as trustworthy as your evidence about who holds the other private key.**
>
> Before sending anything sensitive, the client must establish that the offered public key belongs to the server it meant to reach. If it cannot, it must abort.

That check is **endpoint authentication**, where an *endpoint* is a party at one end of a connection. In control-flow form (pseudocode):

```text
offered_key = public key received during the handshake
if no trustworthy evidence that offered_key belongs to the server I meant:
    abort            # fail closed: no token, no body
complete handshake, then send
```

The evidence must come from something the attacker on this connection cannot control. You have met this requirement before as **authenticated public-key distribution**.

#### Faded example: your turn

A metrics agent runs in a **virtual private cloud** (a walled-off section of a cloud provider's network):

```javascript
const https = require("node:https");

const req = https.request("https://metrics.internal.example/ingest", {
  method: "POST",
  headers: { "X-Api-Key": apiKey },
  rejectUnauthorized: false,   // "isolated network, so it's fine"
});
req.end(JSON.stringify(samples));
```

> [!question] Complete the trace
>
> 1. **Attacker (given):** a compromised neighbouring service that can redirect and alter traffic, but cannot break AEAD.
> 2. The agent accepts the public key ______ because ______.
> 3. The first session is between ______ and ______. The second is between ______ and ______.
> 4. The attacker can read ______ and change ______.
> 5. The repair is ______, plus this cleanup: ______.

> [!check]- Answer & Why  
> 2. $pk_M$, because `rejectUnauthorized: false` switches off the server check.  
> 3. The agent and the interceptor; the interceptor and the metrics server. The attacker is an endpoint of **both**.  
> 4. It can read the API key and samples. It can change the samples, for example to hide the spike its own activity causes.  
> 5. Remove the option so verification runs, and fix whatever made it fail. Then **replace the API key**, because you must assume it may have been copied. Restoring verification cannot recall a leaked secret.

### First-Principles Mechanism & Misconceptions

#### Why encryption cannot save you here

Cause leads to effect in four links:

1. Encryption hides data from everyone who **lacks the key**.
2. The handshake decides **who gets the key**.
3. That decision rests on which public key the client accepts.
4. If the client accepts any key, the attacker gets to decide.

The cipher does its job faithfully for the wrong recipient.

#### Boundary conditions

| Situation | With verification off | With verification on and working |
| --- | --- | --- |
| Attacker only listens | Sees ciphertext | Sees ciphertext |
| Attacker offers $pk_M$ | Full read and change | Check fails, client aborts before sending the token |
| Attacker offers the real $pk_S$ | Cannot get the session key | Cannot get the session key |
| Attacker drops traffic | Can deny service | Can deny service |

The third row matters. The attacker may copy $pk_S$, since it is public, but without $sk_S$ the handshake contract gives it no session key.

Verification has limits too. It does not hide message lengths or timing, and it cannot help if $sk_S$ itself has been stolen.

#### Misconception 1: "It's encrypted, so it's the right server"

> [!question] Predict  
> A connection uses AES-256-GCM and every tag verifies. Does that show you are talking to the payroll server?

> [!check]- Answer & Why  
> **Refute:** No. In the trace, the job's connection to the interceptor has strong encryption and valid tags.
>
> **Repair:** Encryption answers "can outsiders read this pipe?" Endpoint authentication answers "who is at the other end?" You need both.

#### Misconception 2: "It's a private network, so skipping is fine"

> [!question] Predict  
> The server has no address reachable from the public internet. Who could still intercept?

> [!check]- Answer & Why  
> **Refute:** Anything that gets a position on the internal path, such as a compromised service, a stolen laptop on the VPN (a tunnel into the private network), a tampered router or a malicious insider.
>
> **Repair:** "Private" limits who can easily get on the path. It does not identify the machine that answered. Name the attacker, including one who is already inside.

#### Misconception 3: "Longer keys would fix it"

> [!question] Predict  
> You double the length of every key. Which step of the trace now fails?

> [!check]- Answer & Why  
> **Refute:** None. Key length raises the cost of **guessing** a key. The interceptor guesses nothing, because it is a legitimate holder of $K_1$ and $K_2$.
>
> **Repair:** Check who receives the key before asking how long it is.

#### Misconception 4: "Valid tags mean the message was not altered"

> [!question] Predict  
> The server's AEAD check passes on the edited payment. Is the check broken?

> [!check]- Answer & Why  
> **Refute:** It works correctly. The interceptor sealed the edited message with $K_2$, which it legitimately shares with the server.
>
> **Repair:** A tag shows the data is unchanged **since a holder of that key sealed it**. It cannot show what happened before that.

#### Misconception 5: "TLS authenticates my application messages end to end"

> [!question] Predict  
> A payment provider sends your server a webhook over properly verified HTTPS. Has TLS shown your server that the provider sent it?

> [!check]- Answer & Why  
> **Refute:** No. In a webhook **you** are the TLS server. In ordinary HTTPS the caller checks your key, but your handshake does not check the caller's identity. Anyone can connect to you.
>
> Also, TLS protection stops where the connection ends. A **load balancer** (a front-door machine that spreads requests among servers) often ends TLS and forwards the request over a second connection.
>
> **Repair:** Verify an HMAC or signature over the raw body in the application, with the timestamp and message-ID checks against replay.

### Contrasting Cases

#### Same danger, different disguises

**Case A: a deploy script**

```bash
curl -k -H "Authorization: Bearer $DEPLOY_TOKEN" https://deploy.internal.example/release
```

`-k` means "do not verify". It is `verify=False` in two characters.

**Case B: the "safe" fallback**

```python
try:
    requests.post(url, headers=headers, data=body, timeout=10)
except requests.exceptions.SSLError:
    requests.post(url, headers=headers, data=body, timeout=10, verify=False)
```

This verifies until verification matters. An interceptor offers $pk_M$, the first attempt fails, and the code hands it the token on the second. This is **fail-open** control flow.

**Case C: the repair**

```python
response = requests.post(
    API,
    json={"employee_id": employee_id, "amount_cents": amount_cents},
    headers={"Authorization": f"Bearer {TOKEN}"},
    timeout=10,          # no verify= argument: verification is on by default
)
```

If this raises `SSLError`, let the payment fail and alert someone. Some internal servers need the client to be given extra trust material through a path you already trust. The `verify` option can take a file path for that purpose, and later units explain what belongs in the file.

After the fix, replace the old token and review past payments, since either may have been exposed or altered.

#### Non-example: a failure that is not this one

An attacker steals $sk_S$ from the payroll server's disk and then intercepts. Verification is on, and it **passes**, because the attacker can satisfy the contract for the real key.

|  | `verify=False` | Stolen $sk_S$ |
| --- | --- | --- |
| What broke | The client's check | The server's secrecy of its key |
| Key the attacker uses | Any key it makes | The real key pair |
| Repair | Turn verification on | Treat the key as compromised and replace it |

Both allow interception, but only the first is fixed by changing client code.

### Exit Check (Unassisted Production)

Close the material above and write each answer before opening it.

> [!question] 1. Mechanism recall  
> Explain how an interceptor reads an "encrypted" connection. Name the keys it holds, the check that was missing, and the number of TLS sessions.

> [!check]- Answer & Why  
> The attacker gets onto the path and offers its own $pk_M$. The client skips verification and accepts it. The attacker holds $sk_M$, so it shares $K_1$ with the client. It opens a separate session with the real server and shares $K_2$. There are **two** sessions, and it opens and reseals everything between them.
>
> The missing check is whether the offered public key belongs to the intended server.

> [!question] 2. Discrimination  
> Which of these let an active interceptor read the request by substituting its own key?
>
> - **P.** Verification is on. The interceptor offers $pk_M$.
> - **Q.** Verification is off, on a company-only network.
> - **R.** Verification is on, with a retry that turns it off after an `SSLError`.
> - **S.** Verification is off, but the request body is also signed with Ed25519, and the server verifies the signature.

> [!check]- Answer & Why  
> **Q, R and S.**
>
> - **P** aborts before the request is sent.
> - **Q** fails because network location is not identity.
> - **R** lets the attacker trigger the unsafe branch.
> - **S** is the subtle one. The signature stops the attacker from **changing** the signed body undetected, but signing does not encrypt. The body is readable, and so are any headers such as bearer tokens. A captured signed request may also be replayed unless replay checks exist.

> [!question] 3. Novel transfer  
> A warehouse system receives signed "release shipment" messages. At startup it runs:
>
> 
>
```python
supplier_key = requests.get(
    "https://supplier.example/signing-key", verify=False, timeout=10
).content
```
>
> It then verifies every message with Ed25519 using `supplier_key`, rejecting any that fail. An interceptor is on the path at startup and can also send messages to the warehouse. What happens, and what is the repair?

> [!check]- Answer & Why  
> The interceptor answers the key request with its **own** signing public key. It then signs fake release messages with the matching private key, and verification **succeeds**. Genuine supplier messages now fail.
>
> This is public-key substitution one layer up. Ed25519 is correct, but it is answering "did the holder of this key sign?" about the wrong key.
>
> **Repair:** obtain the key through an authenticated route, either a verified HTTPS connection or a key installed in advance through a trusted process. Pin which key the verifier accepts and fail closed. Then discard the fetched key and investigate the shipments released under it.

> [!question] 4. Spiral link: name the attacker first  
> For the payroll job, write one sentence each for: what is protected, what the attacker can do, what the attacker cannot do, and which security property each of your protections provides.

> [!check]- Answer & Why
>
> - **Protected:** the token, and the confidentiality and integrity of payment requests and replies.
> - **Can:** get onto the network path, then read, redirect, alter, drop and create traffic.
> - **Cannot:** break AEAD or signatures, or obtain the real server's private key.
> - **Properties:** verified TLS authenticates the server to the client, and protects confidentiality and integrity between the two TLS endpoints. It does not guarantee delivery. It also does not authenticate the job to the server; that is the bearer token's role.
>
> Stating "can alter and redirect" exposes the bug at once. A threat model that assumed only listening would have missed it.

### Retention Anchors

**Primitives**

- **Man-in-the-middle interception:** the attacker is the far end of your connection and the near end of the server's.
- **Public-key substitution:** the attacker's key is accepted in place of the real one.
- **Endpoint authentication:** establishing that the key belongs to the party you meant, before sending secrets.

**Causal edges**

- No check → any public key accepted → the attacker gets a session key → it can read and change data.
- Verification fails → abort. Never retry without it.
- A secret sent while unverified → assume exposed → replace it.

**Refuted**

- "Encrypted means the right server." Encryption does not identify the recipient.
- "Private network, so skip it." Location is not identity.
- "Bigger keys fix it." Nothing is being guessed.
- "Valid tags mean nothing changed." They cover only what happened after sealing.
- "TLS authenticates the message end to end." It covers one connection between its two endpoints.

**Audit reflex:** search for `verify=False`, `curl -k`, `--insecure`, `rejectUnauthorized: false` and `InsecureSkipVerify`.

**Carried into the next unit:** a client may never have met a server before, so it needs trustworthy evidence linking a name to a public key. The certificate black box holds that evidence, and *Certificates* opens it.
