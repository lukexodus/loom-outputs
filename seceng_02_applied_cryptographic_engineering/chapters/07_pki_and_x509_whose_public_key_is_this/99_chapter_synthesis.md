## Chapter 7 Synthesis: PKI and X.509: Whose Public Key Is This?

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    CSR["CSR arrives: requester proves key possession"] --> CA{"Outside evidence grants these names?"}
    CA -->|no| REFUSE["CA refuses to issue"]
    CA -->|yes| CERT["Certificate: name and public key, signed by issuer"]

    DIST["Root distributed AND loaded"] --> YOU["Verifier's own inputs: trust anchors and expected name"]
    CERT --> PEER["Peer presents certificate chain"]

    PEER --> PATH{"Signatures lead to a stored anchor?"}
    YOU --> PATH
    PATH -->|yes| RULES{"Dates, CA power, path length, purpose?"}
    RULES -->|yes| NAME{"SAN matches the expected name?"}
    YOU --> NAME
    NAME -->|yes| REV{"Passes the revocation policy?"}
    REV -->|yes| POP{"Fresh signature proves key possession?"}
    POP -->|yes| ACCEPT["Endpoint authenticated"]
    ACCEPT --> PERM["Check permission, then act"]

    PATH -->|no| ABORT["Abort: send no application data"]
    RULES -->|no| ABORT
    NAME -->|no| ABORT
    REV -->|no| ABORT
    POP -->|no| ABORT

    STOLEN["Leaf private key stolen"] --> REVOKE["Revoke: clients must learn of it and enforce it"]
    REVOKE --> REV
    SHORT["Short lifetime"] -->|limits exposure from| STOLEN

    BYPASS["verify=False or a permissive callback"] -->|replaces or skips checks| MITM["Attacker's key can be accepted"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use or ask A when | Use or ask B when | Failure if you confuse them |
| --- | --- | --- | --- |
| **A:** Trust anchor / **B:** Intermediate CA | You already hold the key and chose to trust it | The key must be vouched for by a certificate above it | You trust a root just because the peer sent it |
| **A:** Chain validation / **B:** Name matching | Asking "did an authorized issuer bind this name to this key?" | Asking "is that name the one I meant to call?" | A valid certificate for the *wrong* party is accepted |
| **A:** Certificate / **B:** Proof of possession | You need the public name-to-key statement | You need evidence the peer holds the private key *now* | Anyone who copied the public certificate can impersonate its subject |
| **A:** Valid signature / **B:** Permission to sign | Testing that the issuer's key signed the child | Testing CA flag, certificate signing usage and `pathLen` | An ordinary leaf key creates accepted certificates |
| **A:** Revocation / **B:** Rotation | A certificate must stop being accepted before expiry | You are replacing a key or certificate, as planned or after an incident | The stolen certificate keeps working beside the new one |
| **A:** Soft-fail / **B:** Hard-fail | Availability matters more, and you accept exposure until expiry | Rejecting is safer than accepting without a fresh answer | An attacker blocks status checks, or a status outage stops your service unexpectedly |
| **A:** Revocation checking / **B:** Short lifetimes | You can deliver fresh status to every verifier | You can renew reliably and tolerate exposure until expiry | Neither the status service nor the renewal pipeline gets planned for |
| **A:** Pinning / **B:** Validation | You want an *extra* restriction on acceptable keys | Always | A pin replaces dates, name or purpose checks |
| **A:** Authentication / **B:** Authorization | Establishing who the peer is | Deciding what that peer may do | Every certificate holder gets every action |

### Interleaved Practice Set

> [!question] Problem 1: The private network client  
> A reviewer finds this code. The company root signs certificates for all internal services. An attacker has stolen the private key of the `reports` service and can redirect network traffic. What can the attacker do, and what is the smallest correct fix?
>
> 
>
```python
ctx = ssl.create_default_context(cafile="company-root.pem")
ctx.check_hostname = False

with socket.create_connection(("billing.internal.example", 443)) as raw:
    with ctx.wrap_socket(raw) as tls:
        tls.sendall(API_TOKEN)
```

> [!check]- Answer & Why  
> **The attacker can pose as `billing` and capture the token.** They present the `reports` certificate and prove possession of its key. The chain reaches the company root, so chain validation passes. Nothing asks whether the certificate is for `billing`.
>
> **Fix:** delete the `check_hostname = False` line and pass the name you meant to call:
>
> 
>
```python
with ctx.wrap_socket(raw, server_hostname="billing.internal.example") as tls:
```
>
> Then:
>
> - Test that a `reports` certificate is **rejected**.
> - Replace `API_TOKEN`, because it was sent without endpoint authentication.
> - Revoke and replace the stolen `reports` certificate and key.
>
> A private CA narrows who can issue certificates. It does not make its certificates interchangeable.

> [!question] Problem 2: Every signature verifies  
> A browser-like client is connecting to `shop.example.com`. All signatures verify and all dates are valid. Should it accept?
>
| Position | Certificate | Relevant fields |
| --- | --- | --- |
| 0 | Leaf | SAN `shop.example.com`, purpose: client authentication only |
| 1 | CA C | CA: true, may sign certificates |
| 2 | CA B | CA: true, may sign certificates, `pathLen = 0` |
| 3 | Root A | In the client's trust store |

> [!check]- Answer & Why  
> **Reject, for two independent reasons.**
>
> 1. **Path length.** CA B is at position $i = 2$, so it needs $2 - 1 \le 0$. That is false. B may issue leaves, but it may not have another CA below it on this path.
> 2. **Purpose.** The leaf is permitted only for client authentication, and you are asking it to act as a server.
>
> The matching name and good signatures do not offset either failure. Every required check must pass.

> [!question] Problem 3: The stolen server key  
> A server key is stolen at 09:00. The CA revokes the certificate at 10:00. The certificate expires in 20 days. The attacker can impersonate the server's address and block status requests. A replacement certificate is installed on the real server at 10:15.
>
> 1. Does installing the replacement stop the attacker?
> 2. What is the outcome for a soft-fail client?
> 3. What is the latest rejection time for a hard-fail client that accepts status answers no older than 4 hours?

> [!check]- Answer & Why
>
> 1. **No.** Rotation is not revocation. The attacker still presents the old certificate, which has the right name, a good chain and a matching private key.
> 2. **The client can be fooled until the certificate expires**, about 20 days later, because a blocked status check counts as acceptance.
> 3. **14:00 the same day** ($R + A$). An attacker can replay a "good" answer signed just before 10:00, but it becomes too old by 14:00.
>
> The total exposure for the hard-fail client can still be **5 hours**, since it starts at the theft, not at the revocation.

> [!question] Problem 4: The trusted header  
> A proxy checks client certificates against the company CA, then adds `X-Client-Name` to the request. The application lets anyone with that header approve payments. The application also listens on a port that other internal machines can reach. The proxy keeps any `X-Client-Name` header the client already sent and appends its own. Find the flaws.

> [!check]- Answer & Why  
> There are three:
>
> - **Bypass:** an internal machine can call the application directly and type any name into the header. Allow only the proxy to reach that port, using an authenticated connection where possible.
> - **Header injection:** a client can supply a fake value that the application may read first. The proxy must **remove and overwrite** incoming identity headers.
> - **No authorization:** a proven identity is not permission to approve payments. The application needs an explicit rule saying which identities may approve which payments.
>
> Fixing the certificate check at the proxy would solve none of these, because that check is not what failed.

### Novel Transfer Challenge

> [!question] River sensors with a long memory  
> A town runs flood sensors that upload readings to one server. Each sensor verifies the server with a private root, `R1`, and authenticates itself with its own client certificate under the same root.
>
> - `R1` expires in 14 months.
> - Remote sensors can receive a new trust store only during a technician's visit, once every 12 months.
> - After a full power loss, a sensor's clock resets to the year 2000, and uploads then fail. A technician proposes setting `CERT_NONE` "only for rebooted sensors."
> - Sensor 17 has just been stolen.
>
> Answer:
>
> 1. Why do rebooted sensors fail, and what should replace the proposal?
> 2. In what order do you move to a new root, `R2`?
> 3. What can the thief do with sensor 17, and how do you limit it?

> [!check]- Answer & Why  
> **1. The clock**
>
> With the date set to 2000, the server's certificate appears **not yet valid**. The check is working on a false input, so fix the input: add a battery-backed clock, or obtain time from a source an attacker cannot easily forge. Hold readings until the time is reliable and the server verifies. `CERT_NONE` would let anyone who can cause a power cut or wait for one pose as the server.
>
> **2. The root change**
>
> 1. Create `R2` and **start distributing it now**, alongside `R1`. A 12-month visit cycle against a 14-month deadline leaves only about 2 months of margin for a missed visit.
> 2. Make the server trust both roots for client certificates.
> 3. Confirm that each sensor has **loaded** `R2`, not merely been sent it.
> 4. Only then move the server certificate to `R2`. Until every sensor has loaded it, keep presenting a certificate under `R1`.
> 5. Reissue the sensor client certificates under `R2`. This can happen on the same visits if the server already trusts `R2`.
> 6. Remove `R1` once nothing valid depends on it.
>
> All of this must finish before `R1` expires.
>
> **3. The stolen sensor**
>
> The thief may extract its private key and upload false readings **as sensor 17**. To limit this:
>
> - **Reject its certificate at the server.** The server is the only verifier of sensor certificates, so one enforced update covers them all. Also close any connection it already has open.
> - **Bind permission to identity.** Sensor 17's certificate may submit readings only for sensor 17.
> - **Restrict purpose.** A client-only certificate cannot pass as the server, provided sensors check purpose.
> - **Treat its recent readings as suspect**, back to when it was last known to be in your hands.
>
> Installing a new sensor with a new certificate does not by itself revoke the old one. Stealing one leaf key also does not require replacing the root, because the root's private key was never on the sensor.
