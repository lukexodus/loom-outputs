## Reading Who Acts for Whom in Claims

### Advance Organizer

**Where you are:** Chapter 6, Delegation Chains and the Confused Deputy.

**Prerequisite refresher:** Token *passthrough* forwards the token a service received, while *token exchange* (RFC 8693, a published internet standard) trades it at the authorization server for a new token aimed at the next service.

**Problem solved:** After a few exchanges, one token can name a user and several services. You need to know which names count when deciding whether to allow a request. Reading them wrongly lets a service use rights it was never given.

> [!question] Entry Prediction  
> An invoice service has one caller rule: **only `svc-billing` may request a refund.** A different service, `svc-reporting`, sends `POST /invoices/inv_204/refund` with a genuine, unexpired token. Its payload includes:
>
> 
>
```json
{
  "sub": "user-7f3a",
  "scope": "invoices:refund",
  "act": { "sub": "svc-reporting",
           "act": { "sub": "svc-billing" } }
}
```
>
> Here `act` means "actor", a service using the token for the user. Allow or deny? Name the one field that decides it.

> [!check]- Answer & Why  
> **Deny.** The deciding field is the outer `act.sub`, which is `svc-reporting`. That is the service acting *now*. The inner `svc-billing` only records that billing acted at an earlier step. Its name being in the token does not mean billing is making this request.

### Concrete-to-Abstract Model

#### Grounded case: three ways to say "this is for Priya"

`svc-billing` needs to read an invoice for a user, Priya (`user-7f3a`).

**Shortcut 1: shared key plus a header**

```http
GET /invoices/inv_204 HTTP/1.1
X-Api-Key: <long-lived key shared by internal services>
X-User-Id: user-7f3a
```

The user is only the caller's claim. Anyone who steals the key can type any user ID, and the key keeps working until someone replaces it. Being an "internal" service does not make this safe.

**Option 2: a token that shows only Priya**

```json
{ "iss": "https://auth.example", "sub": "user-7f3a",
  "aud": "https://invoices.internal", "scope": "invoices:read",
  "tenant_id": "acme", "iat": 1798156800, "exp": 1798157100 }
```

This is **impersonation**: a service holds a token that presents it *as* the subject. From the token alone, the invoice service cannot tell whether Priya's own session or `svc-billing` is behind the request.

**Option 3: a token that shows Priya and the service**

```json
{ "iss": "https://auth.example", "sub": "user-7f3a",
  "aud": "https://invoices.internal", "scope": "invoices:read",
  "tenant_id": "acme", "iat": 1798156800, "exp": 1798157100,
  "act": { "sub": "svc-billing" } }
```

This is **delegation**: the service acts for the subject while keeping its own identity visible. The **actor (`act`) claim** is a JSON object in the payload that identifies that service.

| Question the invoice service asks | Impersonation | Delegation with `act` |
| --- | --- | --- |
| Whom is this request for? | `sub` | `sub` |
| Which service is acting? | Not stated | `act.sub` |
| Can a per-service rule use the token? | No | Yes |
| If that service is compromised | Its requests look like the user's | Its requests carry its name |

Impersonation is a legitimate, standardized choice, but it discards information. That matters for confused deputies: you cannot restrict a deputy that the token does not show.

#### How a chain forms

A *hop* is one service calling the next. At each exchange below, the authorization server signs a new token. If it uses delegation, the newest actor goes on the **outside**, and the earlier `act` moves one level **inward**.

```mermaid
sequenceDiagram
    participant W as Web BFF
    participant G as svc-gateway
    participant B as svc-billing
    participant AS as Authorization server
    participant I as Invoice service
    W->>G: T0 with sub=Priya, no act
    G->>AS: Exchange T0, actor is svc-gateway
    AS-->>G: T1 with act = gateway
    G->>B: Call with T1
    B->>AS: Exchange T1, actor is svc-billing
    AS-->>B: T2 with act = billing, containing act = gateway
    B->>I: Call with T2
```

Here is billing's exchange request (line breaks added, URL encoding omitted):

```http
POST /oauth/token HTTP/1.1
Host: auth.example
Content-Type: application/x-www-form-urlencoded

grant_type=urn:ietf:params:oauth:grant-type:token-exchange
&subject_token=<T1>
&subject_token_type=urn:ietf:params:oauth:token-type:access_token
&actor_token=<JWT identifying svc-billing>
&actor_token_type=urn:ietf:params:oauth:token-type:jwt
&audience=https://invoices.internal
&scope=invoices:read
&client_assertion_type=urn:ietf:params:oauth:client-assertion-type:jwt-bearer
&client_assertion=<billing's signed client assertion>
```

Two cautions:

- Sending an `actor_token` does not guarantee you get `act` back. The authorization server's policy and product support decide that, so inspect the issued token.
- `act` is not a map of every machine the request touched. The web BFF (backend-for-frontend) is absent here.

#### The reading rule

First validate the token. A JWT payload is only base64url-encoded, so anyone can read it or write one. Check the signature with a pinned algorithm and the issuer's keys, then `iss`, `aud`, expiry, and token purpose. An **ID token** may carry the same `sub`, but it tells the client who logged in. It is not an access token, and the invoice service must reject it.

Then read T2:

| Path in payload | Role | May the access decision use it? |
| --- | --- | --- |
| `sub` | **Subject**: whom the request is for | Yes |
| `act.sub` | **Current actor**: who is acting now | Yes |
| `act.act.sub` and deeper | **Prior actors**: deeper means older | **No**, information only |

RFC 8693 §4.1 requires this: access control considers the top-level claims and the current actor only. Claims inside `act` serve to identify actors. Do not treat anything in there, such as a `scope` or `exp`, as granting or limiting the request.

**Invariant:** Changing only the prior actors must never change an allow or deny result.

### Worked → Faded Practice + Misconception Repair

#### Worked example: decide on T2

Request: `GET /invoices/inv_204`, carrying T2, over mutual TLS from `svc-billing`.

```python
ALLOWED_ACTORS = {"svc-billing"}   # callers allowed on this route

def read_invoice(claims, tls_peer, invoice_id):   # claims already validated
    actor = claims.get("act", {}).get("sub")      # outermost only
    if actor not in ALLOWED_ACTORS:
        return deny(403)
    if tls_peer != actor:
        return deny(403)
    if "invoices:read" not in claims["scope"].split():
        return deny(403)
    row = db.one(
        "SELECT * FROM invoices "
        "WHERE id = ? AND tenant_id = ? AND owner_sub = ?",
        invoice_id, claims["tenant_id"], claims["sub"])
    return row if row else deny(404)
```

| Step | Value for T2 | Why this step exists |
| --- | --- | --- |
| Read actor | `svc-billing` | Identifies who is acting now. A missing `act` gives no actor, so this internal route fails closed. |
| Check caller rule | Passes | A valid identity is not yet permission. This is the permission check for the service. |
| Match the connection | Peer is `svc-billing` | `act` does not prove who sent these bytes. A stolen bearer token carries the same `act`. |
| Check scope | `invoices:read` present | Limits which action the token covers. |
| Query by tenant and owner | `acme`, `user-7f3a` | The token may be fine while the requested invoice belongs to someone else. |

The connection match is this design's own rule, not an RFC 8693 requirement. It assumes `svc-billing` connects directly and that the TLS identity and `act.sub` use the same naming. If actors come from several issuers, compare `iss` and `sub` together.

#### Faded example: you finish it

> [!question] Faded Step  
> A document service receives this validated token. `GET /documents/{id}` allows the actors `svc-search` and `svc-gateway`.
>
> 
>
```json
{ "sub": "user-91c2", "tenant_id": "globex", "scope": "docs:read",
  "act": { "sub": "svc-export",
           "act": { "sub": "svc-search",
                    "act": { "sub": "svc-gateway" } } } }
```
>
> Fill in:
>
> 1. Subject: ____
> 2. Current actor: ____
> 3. Prior actors, oldest first: ____
> 4. `actor = ____` (the line of code)
> 5. Allow or deny, and why?

> [!check]- Answer & Why
>
> 1. `user-91c2`, whose tenant is `globex`.
> 2. `svc-export`, the outermost `act`.
> 3. `svc-gateway`, then `svc-search`. The deepest is the oldest.
> 4. `actor = claims.get("act", {}).get("sub")`
> 5. **Deny.** `svc-export` is not an allowed actor. Two allowed names appear deeper, but neither is acting now.

#### Misconception repair: "Every actor in the chain contributes authority"

It does not. Consider this plausible bug:

```python
# WRONG: any name in the history can satisfy the rule
node = claims.get("act")
while node:
    if node["sub"] in ALLOWED_ACTORS:
        return allow()
    node = node.get("act")
```

A **counterexample trace** shows the damage. The rule is that only `svc-billing`, as current actor, may request refunds.

1. `svc-billing` asks `svc-reporting` to build a statement, passing a properly exchanged token.
2. `svc-reporting` has a flaw that lets an attacker control its outgoing requests.
3. It exchanges the token for one aimed at the invoice service. Assume the authorization server's loose policy grants `invoices:refund`.
4. The new chain is `svc-reporting`, containing `svc-billing`.
5. The buggy loop finds `svc-billing` and allows the refund.

Every signature was genuine. The signature shows that the authorization server wrote the history. It does not turn that history into permission.

The opposite bug is also wrong: denying because a prior actor is missing from the allowlist still lets history decide. Log prior actors for investigation, and keep them out of the decision.

**Negative test:** Send two validated claim sets to the refund route that differ only below the outer `act`. Put `svc-billing` in one history and not the other, with `svc-reporting` as current actor in both. Both must be denied.

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> Why must a resource server leave prior actors out of its decision, even though they sit inside a correctly signed token?

> [!check]- Answer & Why  
> A prior actor is not the party making this request. The signature protects the record from alteration, but the record only says who acted at earlier steps. If an old name could satisfy a rule, any later service would benefit from rights belonging to a service that once handled the request. RFC 8693 therefore limits access control to the top-level claims and the current actor.

> [!question] Apply it to a deployment pipeline  
> A deploy API requires `svc-release-manager` as the caller for production. It receives this validated token over mutual TLS from `svc-preview-builder`:
>
> 
>
```json
{ "sub": "repo:acme/shop:ref:refs/heads/main",
  "scope": "deploy:prod",
  "act": { "sub": "svc-preview-builder",
           "act": { "sub": "svc-release-manager" } } }
```
>
> A colleague proposes: "Allow it, because the release manager is in the chain."
>
> 1. Name the subject, current actor, and prior actor.
> 2. What identities may the decision use, and what is the result?
> 3. If the token had no `act` at all, could you conclude that no intermediate service was involved?

> [!check]- Answer & Why
>
> 1. The subject is the main-branch pipeline identity, a **non-human** subject. The current actor is `svc-preview-builder`, and the prior actor is `svc-release-manager`.
> 2. It may use the subject and `svc-preview-builder`, along with the other top-level claims. **Deny**, because the current actor is not the required caller. The colleague's rule would let a preview builder deploy to production, which is especially dangerous if it runs code from unreviewed pull requests.
> 3. **No.** A service using an impersonation token is not identified in it. A missing `act` means only that the token names no actor. A route that requires a particular actor should deny it.

### Retention Anchors

**Core primitives**

- **Impersonation:** the service appears as the subject, and the token does not show the service separately.
- **Delegation:** the subject and the acting service remain distinct.
- **`act` claim:** the outermost entry is the current actor, and nested entries are older actors.

**Causal edges**

- Exchange with delegation → new actor goes outside → older actors move inward.
- Actor visible → per-service rules become possible.
- History used as permission → a later service can gain rights it was never given.

**Decision recipe:** Validate, read `sub`, read only the outer `act`, then apply policy and object checks.

**Boundary conditions**

- `act` identifies an actor. It does not authorize one, and it does not prove who is holding a bearer token.
- A missing `act` does not prove that no service sits in the middle.
- A signed chain describes the time of issuance. Disabling a service does not rewrite tokens already issued. Cutting them off before expiry needs server-side state, such as a denylist or introspection.

**Next:** You can now identify *which* parties the decision may consider. The next unit addresses how much the current actor should be able to do for the subject.
