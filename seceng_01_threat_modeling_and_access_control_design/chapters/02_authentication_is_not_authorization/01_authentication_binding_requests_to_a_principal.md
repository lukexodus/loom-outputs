## Authentication: Binding Requests to a Principal

### Advance Organizer

In Chapter 1 you learned that a `user_id` typed into a request is only a **claim**. This unit answers the next question: **how does a server ever turn "I am Ana" into a server-verified fact?**

| Stage | Question | Where |
| --- | --- | --- |
| Claimed versus verified | Can I believe this value? | Chapter 1 |
| **Authentication** | **Which principal is behind this request?** | **This unit** |
| Authorization | May that principal do this? | Next unit |

Three quick refreshers:

- **Server-side session:** the server keeps a table from session ID to data, and the browser sends the ID back in a cookie automatically.
- **Hashes and signatures:** a hash is a one-way fingerprint, a signature made with a private key can be checked with the matching public key, and Base64url is only reversible formatting that hides nothing.
- **Dissecting a request:** ask who is acting, on what, and for whom.

This unit stays on the binding step. How services and software agents act on a user's behalf comes in later units.

> [!question] Entry Prediction  
> A clinic portal lives at `https://portal.clinic.example`. To log in, Ana types her password and a 6-digit code from a phone app. The code changes every 30 seconds.
>
> An email leads her to a lookalike, `https://portal-clinic.example`. She types both. The attacker's server forwards them to the real portal 3 seconds later.
>
> Does the login succeed? If it does, who ends up holding the session?

> [!check]- Answer & Why  
> It succeeds, and **the attacker holds Ana's session**. The password is correct and the code is still current. The real portal receives exactly what Ana would have sent, and neither value records *where Ana typed it*. The short lifetime only forces the attacker to be quick, which a program easily is.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one login on the wire

```http
POST /login HTTP/1.1
Host: portal.clinic.example
Content-Type: application/json

{"username":"ana@example.com","password":"(Ana's password)"}

HTTP/1.1 200 OK
Set-Cookie: sid=7Qm2xR...; Secure; HttpOnly; SameSite=Lax; Path=/

GET /appointments HTTP/1.1
Host: portal.clinic.example
Cookie: sid=7Qm2xR...
```

The last request contains no name and no password. The server knows it is Ana only because of a row it wrote during login:

| hash of sid | user_id | tenant_id | expires |
| --- | --- | --- | --- |
| `9c1f...` | 42 (Ana) | north-clinic | 17:00 |

Two new terms:

- A **credential** is what someone presents to prove an identity claim, such as a password, a code, or a cryptographic key. (Some standards use the word more narrowly, for the server's record linking an account to a login method.)
- **Authentication** is the server checking a credential and, if the check passes, tying what follows to one principal.

The username says *who you claim to be*. The credential is the *evidence*. A principal need not be a person: a build script or another service can authenticate too.

#### Representational: the chain

```mermaid
sequenceDiagram
    participant B as Ana's browser
    participant S as Portal server
    participant D as Server data
    B->>S: POST /login with username and password
    Note over S: The username is still only a claim
    S->>D: Fetch stored password hash
    S->>S: Hash the submitted password and compare
    S->>D: Delete any old session, write a new row for Ana
    S-->>B: 200 with a new sid cookie
    B->>S: GET /appointments with sid cookie
    S->>D: Look up hash of sid
    D-->>S: user 42, tenant north-clinic
    S-->>B: 200 with Ana's appointments
```

The server stores a *hash* of the password, made by a deliberately slow, per-user randomized method (Argon2id is one). It also stores a hash of the session ID, so that someone who reads a copy of the table gets no usable cookies. A fast hash is enough for the ID because it is long and random, unlike a human-chosen password.

#### In code

```python
def login(request, users, sessions):
    user = users.get(request.body["username"])          # a claim
    if user is None or not password_matches(request.body["password"], user.password_hash):
        return response(401)                            # nothing gets bound

    old_sid = request.cookies.get("sid")
    if old_sid is not None:
        sessions.pop(sha256(old_sid), None)             # retire the ID that arrived

    new_sid = random_id()                               # server-chosen, unguessable
    sessions[sha256(new_sid)] = {
        "user_id": user.id,
        "tenant_id": user.tenant_id,
        "expires": now() + EIGHT_HOURS,
    }
    return response(200, set_cookie=f"sid={new_sid}; Secure; HttpOnly; SameSite=Lax; Path=/")
```

Later requests run one lookup, and both the user and the tenant come out of it:

```sql
SELECT user_id, tenant_id FROM sessions
WHERE sid_hash = $1 AND expires_at > now();
```

A header such as `X-Tenant-ID: south-clinic` plays no part. It is still just a claim.

#### Abstract: the binding invariant

$$
\text{principal}(r) = \text{Sessions}[\,\text{hash}(\text{sid}(r))\,].\text{user}
$$

Here $r$ is a request. The formula is safe only if **every** such row satisfies three clauses:

1. **Proven:** server code wrote it only after verifying that user's credential.
2. **Secret:** only that user's client holds the session ID.
3. **Fresh:** the server generated the ID at the moment of login.

A threat is any reachable sequence of events that breaks a clause. That is what you search for when threat modeling a login: a counterexample trace, not a ticked box saying "has MFA".

### First-Principles Mechanism & Misconceptions

#### Why the session ID matters as much as the password

Each HTTP request stands alone. Resending the password every time would expose it constantly, so the server trades it **once** for a session ID. The consequence is that until the session ends, holding the ID is as good as having logged in.

Keeping the row on the server also gives you an off switch: delete it, and the cookie is useless on the next request. A later unit looks at designs that drop this row and what they give up.

#### Phishable versus phishing-resistant authenticators

**Phishing** means tricking someone into handing a secret, or approving a login, to the attacker's benefit. An **authenticator** is whatever produces the proof: your memory of a password, a code app, a security key.

The test is one question: **if the user deals with the wrong site, can that site use the result at the right one?**

- **Phishable:** yes. NIST states that passwords are not phishing-resistant. It has also held that codes typed by hand fail this test, because typing does not tie the code to the particular login session. [pages.nist.gov](https://pages.nist.gov/800-63-4/sp800-63b/authenticators)[learn.microsoft.com](https://learn.microsoft.com/compliance/anz/e8-mfa)
- **Phishing-resistant:** no, and this does not depend on the user being watchful. [nist](https://www.nist.gov/blogs/cybersecurity-insights/phishing-resistance-protecting-keys-your-kingdom)

The common phishing-resistant example is a **passkey**: a private key held by your device or password manager, with only the public key stored by the site. At login the server sends a **challenge** (a fresh random value), and the authenticator signs data that includes this, after the browser Base64url-decodes nothing secret from it:

```json
{
  "type": "webauthn.get",
  "challenge": "Jt9cXw...",
  "origin": "https://portal.clinic.example"
}
```

Two separate locks protect it:

1. The passkey is registered to a domain, and is only valid for that domain. On `portal-clinic.example`, the browser will not offer it. [nist](https://www.nist.gov/node/1732071)
2. The **browser**, not the page, fills in `origin`, and the signature covers it. The server checks the signature, the challenge, and the origin, so altering or reusing the data fails.

#### Misconception: "Any form of multi-factor authentication defeats phishing"

**Multi-factor authentication (MFA)** requires two or more different kinds of proof: something you know, have, or are.

> [!question] Predict  
> Ben uses a password plus a phone notification: "Tap Approve to sign in." He is on a lookalike site. Does the second factor stop the attacker?

> [!check]- Answer & Why  
> No. The attacker forwards the password, the **real** server sends the real notification, and Ben is expecting one because he believes he is signing in. His tap approves the attacker's attempt.

**Refute** it with the trace:

```mermaid
sequenceDiagram
    participant V as Ben
    participant F as Lookalike site (attacker)
    participant R as Real portal
    V->>F: Password
    F->>R: Same password
    R-->>V: Approve this sign-in? (sent to phone)
    V->>R: Taps Approve
    R-->>F: Session cookie bound to Ben
```

**Repair** the idea by separating two questions. MFA answers "how many things must the attacker get?" Phishing resistance answers "can what they get from a fake site be used on the real one?"

| Method | Stops a stolen password alone? | Stops a live lookalike site? |
| --- | --- | --- |
| Password + texted code | Yes | No |
| Password + app code | Yes | No |
| Password + tap to approve | Yes | No |
| Same, but Ben must enter a number shown on screen | Yes | No, the lookalike shows him the real number |
| Passkey | No password to steal | Yes |

MFA is still far better than a password alone. It just answers a different question.

#### Worked example: pre-setting a session ID

**Setup:** the portal gives every visitor a session ID before login and keeps the same ID afterwards. The attacker can run a script on `blog.clinic.example`.

| Step | What happens | Why it works |
| --- | --- | --- |
| 1 | Attacker visits the portal and receives `sid=AAA` | It is a genuine ID in the server's table |
| 2 | Attacker's blog script sets `sid=AAA; Domain=clinic.example` in Ana's browser | A subdomain can set a cookie for the parent domain |
| 3 | Ana, who had no portal cookie yet, visits and sends `sid=AAA` | Cookies are sent automatically |
| 4 | Ana logs in with a **passkey** | Every check passes on the real origin |
| 5 | Server marks `AAA` as Ana | The **fresh** clause is now broken |
| 6 | Attacker sends `Cookie: sid=AAA` | The attacker never had to read anything |

`HttpOnly` does not help, because the attacker already *knows* the value. This attack is called **session fixation**. The strong authenticator did its job, and the binding was still wrong.

The fix is **session rotation at login**: at step 5, delete `AAA`, issue a new ID, and send it only in the response to Ana's login. The attacker is left with a dead value. OWASP guidance calls for renewing the ID at login, and also at later changes in the session's level of access, such as after a second factor. [drupal](https://www.drupal.org/node/2631220)

```mermaid
stateDiagram-v2
    [*] --> Anonymous : first visit, ID A
    Anonymous --> Authenticated : credential verified / delete A, issue B
    Authenticated --> Ended : logout or expiry / delete B
    Ended --> [*]
```

The transition you must reject is "A becomes authenticated."

#### Faded example: stealing a long-lived key

A build server that deploys your software (often called **CI**) calls an internal service with `X-API-Key: k_9f3...`. An **API key** is a long secret string that identifies a program. This one never expires. A debug log records request headers, and a contractor who can read logs copies the key.

> [!question] Fill in the blanks
>
> 1. The credential here is ______.
> 2. A request from the contractor's laptop with this key is bound to the principal ______.
> 3. To get it, the attacker had to phish ______.
> 4. The access lasts until ______.
> 5. "The service is internal only" changes answer 2: yes or no?

> [!check]- Answer & Why
>
> 1. The key string itself.
> 2. **The CI system.** The service sees valid evidence and cannot tell who is typing.
> 3. **Nobody.** Stealing and phishing are different routes to the same result.
> 4. Someone notices and revokes the key.
> 5. **No.** An internal network limits who can *reach* the service, not whom the service *believes*. Anyone inside with the key is the CI system. A key that never expires turns one old log line into lasting access.

#### What each piece gives an attacker

| Piece | If phished | If stolen (copied from where it lives) | If pre-set by the attacker |
| --- | --- | --- | --- |
| Password | Works at the real site | Works until changed | A default password they already know lets them in |
| One-time code | Works if forwarded quickly | The app's underlying secret lets them make codes | Not the usual route |
| Passkey private key | A lookalike gets nothing usable | Harder, but a compromised device or sync account exposes it | Adding *their* passkey to Ana's account gives lasting access |
| Session ID before login | Not the usual route | Harmless **if rotated** | Becomes Ana's session if not rotated |
| Session ID after login | Ana could be talked into copying it out | Acts as Ana until deleted or expired | Ana ends up working inside *their* account |
| API key | A person can be tricked into pasting it | Acts as that program until revoked | Not the usual route |

#### Boundary conditions

- **A passkey protects the login, not the session.** Malware can copy the cookie afterwards. With XSS, `HttpOnly` stops a script reading the cookie, but the script can still send requests that carry it.
- **The weakest way in sets the level.** If "email me a code instead" still exists, the lookalike simply asks for the code. Account recovery counts too.
- **Rotation does not stop a planted logged-in session.** Naming the cookie `__Host-sid` helps: browsers then refuse a version set with `Domain`, which blocks the subdomain trick.
- **Login is not permission.** It establishes "this is Ana", not "Ana may open record 88". That is the next unit.

### Contrasting Cases

| Case | Authentication happens? | Survives a lookalike site? | Remaining weakness |
| --- | --- | --- | --- |
| A. Password + app code, ID rotated | Yes | No | Live forwarding |
| B. Passkey only, ID rotated, no weaker fallback | Yes | Yes | Theft after login |
| C. Build server with a permanent API key | Yes, of a program | No login page to imitate | Copied key works until revoked |
| D. Passkey, ID **not** rotated | Yes | Yes | Session fixation |

**Non-example:** the portal's API passes `X-User-ID: 42` to a records service.

```mermaid
flowchart LR
    B["Ana's browser"] -->|"sid cookie"| A["Portal API"]
    A -->|"API key plus X-User-ID 42"| R["Records service"]
    X["Anyone who can reach the service"] -.->|"X-User-ID 42 only"| R
```

A header containing `42` is a name with no evidence, so it is **not authentication**. The records service must first verify the API's own credential. Even then, "user 42" is the API's statement about the user, not something the records service checked itself. If it accepts the dotted arrow, anyone who reaches it can be anyone.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, trace how a password typed once causes a later request with no password to be treated as Ana. Why must the session ID change at login?

> [!check]- Answer & Why  
> The server checks the password against its stored hash, generates a new random ID, records that this ID means Ana, and sends it as a cookie. Later requests carry the cookie and the server looks up the row. The ID must change because anyone who knew the earlier value, including someone who planted it, would otherwise hold an authenticated session.

> [!question] 2. Discrimination  
> Which of these are phishing-resistant? (a) a texted code, (b) a 20-character password filled in by a password manager, (c) a tap-to-approve prompt, (d) a passkey.

> [!check]- Answer & Why  
> Only **(d)**. A password manager that refuses to autofill on the wrong domain is a useful warning, but Ana can still copy and paste the password, and whatever she pastes works on the real site. (a) and (c) can both be driven by a lookalike in real time. Length defends against guessing, not against being handed over.

> [!question] 3. Novel transfer  
> A property-management app serves several landlord companies (tenants in the database sense):
>
> - Staff log in with a passkey, or "email me a 6-digit code" if the passkey is unavailable.
> - The session ID may arrive as `?sid=...` in a link, and it stays the same after login.
> - The company to show is read from `company_id` in the request body.
>
> Find the ways a request gets bound to the wrong principal or company. Give one attack trace and a fix for each.

> [!check]- Answer & Why
>
> 1. **Fixation:** the attacker sends a staff member a link containing `?sid=AAA`. She logs in, and `AAA` becomes her. *Fix:* rotate at login and accept the ID only from the cookie. IDs in addresses also leak through history and logs.
> 2. **Phishable fallback:** a lookalike says the passkey failed, triggers the emailed code, and forwards what she types. *Fix:* require a second registered passkey or an equally strong recovery route. If the business keeps the code, record the phishing exposure as residual risk.
> 3. **Claimed company:** a correctly logged-in user from company A sends `company_id` for company B. The person is verified, but the company is not. *Fix:* take it from the session row, filled at login from the server's own records.
>
> A passkey addresses none of 1 or 3, and the fallback undoes it for 2.

> [!question] 4. Spiral link  
> A request has `Cookie: sid=K`, header `X-User-ID: 7`, and body `{"tenant_id":"acme"}`. Which values are attacker-controlled? Where do the verified facts come from? Does `HttpOnly` prevent phishing or fixation?

> [!check]- Answer & Why  
> **All three** request values are attacker-controlled, since a client can send anything. `K` is useful only because the server looks it up, and the verified user and tenant come from that row, not from the header or body. `HttpOnly` prevents neither phishing nor fixation. It only stops page scripts from reading the cookie.

### Retention Anchors

**Primitives**

- **Credential:** evidence for an identity claim.
- **Authentication:** verifying that evidence and binding requests to one principal.
- **Phishing-resistant:** what a fake site obtains cannot be used at the real one.
- **Rotation:** at login, kill the old session ID and issue a new one.

**Causal edges**

- Credential verified → new session row → cookie → later requests attributed to that principal.
- Output can be moved between sites → a lookalike can forward it → the attacker gets the session.
- ID kept across login → whoever planted it becomes the victim.
- ID or API key copied → attacker is believed until it expires or is revoked.

**Refuted**

- "MFA defeats phishing." Only phishing-resistant methods do.
- "A passkey secures the account." Sessions, fallbacks, and recovery still need their own analysis.
- "Internal keys can live forever." Location does not change whom a copied key identifies.
- "Logged in means allowed." That is a separate question.
