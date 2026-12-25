## Chapter 8 Synthesis: TLS 1.3, mTLS, End-to-End Authenticity, and Capstones

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Ephemeral key exchange<br/>fresh shared secret"] -->|"no identity yet"| B["Certificate + CertificateVerify<br/>who holds this key?"]
    B --> C["Finished<br/>same secret, same history"]
    A --> D["HKDF<br/>traffic keys per direction and phase"]
    C --> E["Authenticated TLS connection"]
    D --> E
    D -.->|"early data: PSK + ClientHello only"| R["Replay risk"]
    E -->|"require a client certificate"| F["mTLS<br/>caller identity"]
    F --> G["Policy check<br/>may this caller do this?"]
    E -->|"proxy or broker ends TLS"| H["Proof stops at this hop"]
    H -->|"identity copied as text"| I["Header is only as trustworthy<br/>as whoever can write it"]
    H -->|"message must survive the hop"| J["Signed message<br/>author + intent"]
    J --> K["Expiry + unique ID + transaction<br/>stops reuse"]
    R --> K
    B --> L["Key lifecycle<br/>inventory, rotate, compromise plan"]
    J --> L
    G --> M["Composition audit<br/>promises, attacks, limits"]
    I --> M
    K --> M
    L --> M
```

### Side-by-Side Discrimination Table

| Confusable pair | Use or rely on A for | Use or rely on B for | Failure if confused |
| --- | --- | --- | --- |
| **A:** Ephemeral key exchange **B:** Certificate signature | A fresh secret that a later certificate-key theft won't reveal | Proving which server took part | Key exchange alone lets an active attacker sit in the middle |
| **A:** CertificateVerify **B:** Finished | Proof of holding the certificate's private key | Confirming the same secret and transcript | A matching Finished alone doesn't say *whose* secret you share |
| **A:** 1-RTT data **B:** 0-RTT early data | Requests that must not be replayed by the network | Requests that are harmless to receive many times | A recorded early request runs again |
| **A:** mTLS **B:** Authorization | *Who* is calling | *What* that caller may do | Every certified workload gets every power |
| **A:** TLS or mTLS **B:** Message signature | Protecting one connection | Proving authorship across proxies, queues, and storage | A middle component can alter or invent the message |
| **A:** Ed25519 **B:** HMAC or AEAD | Verifiers who must not be able to forge | Parties trusted to share one key (AEAD also hides) | Any verifier holding the shared key can forge |
| **A:** Valid signature **B:** Freshness state | Authenticity of the signed bytes | Whether they are still current and unused | A genuine command is accepted twice |
| **A:** Re-wrap **B:** Re-encrypt | Moving a safe DEK under a new KEK | Replacing an exposed DEK | The attacker's copy of the DEK still opens the data |
| **A:** Planned rotation **B:** Compromise response | Overlap, so honest old messages still verify | Cut off the stolen key, then assess the damage | Courtesy overlap also serves the thief |

### Interleaved Practice Set

> [!question] 1. The voucher that paid twice  
> A mobile wallet resumes TLS 1.3 sessions and sends `POST /redeem-voucher` as early data to a cluster of servers. The request body is signed with Ed25519, and the signature covers the voucher code and account. A developer says: "It's encrypted and signed, so it's safe."
>
> What can an on-path attacker still do, and what two changes would you make?

> [!check]- Answer & Why  
> **Attack:** The attacker records the early-data flight and sends it again, possibly to a different server in the cluster. They don't need to read or change anything. The bytes are genuine, so decryption and signature checks can pass.
>
> **Changes:**
>
> 1. Don't accept redemption as early data. Require it after the handshake completes, or answer early attempts with `425 Too Early`.
> 2. Record a unique voucher or request ID in the **same database transaction** that credits the account, in a store shared by all servers.
>
> **Why both:** The first closes the TLS-level replay. The second also covers application retries and any other path that delivers the same signed body twice. The signature proves authorship, not newness.
>
> **Also note:** Early data lacks the forward secrecy that a fresh ephemeral exchange gives.

> [!question] 2. The helpful proxy  
> The proxy requires a client certificate and extracts `cert_identity` from it. The backend listens on the internal network.
>
> 
>
```python
# proxy
headers = dict(incoming.headers)
headers.setdefault("X-Caller", cert_identity)
forward("http://backend:8080", headers, incoming.body)

# backend
caller = request.headers.get("X-Caller", "")
if caller.startswith("spiffe://corp/"):
    issue_refund(request.json)
```
>
> Find three separate ways an unintended caller can get a refund issued.

> [!check]- Answer & Why
>
> 1. **A caller supplies the header.** `setdefault` keeps an incoming `X-Caller`, so a certified workload can claim to be another one.
> 2. **A caller skips the proxy.** The backend accepts plain HTTP from anyone who can reach it, so an attacker writes the header directly.
> 3. **Any corporate identity is allowed.** The prefix check lets every workload issue refunds, even with an honest proxy and header.
>
> **Repair:**
>
> - The proxy removes every incoming copy of `X-Caller`, in any letter case, then writes its verified value.
> - The backend requires mTLS and accepts this header only from the proxy's exact identity.
> - The policy compares the caller exactly and allows `refund` only for listed identities. Everything else is denied.
>
> **Why:** Each bug breaks a different link: who writes the identity, who sent the connection, and what that identity permits. Fixing one leaves the others open. A compromised proxy can still lie, and that belongs under Limits.

> [!question] 3. Last year's recordings  
> An attacker has recorded months of your TLS 1.3 traffic. Today they steal the server's **certificate private key**. The connections used ephemeral key exchange.
>
> What is exposed, what is still at risk, and what is the response order?

> [!check]- Answer & Why  
> **Past recordings:** The certificate key alone doesn't decrypt them. It signs the handshake but is not an input to the shared secret.
>
> **Going forward:** The attacker can impersonate the server to clients that accept that certificate, if they can also get in the path or redirect traffic.
>
> **Response:**
>
> 1. Contain the source of the theft, or the new key may be stolen too.
> 2. Generate a **new** key pair and obtain a new certificate.
> 3. Deploy it and confirm that servers present it.
> 4. Revoke the old certificate and remove the old key, with no courtesy overlap.
> 5. Investigate for impersonation during the exposure window.
>
> **Limit:** Revocation is not reliably checked by every client, so the old certificate may remain usable against some until it expires. If the attacker could also read server memory or session-ticket keys, the answer about past data may change.

> [!question] 4. The refund queue  
> Both producers and workers connect to the broker with mTLS.
>
> 
>
```python
seen = set()

def handle(envelope):                      # from the "refunds" queue
    key = keyring[envelope["key_id"]]      # keys of ALL internal services
    key.verify(envelope["sig"], envelope["body"])
    body = json.loads(envelope["body"])    # {"account": ..., "amount": ...}
    if envelope["msg_id"] in seen:
        return
    seen.add(envelope["msg_id"])
    refund(body["account"], body["amount"])
```
>
> Name the broken promises and repair them.

> [!check]- Answer & Why
>
| Flaw | Attack | Repair |
| --- | --- | --- |
| `msg_id` is unsigned | Change the ID and replay the message | Put the ID inside the signed bytes |
| Any internal key is accepted | A compromised low-privilege service signs refunds | Accept only keys assigned to the refund producer |
| Operation and audience are unsigned | A signed "charge" body with the same fields is moved to the refund queue | Cover version, operation, audience, account, amount, ID, and expiry |
| `seen` is in memory | Replay after a restart or to another worker | Use a durable unique constraint, committed in a transaction with the refund record |
>
> The worker should rebuild the signed bytes using its own constants for operation and audience. If the refund happens at an external payment service, one local transaction can't cover it, so pass that service an idempotency key too.
>
> **Why mTLS didn't help:** It authenticated connections to the broker. It did not show the worker who authored the message. When rotating keys, keep old verification keys for at least as long as messages can wait, unless the key was stolen.

### Novel Transfer Challenge

> [!question] The floodgate and the motorcycle courier  
> A district engineering office sends commands such as "set gate 7 to 30% open" to floodgate controllers with no network connection. A courier carries commands on a phone, visiting each gate every few days. A vendor proposes:
>
> - TLS from the office to the phone
> - mTLS from the phone to the controller
> - One AES-GCM key shared by all controllers
>
> Explain why this falls short. Then design a replacement using **Goals → Attacker → Primitives and keys → Formats and checks → Limits**, including office key rotation.

> [!check]- Answer & Why  
> **Why the proposal fails**
>
> - TLS ends at the phone, so the phone can change what it carries if nothing else protects the command.
> - mTLS to the controller authenticates the courier's phone, not the office.
> - One shared key means that extracting it from any controller allows forging commands for every gate.
> - Nothing stated stops an old command from being replayed.
>
> **Goals:** Only the office authorizes movements. A command works only for its intended gate and can't be reused. The office can check what the controller did.
>
> **Attacker:** Can read, copy, alter, delay, reorder, or drop whatever the courier carries, and may steal one controller.
>
> **Primitives and keys**
>
> - An office Ed25519 key signs commands. Controllers hold only its public key.
> - Each controller has its own Ed25519 key for receipts.
> - A separate offline recovery key can authorize replacing a compromised office key.
>
> **Formats and checks**
>
> - Sign: protocol version, operation, gate ID, target position, sequence number, expiry, and key ID, in one unambiguous encoding.
> - The controller accepts only if the signature verifies under a trusted key, the gate and operation match, the sequence exceeds the stored one, the command is unexpired, and the value is within safe limits.
> - Store the sequence number durably **before** moving the gate. A crash may lose a command but won't run it twice. The missing receipt tells the office to follow up with a new number.
> - Use absolute positions ("30% open"), not relative ones ("open 10% more").
> - Receipts sign the gate ID, sequence number, result, and resulting position.
>
> **Planned rotation:** Publish the new public key in an update signed by a currently trusted key. Wait for receipts showing that **every** controller has it. Switch signing. Wait until old-signed commands have expired, then remove the old key.
>
> **Compromise:** Don't trust a replacement signed by the stolen key. Send a recovery-key-signed update that removes it. Until a gate receives that update, it remains exposed.
>
> **Limits**
>
> - The courier can withhold commands, and cryptography can't force delivery. The gates need a local manual or fail-safe procedure.
> - Sequence numbers block replay, but not late delivery of a command the gate hasn't yet superseded. Expiry handles that only if the controller has a trustworthy clock.
> - A stolen office key can forge commands, and a physically compromised controller can ignore its checks.
> - Signatures don't hide the commands. Add encryption if secrecy is a goal.
