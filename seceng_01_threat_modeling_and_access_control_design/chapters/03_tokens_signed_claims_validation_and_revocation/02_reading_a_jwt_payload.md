## Reading a JWT Payload

### Advance Organizer

**Where you are.** You are in the chapter on tokens, between knowing that a bearer token grants access and writing code that checks one.

**Two refreshers:**

- A **bearer token** works for whoever holds it, so a stolen copy is as usable as the original.
- **Encoding** only changes how data is written, while a **signature** lets others check who produced the data and whether it changed.

**The problem.** A billing service receives a long string with a request. Before deciding anything, it needs answers to four questions:

| Question | Why the service cares |
| --- | --- |
| Who issued this? | Is it someone I trust to vouch for callers? |
| Whom does it describe? | Which person or program is this about? |
| Who should accept it? | Was it meant for *me*? |
| Until when? | Is it still usable? |

**Two terms first.** A **JWT** (JSON Web Token, often said "jot") is a common format for such a string. An **identity provider (IdP)** is a login service, often run by another company, that authenticates callers and hands out tokens.

> [!question] Entry Prediction  
> A support engineer finds a signed JWT in a log file. They have **no keys at all**. Which of these can they do?
>
> 1. Read what is inside it.
> 2. Change the user ID and have a correctly built service accept the change.
> 3. Send it unchanged and get access.

> [!check]- Answer & Why  
> **1: Yes.** The contents are only encoded, and decoding needs no key.
>
> **2: No.** They can edit the text, but the old signature no longer matches it. A service that checks the signature rejects it.
>
> **3: Yes,** if they send it to the service it was meant for, before it expires. It is a bearer token, and the signature says nothing about who is carrying it.

### Concrete-to-Abstract Model

#### Concrete: one request

Maria, a user at the company Acme, opens an invoice. Her browser's app sends this over TLS:

```http
GET /v1/invoices/inv_301 HTTP/1.1
Host: billing.example.com
Authorization: Bearer eyJhbGciOiJFUzI1NiIs...   (shortened)
```

The full token is one line. It is broken here at its two dots:

```text
eyJhbGciOiJFUzI1NiIsInR5cCI6IkpXVCJ9
.
eyJpc3MiOiJodHRwczovL2lkcC5leGFtcGxlLmNvbSIsInN1YiI6InVfODg0MiIsImF1ZCI6Imh0dHBzOi8vYmlsbGluZy5leGFtcGxlLmNvbSIsImV4cCI6MTc5ODE5MzEwMCwidGVuYW50X2lkIjoidF9hY21lIn0
.
U0b8pyy6vULxGEbYrtZq70oJQMI7wjg3TKI14NIO4AzQQugBOvdhtb-aoKrmp8Bl_UqEkJ67WftgIF1uWEwUUg
```

These are the three parts: **header**, **payload**, and **signature**. The first two are JSON written in Base64url. You can decode them with a few lines of Python:

```python
import base64, json

def read_part(part):
    padded = part + "=" * (-len(part) % 4)   # restore padding that JWTs leave off
    return json.loads(base64.urlsafe_b64decode(padded))

# For reading only. This does NOT check the signature.
header_text, payload_text, signature_text = input("token: ").split(".")
print(read_part(header_text))
print(read_part(payload_text))
```

#### What comes out

Header, which describes how the token was signed (`ES256` names a public-key signature method):

```json
{"alg": "ES256", "typ": "JWT"}
```

Payload, which holds what the token says:

```json
{
  "iss": "https://idp.example.com",
  "sub": "u_8842",
  "aud": "https://billing.example.com",
  "exp": 1798193100,
  "tenant_id": "t_acme"
}
```

The signature is not JSON. It is raw bytes computed with the issuer's private key over the encoded header, the dot, and the encoded payload.

#### The four claims that answer the four questions

Each name and value in the payload is called a **claim**, meaning a statement the token makes.

| Claim | Name | Meaning | Watch out for |
| --- | --- | --- | --- |
| `iss` | Issuer | Who created and signed the token | Anyone can *type* any issuer. The signature check is what backs it up. |
| `sub` | Subject | Whom the token describes: a person or a program | An ID is only unique within its issuer. Identify a caller by `iss` **and** `sub`. |
| `aud` | Audience | Which service or services should accept it | It can be one string or a list of strings. A service not named must reject. |
| `exp` | Expiry | The moment the token stops being acceptable | Counted in seconds since 1970-01-01 00:00 UTC. Accept only while now < `exp`. |

`tenant_id` is an extra claim that this application and its IdP agreed on. The JWT standard defines the four names above but leaves them optional in general. A secure design should **require** all four.

#### Representational: from string to decision

```mermaid
flowchart TD
    T["Token: header . payload . signature"] --> D["Decode header and payload<br/>(no key needed)"]
    D --> U["Claimed only:<br/>attacker-controlled input"]
    U --> S{"Signature matches, using the<br/>trusted issuer's public key?"}
    S -- No --> R["Reject"]
    S -- Yes --> C{"iss trusted, aud names me,<br/>and now before exp?"}
    C -- No --> R
    C -- Yes --> V["Server-verified fact:<br/>what the issuer stated"]
    V --> A{"Is this subject allowed this<br/>action on this object?"}
    A -- No --> R
    A -- Yes --> OK["Perform the action"]
```

#### Abstract: the invariant

> A service acts on a token's claims **only if** the signature matches under a trusted issuer's key, `iss` is that issuer, `aud` names this service, and now < `exp`.

This is the line between claimed and verified. Decoding tells you what the token **claims**. Passing all the checks tells you what the issuer **said**. A request that is acted on while any one condition is false is a violation you can trace and test. The next unit turns these checks into code.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: Maria's token

The billing service receives it at **10:03:00 UTC on 25 December 2026**, which is `1798192980` in token time.

| Step | What you do | Result | Why this step |
| --- | --- | --- | --- |
| 1 | Split at the dots | 3 parts | Each part has a different job. |
| 2 | Decode parts 1 and 2 | JSON above | You need the claims in readable form. |
| 3 | Read `iss` | `idp.example.com` | It must be an issuer billing already trusts, which determines the key to check with. |
| 4 | Read `sub` | `u_8842` | This says which caller. It does not say what they may do. |
| 5 | Read `aud` | billing | It matches this service. |
| 6 | Compare `exp` with now | 1798193100 − 1798192980 = 120 | 120 seconds remain. It stops being acceptable at 10:05:00. |

**Readout:** "`idp.example.com` states that this is about `u_8842` of tenant `t_acme`, for billing only, until 10:05:00 UTC."

Treat that readout as unconfirmed until the signature has been checked.

**Why `aud` matters.** Billing now holds a copy of Maria's token. Suppose the reports service ignored `aud`. A faulty or compromised billing service could send that token to reports and act as Maria there. The audience check stops this path.

#### Faded example: a program's token

A **non-human identity** is an account used by software instead of a person. Here, a nightly export job has a **service account** and receives this payload:

```json
{
  "iss": "https://idp.example.com",
  "sub": "svc_nightly_export",
  "aud": "https://reports.example.com",
  "exp": 1798193400,
  "tenant_id": "t_acme"
}
```

> [!question] Complete the last two steps  
> Already done: the issuer is `idp.example.com`, and the subject is the program `svc_nightly_export`. Given that `1798192800` is 10:00:00 UTC:
>
> 1. Until what clock time is the token acceptable?
> 2. At 10:07 the job sends it to **billing**. The signature is good. Should billing accept it?

> [!check]- Answer & Why
>
> 1. 1798193400 − 1798192800 = 600 seconds, so it expires at **10:10:00 UTC**. At that instant and afterward it must be rejected.
> 2. **No.** It is unexpired and genuinely signed, but `aud` names reports, not billing. A genuine token can still be at the wrong service. Programs get the same checks as people.

#### Misconception repair: "It's signed, so it's safe to put secrets in it"

This is false. A signed JWT of this three-part kind is **not encrypted**.

| Protection | Stops reading? | Reveals changes? |
| --- | --- | --- |
| Base64url | No | No |
| Signature (when checked) | No | Yes |
| TLS | Yes, but only on the network connection | Yes, but only on the network connection |

Here is the failure as a trace. A developer adds `"db_password"` to the export job's token:

1. The job sends the token over TLS.
2. TLS ends at the reports service, which writes the `Authorization` header to its log.
3. Someone with log access decodes the payload without any key.
4. They now have the database password.

The token expires in minutes, but the **password keeps working** until someone changes it. The fix is to keep secrets out of the payload and carry only identifiers. A secret that was already included should be replaced.

An encrypted token format also exists (called JWE, with five parts). Do not assume a token is encrypted because it is signed.

#### Two more limits of what you just read

**Authenticated is not authorized.** Maria's valid token might accompany `GET /v1/invoices/inv_977`, an invoice belonging to another tenant. Every token check passes, and the request must still be denied. The object lookup needs an ownership predicate using the *verified* tenant:

```sql
SELECT * FROM invoices WHERE id = ? AND tenant_id = ?;
-- inv_977 from the path, t_acme from the verified token  →  no row
```

**Expiry limits the damage.** A copy leaked at 10:01 from the export job's token works for at most 9 more minutes. With `exp` set a year ahead, it behaves like a long-lived API key, which is just as risky for an internal program as for a person.

`exp` is also only an upper limit. If the job's account is disabled at 10:02, the token's text does not change. Stopping it early takes information kept on the server, which a later unit covers.

### Exit Check (Production & Transfer)

An AI support agent (a program that works by calling your APIs) uses this signed token:

```json
{
  "iss": "https://login.partner.example",
  "sub": "agent_ticket_bot",
  "aud": ["https://tickets.example.com", "https://crm.example.com"],
  "exp": 1798196400,
  "tenant_id": "t_globex",
  "crm_api_key": "ck_live_EXAMPLE"
}
```

> [!question] Explain and apply  
> The time is 10:40:00 UTC, which is `1798195200`.
>
> 1. Say who issued the token, whom it describes, which services should accept it, and how long it has left.
> 2. A stolen copy is sent to `https://payments.example.com`. What should happen?
> 3. A thief changes `tenant_id` to `t_acme` and sends it to tickets. Explain what happens and what that result depends on.
> 4. Find the design problems and propose fixes.

> [!check]- Answer & Why
>
> 1. Issuer: `login.partner.example`. Subject: the program `agent_ticket_bot` under that issuer. Audience: tickets and CRM. Time left: 1798196400 − 1798195200 = 1200 seconds, or **20 minutes**. These remain claims until verified, and each service must also trust this issuer.
> 2. **Reject.** Payments is not in the audience list.
> 3. The edit changes the signed text, so the old signature no longer matches and tickets rejects it. This depends on tickets **actually checking** the signature with the trusted issuer's key. A service that only decodes would read `t_acme` and could expose Acme's data.
> 4. **The key in the payload** is readable by anyone who gets the token, and it may outlive the token. Remove it, replace the exposed key, and have the agent use short-lived tokens for CRM. **The two-service audience** widens the blast radius (how much one leak can reach): a copy works at both services, and either service could reuse it at the other. Issue a separate token for each.

### Retention Anchors

**Core primitives**

- **Header:** how the token was signed.
- **Payload:** the claims, readable by anyone who has the token.
- **Signature:** lets a service check the issuer and detect changes.
- **`iss` / `sub` / `aud` / `exp`:** who said it / about whom / for which service / until when.

**Causal edges**

- Encoding needs no key → holders can read the payload → no secrets in it.
- The signature covers header and payload → edits are detected, **if the service checks**.
- `aud` is enforced → a token taken from one service fails at services it does not name.
- A shorter lifetime → a leaked copy is useful for less time.

**Boundary conditions**

- Decoded is not verified.
- Verified is not authorized: still check the action, the object, and the tenant.
- Unexpired does not mean the account is still enabled.
- A signature does not show that the sender is the rightful holder.
