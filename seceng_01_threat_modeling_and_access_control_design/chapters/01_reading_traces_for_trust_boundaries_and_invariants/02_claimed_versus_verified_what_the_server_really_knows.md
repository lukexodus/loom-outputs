## Claimed Versus Verified: What the Server Really Knows

### Advance Organizer

In the last unit (ch01.it01) you picked out the **principal** (who acts), the **action**, the **asset** (what is acted on), and the **tenant** (which customer organization it belongs to). This unit asks the next question about each of them: **how does the server know that?**

A request can say anything. A server that believes the wrong part of it will hand one company's records to another, even with HTTPS, logins, and safe database queries all in place. The next unit applies the same habit to requests that pass through several services.

You already have two tools from ch00.it06. Encoding can be reversed or redone by anyone, and a plain hash can be computed by anyone. A MAC (message authentication code) needs a shared secret key, and a public-key signature needs a private key.

---

> [!question] Entry Prediction  
> An invoicing app serves two companies: Acme (tenant `7`) and Birch (tenant `12`). Mina works at Acme. Her browser sends this over HTTPS:
>
> 
>
```http
POST /api/invoices/search HTTP/1.1
Host: app.example.com
Cookie: sid=9f2c...
Content-Type: application/json

{"tenant_id": 7, "status": "unpaid"}
```
>
> The server runs:
>
> 
>
```python
def search(request):
    session = sessions.get(request.cookies.get("sid"))
    if session is None:
        return 401, None
    rows = db.all(
        "SELECT id, amount FROM invoices WHERE tenant_id = ? AND status = ?",
        (request.json["tenant_id"], request.json["status"]))
    return 200, rows
```
>
> Mina resends the request with `7` changed to `12`. **Predict the status code and whose rows come back.** Commit before opening the answer.

> [!check]- Answer & Why  
> **200, with Birch's unpaid invoices.**
>
> - The session check passes, because Mina's cookie is real.
> - HTTPS works as designed. It protects the message on the way, and Mina is the one writing it.
> - The parameterized query works as designed. `12` is treated as a number, not as SQL code.
>
> No line asks whether *this user* may see tenant `12`. The server checked one value (`sid`) and then believed a different one (`tenant_id`).

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a note versus a record

Think of a hotel desk. A guest says, "I'm in room 512, charge it there." The sentence tells the clerk what the guest *wants*. Whether that room is theirs comes from the hotel's own register, which the guest cannot write in.

The search code above charged the room on the guest's word.

#### Three ideas

**1. Attacker-controlled input** is any value the sender can choose or change. In an HTTP request that means the method, path, query string, every header, every cookie, and the body.

"Attacker" here just means a caller who sends something you did not intend. It can be a paying, logged-in customer such as Mina.

**2. A server-verified fact** is a statement the server has established by running a check that relies on something the caller cannot choose, such as the server's own records or a secret key. If you cannot name the check, the value is still only **claimed**.

**3. A source of authority** is what the server consults to decide that this principal may do this action on this asset. Examples are a membership table that only controlled server code can change, or a signed statement from an issuer the server has deliberately decided to accept for that purpose.

These answer different questions:

| Question | Answered by | In the invoice app |
| --- | --- | --- |
| What is being asked? | Claimed values | "Show tenant 12's unpaid invoices" |
| What has been established? | A check | "This session belongs to user 31" |
| Is it allowed? | The source of authority | The `memberships` table says user 31 belongs to tenant 7 |

Knowing who is calling does not settle what they may do. The original code answered the second question and skipped the third.

#### Worked example: mark every value, then repair

A new request asks for a single invoice:

```http
GET /api/invoices/42?tenant_id=7 HTTP/1.1
Cookie: sid=9f2c...
```

**Step 1. Start by marking everything claimed.** The reason: all of these bytes were written by the sender. A value earns "verified" only through a check.

**Step 2. Run the check on `sid`.** The server looks it up in its session store (a server-side table of the session IDs it has issued). A made-up ID finds nothing. A match gives a verified fact: *this request carries an ID the server issued, and the server's record links it to user 31.*

**Step 3. Treat `42` as a choice.** It says which invoice the caller wants. That is fine, but it proves nothing about ownership.

**Step 4. Decide from records.** Join the invoice to the user's memberships, so a row appears only if the two really are connected.

```python
def get_invoice(request, invoice_id):
    session = sessions.get(request.cookies.get("sid"))
    if session is None:
        return 401, None
    row = db.one(
        """SELECT invoices.id, invoices.amount
           FROM invoices
           JOIN memberships ON memberships.tenant_id = invoices.tenant_id
           WHERE invoices.id = ? AND memberships.user_id = ?""",
        (invoice_id, session.user_id))
    if row is None:
        return 404, None
    return 200, row
```

**Step 5. Drop `tenant_id` from the decision.** The server can derive the tenant from records, so the caller's version adds nothing. Code that never reads it cannot be fooled by it.

The `404` is deliberate: it does not tell an outsider whether invoice 42 exists. This example assumes every member of a tenant may view all of that tenant's invoices.

| Value | Status | Check | If the caller changes it, they gain... |
| --- | --- | --- | --- |
| `sid` | Claimed, then verified | Session store lookup | Nothing, unless they hold another person's valid ID |
| `42` | Claimed (a choice) | Join limits it to the user's tenant | Only other invoices they may already view |
| `tenant_id=7` | Claimed, ignored | None needed | Nothing |
| `user_id` = 31 | Verified | Read from the server's session record | Not sent by the caller, so cannot be edited |

#### Representational: where each fact comes from

```mermaid
flowchart TD
    REQ["Request from caller: every value is claimed"]
    REQ -->|sid| C1{"Check: is sid in the session store?"}
    SS[("Session store: written by server")] --> C1
    C1 -->|no| X1["401"]
    C1 -->|yes| F1["Verified fact: user_id is 31"]
    F1 --> C2{"Check: does this user's tenant own the invoice?"}
    REQ -->|invoice id as a choice| C2
    DB[("memberships and invoices: source of authority")] --> C2
    C2 -->|no row| X2["404"]
    C2 -->|row found| OK["200 with invoice"]
```

#### Abstract: the rule

> For every value a permission decision reads, either **name the check that verified it**, or show that **the decision stays correct whatever the caller puts there**.

In short, a claimed value may say what the caller *wants*. It may never say what the caller is *allowed*.

---

### First-Principles Mechanism & Misconceptions

#### Why everything starts as claimed

The server does not receive a browser, a button, or your JavaScript. It receives a message. Any program that can open a connection can write that message.

Your frontend (the part of the app running in the browser) runs on the caller's machine. The caller can read it, change it, or skip it entirely.

#### Misconception: "Our own frontend set it, so we can trust it"

> [!question] Predict  
> Your page never shows ordinary users a delete button. When an administrator deletes, your JavaScript adds the header `X-User-Role: admin`. The server deletes only if that header says `admin`. Can Mina, an ordinary member, delete something? Why or why not?

> [!check]- Answer & Why  
> **Yes.** She does not need the button. She can send the request herself with `curl`, a command-line program that sends whatever HTTP request you type:
>
> 
>
```bash
curl -X DELETE https://app.example.com/api/invoices/42 \
  -H 'Cookie: sid=9f2c...' \
  -H 'X-User-Role: admin'
```
>
> Her browser's developer tools (built-in panels for inspecting pages and requests) show her the cookie and the request format.

**Refute.** The `if` in the server code is a guard condition, but it reads a value written by the very person it is meant to stop. The same is true of a **hidden field** (a form input that the page does not display). "Hidden" describes the screen, not who can edit the value.

**Repair.** Take only the identity from a checked source (the session), then read the role from the server's records:

```python
member = db.one(
    "SELECT role FROM memberships WHERE user_id = ? AND tenant_id = "
    "(SELECT tenant_id FROM invoices WHERE id = ?)",
    (session.user_id, invoice_id))
if member is None or member.role != "admin":
    return 403, None
```

Familiar protections do not change this:

- **HTTPS (TLS)** protects the exchange from others on the network. The caller is one of its two ends.
- **CORS and the same-origin policy** are enforced by browsers to restrict web pages. `curl` is not a web page.
- **HttpOnly** stops page scripts from reading a cookie. The person who owns the browser can still see and resend it.

#### What a check does and does not prove

A check establishes one specific statement and nothing more.

| Check | What it establishes | What it leaves open |
| --- | --- | --- |
| Session lookup | The sender holds an ID this server issued | Whether the real user is at the keyboard or meant to send this (recall XSS and CSRF) |
| MAC | A holder of the shared key produced the covered bytes | Whether the contents are permitted |
| Public-key signature | A holder of the private key signed the covered bytes | Whether the contents are still true today |
| Plain hash | The bytes match the hash | Who made either one |
| Parameterized query | The value is handled as data, not SQL | Whether the caller may use that value |
| "Is it an integer?" | The value has the right shape | Whose it is |

#### Two boundary conditions

**Storing a claim does not verify it.** Suppose a profile page lets users save any JSON fields to their own user row, including `role`. The server later reads `role` from its database. The value came from the server's storage, but the caller wrote it, so it is still a claim. Ask **who can write here, and after what check?**

**A check covers only what it was computed over.** A MAC over the body says nothing about the path or headers. A signed note saying `role: admin` keeps a valid signature after the person loses that role. The signature shows who wrote it, not that it is current.

---

### Contrasting Cases

Here are callers that are not all people. A **CI job** is an automated program that builds and releases software.

```http
POST /api/deploys HTTP/1.1
X-Project: web
X-Body-MAC: 7d0a...
Content-Type: application/json

{"environment": "production", "commit": "a1b9"}
```

The server uses `X-Project` to pick a key, then recomputes the MAC over the body. A claimed value may **select which check to run** when a false claim makes that check fail. Someone without the `web` key cannot produce the matching MAC.

| Case | What arrives | Check | Verified fact | Where permission must come from |
| --- | --- | --- | --- | --- |
| **A. Shop checkout** | Hidden fields `item=5`, `price=20` | Session lookup | Which user is buying | Price from the `products` table; ignore the sent price |
| **B. CI deploy** | Project name, body, MAC | Recompute MAC with that project's key | A holder of the `web` key sent this body | A server table saying whether `web` may deploy to `production` |
| **C. Forwarded identity** | A gateway (a server that relays requests inward) adds `X-User-Id: 31` and a MAC over it | Recompute MAC with the gateway's key | The gateway stated user 31 | Records for user 31 |
| **Non-example** | `X-User-Id: 31` with no MAC or other check of the sender | None | **Nothing** | Cannot decide safely |

Case B shows that **genuine is not the same as permitted**. The MAC shows the job really asked for `production`. It does not show the job may have it.

In case C, the header's name and origin story are not the check. If the receiving server cannot tell the gateway's header from one typed by an outsider, you have the non-example. A real design must also handle old messages being sent again, which a MAC over a user ID alone does not prevent.

#### A second non-example: it only looks protected

```http
Cookie: prefs=eyJyb2xlIjoibWVtYmVyIn0
```

This looks scrambled, but it is base64url for `{"role":"member"}`. Anyone can replace it with `eyJyb2xlIjoiYWRtaW4ifQ`, which encodes `{"role":"admin"}`. Encoding changes how a value looks, not who can choose it.

#### Faded example: your turn

A support worker issues a refund through a web form. `refund_limit` is a hidden field.

```http
POST /api/refunds HTTP/1.1
Cookie: sid=41aa...
Content-Type: application/x-www-form-urlencoded

order_id=880&refund_limit=50&amount=40
```

```python
# after a successful session lookup
if int(form["amount"]) > int(form["refund_limit"]):
    return 403, None
issue_refund(form["order_id"], form["amount"])
```

> [!question] Complete the table  
> The first row is done. Fill in the other three, then say what the server should read instead.
>
| Value | Status and check | Caller gains by changing it |
| --- | --- | --- |
| `sid` | Verified by session lookup | Nothing without another valid ID |
| `refund_limit` | ? | ? |
| `order_id` | ? | ? |
| `amount` | ? | ? |

> [!check]- Answer & Why
>
| Value | Status and check | Caller gains by changing it |
| --- | --- | --- |
| `refund_limit` | Claimed, no check | Any limit, so any refund size |
| `order_id` | Claimed choice, no ownership check | Refunds on other orders, including other tenants' |
| `amount` | Claimed choice, compared only with another claim | Any amount, once the limit is raised |
>
> **Repair:**
>
> 1. Read the worker's refund limit from server records, using the user ID in the session.
> 2. Fetch the order only if it belongs to the worker's tenant.
> 3. Require `amount` to be above zero and no more than both the limit and what remains refundable on that order.
>
> **Why:** `order_id` and `amount` are legitimately the caller's choices, so they stay in the request. The limits on those choices must come from somewhere the caller cannot write. Comparing one claim with another claim restrains nobody who controls both.

---

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Define attacker-controlled input, server-verified fact, and source of authority. Why can a value be verified and still not permit the action?

> [!check]- Answer & Why
>
> - **Attacker-controlled input:** a value the sender can choose or change.
> - **Server-verified fact:** a statement established by a named check that relies on something the caller cannot choose.
> - **Source of authority:** what the server consults to decide whether this principal may do this action on this asset.
>
> Verification establishes that something is so, such as who sent the bytes. Permission is a separate decision. A verified user 31 asking for another tenant's invoice is still not allowed to see it.

> [!question] 2. Discrimination  
> Which of these gives the server a tenant value it can rely on for a permission decision?
>
> - (a) `X-Tenant: 7`, added by your frontend and sent over HTTPS
> - (b) `tenant_id` in the server's session record, copied at login from the `memberships` table
> - (c) Cookie `tenant=Nw`, the base64url form of `7`
> - (d) `tenant_id` from the body, confirmed to be a positive integer
> - (e) `tenant_id` in the server's session record, copied at login from a form field

> [!check]- Answer & Why  
> **Only (b).**
>
> - (a) HTTPS protects delivery, not truthfulness.
> - (c) Anyone can encode a different number.
> - (d) A shape check does not establish membership.
> - (e) Saving a claim on the server does not verify it.
>
> (b) and (e) look identical at the moment of reading. The difference is where the value came from. Even (b) can go out of date if Mina's membership is removed while her session stays active, so the server must end or update that session, or re-read the records.

> [!question] 3. Novel transfer  
> An **agent** (a program that takes actions for a person) sends this. The server recomputes the MAC with the key for `helper-3`, and it matches.
>
> 
>
```http
POST /api/exports HTTP/1.1
X-Agent-Id: helper-3
X-Body-MAC: 5be1...
Content-Type: application/json

{"on_behalf_of": 31, "tenant_id": 12, "report": "all-invoices"}
```
>
> What is verified? What is still claimed? What could a faulty or manipulated agent gain? What should the server consult?

> [!check]- Answer & Why  
> **Verified:** a holder of `helper-3`'s key produced this body, and it was not altered afterward.
>
> **Still claimed:** that user 31 permitted this, and that tenant `12` is one the agent or user may access. The MAC makes these the agent's *genuine statements*, not established facts.
>
> **Gain:** by naming another user or tenant, the agent could export any company's invoices if the server believes the body.
>
> **Consult:**
>
> 1. A server record, created through user 31's own checked approval, saying `helper-3` may export for user 31.
> 2. The `memberships` records, to find user 31's tenant and whether that user may export. User 31 is Mina in tenant 7, so this request for `12` should be refused.
>
> **Why:** an agent acting for someone should not get more than both the approval and that person's own permissions allow. A stored approval still does not prove Mina asked for this particular export today. It only shows what she permitted.

> [!question] 4. Spiral link (ch00.it01 and ch00.it06)  
> A teammate says: "The price is safe. We send it over HTTPS with a SHA-256 hash of the body, and the server checks the hash." Explain what a buyer can do and what to change.

> [!check]- Answer & Why  
> The buyer can change the price, compute a new SHA-256 hash of the changed body, and send both over their own HTTPS connection. The hash matches.
>
> A plain hash involves no secret, and HTTPS does not restrain the sender. The server should look up the price by item ID in its own records. Putting a MAC key in the frontend would not help either, because the buyer could extract it.

---

### Retention Anchors

**Primitives**

- **Attacker-controlled input:** anything the sender can choose.
- **Server-verified fact:** a statement plus the check that established it.
- **Source of authority:** what decides permission, outside the caller's ability to write.

**Causal edges**

- Sender writes the message → every value arrives claimed.
- A named check succeeds → one specific fact is verified, and no more.
- A permission decision reads a claim → changing the claim can change the decision.
- Permission comes from records the caller cannot write → editing the request grants nothing extra.

**Refuted**

- "Our frontend set it." The caller controls the frontend and can bypass it.
- "It came over HTTPS." Protected in transit is not the same as true.
- "It's encoded or hashed." Anyone can redo both.
- "The user is logged in." Identity is not permission.
- "It's in our database" or "it's signed." Ask who wrote it and what that proves.

**One question to carry forward:** *What would the caller gain by changing this, and what stops them?*
