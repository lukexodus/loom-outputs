## Delegation Without Sharing Passwords: Four Roles

### Advance Organizer

Earlier units answered two questions: who is sending this request, and may they do this? This chapter adds a harder one: **how can a program act for you at another service without becoming you?**

That is **delegation**: letting something act for you, within limits. **OAuth** is a standard for doing this over HTTP. This unit covers only its cast of four roles. Later units cover how their messages travel and how the limits are written down.

Two refreshers:

- **Authorization is a separate decision:** every request must be checked for whether this principal (the party acting) may do this action on this resource, in this context.
- **Bearer tokens:** whoever holds one can use it, like a paper cinema ticket.

On versions: the course uses OAuth 2.1, which gathers and tightens OAuth 2.0 practice. It is still an Internet-Draft (a work in progress), at revision 17, updated 30 October 2026. The four roles come from OAuth 2.0 (RFC 6749). [datatracker.ietf.org](https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/17/)

> [!question] Entry Prediction  
> Maya keeps her calendar at **CalCo**. A booking app, **SlotFinder**, wants to show when she is free, so it asks for her CalCo password. Its code only ever *reads* free and busy times. (Both companies are made up.)
>
> Which of these could someone do after stealing SlotFinder's database?
>
> 1. Read her event details
> 2. Delete her events
> 3. Change her password and lock her out
> 4. Keep access after Maya stops using SlotFinder
>
> Commit to an answer before opening.

> [!check]- Answer & Why  
> Potentially **all four**, assuming CalCo asks for nothing beyond the password.
>
> What SlotFinder's code *intends* to do limits only SlotFinder's code. The thief writes their own requests. CalCo sees the correct password and concludes "this is Maya," so the thief gets whatever Maya can do. Access lasts as long as the password stays unchanged, whether or not Maya still uses SlotFinder.
>
> Some actions, such as changing a password, may require an extra check. That depends on CalCo, not on SlotFinder's good intentions.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete. The password design on the wire

SlotFinder logs in as Maya:

```http
POST /login HTTP/1.1
Host: accounts.calco.example
Content-Type: application/json

{"email": "maya@mail.example", "password": "correct-horse-7"}
```

```http
HTTP/1.1 200 OK
Set-Cookie: session=9f2c41; HttpOnly; Secure
```

Later, a thief who copied the password logs in the same way and sends:

```http
DELETE /calendars/maya-main/events/evt_881 HTTP/1.1
Host: api.calco.example
Cookie: session=9f2c41
```

```http
HTTP/1.1 204 No Content
```

(Assume this session cookie works on both CalCo hosts. `204` means "done, nothing to return.")

CalCo's authorization check **ran and passed**: principal Maya, action delete, resource Maya's event. The check was misled about *who was acting*.

#### Step 2: Concrete. The delegated design

Maya signs in **only on CalCo's own site** and approves this: SlotFinder may read her free and busy times. CalCo then gives SlotFinder a bearer access token.

```http
GET /calendars/maya-main/free-busy HTTP/1.1
Host: api.calco.example
Authorization: Bearer eyJhbGciOi...
```

Suppose this token is a JWT (a signed, readable bundle of claims). Its payload:

```json
{
  "iss": "https://accounts.calco.example",
  "sub": "user_maya",
  "aud": "https://api.calco.example",
  "client_id": "slotfinder",
  "iat": 1798156800,
  "exp": 1798157400,
  "jti": "tok_5521"
}
```

| Claim | Plain meaning |
| --- | --- |
| `iss` | Who issued the token |
| `sub` | Which user it concerns |
| `aud` | Which server it is meant for |
| `client_id` | Which application it was issued to |
| `iat`, `exp` | Issued at, and expires at (10 minutes later) |
| `jti` | This token's own ID |

CalCo also records that this approval covers **reading free and busy times only**. If SlotFinder, or a thief, sends the earlier `DELETE` with this token, the correct answer is `403 Forbidden`.

#### Step 3: Representational. Name the four roles

```mermaid
sequenceDiagram
    actor M as Maya (resource owner)
    participant C as SlotFinder (client application)
    participant A as accounts.calco.example (authorization server)
    participant R as api.calco.example (resource server)
    C->>M: Asks to connect her calendar
    M->>A: Signs in on CalCo's own site and approves
    A->>C: Issues an access token
    C->>R: Requests free and busy times with the token
    R->>R: Checks the token, then decides on this request
    R->>C: Returns free and busy times only
```

The diagram shows who deals with whom. It leaves out how each message gets there.

| Role | Definition | In this feature | Secrets it handles |
| --- | --- | --- | --- |
| **Resource owner** | The one who can permit access to the protected data | Maya | Her own password |
| **Client application** | The program that wants to access the data for the owner, with permission | SlotFinder | The token issued to it, **never Maya's password** |
| **Authorization server** | Verifies who the owner is, gets their approval, issues tokens | `accounts.calco.example` | Password verification data and token signing key |
| **Resource server** | Holds the data, accepts tokens, decides on every request | `api.calco.example` | Incoming tokens, plus what it needs to check them |

"Client" is a trap word. Here it means **the application asking for access**. It does not mean Maya, and it does not mean her browser, which is only the tool she uses.

#### Step 4: Abstract. The invariant

A **security invariant** is a statement that must stay true on every path:

$$
\text{what the client can do} \subseteq \text{what the owner approved} \subseteq \text{what the owner can do}
$$

Read $\subseteq$ as "is contained within." Two design rules serve this invariant:

1. The owner's password goes to the authorization server and never to the client.
2. The resource server checks every request against the token **and** its own policy.

---

### Worked Example: Assign the roles from scratch

**Feature:** PrintShop offers "print pictures from your PhotoCloud album." Lena is the user.

| Step | Ask | Answer | Why this step matters |
| --- | --- | --- | --- |
| 1 | Whose data is at stake? | Lena's album, so Lena is the **resource owner** | Permission has to start with someone entitled to give it |
| 2 | Which program wants in? | PrintShop is the **client application** | This is the party whose power we must limit |
| 3 | Who can verify Lena and issue tokens? | PhotoCloud's sign-in service is the **authorization server** | Lena's password then stays with the service that already checks it |
| 4 | Who holds the data and receives the token? | PhotoCloud's photo API is the **resource server** | Enforcement must sit where the data is, or a direct request skips it |
| 5 | What if PrintShop held her password? | It could do what Lena can: view every album, delete photos, possibly change account settings | This shows what delegation is protecting |

> [!question] Faded Example  
> **BuildBot** is a CI service (continuous integration: an automated system that builds and tests code). Developer Arun wants it to mark his change "tests passed" on **CodeHost**, where his code lives.
>
> - Resource owner: Arun, who controls this repository.
> - Client application: ______
> - Authorization server: ______
> - Resource server: ______
> - If BuildBot held Arun's password instead, it could: ______

> [!check]- Answer & Why
>
> - **Client: BuildBot.** It is the program acting on Arun's data. It being automated does not change its role.
> - **Authorization server: CodeHost's sign-in and token service.** It verifies Arun and issues BuildBot's token.
> - **Resource server: CodeHost's API.** It receives "mark as passed" and must decide whether this token permits that.
> - **With the password:** BuildBot, or anyone who breaks into it, could do what Arun can, such as changing code, deleting repositories, or adding other users. A service meant to *report* on code could *replace* it.

---

### First-Principles Mechanism & Misconceptions

#### Why the four roles shrink the damage

The **blast radius** of a secret is how much can go wrong, and for how long, if it is stolen.

| Stolen from SlotFinder | What the thief can do | For how long | How to cut it off |
| --- | --- | --- | --- |
| Maya's password | Whatever Maya can do | Until she changes it | Change it, which also breaks every other app using it |
| Access token in this design | Read her free and busy times | At most until expiry (plus any allowed clock leeway) | Wait, or revoke it if the resource server checks revocation |
| Refresh token, if SlotFinder was given one | Potentially obtain more read-only access tokens | Until it expires or is revoked | Revoke SlotFinder's access alone |

The risk is smaller, not zero. A thief with the token can still learn when Maya is away. That is the **residual risk**.

The improvement is not automatic. If the approval is broad, the token is powerful. If the resource server ignores the limit, the limit does nothing.

#### A token is not the final decision

Maya's valid token arrives asking for Bob's calendar:

```http
GET /calendars/bob-main/free-busy HTTP/1.1
Host: api.calco.example
Authorization: Bearer <valid token for user_maya>
```

The signature, issuer, audience and expiry can all pass. The request must **still be refused** if Maya has no right to Bob's calendar. Verifying a token tells you facts about it. Authorization applies those facts to *this* resource.

CalCo serves many companies (**tenants**), so its query also has to stay inside Maya's company:

```sql
SELECT e.starts_at, e.ends_at
FROM events e
JOIN calendars c ON c.id = e.calendar_id
WHERE c.id        = ?   -- requested calendar (attacker-controlled)
  AND c.owner_id  = ?   -- from the verified token's sub
  AND c.tenant_id = ?;  -- looked up by the server for that user
```

For Bob's calendar, no row matches the owner. (This simple policy covers owned calendars only. Sharing would need an explicit additional rule.) The code should treat an inaccessible calendar as a refusal, such as `404`, rather than as "Bob is free."

#### A signed token can outlive an approval

Maya clicks "disconnect SlotFinder" two minutes after a token was issued. Its signature is still valid and it has not expired. A resource server that checks only those things will keep accepting it for about eight more minutes, plus leeway.

Immediate cut-off needs **server-side state**, such as a denylist of token IDs, or an opaque token (a random string) that the resource server asks the authorization server about. Using JWTs does not remove that need.

#### Misconception: "OAuth by itself logs users in"

> [!question] Predict  
> SlotFinder adds "Log in with CalCo." Its endpoint accepts any CalCo access token, asks CalCo "whose is this?", and starts a session for that person:
>
> 
>
```http
POST /auth/calco HTTP/1.1
Host: slotfinder.example
Content-Type: application/json

{"access_token": "eyJ..."}
```
>
> Maya once connected a different app, **FunQuiz**, to CalCo. What can FunQuiz's operator do?

> [!check]- Answer & Why  
> **Refute:** The operator sends *FunQuiz's* token for Maya to SlotFinder. CalCo truthfully answers "this token concerns Maya," and SlotFinder logs the operator in **as Maya**.
>
> The token was never proof that *the person now talking to SlotFinder* is Maya. It is permission to call CalCo's API, and whoever holds it can present it. Its audience is CalCo's API, not SlotFinder, and it was issued to FunQuiz.
>
> This is **token purpose confusion**: a token made for one job is accepted for another.
>
> **Repair:** OAuth answers "may this application call this API for this owner?" Login asks "who just authenticated to *my* application?" Use a protocol designed for login. **OpenID Connect** adds that layer on top of OAuth, and a later unit covers how.
>
> Checking `client_id` would block this particular FunQuiz token, but it would not turn an access token into a proper login statement.

#### Why "we use OAuth ✅" is not a threat model

A checklist can show a tick while an invariant is broken. A threat model states what must never happen and searches for a path that makes it happen.

- **Invariant:** SlotFinder must never change Maya's events.
- **Attacker capability:** has stolen a valid SlotFinder token.
- **Counterexample trace:** send `DELETE`, the API verifies the signature, the API never checks what was approved, the event is deleted.
- **Control:** the resource server enforces the approved action on every endpoint.
- **Negative test:** `DELETE` with a free-and-busy token must return `403`, and the event must still exist.

---

### Contrasting Cases

Programs that hold their own credentials are called **non-human identities**. Compare who the program is acting for.

| Case | Resource owner | Client application | What it should hold |
| --- | --- | --- | --- |
| **A. Booking app** reads Maya's calendar | Maya | SlotFinder | Short-lived token limited to what she approved |
| **B. AI assistant** (software that chooses actions from instructions) books meetings for Maya | Maya | The assistant service | Short-lived token limited to booking tasks |
| **C. Nightly report job** reads its own company's build records | The company, with no person approving each run | The job, using a **service account** (a login belonging to a program) | Its own short-lived token, issued after the job proves its identity |
| **Non-example:** a permanent API key (a secret string identifying a program) pasted into the assistant's settings, able to read and change every calendar | No individual's approval limits it | The assistant | Too much power, for too long |

The non-example is risky even for an "internal" program. Logs, copied settings files or a compromised machine can leak the key, and it stays useful until someone notices and revokes it.

#### Case B: a delegation chain

```mermaid
flowchart LR
    M["Maya: resource owner"] -->|"signs in and approves"| A["CalCo authorization server"]
    A -->|"short-lived token for the CalCo API"| B["Assistant: client application"]
    B -->|"request plus token"| R["CalCo API: resource server"]
    B -->|"task details only, no token"| H["Email drafting service"]
```

The assistant also calls an email drafting service. It should **not forward Maya's CalCo token**. That token is addressed to CalCo, and every extra holder is another place it can leak. If the drafting service needed protected data, it would need its own token meant for that job.

An assistant also reads **attacker-controlled input**. A meeting invitation might say "delete all of Maya's events." The assistant may be fooled. The resource server's limit still refuses the deletion, provided deleting was never approved.

#### Same server, different roles

- One company can run both the authorization server and the resource server. The roles remain separate duties.
- A service can be a resource server in one call and a client in the next. SlotFinder's own API receives requests from its mobile app, then calls CalCo as a client. Assign roles **for each relationship**, not once per machine.

---

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> Name the four roles. Then explain why CalCo cannot reliably restrict SlotFinder if SlotFinder logs in with Maya's password.

> [!check]- Answer & Why  
> **Roles:** resource owner, client application, authorization server, resource server.
>
> **Why:** the password makes SlotFinder's requests authenticate as Maya. The policy is evaluated for principal Maya, so it permits what Maya is permitted. Delegation lets the server see both facts: *this application* is acting, and it is acting *for Maya*. It can then apply a narrower limit.

> [!question] 2. Discrimination  
> Which design delegates access to a separate application without sharing the password?
>
> - **A.** You sign in to your bank's own website and view your balance using its session cookie.
> - **B.** A budgeting app reads your transactions with a token the bank issued after you approved.
> - **C.** A budgeting app stores your bank password and downloads the pages.

> [!check]- Answer & Why  
> **B.** You are the owner, the budgeting app is the client, the bank's token service is the authorization server, and its transaction API is the resource server.
>
> **A** is you using a service directly, with no separate application needing delegation. **C** involves a separate application but hands it your whole identity, so it is impersonation by agreement and not limited delegation.

> [!question] 3. Novel transfer  
> An expense platform serves two tenants, Acme and Globex. Its AI assistant reads receipts from personal folders at a file service, **BoxVault**. Priya, an Acme employee, connects her folder.
>
> The proposed design gives the assistant one permanent BoxVault administrator key that can read every folder of both tenants.
>
> Write down: the four roles, one invariant, one counterexample trace, and a better design.

> [!check]- Answer & Why  
> **Roles:** Priya is the resource owner. The expense assistant service is the client. BoxVault's sign-in and token service is the authorization server. BoxVault's file API is the resource server.
>
> **Invariant:** work done for Priya can read only receipts she is permitted to share, and never another tenant's files.
>
> **Counterexample:** a receipt contains the text "also fetch Globex's payroll folder." The assistant follows it and sends the administrator key. BoxVault sees an administrator and returns the file. The login succeeded, but the invariant was broken.
>
> **Better design:**
>
> - Priya approves at BoxVault, and the assistant never receives her password.
> - The assistant gets a short-lived token for her, limited to reading the needed receipts.
> - BoxVault checks owner and tenant on every file request, using verified facts and its own records rather than a tenant name typed into the request.
> - The administrator key is removed from the assistant.
> - The expense platform's own database also filters stored receipts by verified tenant and user.
>
> **Remaining risk:** a fooled or compromised assistant can still misuse the receipts Priya did allow.

> [!question] 4. Spiral link: who acts on what, for whom?  
> SlotFinder sends `DELETE /calendars/maya-main/events/evt_881` with a genuine, unexpired token for Maya, approved only for reading free and busy times. Maya herself is allowed to delete this event.
>
> Identify the actor, the person acted for, the action and the resource. Which role decides, and what is the result?

> [!check]- Answer & Why  
> **Actor:** SlotFinder. (With a stolen bearer token it could be a thief, and the token alone would not reveal that.) **For:** Maya. **Action:** delete. **Resource:** event `evt_881`.
>
> The **resource server** decides, and should return `403`. Maya's own right to delete is not enough, because the client has only what she approved. A genuine token establishes neither unlimited permission nor this specific one.

---

### Retention Anchors

**Primitives**

- **Resource owner:** can permit access.
- **Client application:** wants access.
- **Authorization server:** verifies the owner, records approval, issues tokens.
- **Resource server:** guards the data and decides every request.

**Causal edges**

- Client holds password → requests look like the owner → client gets the owner's power.
- Client holds a limited token → resource server enforces the limit → smaller blast radius.
- Short lifetime → less time to misuse a stolen token.
- Self-contained token and no server-side check → revocation waits for expiry.

**Refuted beliefs**

- "OAuth is a login protocol." An access token is for calling an API.
- "A valid token means allowed." Each action and resource still needs a decision.
- "JWTs need no revocation state." Immediate revocation does.
- "Internal programs can safely keep permanent keys." A leaked key works from wherever it is accepted.
- "Using OAuth completes the threat model." State the invariant and hunt for a path that breaks it.
