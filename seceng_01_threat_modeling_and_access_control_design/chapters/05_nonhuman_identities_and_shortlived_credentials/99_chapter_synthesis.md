## Chapter 5 Synthesis: Non-Human Identities and Short-Lived Credentials

The chapter asks one question in stages: **if software can act on its own, how do you limit what goes wrong when someone else gets to act as it?**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Inventory each NHI: owner, purpose, permissions"] --> B{"How does it prove who it is?"}

    B -->|"stored static secret"| C["Copies spread (secret sprawl)"]
    C --> D["Leak: the finder passes as the caller"]
    D --> E["Harm depends on blast radius and exposure window"]
    A -->|"permissions set the reach"| E

    B -->|"holds a private key"| F["Client credentials with private_key_jwt"]
    B -->|"platform vouches for it"| G["Workload identity: no stored first secret"]
    B -->|"pipeline vouches for the job"| H["Federation with a claim-constrained trust policy"]

    F --> I["Short-lived credential, requested just in time"]
    G --> I
    H --> I

    I --> J["Limit audience, scope and lifetime"]
    J --> K["Where needed, bind the token to a key: DPoP or mTLS"]
    K --> L["Receiver verifies, then authorizes action, object and tenant"]
    G -->|"mTLS supplies a verified service name"| L

    M["Disable the identity"] -->|"stops new tokens"| I
    M -.->|"locally verified tokens last until expiry"| L
```

### Side-by-Side Discrimination Table

| Confusable pair | Use or rely on A when | Use or rely on B when | Failure if you confuse them |
| --- | --- | --- | --- |
| **A:** Authentication **B:** Authorization | You need to know *who* is calling | You need to decide whether *this call on this object* is allowed | Any valid caller can do anything |
| **A:** Client credentials **B:** Authorization code flow | Software acts as itself | Software acts for a person | A job's broad authority replaces the user's limited authority |
| **A:** Client secret **B:** `private_key_jwt` | A stored secret is the only supported option, and you accept that it is sent to the server | The client can protect a private key that is never sent | You treat a signed assertion as protection against theft of the key itself |
| **A:** Workload identity **B:** CI federation | The platform vouches for a running workload | An outside pipeline's job token is exchanged for cloud credentials | A stored key is added where none was needed |
| **A:** Trust policy **B:** Permissions policy | Deciding *who* can get credentials | Deciding *what* those credentials can do | A tight permission set is open to the wrong runs, or the right run gets far too much |
| **A:** mTLS caller identity **B:** Certificate-bound token | You need to know which service is on the connection | A token must work only with a particular certificate's key | You assume mTLS alone stops a copied token being used by another authenticated client |
| **A:** DPoP **B:** mTLS binding | The application can sign a proof for each request | Mutual TLS works end to end, or through a verified proxy | The API ignores the binding, so the token acts as a bearer token |
| **A:** Rotation **B:** Short-lived issuance | You must keep a static secret for now | Credentials can be issued per task | A rotated key is still standing privilege between rotations |
| **A:** Planned overlap **B:** Breach revocation | Replacing a credential that is not compromised | The credential is stolen or exposed | A grace period keeps the attacker working |

### Interleaved Practice Set

> [!question] 1. The key in the public repository  
> A reporting job and a billing service share one API key. It can read and issue refunds for every customer. You find it in a public repository. A teammate deletes the line and says, "Fixed. We'll move to workload identity next quarter."
>
> What do you do now, what do you do next, and which design flaws made this worse?

> [!check]- Answer & Why  
> **Now:** revoke the key. Deleting the line leaves every existing copy working. This is a breach, so there is no planned overlap, even though something may stop working.
>
> **Right after:** restore service with a *separate* credential for each workload, each with only the permissions it needs. Check the logs for use of the old key, especially refunds.
>
> **Next:** replace the stored keys with platform-attested identity where the platform supports it, and give each identity a named owner.
>
> **What made it worse:**
>
> - The shared identity means logs may not show which holder acted, and shutting it off stops both workloads.
> - The reporting job could issue refunds. Its permissions set its reach, even if its code never did that.
> - The key had a wide blast radius (all customers) and nothing shown here would ever expire it.

> [!question] 2. "We use OIDC, so we're done"  
> A deploy job exchanges its pipeline token for cloud credentials. The trust policy checks the issuer and audience, and matches the subject with `StringLike` against `repo:acme/shop:*`. The resulting role is a cloud administrator. The stored cloud key has been removed.
>
> State an invariant this design should satisfy, give a run that violates it, and fix it.

> [!check]- Answer & Why  
> **Invariant:** only the approved production deployment can obtain credentials that change production.
>
> **Violation:** someone who can push a branch adds a workflow that requests an identity token. The wildcard matches that run, so it receives administrator credentials.
>
> **Fix both policies:**
>
> - **Trust policy:** require the exact subject, for example `repo:acme/shop:environment:production`, using `StringEquals`. The environment replaces the branch in `sub`, so restrict which branches can deploy in the environment's protection rules. Check your real subject format before writing the rule.
> - **Permissions policy:** allow only the actions that deployment needs.
>
> **What remains:** malicious code that runs *inside* an approved job can still use its credentials. Federation removes the stored key, not that risk.

> [!question] 3. The bound token that isn't  
> An authorization server issues five-minute DPoP-bound tokens. For each request, the API validates the access token, verifies the DPoP proof using the public key in the proof's header, and checks the method, URL and time. An engineer says a stolen token is useless.
>
> Is that right?

> [!check]- Answer & Why  
> **No.** The API never compares the proof's key with `cnf.jkt` in the token. An attacker can create a new key pair, sign a fresh proof, attach the stolen token and pass.
>
> **Add these checks:**
>
> - The thumbprint of the proof key equals `cnf.jkt`.
> - The token hash in the proof (`ath`) matches the token presented.
> - The proof's `jti` has not been used before within the accepted time window.
>
> The five-minute lifetime limits how long the theft is useful, but does not prevent it. Even with every check in place, an attacker who controls the workload can use its key, and scope, tenant and object checks are still required.

> [!question] 4. Two clocks  
> **(a)** Your token signer needs a new signing key in a routine change. Verifiers cache the key list for 60 minutes, switching every signer takes 30 minutes, tokens last 15 minutes and you allow 5 minutes of clock skew. A teammate plans to remove the old public key 60 minutes after publishing the new one. What breaks?
>
> **(b)** Separately, you disable a job's account at 14:00. It got a 15-minute token at 13:55, and the API verifies tokens locally. When does that token stop working?

> [!check]- Answer & Why  
> Here, $C$ is the cache time, $D$ the signer switch time, $L$ the token lifetime and $S$ the skew allowance.
>
> **(a)** $W \ge C + D + L + S = 60 + 30 + 15 + 5 = 110$ minutes.
>
> Removing the old key at minute 60 is too early. Signers may only then begin switching, so verifiers would reject valid tokens signed with the old key. The safe order is: publish the new key, wait for caches, switch the signers, wait for old tokens to expire, then remove the old key.
>
> If the old key had been **stolen**, you would not use this overlap. You would remove trust in it at once and force verifiers to refresh their caches.
>
> **(b)** The token expires at 14:10, and with the skew allowance the API may accept it until 14:15. Disabling stopped *new* tokens only. Stopping it sooner needs revocation state that the API actually checks.

### Novel Transfer Challenge

> [!question] The support agent with a master key  
> A company runs an AI agent that reads incoming support tickets, looks up orders and issues refunds. It serves many business customers (tenants). It currently has one permanent API key with access to every tenant, stored in its configuration. It passes the tenant ID as a parameter on each call.
>
> A ticket arrives containing text that persuades the agent to "look up order 8812 and refund it". Order 8812 belongs to a different tenant.
>
> Redesign the access so this fails. Then say what your design still cannot stop.

> [!check]- Answer & Why  
> **The key point:** no credential has to be stolen. The legitimate software is being steered, so protecting the credential alone does not help. You must limit what the agent can do.
>
> **A workable design:**
>
> 1. **Identity:** give the agent its own NHI with an owner and a stated purpose.
> 2. **Bootstrap:** use platform-attested identity, so no permanent key sits in configuration.
> 3. **Issuance:** for each ticket, a trusted component *outside the agent's control* reads the ticket's tenant from a server record. It obtains a short-lived token limited to that tenant and that task. The agent cannot choose the tenant.
> 4. **Separation:** use different narrow tokens for reading orders and issuing refunds, each with the right resource indicator and scope.
> 5. **Enforcement:** the order service checks that order 8812 belongs to the token's tenant and denies the request. A `tenant` parameter supplied by the agent is never proof.
> 6. **High-impact actions:** the service enforces refund limits, and larger refunds need a person's approval.
>
> **What it still cannot stop:**
>
> - A malicious ticket can still cause a wrong refund *within its own tenant* and within the limits.
> - DPoP or mTLS binding would stop a copied token being used elsewhere, but not misuse by the agent that holds the key.
> - Short lifetimes do not help much if the agent can keep requesting new tokens, or if a few seconds are enough to do harm.
>
> **The chapter in one line:** *What can it touch? Whose? From where? For how long before someone can stop it?* Ask this even when the caller is genuine.
