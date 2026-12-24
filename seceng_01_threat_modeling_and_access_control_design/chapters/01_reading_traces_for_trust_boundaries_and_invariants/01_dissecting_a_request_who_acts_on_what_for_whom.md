## Dissecting a Request: Who Acts on What, for Whom

### Advance Organizer

You can already read an HTTP exchange and follow how a session cookie connects a browser to a logged-in user. This unit adds the next move: turning that exchange into **one precise sentence about who is doing what to whose thing**.

Later questions about security depend on that sentence. "Should this be allowed?" has no answer until you know what "this" is.

| Where you have been | This unit | What comes next |
| --- | --- | --- |
| Read the method, path, headers, body and status | Name the four parts of what is happening | Ask which parts the server really knows and which it was only told |

The running example is **Ledgerly**, an invented invoicing web app. Many businesses share this one app, and each sees its own invoices.

> [!question] Entry Prediction  
> It is 3 a.m. and nobody at Ledgerly or its customers is awake. A scheduled program sends `GET /api/invoices/1042`. The reply says the invoice is billed to "Rivera Cafe" and has `"org_id": 7`, which is the number for Acme Bakery.
>
> 1. Who is acting: nobody, the programmer who wrote the program, or the program?
> 2. Whose invoice is it: Rivera Cafe's or Acme Bakery's?
>
> Commit to both answers before reading on.

> [!check]- Answer & Why
>
> 1. **The program.** It sends the request under an identity of its own. The programmer may be asleep, or may have left the company, and the requests still arrive.
> 2. **Acme Bakery's.** Acme is the Ledgerly customer that created and keeps this invoice. Rivera Cafe is who Acme is billing. Its name is information *inside* Acme's invoice.
>
> If you missed either one, the rest of the unit shows the reason.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one trace

A **trace** is a written record of a request and its response. Priya works at Acme Bakery and clicks an invoice in her browser. The exchange travels over TLS; this is what the two ends see after decryption.

```http
GET /api/invoices/1042 HTTP/1.1
Host: app.ledgerly.example
Cookie: sid=k3J9xQ
Accept: application/json
```

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"id": 1042, "org_id": 7, "billed_to": "Rivera Cafe",
 "amount_due": "1250.00", "status": "open"}
```

The server also holds these records:

| Record | Contents |
| --- | --- |
| Session store | `k3J9xQ` → user 31 |
| Users | 31 = Priya, organization 7; 58 = Marco, organization 12 |
| Organizations | 7 = Acme Bakery; 12 = Birch Dental |
| Invoices | 1042 has `org_id` 7; 2001 has `org_id` 12 |

To answer the request, the server runs a parameterized query, with `$1` set to 1042:

```sql
SELECT i.id, i.org_id, o.name AS owner_name, i.billed_to, i.amount_due
FROM invoices AS i
JOIN organizations AS o ON o.id = i.org_id
WHERE i.id = $1;
```

#### Worked example: four parts, one at a time

**Step 1: Who is acting? User 31, Priya.**  
The request never says "Priya". It carries `sid=k3J9xQ`, and the session store maps that value to user 31. *Why this way:* a server never sees a person. It sees bytes, and it connects the credential in those bytes to an identity.

This identity is the **principal**: whoever or whatever a request is made as, under a name the system can tell apart from others.

**Step 2: What is being done? Reading.**  
The method is `GET` and the reply returns the invoice without changing it. *Why check both:* the method is a strong hint, but what the server code actually does settles it.

This is the **action**: the verb applied to something, such as read, create, change, delete or pay.

**Step 3: What is it being done to? Invoice 1042.**  
The path contains `1042`. *Why be this specific:* "the database" or "invoices" is too coarse. Permission to see one invoice need not include permission to see another.

This is the **asset**: the particular thing of value that the action touches. It can be data, such as an invoice, or an ability, such as sending money.

**Step 4: Whose is it? Acme Bakery's.**  
The invoice row has `org_id` 7. *Why look at the row:* ownership is recorded with the asset. The `billed_to` field names someone else, and the path does not mention an organization at all.

Acme is a **tenant**: one customer organization whose data is meant to be kept apart from that of other customers sharing the same system.

**Assembled:** *Priya reads invoice 1042, which belongs to Acme Bakery.*

#### Representational: the shape of the sentence

```mermaid
flowchart LR
    P["Principal: user 31, Priya"] -->|"Action: read"| A["Asset: invoice 1042"]
    A -->|"owned by"| T["Tenant: Acme Bakery, org 7"]
    P -->|"member of"| T
```

The diagram has two separate paths to the tenant. One starts at the asset (who owns it) and one at the principal (where she belongs). Here they meet at Acme. They do not have to.

#### Abstract: the general rule

> **A principal** (sometimes acting for another principal) **performs an action on an asset that belongs to a tenant.**

| Part | Question to ask | Where to find evidence | Easy to confuse with |
| --- | --- | --- | --- |
| Principal | As whom is this request made? | Credential in the headers, plus server records | The device, the browser, the person who wrote the program |
| Action | What happens to the asset? | Method, path, body, what the server code does | The method name alone |
| Asset | Which exact thing is touched? | IDs in the path or body, the matching records | The whole server or database |
| Tenant | Which customer organization owns that thing? | The ownership column on the asset's record | The principal's employer, a name written inside the data |

"Belongs to a tenant" applies to customer data in a shared system. A public logo file belongs to no tenant.

#### Faded example: you finish it

> [!question] Fill the gaps
>
> 
>
```http
POST /api/invoices/2001/pay HTTP/1.1
Host: app.ledgerly.example
Cookie: sid=Wm2pLd
```
>
> The session store maps `Wm2pLd` to user 58. The server code charges the stored bank account and marks the invoice as paid. Use the records table above.
>
> - Principal: ______
> - Action: **pay** (given)
> - Asset: ______
> - Tenant: ______

> [!check]- Answer & Why
>
> - **Principal:** user 58, Marco, because the session ID leads to him.
> - **Asset:** invoice 2001. The stored bank account is also an asset, since money moves out of it. One request can touch more than one.
> - **Tenant:** Birch Dental, because invoice 2001 has `org_id` 12.
>
> "Pay" comes from the effect. `POST` alone could equally mean adding a comment.

### First-Principles Mechanism & Misconceptions

#### Why all four parts are needed

Suppose Ledgerly's rules are these: members may read their own organization's invoices, only an organization's owner may delete them, and Priya is a member but not an owner. Change one part at a time:

| Principal | Action | Asset (tenant) | Result under these rules |
| --- | --- | --- | --- |
| Priya | read | 1042 (Acme) | Allowed |
| **Marco** | read | 1042 (Acme) | Refused: wrong organization |
| Priya | **delete** | 1042 (Acme) | Refused: not an owner |
| Priya | read | **2001 (Birch)** | Refused: wrong organization |

Each change flips the answer, so a description that drops a part cannot settle the question.

The sentence describes what is **attempted**, not what is **permitted**. If Marco requests invoice 1042 and receives `404 Not Found`, the four parts are still Marco, read, invoice 1042, Acme. Knowing who is asking (*authentication*) does not decide whether they may (*authorization*).

TLS does not fill in the principal either. In ordinary web use it protects the exchange in transit and lets the browser check which server it reached. It does not by itself tell the server which user is calling.

#### Misconception: "A principal is always a human at a keyboard"

> [!question] Predict  
> Priya asks an AI assistant (a program that uses a language model to choose which requests to send), "What does Rivera owe us?" The assistant sends:
>
> 
>
```http
GET /api/invoices/1042 HTTP/1.1
Host: app.ledgerly.example
Authorization: Bearer <token>
```
>
> Priya typed a question. Who is the principal sending this request?

> [!check]- Refute & Why  
> **The assistant is the acting principal, and it is acting for Priya.** She never sent this request or chose its path. Recording only "Priya" would hide that a program made the choice. Recording only "the assistant" would lose whose business it was doing.

**Repair.** A principal is an identity that requests are made as. Humans are one kind. Programs with their own identities are often called **non-human identities**.

A **token** is a string a program attaches to a request as its credential. "Bearer" means that whoever holds the string can use it. Unlike a cookie, the browser does not attach it automatically: the program adds it deliberately.

Some tokens carry a readable, signed payload. It is Base64url encoded, not encrypted, and the signature lets a server detect changes. Decoded, the assistant's payload could look like this:

```json
{
  "iss": "https://login.ledgerly.example",
  "sub": "user:31",
  "act": { "sub": "agent:billing-assistant" },
  "scope": "invoices:read",
  "iat": 1798070400,
  "exp": 1798071000
}
```

| Field | Plain meaning |
| --- | --- |
| `iss` | Which service issued the token |
| `sub` | The subject: here, the user **for whom** the work is done |
| `act.sub` | The actor: who is **doing** it |
| `scope` | Which kinds of action the token was issued for |
| `iat`, `exp` | Issue and expiry times in seconds; here, 600 seconds (10 minutes) apart |

The `act` field comes from a published standard called OAuth Token Exchange (RFC 8693). Other systems may record the same relationship differently, or not at all.

Notice that `invoices:read` names a kind of action on a kind of asset. It does **not** name invoice 1042 or Acme. You still have to find those in the request and the records.

#### The same four parts on a consent screen

A **consent screen** is the page where a user approves what an app may do for them. Suppose it says:

> Billing Assistant wants to: **View invoices** and **Pay invoices**

Read it as a set of future sentences. The assistant, acting for you, may read **or pay** invoices. Unless the system narrows the grant, that could cover every invoice you can reach. A bookkeeper who serves both Acme and Birch might be approving access that spans two tenants.

This total reach is the grant's **blast radius**: everything that could be affected through it, not just the one task you had in mind.

#### Edge cases

- **Many assets at once.** `GET /api/invoices/export` may touch every invoice of a tenant. Name the whole set, because exporting 5,000 invoices differs from reading one.
- **A misleading method.** `POST /api/invoices/search` may only read. A badly designed `GET /api/invoices/1042/mark-paid` changes data.
- **A shared key.** If five internal programs use one API key (a long secret string that identifies a caller), the server sees one principal and cannot tell the five apart from the key. If the key never expires, anyone who copied it can keep acting as that principal until someone disables it.

### Contrasting Cases

All four requests below concern Acme's invoice 1042. Compare which parts change.

| Case | What arrives | Principal | Action | Lesson |
| --- | --- | --- | --- | --- |
| A. Priya in her browser | `GET`, session cookie | user 31 | read | Human acting for herself |
| B. Nightly reminder job | `POST .../1042/reminders`, token for `svc:reminders` | the job's **service account** (an identity made for a program) | send a reminder | No human is present |
| C. Release check | `GET`, token for `ci:smoke-test` | a **CI job** (an automatic build-and-test run) | read | The developer who saved the code is not the sender |
| D. Ledgerly support | `POST .../1042/void`, Dana's session | Dana, Ledgerly staff | void (cancel) | Her organization is Ledgerly; the asset's tenant is Acme |

In all four, the asset is invoice 1042 and the tenant is Acme. **Who acts and what they do can change while ownership stays put.** Case C also deserves a second look: a test program reading a real customer's invoice is something you would want to notice.

**Non-example.** A visitor's browser sends `GET /static/logo.png` with no credential and receives Ledgerly's public logo.

- No identified principal is present. Some systems use a placeholder called "anonymous".
- The action is read, and the asset is a public file.
- No tenant owns it. Do not invent one to fill the slot.

Likewise, Rivera Cafe is **not** a tenant here. It has no space of its own in Ledgerly in this scenario; it is a name stored in Acme's invoice.

### Exit Check (Unassisted Production)

Answer from memory, in writing, before opening each block.

> [!question] 1. Mechanism recall  
> State the general sentence and its four parts. Then explain why `GET /api/invoices/1042` alone cannot give you all four.

> [!check]- Answer & Why  
> A principal performs an action on an asset that belongs to a tenant.
>
> The request line suggests the action (read) and identifies the asset (invoice 1042). It names no principal, which comes from a credential and server records. It names no tenant, which comes from the asset's ownership record. The method is also only a hint until you know what the server does.

> [!question] 2. Discrimination  
> Marco (Birch Dental) sends `GET /api/invoices/1042`. The reply is `404`. The invoice row has `org_id` 7 and `billed_to` "Birch Dental". Name all four parts.

> [!check]- Answer & Why  
> Principal: Marco. Action: read (attempted). Asset: invoice 1042. Tenant: **Acme**.
>
> Birch being billed does not make Birch the owner within Ledgerly; `org_id` records that. The `404` tells you the outcome, not a different set of parts. Whether a billed party *should* be able to see the invoice is a rule Ledgerly would have to define.

> [!question] 3. Novel transfer  
> A shared appointment system serves several clinics.
>
> 
>
```http
POST /v1/appointments/9001/cancel HTTP/1.1
Host: api.clinicbook.example
Authorization: Bearer <token>
```
>
> Decoded payload: `"sub": "user:204"`, `"act": {"sub": "agent:scheduler"}`. Records: user 204 is Noor, a receptionist at Lakeside Clinic. Appointment 9001 has `clinic_id` 3 (Lakeside Clinic) and patient "J. Ortiz". Write the full sentence.

> [!check]- Answer & Why  
> **The scheduler agent, acting for Noor, cancels appointment 9001, which belongs to Lakeside Clinic.**
>
> The agent sends the request (`act.sub`), and Noor is the one it works for (`sub`). The action is cancel, taken from the path's meaning rather than from `POST`. The patient is someone the data is about, not the tenant; the clinic is the customer organization that owns the record.

> [!question] 4. Spiral link  
> Priya is logged in to Ledgerly. Her session cookie is set with `SameSite=None`, and Ledgerly has no other CSRF defense. A page on another site makes her browser send `POST /api/invoices/1042/pay`. Which principal does the server see, and did Priya choose the action?

> [!check]- Answer & Why  
> The server sees **Priya** as the principal, because her browser attaches the session cookie automatically and the session ID maps to her. She did **not** choose to pay.
>
> This is cross-site request forgery. The principal is the identity a request arrives under, which is not proof that the person intended it. TLS would not change this, since the forged request can travel over TLS like any other.

### Retention Anchors

**Primitives**

- **Principal:** the identity a request is made as, human or not.
- **Action:** the verb that actually happens.
- **Asset:** the exact thing of value touched.
- **Tenant:** the customer organization that owns it.

**Causal links**

- Credential + server records → principal.
- Method, path, body and server behavior → action.
- Specific ID → asset → ownership record → tenant.
- Change any one part → the permission answer may change.
- Program acting for a user → record both **who did it** and **for whom**.

**Refuted**

- "A principal is always a human at a keyboard." Service accounts, CI jobs and agents act as principals too.
- "Knowing who is calling means they are allowed." Identity is one input to that decision.
- "The tenant is whoever is named in the data, or wherever the caller works." Check who owns the asset.
