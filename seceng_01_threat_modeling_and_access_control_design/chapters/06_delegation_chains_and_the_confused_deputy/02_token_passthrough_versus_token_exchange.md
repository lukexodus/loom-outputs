## Token Passthrough Versus Token Exchange

### Advance Organizer

**Where you are:** Chapter 6 of 10, on delegation chains and the confused deputy (unit 47 of 75).

**What you bring** (one-line refreshers):

- **Confused deputy:** a program with its own power is led into using that power for someone who should not benefit.
- **Token validation:** before trusting any claim, check the pinned algorithm, signature, issuer, audience, expiry and token purpose.
- **Just-in-time, task-scoped tokens:** issue a short-lived token when a task needs it, with only that task's audience and scope.

**The problem this unit solves:** one user click often makes service A call service B, which calls service C. Each service is a non-human identity (software with its own account) that needs *some* credential for the next call. The easiest choice is to resend the token it received. You will see where that copy can be replayed, then give each **hop** (one service-to-service call) its own narrower token.

> [!question] Entry Prediction  
> A multi-tenant help desk has this call path: web backend (BFF) → `reports-api` → `search-api` → `tickets-api`. A separate `billing-api` is **not** on the path. Every service forwards this token unchanged, and every API accepts its audience:
>
> 
>
```json
{
  "iss": "https://auth.helpdesk.example",
  "sub": "user-314",
  "tenant_id": "acme",
  "aud": "https://api.helpdesk.example",
  "scope": "reports:read tickets:read tickets:delete billing:write"
}
```
>
> `search-api` accidentally writes the `Authorization` header to a log. Someone reads the log before the token expires. What can they do?
>
> - **A.** Only run searches
> - **B.** Read Acme's tickets
> - **C.** Read and delete Acme's tickets
> - **D.** Read and delete tickets, and change Acme's billing

> [!check]- Answer & Why  
> **D**, assuming the APIs are reachable and user-314 really is allowed to do those things.
>
> A bearer token works for whoever holds it. Where it *leaked* does not limit where it *works*. The `aud` and `scope` claims set that limit, and here both are broad.

### Concrete-to-Abstract Model

#### The grounded case

The user once saw a consent screen for the web app: *read reports, read tickets, delete tickets, change billing*. The app needs all four across its many pages. A weekly report needs only two kinds of reading.

Here is one "show weekly report" click, with the token labeled `T0`:

```http
GET /reports/weekly        Host: reports.helpdesk.example
Authorization: Bearer T0

GET /search?status=open    Host: search.helpdesk.example
Authorization: Bearer T0        <- same bytes

GET /tickets?status=open   Host: tickets.helpdesk.example
Authorization: Bearer T0        <- same bytes
```

This is **token passthrough**: a service receives a token and sends that same token to another service.

Now the replay, sent by the person who read the log:

```http
POST /billing/payout-account   Host: billing.helpdesk.example
Authorization: Bearer T0

HTTP/1.1 200 OK
```

`billing-api` did its checks. The signature, issuer, audience and expiry were valid, the scope included `billing:write`, and the tenant matched. Object-level checks also pass, because the token names a real user acting on her own tenant's data.

#### The structure

```mermaid
flowchart LR
  B["BFF"] -->|"T0"| R["reports-api"]
  R -->|"same T0"| S["search-api"]
  S -->|"same T0"| T["tickets-api"]
  S -.->|"T0 leaks in a log"| X["Attacker holds T0"]
  X -->|"accepted"| R
  X -->|"accepted"| T
  X -->|"accepted"| P["billing-api"]
```

Passthrough also forces a weak audience check. If `tickets-api` demanded `aud = https://tickets.helpdesk.example`, the forwarded `T0` would be rejected. To make forwarding work, every service must accept one shared audience (or skip the check).

```python
# Passthrough only works if every service is configured like this
validate(token, expected_audience="https://api.helpdesk.example")
```

The same broad token also travels with any service that is tricked. If `search-api` has an SSRF flaw and attaches its incoming header to an attacker-chosen URL, all of `T0` leaves with the request.

#### The invariant

State what must always be true, then look for a reachable violation:

> **Security invariant:** a token that one service receives is accepted by no other service, and it carries no more scope than that service's task needs.

The log replay is a **counterexample trace**: `search-api` receives `T0` → `T0` is logged → `billing-api` accepts `T0`. That is a reachable violation, so it is a threat.

Two ideas restore the invariant:

- **Per-hop audience restriction:** each hop gets a token whose `aud` names only the service receiving that call, and each service accepts only its own name.
- **Token exchange (RFC 8693):** a standard request in which a service hands the authorization server the token it received and asks for a *new* token for a particular next step.

```mermaid
flowchart LR
  C["Caller"] -->|"token A, aud = this service"| S["This service"]
  S -->|"token A plus proof of own identity"| AS["Authorization server"]
  AS -->|"token B, aud = next service, scope no wider"| S
  S -->|"token B only"| N["Next service"]
```

### Worked -> Faded Practice + Misconception Repair

#### Worked example: rewrite hop 1 (`reports-api` → `search-api`)

**Step 1. Fix the token that enters the chain.** The BFF uses a resource indicator (the field naming the target service) to get `T1` for `reports-api` only:

```json
{
  "iss": "https://auth.helpdesk.example",
  "sub": "user-314",
  "tenant_id": "acme",
  "aud": "https://reports.helpdesk.example",
  "scope": "reports:read tickets:read",
  "iat": 0,
  "exp": 600
}
```

*Why:* `delete` and `billing` play no part in a report, so they should never enter this path. Times here are seconds counted from when `T1` was issued.

**Step 2. Name what the next hop needs.** The audience is `search-api`, and the scope is `tickets:read`.

*Why:* you decide this from the task, before looking at what the incoming token happens to allow.

**Step 3. Send the exchange request.** It goes to the authorization server's token endpoint (the URL that issues tokens). The body is shown unencoded, one field per line.

```http
POST /oauth/token HTTP/1.1
Host: auth.helpdesk.example
Content-Type: application/x-www-form-urlencoded

grant_type=urn:ietf:params:oauth:grant-type:token-exchange
subject_token=T1
subject_token_type=urn:ietf:params:oauth:token-type:access_token
resource=https://search.helpdesk.example
scope=tickets:read
client_assertion_type=urn:ietf:params:oauth:client-assertion-type:jwt-bearer
client_assertion=<short-lived JWT signed with reports-api's private key>
```

- `grant_type` says which kind of token request this is.
- `subject_token` is the token that arrived.
- `resource` and `scope` say what is wanted next.
- `client_assertion` proves that `reports-api` is the one asking, with no long-lived shared secret.

**Step 4. The authorization server applies guards.** Any failed guard is a rejected transition: no token is issued.

| Guard | If it fails | Why it exists |
| --- | --- | --- |
| The caller authenticates | `invalid_client` | A thief holding only `T1` cannot exchange it |
| `T1` passes validation | `invalid_request` | Bad input must not become a fresh token |
| `T1`'s `aud` is this caller | `invalid_request` | A service may exchange only tokens addressed to it |
| This caller may call the target | `invalid_target` | Limits which hops can exist |
| Scope is within `T1`'s and allowed for this hop | `invalid_scope` | An exchange must never add scope |

RFC 8693 defines the request and response, but **your policy does the narrowing**. In this design, requiring caller authentication, requiring the caller to match `aud`, and capping lifetime are choices you must configure. Not every identity provider supports this standard, so check yours.

**Step 5. Receive the new token.**

```json
{
  "access_token": "T2",
  "issued_token_type": "urn:ietf:params:oauth:token-type:access_token",
  "token_type": "Bearer",
  "expires_in": 120,
  "scope": "tickets:read"
}
```

`T2` keeps `sub = user-314` and `tenant_id = acme`, but its `aud` is now `search-api`. The exchange happened at second 5, and this design uses:

$$
\text{new exp} = \min(\text{incoming exp},\ \text{now} + 120) = \min(600,\ 125) = 125
$$

*Why:* the new token never outlives the one it came from, and a stolen copy has a short exposure window (plus any clock leeway).

**Step 6. The receiver checks its own name.** `search-api` validates with `expected_audience="https://search.helpdesk.example"`.

**Step 7. Retry the attack.** A logged `T2` sent to `billing-api` or `tickets-api` now gets `401`, because the audience is wrong.

> [!question] Faded Step: you write hop 2 (`search-api` → `tickets-api`)  
> `search-api` has just received `T2`. The time is second 6. Fill in blanks ① to ④:
>
> 
>
```http
grant_type=urn:ietf:params:oauth:grant-type:token-exchange
subject_token=①
subject_token_type=urn:ietf:params:oauth:token-type:access_token
resource=②
scope=③
client_assertion_type=urn:ietf:params:oauth:client-assertion-type:jwt-bearer
client_assertion=<JWT signed by ④>
```
>
> Then predict:
>
> 1. What is the new token's `exp`?
> 2. What happens if `search-api` asks for `tickets:delete`?
> 3. What happens if `reports-api` submits `T2` to get a `tickets-api` token?

> [!check]- Answer & Why  
> ① `T2`. It is the token addressed to `search-api`. Reusing `T1` would fail, and `search-api` should never have received it.
>
> ② `https://tickets.helpdesk.example`, the only service that will receive the new token.
>
> ③ `tickets:read`. The task is still a read.
>
> ④ `search-api`, using its own key. Each service proves its own identity.
>
> 1. `exp = min(125, 6 + 120) = 125`. Exchanging again does not extend the lifetime.
> 2. `invalid_scope`, because `T2` never carried `tickets:delete`.
> 3. `invalid_request`, because `T2`'s audience is `search-api`, not the caller.

#### The replay map

For each copied token, ask which APIs accept it.

| Stolen token | `reports-api` | `search-api` | `tickets-api` | `billing-api` |
| --- | --- | --- | --- | --- |
| `T0` (passthrough) | accepts | accepts | accepts | accepts |
| `T1` | accepts | rejects | rejects | rejects |
| `T2` | rejects | accepts | rejects | rejects |
| `T3` (from hop 2) | rejects | rejects | accepts | rejects |

A token can still be replayed **at its own audience** until it expires. Where that risk matters, use proof of possession (DPoP or certificate-bound tokens), so that a copied string alone is not enough.

#### Misconception repair

**"Forwarding the user's token preserves least privilege, since the user gets no extra rights."**

Forwarding preserves *identity*: who the user is and which tenant she belongs to. It does not preserve least privilege, because every service on the path now holds everything that token permits. "`search-api` only ever sends `GET`" describes its normal code. It says nothing about what a thief, or compromised code, can send with the token.

You need to narrow **both** audience and scope:

| Change made | What can still go wrong |
| --- | --- |
| Narrow scope, shared audience | The token is accepted by services that were never on the path |
| Narrow audience, broad scope | A `tickets-api` token could still delete tickets |
| Narrow both | Replay is limited to that service and that kind of action |

**"A valid exchanged token means the request is authorized."** Validation establishes that the claims can be trusted. `tickets-api` must still check the scope and the specific object:

```sql
-- :tenant comes from the validated token, never from the request
SELECT id, subject, body
FROM tickets
WHERE tenant_id = :tenant AND id = :ticket_id;
```

Any per-user rule, such as "agents see only assigned tickets", belongs in this decision too.

**"Internal calls can use a long-lived API key plus an `X-User-Id` header."** Whoever steals that key can name any user in the header. The header is attacker-controlled input, not a server-verified fact.

**"Short-lived JWTs mean no revocation state is needed."** If the user's session is revoked at second 30, `T2` can still be accepted until second 125. To refuse *new* exchanges from a revoked `T1`, the authorization server needs server-side state, such as a session record or denylist. If 125 seconds is too long, resource servers need a revocation check too.

#### What exchange does not fix

A fully compromised `search-api` has both its incoming tokens and its own key. It can exchange any live token that reaches it for a `tickets:read` token. Narrowing limits the damage to that action, those users and that time window. It does not remove the damage. Record this as residual risk.

Two operating rules keep the design intact:

- **Fail closed.** If the exchange fails, the call fails. Never fall back to forwarding.
- **Cache carefully.** If you cache exchanged tokens to save round trips, key each entry on a hash of the incoming token, the target and the scope. A key of only target and scope could give one tenant's token to another tenant's request.

### Exit Check (Production & Transfer)

> [!question] Exit Check: an expense product  
> A multi-tenant expense app's BFF calls `approvals-api` with token `E0`:
>
> 
>
```json
{
  "sub": "user-52",
  "tenant_id": "northwind",
  "aud": "https://api.spend.example",
  "scope": "expenses:read expenses:approve payouts:write"
}
```
>
> To approve an expense, `approvals-api` forwards `E0` to two places:
>
> - `ledger-api`, to read existing entries for that expense
> - An outside text-recognition vendor, to read a receipt image. The vendor does not use your authorization server.
>
> Produce the following:
>
> 1. **Explain:** why would changing only `ledger-api`'s expected audience to its own URL break the app?
> 2. **Trace:** write a counterexample that starts at the vendor.
> 3. **Redesign:** give each call its credential, audience and scope.
> 4. **Judge:** a colleague says, "If the authorization server is down, forward `E0` temporarily."

> [!check]- Answer & Why  
> **1.** `ledger-api` would receive a token addressed to `https://api.spend.example` and reject it with `401`. The sender must change too. Passthrough and per-hop audience restriction cannot both hold.
>
> **2.** `approvals-api` sends `E0` to the vendor → the vendor's logs or systems are breached → the attacker sends `E0` to your payout endpoint → the audience and `payouts:write` scope pass → money settings or payouts for Northwind are changed. This assumes the endpoint is reachable, user-52 is allowed to do this, and `E0` is still live.
>
> **3.**
>
> - **BFF → `approvals-api`:** `E1`, audience `approvals-api`, scope `expenses:read expenses:approve`. Drop `payouts:write`, since approval in this flow only reads the ledger and never issues a payout.
> - **`approvals-api` → `ledger-api`:** exchange `E1` for `E2`, audience `ledger-api`, scope `expenses:read`, short-lived. `ledger-api` still filters by the token's `tenant_id`.
> - **`approvals-api` → vendor:** send **no user token, original or exchanged**. Send only the image, using a credential the vendor issued to this service (short-lived if the vendor offers it). The vendor has no use for your user's authority, so giving it a token only creates something to leak. Treat the text it returns as attacker-controllable input, because it comes from a user-supplied image across a trust boundary.
>
> **4.** Reject it. For the fallback to work, `ledger-api` must keep accepting the broad audience all the time, so the weakness exists even when the authorization server is healthy. Fail the request and retry later.
>
> **Reasoning to reuse:** for each call, ask who receives the credential, where that credential is accepted, and what it permits there.

### Retention Anchors

**Core primitives**

- **Token passthrough:** resending the token you received.
- **Token exchange (RFC 8693):** trading the received token for a new one for the next step, after authenticating yourself.
- **Per-hop audience restriction:** every token names one receiver, and every receiver accepts only its own name.

**Causal edges**

- Passthrough → needs a shared or unchecked audience → one leak works at many services.
- Exchange plus strict policy → narrower audience and scope → smaller blast radius.
- Caller must match the incoming `aud` → a token cannot be exchanged by an unrelated service.

**Boundary conditions**

- Exchange does not narrow anything unless policy says so.
- A narrow bearer token can still be replayed at its own audience until it expires.
- A compromised middle service keeps whatever it is allowed to exchange for.
- A valid token still needs function, object and tenant authorization.

**Carry forward:** `T3` names the user and tenant, but nothing you have inspected in it says which service is making the call. The next unit reads claims to answer that question.
