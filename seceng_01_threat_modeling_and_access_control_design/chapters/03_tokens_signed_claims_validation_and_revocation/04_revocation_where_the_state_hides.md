## Revocation: Where the State Hides

### Advance Organizer

**Authentication** binds a request to a principal (ch02.it01). A **bearer token** does that by possession: whoever holds it is treated as that principal (ch03.it01). You can now validate a signed token.

This unit asks the next question: **after a logout or a firing, how does a valid token stop working?** Making a token stop being accepted before its expiry is called **revocation**.

```text
Bearer token → Claims → Validation → REVOCATION (you are here) → How long old tokens live
```

> [!question] Entry Prediction  
> Dana logs in and receives a signed JWT that expires at 10:00. An attacker copies it. At 09:00 Dana clicks **Log out**, and her browser deletes its copy. At 09:01 the attacker sends the token to an API that checks signature, algorithm, issuer, audience and expiry. What status code comes back?

> [!check]- Answer & Why  
> **200 OK.** The signature, algorithm, issuer and audience are unchanged, and it is not yet 10:00. The logout changed something in Dana's browser. The API reads nothing from her browser when it judges the attacker's request.

### Intuition to Formalism (Concreteness Fading)

#### Two refreshers

- **Token validation (ch03.it03):** check the signature with a pinned algorithm and the issuer's key, then check issuer, audience and expiry, allowing a small clock leeway.
- **State-machine notation (ch00.it07):** boxes are states, arrows are events, and a guard in `[brackets]` must be true for the arrow to be taken.

One default for this unit: the **issuer** (the login service that creates tokens) is one your team runs, so you can choose what goes into them. With a third-party identity provider (IdP), confirm that it supports a feature before your design depends on it.

#### Concrete: the trace

```http
POST /logout HTTP/1.1
Host: login.example.com
Authorization: Bearer eyJ...T1

HTTP/1.1 204 No Content
```

```http
GET /invoices/77 HTTP/1.1
Host: invoices.example.com
Authorization: Bearer eyJ...T1      ← attacker's copy, after logout

HTTP/1.1 200 OK
{"id": 77, "tenant": "acme", "total": 4200}
```

For the second response to be `401 Unauthorized` (your token is not accepted), the invoices service must **read something that the logout changed**. There are three standard choices for that something.

#### Design 1: Opaque token with introspection

An **opaque token** is a random string with no readable claims, such as `op_9fKq2vXz`. The issuer keeps a record of what it stands for. A service learns about it by asking the issuer, which is called **introspection**.

```http
POST /introspect HTTP/1.1
Host: login.example.com
Authorization: Basic <the invoices service's own credential>
Content-Type: application/x-www-form-urlencoded

token=op_9fKq2vXz
```

```http
HTTP/1.1 200 OK
{"active": true, "sub": "user:dana", "aud": "invoices-api", "exp": 1798192800}
```

After logout, the issuer marks the record inactive and answers the same question with `{"active": false}`. The invoices service then returns 401.

Note that the introspection call itself still returns 200. The service must read `active`, not just the status code. In this design, every API request triggers its own lookup, and if the lookup fails the service fails closed.

#### Design 2: Denylist by token ID

Here the token stays a JWT and carries a unique ID in the `jti` ("JWT ID") claim.

```json
{"iss": "https://login.example.com", "sub": "user:dana",
 "aud": "invoices-api", "exp": 1798192800, "jti": "a1"}
```

A **denylist** is a server-side set of revoked IDs. Logout adds `a1`. Each service validates the JWT, then rejects it if `a1` is in the set. Other tokens of Dana's, with other IDs, keep working.

#### Design 3: Per-user token version

The database holds one integer per user. The issuer copies it into each token as a custom claim, here `ver`.

```json
{"iss": "https://login.example.com", "sub": "user:dana",
 "aud": "invoices-api", "exp": 1798192800, "ver": 4}
```

A service compares the token's `ver` with the stored number. To revoke **all** of Dana's earlier tokens, change the stored 4 to 5. This is the **per-user token version**.

#### Both JWT checks as code

```python
def accept(token):
    claims = validate_jwt(token)        # ch03.it03
    if claims is None:
        return None                     # reject

    # Denylist: a token with no ID cannot be revoked, so reject it too
    if "jti" not in claims or claims["jti"] in denylist:
        return None

    # Version: subjects are unique only within an issuer
    current = versions.get((claims["iss"], claims["sub"]))
    if current is None or claims.get("ver") != current:
        return None

    return claims
```

`denylist` and `versions` stand for **shared server-side stores**. A set held in one process's memory would protect only that process. If a store cannot be read, reject.

#### Representational: where the state lives

```mermaid
flowchart LR
    C["Caller holding a token"] --> API["API service"]
    LOG["Logout or firing"]
    API -->|"signature only"| NONE["Reads no revocation state"]
    API -->|"is this token active?"| REC[("Issuer's token records")]
    API -->|"is this jti listed?"| DEN[("Denylist")]
    API -->|"what is the current ver?"| VER[("Version table")]
    LOG -->|"mark inactive"| REC
    LOG -->|"add jti"| DEN
    LOG -->|"add 1"| VER
```

No arrow runs from "Logout or firing" to the signature-only path. That missing arrow is the whole problem.

| Design | State you must keep | Log out one token | Log out all of Dana's tokens |
| --- | --- | --- | --- |
| Opaque + introspection | A record per token | Mark its record inactive | Mark every record naming her |
| JWT + denylist | Set of revoked `jti`s | Add its `jti` | Add every `jti`, so you need a log of what was issued |
| JWT + version | One number per user | Cannot single one out | Add 1 |
| JWT, signature only | None | Not possible before expiry | Not possible before expiry |

#### Abstract: the invariant rule

For a service $s$ and a token $t$:

$$
\text{accept}_s(t) = \text{valid}_s(t) \land \text{live}_s(t)
$$

Here $\text{valid}$ means the ch03.it03 checks pass. $\text{live}$ means the server-side state that $s$ reads still permits $t$. With signature-only checking, $\text{live}_s(t)$ is always true.

**Rule:** an event can revoke a token at service $s$ only if it changes something that $s$ reads when it decides.

### First-Principles Mechanism & Misconceptions

#### Why a signature cannot notice a logout

Signature validation takes the token, the issuer's key, the service's expected values and the clock. Logout changes none of the first three. The clock does change, but only toward `exp`, at the same pace whether or not anyone logged out.

This is the meaning of a **stateless** JWT: the service can validate it without looking anything up. That same property means it cannot learn that something happened after the token was signed.

#### Misconception: "Stateless JWTs need no server-side revocation state"

> [!question] Predict  
> A teammate proposes: "Put `"revoked": false` in the JWT. On logout, issue a new copy with `"revoked": true`. No server table needed." The attacker still holds the original. What happens?

> [!check]- Answer & Why  
> **The attacker is still accepted.** The server cannot edit a string that someone else holds. Issuing a second token does not destroy the first, and the first still says `false` under a genuine signature. Editing it would break the signature, but the attacker has no reason to edit it.

**Refute:** information created after signing cannot be inside the signed token. It has to be somewhere the service looks.

**Repair:** say "JWTs can be *validated* without state. *Revoking* them needs state." If a design names no such state, write "cannot be revoked before expiry" in its residual risk.

A short `exp` makes a token die sooner, but it is not revocation: nothing you do at 09:00 changes that token's fate.

#### Worked Example: firing Dana

Some callers are not people. These are **non-human identities (NHI)**:

- A **service account** is an identity for a program.
- A **CI job** is an automated task that builds or deploys software.
- An **agent** is a program, such as an AI assistant, that acts for a user.

Three tokens exist:

```text
T1  Dana's browser   sub=user:dana       jti=a1  ver=4
                     aud=[invoices-api, reports-api, export-api]
T2  Report agent     sub=user:dana       jti=b7  ver=4
                     act={sub: svc:report-agent}   aud=reports-api
T3  Deploy job       sub=svc:ci-deploy   jti=c9  ver=1
                     aud=export-api    (Dana has a copy on her laptop)
```

`sub` says whom the token is about. `act`, a standard claim, says who is acting for that subject. T2 is a short **delegation chain**: Dana → report agent.

The services check different things:

| Service | Checks after validation |
| --- | --- |
| invoices-api | denylist and version |
| reports-api | version |
| export-api | nothing more |

At 09:00 an administrator adds `a1` to the denylist and changes Dana's version to 5. All tokens are still before `exp`.

**Step 1: check the audience.** A service rejects a token not meant for it, whatever the revocation state. So T2 matters only at reports-api, and T3 only at export-api.

**Step 2: ask what each service reads.** For T1, invoices-api finds `a1` listed. reports-api ignores the denylist but sees `4 ≠ 5`. export-api reads neither.

**Step 3: ask whose state changed.** T2 names Dana as subject, so her version change reaches it. T3 names the CI account, so nothing done to Dana reaches it.

| Token | invoices-api | reports-api | export-api |
| --- | --- | --- | --- |
| T1 | rejected | rejected | **accepted** |
| T2 | rejected (audience) | rejected (version) | rejected (audience) |
| T3 | rejected (audience) | rejected (audience) | **accepted** |

**Step 4: repair both gaps.** export-api must check revocation state on every path that accepts a token. T3 needs its own action: add `c9` to the denylist, or change the CI account's version. **Neither does anything until export-api reads it.**

#### Faded Example

> [!question] Raj loses his phone  
> search-api checks only the denylist. files-api checks only the version. notify-api checks neither. Raj's phone and laptop each hold a JWT (different `jti`, both `ver=2`) accepted by all three. An administrator changes Raj's version to 3.
>
> 1. Which services still accept the phone's token?
> 2. What happens to the laptop?
> 3. What is the smallest further action that stops the phone at search-api?
> 4. What remains open?

> [!check]- Answer & Why
>
> 1. **search-api and notify-api.** Neither reads the version.
> 2. **files-api rejects it** until Raj logs in again, because the version covers all his earlier tokens. The other two still accept it.
> 3. **Add the phone token's `jti` to the denylist.** This requires knowing that ID, for example from the issuer's log.
> 4. **notify-api.** It reads no revocation state, so it needs a code change.

#### A second hiding place: permission data

Authentication does not imply authorization. A token that passes every check still needs an authorization decision. Compare two queries in a multi-tenant database:

```sql
-- invoices-api: asks what is true now
SELECT i.id, i.total
FROM invoices AS i
JOIN memberships AS m ON m.tenant_id = i.tenant_id
WHERE i.id = $1          -- requested invoice
  AND m.user_id = $2     -- from the verified sub
  AND m.active = TRUE;
```

```sql
-- export-api: trusts what was true at signing
SELECT id, total FROM invoices
WHERE tenant_id = $1;    -- from the token's tenant claim
```

If firing sets Dana's membership to inactive, the first query returns no rows, even for a signature-only token. The second still returns Acme's invoices.

The first query does not revoke the token. It removes what Dana's identity is allowed to do. That covers a firing, but not a logout or a stolen token, since Raj is still an active member after losing his phone.

#### Long-lived API keys, including "internal" ones

```http
POST /exports HTTP/1.1
Host: export.internal.example.com
X-Api-Key: key_live_8Qz...
```

Suppose Dana created this key two years ago, it has no expiry, and three CI jobs share it. Firing Dana changes nothing, because the key does not name her.

A key that the server looks up *can* be revoked, much like an opaque token. But nothing ends it unless someone acts, and deleting a shared key breaks all three jobs. "Internal" adds no protection to the key itself: possession is still authority.

A better design:

- Give each workload its own identity.
- Issue its token **just in time** (when the job starts), with one audience, only the permissions the job needs, and a short `exp`.
- Make it revocable through one of the three methods.
- Record which non-human credentials each person can read, and revoke those when they leave.

This limits the **blast radius**: how much a single stolen credential can do.

#### Threat modeling: violate the invariant

A checklist can read: ✅ JWTs signed ✅ expiry set ✅ logout endpoint ✅ account disabled on offboarding. The firing example can satisfy every line and still leak.

- **Invariant:** once Dana's firing is recorded, no credential issued to her or acting for her gets tenant data from any service.
- **Violation condition:** any service returns tenant data for T1 or T2 after 09:00.
- **Counterexample trace:** 09:00 version changed → 09:01 `GET /export` with T1 → 200 with Acme rows.

T3 exposes a coverage gap in that wording: it was never issued *to* Dana. Add a second invariant: **no credential a departed person could read remains usable.**

Disabling an account at the IdP stops new logins. It affects an already issued JWT only where a service reads state that reflects the change.

#### One token at one service

```mermaid
stateDiagram-v2
    [*] --> Accepted : issued for this service
    Accepted --> Accepted : logout [service reads no revocation state]
    Accepted --> Rejected : logout [service reads the changed state]
    Accepted --> Rejected : clock passes exp plus leeway
    Rejected --> Rejected : replay
```

The self-loop on `Accepted` is your counterexample. Draw this **per service**, because one token can be in different states at different services.

#### Boundary conditions

- **Removing a signing key** from the issuer's key set (JWKS) is also server-side revocation. It rejects every token signed with that key, for all users, at services using the updated set.
- **Forgetting the check** behaves differently by design. A service given an opaque token cannot learn who the caller is without asking. A service given a JWT can skip the revocation check and still appear to work, so write a negative test: *revoked token → 401*.
- **Revocation needs a trigger.** If nobody notices a theft, nobody adds the ID or changes the version.

### Contrasting Cases

| Situation | What changes | Effect | Verdict |
| --- | --- | --- | --- |
| Log out one laptop | Add its `jti` to the denylist | That token is rejected where the list is read | Revocation, one token |
| "Sign out everywhere" | Add 1 to the user's version | Earlier tokens are rejected where versions are read | Revocation, one subject |
| Stop one CI runner using an opaque token | Mark its record inactive | Rejected at the next lookup | Revocation, one record |
| **Non-example:** logout clears the cookie | The browser's copy | Stolen copies still work | Not revocation |
| **Non-example:** `exp` shortened for new tokens | Future tokens | Existing tokens are unchanged | Not revocation |

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, name the three revocation methods. For each, state what the server stores and what changes on revocation.

> [!check]- Answer & Why
>
> - **Opaque + introspection:** a record per token; it is marked inactive.
> - **Denylist:** revoked token IDs; an ID is added.
> - **Per-user version:** one current number per user; it is increased.
>
> Each works because the service reads that state while deciding.

> [!question] 2. Discrimination  
> Which of these stop a copied JWT from being *accepted* immediately at a service that reads the relevant state?  
> (a) `Set-Cookie` with `Max-Age=0` (b) adding its `jti` to the denylist (c) deactivating the user's membership (d) removing its signing key from the key set

> [!check]- Answer & Why  
> **(b) and (d).** (d) is far broader, since it rejects everyone's tokens signed with that key. (a) affects only the browser that receives it. (c) can block the action through authorization, but the token still authenticates.

> [!question] 3. Novel transfer  
> In a warehouse platform, each retailer is a tenant. Worker Mia's laptop is stolen.
>
> - Her browser holds a JWT (`jti=m1`, `ver=2`) for labels-api and shipping-api.
> - Her scanning agent holds an opaque token for stock-api, which introspects.
> - A nightly job holds a JWT for shipping-api with `sub=svc:nightly-sync`.
> - labels-api checks the denylist. shipping-api checks the version.
>
> The responder adds only `m1` to the denylist. Predict what is still accepted, then finish the response.

> [!check]- Answer & Why
>
> - **labels-api** rejects Mia's JWT.
> - **shipping-api** still accepts it, because it never reads the denylist.
> - **stock-api** still accepts the agent's token, because its record is still active.
> - **The nightly job** is still accepted. It is a separate identity.
>
> To finish, change Mia's version to 3 and mark the agent's record inactive. Revoke the job's token only if the laptop could have exposed it. If so, shipping-api needs the nightly account's version changed. Also make both JWT services check both stores, so one forgotten step does not leave a gap.

> [!question] 4. Spiral link  
> A request passes signature, denylist and version checks. What has the service learned about who sent it, and what must it still do?

> [!check]- Answer & Why  
> It has learned that the sender **holds a token that names this principal and has not been revoked by these checks**. It has not learned that the sender is the person: possession is authority (ch03.it01). Authentication binds the request to the principal (ch02.it01), and the service must still make an authorization decision about this action on this tenant's resource.

### Retention Anchors

**Primitives**

- **Opaque token + introspection:** meaning is stored at the issuer; services ask.
- **Denylist by token ID:** reject listed `jti`s.
- **Per-user token version:** a mismatched number rejects all older tokens.

**Causal edges**

- Event changes state → service reads state → token rejected.
- Break either link and the token is accepted until another check fails.
- A new token version affects only the subject whose number changed.

**Refuted misconceptions**

- ~~Stateless JWTs need no revocation state.~~ Validation may be stateless; revocation is not.
- ~~Logout kills the token.~~ Deleting one copy does nothing to other copies.
- ~~Authenticated means authorized.~~ Check current permission for the action.
- ~~Internal API keys can safely live forever.~~ Possession still works for whoever has them.
- ~~A ticked checklist is a threat model.~~ Try to build the trace that breaks the invariant.

**The question to ask at every service:** *What did the logout or firing change that this service actually reads?*
