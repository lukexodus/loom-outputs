## Running a Private CA

### Advance Organizer

A **certificate authority (CA)** signs statements that say "this public key belongs to this name". A **private CA** is one you run yourself, trusted only by machines you configure to trust it.

**Goal:** design how a service proves it may have a name, gets a certificate, renews it unattended, and survives replacement of the root with no outage.

**Refreshers**

- **Key states (ch05.it05):** a key moves from pre-active to active, then to a use-old-only state (decrypt-only, or verify-only for signing keys), then destroyed, with compromised as the emergency exit.
- **Short lifetimes (ch07.it06):** revocation checks can fail or be skipped, so a short-lived certificate limits how long a stolen service key stays useful.

**When this applies:** your services connect to each other by internal names such as `api.corp.internal`, and you control both the servers and the machines that verify them.

**Default assumed throughout:** a root key kept offline in a hardware security module, which signs an intermediate. The intermediate's non-exportable key does the daily issuing. A compromise of the online CA can then be handled without replacing the root.

> [!question] Entry Prediction  
> An engineer runs this on a Saturday night. There are 40 services, and each one both serves requests and calls others.
>
> 
>
```text
generate_root("root-2")
ca.use_issuer("intermediate-2")       # signed by root-2
push_to_all_hosts(bundle=["root-2"])  # root-1 removed
restart_all_services()                # each gets a new certificate
```
>
> Hosts update one at a time over 20 minutes. What breaks, and does running it faster fix it?

> [!check]- Answer & Why  
> A **trust bundle** is the list of root certificates a verifier accepts. Mid-rollout there are old and new hosts:
>
| Caller's bundle | Server's certificate chain | Result |
| --- | --- | --- |
| root-1 only | root-1 | works |
| root-1 only | root-2 | **fails** |
| root-2 only | root-1 | **fails** |
| root-2 only | root-2 | works |
>
> Running faster shortens the outage but cannot remove it, because no two machines change at the same instant. A host that was switched off stays broken when it returns, and rolling back creates the same mixed state in reverse. **Replacing a root is not a single switch.**

### Conceptual Why + Worked Example

#### Start with a broken signer

```python
def sign(csr_bytes, days=825):
    csr = parse_csr(csr_bytes)
    if not csr.self_signature_is_valid():
        raise Rejected("malformed request")
    return ca.sign_certificate(
        public_key = csr.public_key,
        names      = csr.requested_names,       # BUG: caller picks identity
        extensions = csr.requested_extensions,  # BUG: caller picks powers
        lifetime   = days,                      # BUG: caller picks duration
    )
```

A **certificate signing request (CSR)** is what an applicant sends to a CA. It holds a public key, the requested names and other fields, and a signature made with the matching private key.

That signature proves one thing: the sender holds the private key. It does **not** prove the sender has any right to the requested name. An attacker can make a key pair, write `payments.corp.internal` in a CSR, and sign it perfectly. With this code they receive a genuine certificate and can impersonate payments. They could also ask for the CA flag, seeking the power to issue certificates themselves.

A longer CA key would not help. The CA key is never broken here; it is simply persuaded to sign.

#### Identity proofing: why should this requester get this name?

The CA needs evidence from **outside the CSR**. For a new service, a good default is an **enrollment token**: a random one-time secret, tied to specific names, expiring in minutes, and delivered by the system that deploys the service. A **name registry** is the CA owner's record of which service may hold which names.

```mermaid
sequenceDiagram
    participant D as Deployment system
    participant R as Name registry
    participant S as New service
    participant C as CA
    D->>R: Request grant for api.corp.internal
    R-->>D: One-time token, expires in 10 minutes
    D->>S: Deliver token over the deploy channel
    S->>S: Generate key pair and CSR
    S->>C: CSR and token
    C->>R: Consume token and read allowed names
    C-->>S: Leaf certificate and intermediate
```

#### The repaired signer

```python
def enroll(csr_bytes, token, now):
    csr = parse_csr(csr_bytes)
    check(csr.self_signature_is_valid())      # 1. holds the private key
    grant = registry.consume(token, now)      # 2. atomic, single-use, unexpired
    check(set(csr.requested_names) == set(grant.names))   # 3. entitled to names
    check(key_type_allowed(csr.public_key))   # 4. CA sets the key policy
    cert = issuing_ca.sign_certificate(
        public_key         = csr.public_key,  # the one value copied from the CSR
        names              = grant.names,     # from the registry
        is_ca              = False,           # fixed by CA policy
        key_usage          = "digitalSignature",
        extended_key_usage = "serverAuth",
        not_before         = now - minutes(5),    # tolerate slow clocks
        not_after          = min(now + days(9), issuing_ca.not_after),
    )
    audit_log.record(cert, grant, now)
    return cert, [issuing_ca.certificate]
```

The rule is **the requester proposes, the CA decides**. Build the certificate from policy rather than copying the request. As a second barrier, give the issuing intermediate a path length of 0, so that correct verifiers reject any sub-CA created beneath it.

A stolen token is still dangerous until used or expired. Keep its life short, and alert on a second use, since that may mean someone else got there first.

#### Automated issuance and renewal

**Automated issuance and renewal** means software requests, installs, and replaces certificates with no human step. Short lifetimes are only practical this way.

Choose the lifetime from the outage you must survive. A common convention is to renew after two thirds of the lifetime $L$. The time left to cope with a failed CA is then $L/3$. To survive 72 hours:

$$
\frac{L}{3} \ge 72 \text{ hours} \quad\Rightarrow\quad L \ge 216 \text{ hours} = 9 \text{ days}
$$

So issue for 9 days and renew at day 6.

```python
def renewal_tick(now):
    cur = load_current()               # key, leaf, intermediate as one unit
    if now < cur.renew_at:             # 2/3 point, minus a random few hours
        return
    new_key = generate_key_pair()      # private key never leaves this host
    csr = make_csr(new_key, MY_NAMES)
    proof = sign(cur.private_key, b"renew-v1" + csr)
    leaf, chain = ca.renew(csr, cur.leaf, proof)
    check(leaf.public_key == new_key.public_key)
    check(set(leaf.names) == set(MY_NAMES))
    check(chains_to(leaf, chain, load_trust_bundle()))
    swap_atomically(new_key, leaf, chain)   # all of it or none of it
    reload_server()
```

- **Why the proof?** The signature by the current key shows that the holder of the existing certificate approves this exact new request. The CA also rechecks the registry and revocation status.
- **Why subtract the random delay (jitter)?** It stops every service renewing at once. Adding it would eat into the 72 hours.
- **On failure:** keep the old certificate, retry with growing pauses, and alert while there is still time to act.

#### Root rotation with trust-bundle overlap

**Trust-bundle overlap** means verifiers trust both the old and new roots for a period, so either chain is accepted. It is the read-old, write-new pattern from ch05.it06, and the key-publishing sequence from ch06.it06: **distribute trust before using the new key.**

Call the old root and intermediate R1 and I1, and the new ones R2 and I2.

| Phase | Verifiers trust | CA issues under | Gate before moving on |
| --- | --- | --- | --- |
| 0: Prepare (R2 pre-active) | R1 | I1 | R2 and I2 created and checked |
| 1: Distribute | R1 + R2 | I1 | **Every** verifier has loaded R2 |
| 2: Switch (R2 active, R1 verify-only) | R1 + R2 | I2 | No server still presents an I1 chain |
| 3: Remove | R2 | I2 | Monitoring stays clean, then retire I1 and R1 keys |

To pass the Phase 1 gate, **measure** rather than assume. Run a test server with an I2 certificate and have every verifier connect to it. A file updated on disk proves nothing if the process read the old bundle at startup.

**Worked timeline.** The slowest verifier reloads its bundle every 35 days, leaves last 9 days, and R1 expires on day 200.

1. Day 0: start distributing R1 + R2. *Nothing presents I2 yet, so nothing can break because of it.*
2. Day 35 at the earliest: switch to I2. *All verifiers now accept both chains.* You can still switch back safely.
3. Day 44 at the earliest: remove R1. *The last I1 leaf, issued just before the switch, has expired (35 + 9).*

The minimum is 44 days. With a 30-day safety margin, start no later than day $200 - 30 - 44 = 126$.

### Faded Example

> [!question] Complete the design  
> A new service, `archive.corp.internal`, joins. The CA may be down for 4 days. The slowest verifiers are kiosks that reload their bundle every 60 days. R1 expires on day 200, you want a 30-day margin, and renewal happens at two thirds of lifetime.
>
> 1. First enrollment evidence: a token that is tied to ____, usable ____ times, and expires ____.
> 2. From the CSR, the CA copies only ____. The names come from ____.
> 3. Minimum leaf lifetime: ____. Renew at day ____.
> 4. Earliest switch to I2: day ____ after starting.
> 5. Earliest removal of R1: day ____ after starting.
> 6. Latest safe start: day ____.

> [!check]- Answer & Why
>
> 1. Tied to **`archive.corp.internal`**, usable **once**, expiring in **minutes**. Each limit narrows what a stolen token can do.
> 2. Only **the public key**. Names come from **the registry grant**, because the CSR is the applicant's own claim.
> 3. $L/3 \ge 4$ days, so $L \ge$ **12 days**, renewing at **day 8**.
> 4. **Day 60**, when the slowest kiosk has loaded R2. The average kiosk is irrelevant here.
> 5. **Day 72**, which is the switch plus one full 12-day leaf lifetime.
> 6. $200 - 30 - 72 =$ **day 98**.

### Boundary Conditions & Failure Modes

| Situation | What breaks | What to do |
| --- | --- | --- |
| Verifiers that can never be updated | Phase 1 never completes | **Cross-sign**: have R1 also certify R2's public key, so old verifiers can chain through R1. This works only while R1 stays valid and safe. |
| R1's key is stolen | Overlap keeps trusting the attacker | Treat it as an incident. Distribute R2 urgently and remove R1, possibly accepting an outage. A root is withdrawn by removing it from bundles. |
| I1's key is stolen | Attacker mints fresh leaves | Revoke I1 and issue a new intermediate under R1. Short leaf lifetimes do **not** contain a stolen CA key. Verifiers must actually enforce the revocation. |
| A service's key is stolen | Thief may renew repeatedly | Revoke it, block renewal in the registry, and re-enroll with a new key. |
| Certificates issued by hand with long lifetimes | They outlive your Phase 2 wait | Search the issuance log for every unexpired certificate under I1. |
| New certificate saved but server not reloaded | Old one expires in memory | Monitor the certificate the server **presents**, not the file. |
| CA outage longer than $L/3$ | Certificates start expiring | Alert early and rehearse CA recovery. |

Give R2 a distinct subject name, such as one containing its creation year. That helps people and chain-building software tell the roots apart.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Audit this renewal endpoint
>
> 
>
```python
def renew(csr_bytes, old_cert):
    csr = parse_csr(csr_bytes)
    check(csr.self_signature_is_valid())
    check(signed_by_our_ca(old_cert))      # checks signatures only
    return issue(public_key=csr.public_key,
                 names=csr.requested_names,
                 is_ca=False, lifetime=days(9))
```
>
> Find the flaws, give the attack, and state the repair.

> [!check]- Answer & Why
>
> - **No proof of the old private key.** Certificates are public, so anyone can copy one and send it. Require a signature by the old key over a renewal label and the exact new CSR bytes, verified with `old_cert`'s public key.
> - **Names come from the CSR.** Any old certificate becomes a ticket to any name. Require the names to match the old certificate *and* the current registry.
> - **No validity or revocation check.** Expired or revoked certificates can be renewed. Check both and fail closed.
> - **No audit record.** Misissuance would be hard to find. Log each decision.
>
> `is_ca=False` is correct. The attack is to copy the certificate of any service, make your own key, ask for `payments.corp.internal`, and receive it.

> [!question] Problem 2: Transfer to field devices  
> Devices verify software update files signed by 30-day certificates under I1. Their trust bundle changes only through such an update. They connect irregularly, and nearly all do so within 120 days. R1 expires on day 200. Sequence the rotation and handle devices that return late.

> [!check]- Answer & Why
>
> 1. **Day 0:** publish an update that adds R2 to the bundle, signed under **I1**. Devices trust only R1, so the new root must arrive through a channel they can already verify.
> 2. **Day 120 or later, say day 130:** sign ordinary updates under I2.
> 3. **Keep the bundle update available, signed under I1**, renewing its signing certificate as needed. A late device installs it first, then accepts I2-signed updates.
> 4. **Day 160 or later:** normal I1-signed releases have expired, so newer bundles can drop R1.
> 5. **Before day 200:** find devices that have not reported R2. After R1 and I1 expire, the old path no longer works for them, so plan a physical or otherwise separately authenticated update.
>
> The trap is destroying I1 at day 160 while stragglers still need it. "Nearly all within 120 days" also means you cannot promise zero failures: count and handle the rest explicitly.

### Retention Anchors

**Decision triggers**

- A CSR arrives: ask what evidence **outside it** grants these names.
- You choose a lifetime: work back from the longest CA outage you must survive.
- A root nears expiry: find the slowest verifier and start well before the deadline.

**Invariants**

- The requester proposes, the CA decides.
- Every verifier trusts a root **before** any server depends on it.
- The old root leaves only **after** nothing valid depends on it.

**Error traps**

- A valid CSR signature proves key possession, not ownership of a name.
- "Bundle pushed" is not "bundle loaded".
- Planned rotation and compromise response are different procedures.
- Short leaf lifetimes protect against stolen leaf keys, not stolen CA keys.
