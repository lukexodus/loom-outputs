## Client Credentials: A Service Gets Its Own Token

### Advance Organizer

**Where you are:** Chapter 5 of 10, Non-Human Identities and Short-Lived Credentials (unit 40 of 75).

**What you are building on:**

- **Why long-lived API keys fail:** a permanent secret that gets copied around stays useful to whoever finds it.
- **Four roles of delegation:** a resource owner lets a client use a resource server through an authorization server, without sharing a password.
- **Validating a token:** a server checks the signature, issuer, audience, and expiry before trusting any claim.

**The problem:** at 02:00 a job emails reminders about overdue invoices. Nobody is logged in. It still has to call the billing API. The job is a **non-human identity (NHI)**: software that acts under its own name. It needs a token, and there is no user to click a consent screen.

---

> [!question] Entry Prediction  
> Maria is an admin at the tenant Acme. She can read and delete Acme's invoices. She registers the reminder job at the identity provider (IdP) and allows it only `invoices:read`. The job then fetches its own token.
>
> Commit to answers before opening:
>
> 1. Whose identity does the token name?
> 2. Can the job delete invoices, since Maria set it up?
> 3. If Maria's account is disabled tomorrow, does the job still get tokens?

> [!check]- Answer & Why
>
> 1. **The job's.** Maria did not log in during the token request, so nothing about her session enters the token.
> 2. **Not through this token.** Its authority comes from what was registered for the job, which is `invoices:read`. An API that validates correctly refuses a delete.
> 3. **Normally yes.** The job's registration is a separate record from Maria's account. Unless your IdP or your process links them, someone must remove the job deliberately. This is why every non-human identity needs a named owner and purpose.

---

### Concrete-to-Abstract Model

#### The grounded case

Four parts are involved:

- **The job**, `invoice-reminder`, runs on your server.
- **The authorization server** is a third-party IdP at `https://auth.example.com`.
- **The billing API** at `https://billing.example.com` is the resource server.
- **The database** holds invoices for many tenants.

A **grant** is a named way of asking the authorization server for a token. In the **client credentials grant**, the client proves its own identity and receives a token for itself. There is no browser, redirect, authorization code, or consent screen. Everything happens on the back channel.

#### Trace 1: the simplest version, with a shared secret

The job sends its **client ID** (its public name) and **client secret** (a password for software) to the **token endpoint**, the URL that hands out tokens.

```http
POST /oauth2/token HTTP/1.1
Host: auth.example.com
Authorization: Basic aW52b2ljZS1yZW1pbmRlcjpzM2NyM3Q=
Content-Type: application/x-www-form-urlencoded

grant_type=client_credentials&scope=invoices%3Aread
```

The body uses *form encoding*: `name=value` pairs joined by `&`, where `%3A` stands for `:`.

The `Basic` value is only Base64. It decodes to `invoice-reminder:s3cr3t`. As you saw with encoding versus encryption, **anyone who sees this header has the secret**. (A real secret would be long and random.)

```http
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: no-store

{"access_token":"eyJ...","token_type":"Bearer","expires_in":600,"scope":"invoices:read"}
```

There is normally no refresh token. When the access token expires, the job authenticates again.

#### Trace 2: the stronger version, with a signed client assertion

An **assertion** is a signed statement. Here the job creates a tiny JWT that says "I am `invoice-reminder`, speaking to this server, right now." It signs it with a **private key** that stays with the job. The IdP holds only the matching **public key**, which can check signatures but cannot create them. This method is called `private_key_jwt`.

```http
POST /oauth2/token HTTP/1.1
Host: auth.example.com
Content-Type: application/x-www-form-urlencoded

grant_type=client_credentials
&scope=invoices%3Aread
&client_assertion_type=urn%3Aietf%3Aparams%3Aoauth%3Aclient-assertion-type%3Ajwt-bearer
&client_assertion=eyJhbGciOiJFUzI1NiIs...
```

(Line breaks are added for reading. The long `urn:...` value is a fixed label meaning "my proof is a JWT".)

Decoded assertion:

```json
{ "alg": "ES256", "kid": "reminder-key-1" }
{
  "iss": "invoice-reminder",
  "sub": "invoice-reminder",
  "aud": "https://auth.example.com",
  "iat": 1798164000,
  "exp": 1798164060,
  "jti": "7f3c9a1e-52b4-4d0e-9a57-0c1d2e3f4a5b"
}
```

`kid` says which registered key to use. `jti` is a unique ID for this one assertion. The lifetime is 60 seconds.

What the authorization server should check:

| Check | What it stops |
| --- | --- |
| Signature verifies with this client's registered key, using an allowed algorithm | Forged assertions |
| `iss` and `sub` both equal the client ID | One client speaking as another |
| `aud` is this server's own issuer identifier | An assertion made for one server being used at another |
| `exp` has not passed and is not far in the future | Old or long-lived captured assertions |
| `jti` has not been used before | Replay within the lifetime |

**Version note on `aud`.** Older guidance let clients put the token endpoint URL there. An IETF update requires the authorization server's issuer identifier as the only audience value, and servers must reject anything else. That update was waiting in the RFC Editor queue, not yet a numbered RFC, at the last status I found. Check what your IdP accepts. [datatracker.ietf.org](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-rfc7523bis-07)[datatracker.ietf.org](https://datatracker.ietf.org/group/oauth/)

**Replay note.** OpenID Connect's definition of `private_key_jwt` requires `jti` and single use. The base OAuth JWT profile leaves the replay check optional. Confirm that your IdP enforces it.

#### The token that comes back

```json
{ "typ": "at+jwt", "alg": "RS256", "kid": "as-key-7" }
{
  "iss": "https://auth.example.com",
  "sub": "invoice-reminder",
  "client_id": "invoice-reminder",
  "aud": "https://billing.example.com",
  "scope": "invoices:read",
  "iat": 1798164001,
  "exp": 1798164601,
  "jti": "b81d0c44"
}
```

This is a **token with no end user**. No claim names a person. The standard JWT access token profile recommends that `sub` identify the client in this case, but IdPs differ in the exact format, so read yours.

Notice the two audiences. The **assertion** is addressed to the authorization server. The **access token** is addressed to the billing API.

#### The structure

```mermaid
sequenceDiagram
    autonumber
    participant J as invoice-reminder job (holds private key)
    participant A as Authorization server (third-party IdP)
    participant B as Billing API
    participant D as Multi-tenant database
    J->>A: POST /oauth2/token with signed assertion
    Note over A: Authenticate the client, check its allowed scopes
    A-->>J: Access token for the job itself
    J->>B: GET /invoices?status=overdue with Bearer token
    Note over B: Validate the token, then authorize this client
    B->>D: Query limited to this client's tenants
    D-->>B: Permitted rows only
    B-->>J: 200 with JSON body
```

Arrows 1 and 4 cross trust boundaries. The receiver must verify what arrives.

#### The invariant

The token says who is calling and which kind of action was granted. It does not say which tenants' rows are allowed. The billing API keeps that fact in its own table:

```sql
SELECT i.id, i.tenant_id, i.amount_cents
FROM invoices AS i
JOIN service_tenant_access AS s ON s.tenant_id = i.tenant_id
WHERE s.client_id = ?        -- taken from the validated token
  AND i.status = 'overdue';
```

> **Invariant:** a client credentials token carries only the client's own authority, on every path that accepts it.

$$
\text{allow} \iff \text{token valid} \;\land\; \text{action} \in \text{scopes} \;\land\; \text{resource tenant} \in \text{tenants of this client}
$$

Proving identity at the token endpoint is **authentication**. The last two conditions are **authorization**. Passing the first never implies the others.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: design the reminder job from scratch

**Step 1. Ask whether there is a user to act for.** The job runs on a timer and serves the system's own purpose, so use client credentials. If it acted because a person asked, using that person's access, you would use the authorization code flow instead.

**Step 2. Check the client type.** This grant is only for **confidential clients**, which can keep a credential private. A server job can. A browser app or mobile app cannot, because its users can extract whatever it ships with.

**Step 3. Choose the proof.** Use `private_key_jwt`. A shared secret travels in every token request, and the server must hold something to compare it with. A private key never travels. This is the difference between a shared key and a public-key signature.

**Step 4. Write down the registration.** This record replaces the consent screen. It is the grant, so its size is the blast radius.

| Field | Value | Why |
| --- | --- | --- |
| Owner and purpose | Billing team, nightly reminders | Someone can review and remove it |
| Public key | `reminder-key-1` | Verifies assertions |
| Allowed scopes | `invoices:read` only | Caps every token it can ever get |
| Token audience | Billing API | Other APIs must refuse the token |
| Token lifetime | 600 seconds | Limits a stolen token |
| Allowed tenants (in billing API) | `t_acme`, `t_globex` | Caps which rows it reaches |

**Step 5. Write the API's decision.**

```python
def can_read_invoice(claims, invoice):   # signature, iss, aud, exp already validated
    if "invoices:read" not in claims["scope"].split():
        return False
    if claims["sub"] == claims["client_id"]:     # machine caller
        tenants = SERVICE_TENANTS.get(claims["client_id"], set())
        return invoice["tenant_id"] in tenants   # unknown client gets nothing
    return user_can_read(claims["sub"], invoice)  # user-delegated token
```

Use the `sub == client_id` test only if your IdP documents that convention **and** prevents any user's `sub` from matching a client ID. Otherwise use whatever reliable marker it provides.

**Step 6. Attack the design.** State what must stay true: *only the reminder job can read invoices under its identity.* Then look for a reachable way to break it. TLS protects data in transit, so look at the ends: logs, debugging output, proxies that decrypt traffic.

| Attacker obtains | What it allows | For how long |
| --- | --- | --- |
| **Client secret** (secret design) | Request new tokens with any scope in the registration, for every allowed tenant | Until the secret is disabled |
| **Used assertion** | Nothing, if `jti` is enforced | None |
| **Used assertion**, `jti` not enforced | Request tokens by replaying it | Until `exp`, plus clock leeway |
| **Unused assertion**, captured first | Obtain a token once | Redeem within about 60 s, then the token lasts 600 s |
| **Access token** | Call the billing API within its scopes and tenants | Until `exp`, plus leeway |
| **Private key** | Sign unlimited fresh assertions | Until the public key is removed |

A replayed assertion should fail like this:

```http
HTTP/1.1 400 Bad Request
Content-Type: application/json

{"error":"invalid_client"}
```

The private key design does **not** make theft harmless. A stolen private key is as powerful as a stolen secret. The gain is that the key is never sent, so there are fewer places to steal it from.

**Residual risk:** a stolen access token works for up to 10 minutes. Disabling the client stops *new* tokens. A JWT already issued still passes offline checks until it expires. Ending it sooner requires server-side state, such as a denylist of `jti` values or introspection.

#### Faded step: repair a teammate's draft

> [!question] Fill the gaps  
> A job named `usage-exporter` reads usage records for the tenant `t_globex` only, from `https://usage.example.com`. The IdP is still `https://auth.example.com`. A teammate drafts this assertion:
>
> 
>
```json
{ "iss": "usage-exporter", "sub": "usage-exporter",
  "aud": "https://usage.example.com",
  "iat": 1798164000, "exp": 1798250400 }
```
>
> 1. Find three defects.
> 2. Fill in the expected access token: `sub: ____`, `client_id: ____`, `aud: ____`, `scope: ____`.
> 3. Where should the limit to `t_globex` be enforced?
> 4. The *corrected* assertion shows up in a log two hours after use. What can the finder do?

> [!check]- Answer & Why
>
> 1. **Wrong `aud`:** the assertion is read by the authorization server, so it must name `https://auth.example.com`. Sending this draft to the usage API's audience mixes up the two tokens' purposes. **Lifetime of 24 hours:** `exp - iat = 86400`, so a copy stays usable all day. Use about 60 seconds. **No `jti`:** the server cannot tell a replay from the first use.
> 2. `sub` and `client_id` are `usage-exporter` (in your IdP's format), `aud` is `https://usage.example.com`, and `scope` is something narrow like `usage:read`.
> 3. In the usage API, using a server-side record that maps this client to `t_globex`, applied in the query and on every endpoint. A `?tenant=` parameter from the job is attacker-controlled input if the job's token is stolen.
> 4. Nothing with that assertion: it expired long ago. Still remove the logging, because the same log may capture access tokens or future unused assertions.

#### Misconception repair: "The token carries some user's permissions"

The belief feels natural because every earlier OAuth flow had a resource owner. Here there is none. The client is asking for access that was granted to **itself**.

A common bad patch is to send the user along as a header:

```http
GET /invoices/inv_88 HTTP/1.1
Host: billing.example.com
Authorization: Bearer eyJ...   (token for the job)
X-User-Id: maria
```

`X-User-Id` is just text the caller typed. It is not signed by the IdP. If the API uses it to apply Maria's permissions, whoever holds the job's token can name **any** user.

The opposite mistake is as dangerous. Suppose an assistant feature answers users' questions using its own broad token. An Acme user asks about an invoice, and the assistant's token can read Globex rows too. Nothing in the token limits the request to what *that user* may see. When software acts for a person, get a token through the authorization code flow that names both the person (`sub`) and the software (`client_id`).

| Question | Authorization code flow | Client credentials grant |
| --- | --- | --- |
| Who is acting? | A client on behalf of a user | A client as itself |
| Who approves? | The user, at consent | Whoever configures the registration |
| What limits access? | The user's permissions **and** the granted scopes | The client's registration **and** the API's rules for that client |

Two related traps:

- **"It is an internal service, so a permanent key is fine."** Internal logs and laptops leak too. This grant gives short-lived access tokens, but the secret or private key behind them may still be long-lived, so it still needs an owner and a way to disable it.
- **"We ticked 'uses OAuth', so it is threat modeled."** A label proves nothing. Step 6 is the work: name what must stay true, then find a concrete sequence that breaks it.

---

### Exit Check (Production & Transfer)

> [!question] A help desk system you have not seen  
> A multi-tenant help desk uses the IdP `https://login.vendor.example`. Its ticket API is `https://tickets.example.net`. An AI component does two things:
>
> - **A.** Every hour, with nobody logged in, it tags new tickets across all tenants.
> - **B.** When Priya, a support rep at `t_initech`, clicks "Summarize", it reads that customer's ticket history.
>
> Produce the following:
>
> 1. **Explain causally:** why does a leaked used assertion give far less than a leaked client secret, while a leaked private key gives about the same?
> 2. For A: the flow, the key assertion claims, the key access token claims, and the API's check.
> 3. For B: the flow and why.
> 4. A's first version used a client secret. Its `Basic` header is found in a log three weeks later. Predict what the finder can do, and respond.

> [!check]- Answer & Why  
> **1.** A secret is the long-term proof itself, and it is sent each time, so one copy lets the holder authenticate repeatedly. A used assertion is a short-lived, single-use *product* of the key: `exp` and `jti` make it worthless. The private key can produce new ones at will, so holding it equals being the client.
>
> **2.** Client credentials with `private_key_jwt`.
>
> - Assertion: `iss` and `sub` are `ticket-tagger`, `aud` is `https://login.vendor.example`, `exp` is about 60 s out, and `jti` is unique.
> - Access token: `iss` is the vendor, `sub` and `client_id` identify `ticket-tagger`, `aud` is the ticket API, `scope` is something like `tickets:read tickets:tag`, with a short expiry.
> - API: validate the token, require the right scope for each action, and check the ticket's tenant against the tagger's server-side list. Deny by default. Do not grant reply, delete, or export. "All tenants" makes the blast radius large, so narrow actions matter even more.
>
> **3.** Authorization code flow (with PKCE, the code verifier and challenge), because the work is done for Priya. The token names Priya as `sub` and the assistant as `client_id`. The API requires **both** that the scope allows reading and that Priya may access that ticket in `t_initech`. Using the tagger's token here would replace Priya's limits with access to every tenant. Keep A and B as separate clients so their grants never merge.
>
> **4.** The finder can decode the header, obtain fresh tokens with every scope registered to that client, and use them on all allowed tenants. This has been possible for up to three weeks, so treat it as a compromise.
>
> - Disable the secret now.
> - Handle tokens already issued: wait out their expiry, or use a denylist or introspection if that window is unacceptable.
> - Review token issuance and ticket access logs for unfamiliar activity.
> - Move to `private_key_jwt` and stop logging `Authorization` headers.

---

### Retention Anchors

**Core primitives**

- **Client credentials grant:** a confidential client authenticates and gets a token for itself.
- **`private_key_jwt`:** the client proves itself with a short, signed, single-use assertion instead of sending a secret.
- **Token with no end user:** its subject is software, and no person's permissions are inside it.

**Causal edges**

- No user in the flow → no user authority in the token → the API needs explicit rules for the client.
- Secret sent on each request → more places it can leak → a leak allows new tokens until disabled.
- Private key never sent → only assertions can be captured in transit logs → short `exp` and `jti` limit them.
- Registration defines the ceiling → a stolen credential reaches that ceiling, not merely what the job usually asks for.

**Boundary conditions**

- Acting for a person → use the authorization code flow.
- Browser or mobile app → it cannot keep the credential, so this grant does not apply.
- Stolen private key → assertions do not protect you.
- Disabled client → issued JWTs stay valid until expiry unless the server keeps revocation state.
- Assertion `aud` names the authorization server. Access token `aud` names the API.

**Status:** OAuth 2.1 was still an Internet-Draft, version 17, at the last check, so confirm details against its current text. [datatracker.ietf.org](https://datatracker.ietf.org/group/oauth/)

**Coming next:** this design assumed the job already holds a private key. The next unit asks how it gets one safely.
