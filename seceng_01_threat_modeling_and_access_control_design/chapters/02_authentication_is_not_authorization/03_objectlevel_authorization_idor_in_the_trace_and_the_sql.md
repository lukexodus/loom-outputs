## Object-Level Authorization: IDOR in the Trace and the SQL

### Advance Organizer

**Where you are:** Chapter 2 of 10, "Authentication Is Not Authorization," unit 17 of 75.

**What you already have:**

- **Authorization is a separate decision (ch02.it02):** after the server knows who is calling, it must still decide whether this *subject* may do this *action* on this *resource* in this *context*, and the default answer is no.
- **SQL filters and joins (ch00.it05):** `WHERE` keeps only matching rows, `JOIN` connects rows through keys, and a parameterized query passes values separately from the SQL text.
- **Counterexample traces (ch01.it05):** you show that a rule can be broken by writing the exact request sequence that breaks it.

**The problem this unit solves:** an application holds many customers' records in one table. A logged-in user changes one number in a request. What stops the server from handing over another customer's record?

A *multi-tenant* database is one shared by several separate customer organizations (**tenants**). This unit uses an invoicing service with two of them.

**users**

| id | name | tenant_id |
| --- | --- | --- |
| 101 | Alice | 7 (Acme) |
| 202 | Bob | 9 (Birch) |

**invoices**

| id | tenant_id | customer_name | total_cents | status |
| --- | --- | --- | --- | --- |
| 1041 | 7 | Northwind | 125000 | open |
| 1042 | 9 | Globex | 980000 | open |
| 1043 | 7 | Initech | 40000 | open |

The policy: **a user may access only their own tenant's invoices.**

> [!question] Entry Prediction  
> A **handler** is the server function that runs for one kind of request. Here is the handler for reading an invoice:
>
> 
>
```python
def get_invoice(request):
    user = session_user(request)      # looks up the session ID from the cookie
    if user is None:
        return 401                    # 401 = "you are not logged in"
    row = db.one(
        "SELECT id, tenant_id, customer_name, total_cents "
        "FROM invoices WHERE id = :invoice_id",
        invoice_id=request.path_id)
    if row is None:
        return 404                    # 404 = "not found"
    return 200, row                   # 200 = success
```
>
> Alice is logged in and sends:
>
> 
>
```http
GET /api/invoices/1042 HTTP/1.1
Host: billing.example
Cookie: session=s_alice_8f2c
```
>
> Write down the status code and the customer name in the response, if any. Then name the line that caused that result.

> [!check]- Answer & Why  
> **200, Globex**, which is Birch's invoice.
>
> 
>
```http
HTTP/1.1 200 OK
Content-Type: application/json

{"id": 1042, "tenant_id": 9, "customer_name": "Globex", "total_cents": 980000}
```
>
> **Why:** the login check passes because Alice really is Alice. The query then asks only "which row has id 1042?" Nothing in it mentions Alice or tenant 7, so the database has no way to leave out Birch's row. The cause is the `WHERE` clause, which is missing a condition.

### Concrete-to-Abstract Model

#### Change one ID, predict the row

Alice controls the number in the path. She can type any value, whether or not the web page ever showed it to her. This makes it **attacker-controlled input**.

| Alice requests | Row belongs to | Current handler returns | Required result |
| --- | --- | --- | --- |
| 1041 | Acme (7) | Northwind | Northwind |
| 1042 | Birch (9) | **Globex** | refused |
| 1043 | Acme (7) | Initech | Initech |
| 9999 | no one | 404 | 404 |

#### Naming what went wrong

An **object** here means one particular record, such as invoice 1042.

**Object-level authorization** is the authorization decision made about *that particular record*: may this principal perform this action on this object? "Alice may read invoices" is not enough. The question is whether she may read **invoice 1042**.

An **insecure direct object reference (IDOR)** is the flaw where the server takes a record's identifier from the request and uses it to reach the record without making that decision. It is also called **BOLA**, *broken object level authorization*, the name used in the OWASP API Security Top 10 (a widely used list of web API risks).

Using an ID in a URL is normal. The flaw is **trusting the ID as if possessing it were permission**.

#### The repair: an ownership predicate

A **predicate** is a condition that is true or false for each row. An **ownership predicate** is a predicate that ties the requested record to a **server-verified fact** about who is asking.

```sql
SELECT id, tenant_id, customer_name, total_cents
FROM invoices
WHERE id = :invoice_id                  -- from the request: which record is wanted
  AND tenant_id = :session_tenant_id;   -- from the server: whose records are allowed
```

For Alice requesting 1042, the database looks for a row with `id = 1042 AND tenant_id = 7`. No row satisfies both, so the handler returns 404.

Returning 404 for "exists but is not yours" is a deliberate choice here. It matches the answer for 9999, so the response does not reveal which invoice numbers exist.

#### The structure

```mermaid
flowchart LR
    subgraph C["Sent by the client: untrusted"]
        ID["Path ID: 1042"]
        CK["Cookie: session ID"]
    end
    subgraph S["Inside the server's trust boundary"]
        SL["Session lookup"]
        T["Verified tenant: 7"]
        Q["Query with both conditions"]
        DB[("invoices")]
    end
    CK --> SL
    SL --> T
    T -->|"limits which rows are allowed"| Q
    ID -->|"says which row is wanted"| Q
    DB --> Q
    Q -->|"no matching row"| R["404 Not Found"]
```

The two inputs to the query have different jobs. The ID **selects**. The verified tenant **restricts**.

#### The invariant

> **On every route, every record that is read, created, changed, or deleted for a principal belongs to a tenant that the server has verified the principal may act for.**

The **violation condition** is any response or database change that touches another tenant's record. This is what threat modeling produces: a rule that must hold, and a search for a request that breaks it. Ticking "IDOR reviewed" on a form does not tell you whether request 1042 returns Globex. A trace does.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: records that have no tenant column

Invoices contain line items:

| invoice_lines.id | invoice_id | description | amount_cents |
| --- | --- | --- | --- |
| 5001 | 1041 | Consulting | 125000 |
| 5002 | 1042 | Licenses | 900000 |
| 5003 | 1042 | Support | 80000 |
| 5004 | 1043 | Training | 40000 |

The route `GET /api/invoices/{id}/lines` currently runs:

```sql
SELECT id, description, amount_cents
FROM invoice_lines
WHERE invoice_id = :invoice_id;
```

**Step 1. State the rule for this data.** Alice may see a line only if its invoice belongs to tenant 7.  
*Why:* without a stated rule, you cannot say which result is wrong.

**Step 2. Separate the inputs.** `invoice_id` comes from the path, so the client chooses it. The tenant comes from session → user → `tenant_id`, so the server establishes it.  
*Why:* only the second kind of value can restrict access.

**Step 3. Write the counterexample trace.**

1. Alice logs in and receives a session.
2. Alice sends `GET /api/invoices/1042/lines`.
3. The server returns lines 5002 and 5003, which are Birch's.

*Why:* this demonstrates that the violation is reachable and gives you something to replay after the fix.

**Step 4. Find the ownership path.** `invoice_lines` has no `tenant_id`. Ownership is reached through `invoice_lines.invoice_id → invoices.id → invoices.tenant_id`.  
*Why:* a child record inherits its owner from its parent, so the query must follow that link.

**Step 5. Put the path and the predicate in the query.**

```sql
SELECT l.id, l.description, l.amount_cents
FROM invoice_lines AS l
JOIN invoices AS i ON i.id = l.invoice_id
WHERE l.invoice_id = :invoice_id
  AND i.tenant_id = :session_tenant_id;
```

*Why:* the `JOIN` brings the owner next to each line, and the last condition discards lines with the wrong owner.

**Step 6. Replay both cases.** For 1042, the joined rows have tenant 9, so the result is empty. For 1041, line 5001 is still returned.  
*Why:* a fix must block the attack and keep legitimate use working.

An empty list is a reasonable response for 1042. It looks the same as a missing invoice or an invoice with no lines, so it reveals nothing.

#### Faded practice: a write

> [!question] Complete the query  
> `POST /api/invoices/{id}/void` cancels an invoice. Alice sends it with ID 1042. Fill in the blank, state where its value comes from, and decide what the server returns if no row changes.
>
> 
>
```sql
UPDATE invoices
SET status = 'void'
WHERE id = :invoice_id
  AND ____________________;
```

> [!check]- Answer & Why
>
> 
>
```sql
  AND tenant_id = :session_tenant_id;
```
>
> The value comes from the server's session and user records. It must not come from the path, query string, body, or a client-set header.
>
> If zero rows change, return **404**.
>
> **Why:** the condition is part of the statement that performs the write, so Birch's row is never selected for change. A handler that updates first and checks ownership afterward may return an error, but the damage has already been done.

#### Misconception repair

**"Our IDs are random UUIDs, so this is access control."**

A *UUID* is a long identifier such as `7f3c9a1e-5b2d-4c8e-9a41-0d6e2f8b3c17`. A randomly generated one is very hard to guess. Suppose invoices use these and the query still filters on `id` alone:

1. Bob pastes a Birch invoice link into an email to an outside consultant.
2. The consultant also has an account in Acme's tenant.
3. The consultant, logged in to Acme, requests that UUID.
4. The server returns Birch's invoice.

Randomness makes the ID harder to **discover**. It does nothing once the ID is **known**, and IDs are routinely copied, shared, and listed. The server never asks how the caller learned it. Random IDs can be an extra obstacle, but the ownership predicate is still required.

**"The handler checks login at the top, so every record it touches is protected."**

The check `if user is None` reads the session and nothing else. It gives the same "pass" for 1041 and 1042 because it never looks at the invoice. **Authentication** establishes who Alice is. It does not establish what belongs to her. Each record the handler reaches needs to be covered, including second and third queries further down.

**"We use parameterized queries, so the query is safe."**

Parameterization stops input from being read as SQL code. It will faithfully run `id = 1042` with the number 1042 as plain data. You need both protections, because they prevent different attacks.

#### When the caller is a program

Callers are often not people. A **service account** is a login identity for a program, such as a nightly report job. An automated build-and-test system (often called *CI*) may hold its own credential. An AI assistant may act for a user. Each is a **principal**, and authenticating it says only which program is calling.

Suppose Alice allows an assistant to read invoices. The server stores that permission:

| agent_grants.agent_id | acts_for_user_id | action |
| --- | --- | --- |
| helper-1 | 101 | read_invoice |

That grant names a kind of action. The query must still limit which records it reaches:

```sql
SELECT i.id, i.customer_name, i.total_cents
FROM agent_grants AS g
JOIN users    AS u ON u.id = g.acts_for_user_id
JOIN invoices AS i ON i.tenant_id = u.tenant_id
WHERE g.agent_id = :authenticated_agent_id
  AND g.action = 'read_invoice'
  AND i.id = :invoice_id;
```

If `helper-1` asks for 1042, the chain is helper-1 → Alice → tenant 7, and invoice 1042 is not in tenant 7. The result is empty.

Without that chain, a program allowed to "read invoices" could read **every tenant's** invoices if it were confused, misused, or had its credential stolen. Removing the grant row also stops this query from returning anything on the next request.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In two or three sentences, explain why a login check cannot prevent IDOR but an ownership predicate can. Use the words *attacker-controlled* and *server-verified*.

> [!check]- Answer & Why  
> A sample answer: "The login check establishes who the caller is but never examines which record the attacker-controlled ID selects. The ownership predicate requires that selected record to match a server-verified fact, such as the session's tenant. Changing the ID can then change which row is requested, but not which tenant's rows are allowed."
>
> **Why this matters:** a complete answer connects the record to the principal. "Add more authentication" does not, because a stronger login still says nothing about invoice 1042.

> [!question] 2. Two IDs, one request  
> Alice sends `DELETE /api/invoices/1041/lines/5002`. The handler runs:
>
> 
>
```python
invoice = db.one(
    "SELECT id FROM invoices "
    "WHERE id = :invoice_id AND tenant_id = :session_tenant_id", ...)
if invoice is None:
    return 404
db.run("DELETE FROM invoice_lines WHERE id = :line_id", ...)
return 204    # 204 = success, with no response body
```
>
> Which tenant loses a row? Rewrite the `DELETE` so that it cannot.

> [!check]- Answer & Why  
> **Birch loses line 5002.** The first query checks invoice 1041, which is Alice's. The second deletes line 5002, which belongs to invoice 1042. The code checked one object and acted on another.
>
> 
>
```sql
DELETE FROM invoice_lines
WHERE id = :line_id
  AND invoice_id = :invoice_id
  AND invoice_id IN (
      SELECT id FROM invoices
      WHERE tenant_id = :session_tenant_id
  );
```
>
> The inner `SELECT` (a query inside a query) lists the invoices of Alice's tenant. Line 5002 has `invoice_id = 1042`, which fails both of the last two conditions. Return 404 if nothing was deleted.
>
> **Why:** the condition restricting ownership must apply to the record actually being changed. `invoice_id = :invoice_id` also ensures the line belongs to the invoice named in the path.

> [!question] 3. Transfer: a predicate that looks right  
> A report service logs in with its service account on Alice's behalf and sends this body to the invoice service:
>
> 
>
```json
{"invoice_id": 1042, "tenant_id": 9}
```
>
> The invoice service authenticates the caller, then runs:
>
> 
>
```sql
SELECT customer_name, total_cents FROM invoices
WHERE id = :body_invoice_id AND tenant_id = :body_tenant_id;
```
>
> Alice was able to influence both body values. What is returned, and what must change in the design?

> [!check]- Answer & Why  
> It returns **Globex, 980000**. The query has a condition on `tenant_id`, but the value being compared comes from the same attacker-influenced request. Alice chooses both the record and the supposed owner.
>
> **Repair:** the invoice service must obtain the tenant from something it can verify on the server. For example, when Alice requests a report, the server records a job ID, Alice's user ID, and the permitted action. The report service is allowed to use that job, and the invoice query joins job → user → tenant → invoice, as in the assistant example. It must also check that the authenticated service is the one assigned to the job.
>
> **Why:** knowing that the report service is genuine does not make every value it forwards true. A predicate is only as trustworthy as the source of the value it compares against.

### Retention Anchors

**Core primitives**

- **Object-level authorization:** may this principal do this action on *this record*?
- **IDOR/BOLA:** the client names a record and the server reaches it without making that decision.
- **Ownership predicate:** a condition linking the record to a server-verified fact about the requester.

**Causal edges**

- Client changes ID + query filters on ID alone → another tenant's row is reachable.
- ID selects the row + verified tenant restricts it → a cross-tenant ID matches nothing.
- Child record → follow keys to the parent → check the parent's tenant.
- Tenant value taken from the request → the predicate can be steered by the attacker.

**Boundary conditions**

- Apply the rule to reads, updates, deletes, and creates. Adding a line to an invoice requires checking who owns that invoice.
- "Own tenant" is this example's policy. If drafts are private to their creator, the predicate must also check the creator.
- An ownership predicate does not decide whether the principal may perform the action at all. A read-only user in the right tenant must still be refused a void.
- It does not stop someone using Alice's stolen session from reaching Alice's tenant. Nor does it make a permanent service key acceptable: it limits which records a query reaches, not how long a stolen key keeps working.

**The habit to keep:** for every ID in a request, change it to another tenant's ID, follow it into the SQL, and predict the row. If a row comes back or changes, you have your counterexample.
