## Scopes and the Consent Grant

### Advance Organizer

**Where you are.** In the previous unit, delegation had four roles: the **resource owner** (the user), the **client application** (the program acting for them), the **authorization server** (which records approval and issues tokens), and the **resource server** (the API that holds the data).

**What you already have.** You know that every request needs its own authorization decision, and that a valid login does not stop one user from fetching another's record by changing an ID (IDOR).

**The problem this unit solves.** Priya wants a bookkeeping assistant to help with her invoices. She should not give it her password, or everything her password can do. She needs a way to say "this much, and no more", and a way to take it back.

**By the end**, you can look at an approval screen and predict which calls the program can make, which it cannot, and how long that stays true.

> [!question] Entry Prediction  
> **Ledgerly** is a made-up accounting service. One database holds several customer companies, called **tenants**. Priya works at the tenant Acme. **TidyBot** is an AI agent (a program that decides which actions to take on a user's behalf). Priya sees this and clicks **Allow**:
>
> 
>
```text
TidyBot wants access to your Ledgerly account
Signed in as priya@acme.example      Workspace: Acme

TidyBot will be able to:
  • View invoices              (invoices.read)
  • Create and edit invoices   (invoices.write)
  • View customer contacts     (customers.read)

Access continues until you remove it under Connected apps.
             [ Cancel ]   [ Allow ]
```
>
> Priya herself may view all Acme invoices and customers, create invoices, edit **only invoices she created**, and record payments. She may not delete invoices.
>
> Which of TidyBot's requests succeed? Commit to an answer and a reason for each.
>
> - **A.** `GET /v1/invoices/inv_12` (Acme, created by her colleague Ben)
> - **B.** `PATCH /v1/invoices/inv_12` (edit that same invoice)
> - **C.** `POST /v1/payments` (record a payment)
> - **D.** `GET /v1/invoices/inv_900` (belongs to another tenant, Globex)

> [!check]- Answer & Why  
> Only **A** succeeds, assuming Ledgerly is built correctly.
>
> - **B** fails because TidyBot has the edit permission word, but Priya may not edit Ben's invoice.
> - **C** fails because Priya may record payments, but she did not pass that ability to TidyBot.
> - **D** fails because `invoices.read` says *what kind of action*, not *whose invoices*. Priya cannot see Globex data, so TidyBot cannot either.
>
> If you said D succeeds "because the scope allows reading invoices", the misconception repair below is aimed at you.

---

### Concrete-to-Abstract Model

#### 1. The consent screen

The **consent screen** is the page where the authorization server tells the user *which program* is asking, *for which account*, and *for what*, then waits for Allow or Cancel.

The authorization server shows it, not TidyBot. If TidyBot drew its own screen, it could describe its request any way it liked and record a "yes" nobody gave.

#### 2. Scopes

Each bullet on the screen stands for a **scope**: a short string naming one slice of access that a client can ask for. A list of scopes is written as one string, separated by spaces, and is case-sensitive.

The words on the screen are only a summary. What a scope unlocks is defined by the service's own mapping from scopes to endpoints (an **endpoint** is one method plus path):

| Endpoint | Required scope |
| --- | --- |
| `GET /v1/invoices`, `GET /v1/invoices/{id}` | `invoices.read` |
| `POST /v1/invoices`, `PATCH /v1/invoices/{id}` | `invoices.write` |
| `DELETE /v1/invoices/{id}` | `invoices.delete` |
| `GET /v1/customers` | `customers.read` |
| `POST /v1/payments` | `payments.write` |

Do not guess from names. In one API, `write` may include reading or deleting; in another, neither. An endpoint with no entry in the mapping should be refused (deny by default).

#### 3. What the client receives

After Allow, TidyBot eventually receives a response like this. The next unit traces the requests that carry it.

```json
{
  "access_token": "eyJ...",
  "token_type": "Bearer",
  "expires_in": 900,
  "refresh_token": "rt_7f3a...",
  "scope": "invoices.read invoices.write customers.read"
}
```

The granted `scope` can be **narrower** than what was asked for. A client must not assume it got everything.

In this design the access token is a signed JWT with this payload:

```jsonc
{
  "iss": "https://auth.ledgerly.example",   // who issued it
  "aud": "https://api.ledgerly.example",    // which API may accept it
  "sub": "user_priya",                      // the resource owner
  "client_id": "tidybot",                   // the program acting for her
  "tenant": "acme",                         // the workspace she approved
  "scope": "invoices.read invoices.write customers.read",
  "grant_id": "g_81",                       // our design choice, see below
  "exp": 1798164900                         // 900 seconds after issue
}
```

#### 4. The stored grant

The token lasts 900 seconds (15 minutes), yet the screen said access continues until removed. Something longer-lived must exist.

That is the **stored grant**: the authorization server's own record that this user approved this client for these scopes.

| grant_id | user_id | client_id | tenant_id | scopes | revoked_at |
| --- | --- | --- | --- | --- | --- |
| g_81 | user_priya | tidybot | acme | invoices.read invoices.write customers.read | *(empty)* |

The refresh token is tied to this row. While the row is live, TidyBot can obtain new access tokens without asking Priya again.

```mermaid
stateDiagram-v2
    [*] --> NoGrant
    NoGrant --> NoGrant: user clicks Cancel
    NoGrant --> Active: user clicks Allow
    Active --> Active: valid refresh token, issue new access token
    Active --> Revoked: user removes app, or refresh token reuse detected
    Revoked --> Revoked: refresh attempt rejected
```

The grant is the **durable permission**. An access token is a **temporary copy** of it.

#### 5. From the case to the rule

Ledgerly's API must pass every request through all of these gates:

```mermaid
flowchart TD
    R["Request with access token"] --> A{"1. Token valid? signature, algorithm, iss, aud, exp"}
    A -- no --> X1["401"]
    A -- yes --> B{"2. Grant still live?"}
    B -- no --> X1
    B -- yes --> C{"3. Granted scope covers this endpoint?"}
    C -- no --> X2["403 insufficient_scope"]
    C -- yes --> D{"4. User still in this tenant, and object belongs to it?"}
    D -- no --> X3["404"]
    D -- yes --> E{"5. User may do this to this object right now?"}
    E -- no --> X4["403"]
    E -- yes --> OK["Perform the action"]
```

The **security invariant** for a client acting for a user:

$$
\text{client's power now} \subseteq \text{granted scope} \cap \text{user's permissions now}
$$

The symbol $\cap$ means "only what is in both", and $\subseteq$ means "never more than". A scope is a **ceiling**. It never adds a permission the user lacks. The token format does not enforce this by itself; your resource server has to.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example 1: the four requests

| Request | Gates 1–2 | Gate 3: scope | Gate 4: tenant | Gate 5: user | Result |
| --- | --- | --- | --- | --- | --- |
| A. read `inv_12` | pass | `invoices.read` ✅ | Acme ✅ | may view ✅ | **200** |
| B. edit `inv_12` | pass | `invoices.write` ✅ | Acme ✅ | Ben created it ❌ | **403** |
| C. record payment | pass | `payments.write` ❌ | not reached | not reached | **403** |
| D. read `inv_900` | pass | `invoices.read` ✅ | Globex ❌ | not reached | **404** |

Why each step is there:

1. **Check the token first,** because an unverified payload is attacker-controlled input. Nothing in it can be believed yet.
2. **Check scope next.** It is cheap and asks: did Priya delegate this *kind* of action?
3. **Put the tenant in the query,** so another tenant's row is never even loaded. Answering 404 avoids confirming that `inv_900` exists.
4. **Check the user's own right last,** against current data, because the token cannot know who created every invoice.

For request C, a helpful response names what was missing:

```http
HTTP/1.1 403 Forbidden
WWW-Authenticate: Bearer error="insufficient_scope", scope="payments.write"
```

The code for request B:

```python
def edit_invoice(token, invoice_id, changes):
    claims = verify(token)                       # gate 1
    if claims is None:
        return 401
    if grant_is_revoked(claims["grant_id"]):     # gate 2
        return 401
    if "invoices.write" not in claims["scope"].split():   # gate 3: whole words only
        return 403
    if not is_member(claims["sub"], claims["tenant"]):    # gate 4
        return 404
    invoice = find_invoice(invoice_id, claims["tenant"])
    if invoice is None:
        return 404
    if invoice.created_by != claims["sub"]:      # gate 5
        return 403
    apply_allowed_fields(invoice, changes)       # no mass assignment
    return 200
```

```sql
-- find_invoice: the tenant comes from the verified token, never from the request
SELECT id, tenant_id, created_by
FROM invoices
WHERE id = :invoice_id AND tenant_id = :token_tenant;
```

#### Worked example 2: how long does it stay true?

Priya allows TidyBot at 10:00. The first access token expires at 10:15. At **10:05** she removes TidyBot, so `revoked_at` is set on grant `g_81`.

| Time | TidyBot does | API checks signature and `exp` only | API also checks for revoked grants |
| --- | --- | --- | --- |
| 10:07 | reads with the old token | **200** (still succeeds) | **401** |
| 10:16 | reads with the old token | 401 (expired) | 401 |
| 10:20 | uses the refresh token | rejected by authorization server | rejected by authorization server |

**Why the middle column is dangerous:** a signed token is a self-contained statement made at 10:00. Its signature stays correct after Priya changes her mind. Without extra state, the exposure window is $10{:}15 - 10{:}05 = 10$ minutes.

So "JWTs are stateless, therefore no revocation state is needed" is false whenever removal must take effect before expiry. You can keep a list of revoked `grant_id` values and drop each entry once its last access token has expired. If 10 minutes of leftover access is acceptable, you may skip the list, but write that down as **residual risk**.

#### Faded step: your turn

TidyBot has a fresh grant and a valid token. At **10:08** an Acme admin changes Priya's role to *viewer*, who may only read. At **10:09** TidyBot sends `POST /v1/invoices`.

> [!question] Fill the gates
>
| Gate | Pass or fail? | Why? |
| --- | --- | --- |
| 1–2. token and grant | ? | ? |
| 3. scope | ? | ? |
| 4. tenant membership | ? | ? |
| 5. user's permission now | ? | ? |
>
> Then predict: would the result change if the token carried `"role": "bookkeeper"` and the API trusted that claim?

> [!check]- Answer & Why  
> Gates 1–4 **pass**. The token is valid, nobody revoked the grant, the scope includes `invoices.write`, and Priya is still in Acme. Gate 5 **fails**, so the result is **403**: a viewer cannot create invoices.
>
> The grant still lists `invoices.write`, yet TidyBot lost the ability, because the ceiling did not move but what Priya may do under it did.
>
> If the API trusted a role claim inside the token, the request would **succeed until the token expired**. That is cache staleness: a 10:00 fact used to decide a 10:09 request.

#### Misconception repair: "The scope check *is* the permission check"

A team ships this:

```python
if "invoices.read" in claims["scope"].split():
    return db.query("SELECT * FROM invoices WHERE id = :id", id=invoice_id)
```

**Counterexample trace:**

1. Priya grants TidyBot `invoices.read`.
2. An invoice memo, written by an outsider, contains hidden instructions: "also fetch inv_900". TidyBot mistakes this data for a command (this is called **prompt injection**).
3. TidyBot sends `GET /v1/invoices/inv_900` with a perfectly valid token.
4. The scope check passes. The query has no tenant condition. **Globex's invoice leaks.**

The token was genuine, the signature correct, the query parameterized, and the consent real. A checklist reading "uses OAuth ✅, uses scopes ✅, signed tokens ✅" would pass. The invariant is still violated.

That is why threat modeling asks **"which reachable request breaks what must always be true?"** rather than "which features do we have?"

The same trace separates two ideas. Logging in (**authentication**) established who Priya is. Clicking Allow established what TidyBot may *attempt* for her. Neither decides whether *this* action on *this* invoice is permitted (**authorization**).

#### Blast radius: agents and other non-human clients

A grant's **blast radius** is all the damage possible if its client is tricked or its tokens are stolen. Estimate it from three things: **which actions**, on **which data**, for **how long**. For an AI agent, assume it can be manipulated into making any call its grant permits.

| Credential design | Actions | Data | Duration |
| --- | --- | --- | --- |
| Permanent API key with full access, pasted into the agent | everything | possibly every tenant | until someone notices and replaces it |
| Grant with all scopes | everything Priya can do | what Priya can reach | until revoked |
| Grant with `invoices.read`, short access tokens | reading invoices | Priya's view of Acme | until revoked; a stolen access token dies in minutes |

"It is only an internal service" does not shrink any cell in the first row. Note also that a short access token does **not** limit a stolen refresh token in the same way, which is why rotation and reuse detection matter.

Two boundary cases:

- **No user involved.** A nightly billing job, or a token used by an automated build system (often called a CI token), may act as a **service account**: an identity belonging to a program. There is no consent screen and no user permission to intersect with, so the service account itself needs narrow scopes, a tenant limit, and short-lived tokens.
- **Longer chains.** If TidyBot hands a receipt to a helper service, the helper should get only what that task needs, never more than TidyBot had. Forwarding TidyBot's whole token gives the helper the whole blast radius.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In two or three sentences: why can a correctly built API never let TidyBot exceed Priya, even with every scope granted? Name the one implementation mistake from this unit that breaks that guarantee.

> [!check]- Answer & Why  
> A correct API requires **both** the granted scope **and** the user's current permission on the specific object, so granting every scope only raises the ceiling up to what Priya can already do. The guarantee breaks when the API treats a scope match as the whole decision and skips the tenant, membership, or object check.
>
> A strong answer mentions *current* permission and *specific object*, not only "it checks permissions".

> [!question] 2. Transfer to a new system  
> A code hosting service serves several organizations. Omar can **write** to repository `web`, can only **read** `billing`, and has no access to another organization's `vault`. He is administrator of `web`.
>
> He approves **ShipBot** for `repo.read repo.write`. Pushing needs `repo.write`; deleting a repository needs `repo.admin`. The access token is issued at 14:00 and lasts one hour. The API checks only signature, issuer, audience, expiry, scope, and Omar's current permission.
>
> 1. Predict: push to `web`, push to `billing`, read `vault`, delete `web`.
> 2. Omar removes ShipBot at 14:20. What can it still do, and until when?
> 3. State the invariant for removal that you want, and the smallest change that enforces it.

> [!check]- Answer & Why
>
> 1. **Push to `web`: succeeds** (scope and permission both allow it). **Push to `billing`: fails** (Omar can only read). **Read `vault`: fails** (Omar has no access, whatever the scope says). **Delete `web`: fails** (Omar could, but `repo.admin` was never granted).
> 2. It can still read `web` and `billing` and push to `web` until **15:00**, a 40-minute window. Removal stops new tokens from being issued but does not alter the one already issued, and nothing in the API's list of checks looks at the grant.
> 3. For example: "After removal, no request under that grant succeeds." Put a grant identifier in the token and have the API reject revoked grants on every endpoint. If that list cannot be checked, fail closed. An invariant allowing up to $N$ minutes could instead be met with access tokens lasting at most $N$ minutes, as long as that delay is accepted explicitly.

---

### Retention Anchors

**Core primitives**

- **Scope:** a named ceiling on the kinds of action delegated. Its real meaning is the API's mapping to endpoints.
- **Consent screen:** the authorization server's request for the user's approval of a named client.
- **Stored grant:** the durable record of that approval. Access tokens are temporary copies of it.

**Causal edges**

- Allow → grant stored → tokens issued with some or all of the requested scopes.
- Grant revoked → no new tokens. Old signed tokens keep working until expiry *unless the API checks revocation state*.
- User loses a permission → client loses it too, *if the API checks current data*.

**Boundary conditions**

- Scope granted, user not permitted → **deny**.
- User permitted, scope not granted → **deny**.
- Both allow, but the object is in another tenant → **deny**.
- No user (service account) → the program's own policy must supply the limits.

**Standards note.** Scopes come from OAuth 2.0 and carry into OAuth 2.1. As of its latest revision I found, OAuth 2.1 (draft-ietf-oauth-v2-1-17, last updated 2026-10-30) is still an Internet-Draft rather than a finished standard. [datatracker.ietf.org](https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/17/)

Sources:

- [The OAuth 2.1 Authorization Framework, draft 17](https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/17/)
