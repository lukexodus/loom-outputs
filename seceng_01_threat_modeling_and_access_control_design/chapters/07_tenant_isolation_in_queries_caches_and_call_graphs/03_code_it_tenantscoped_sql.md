## Code It: Tenant-Scoped SQL

### Advance Organizer

**Goal.** Write reads, joins, inserts and updates that cannot cross tenants, and predict which row leaks when one condition is missing.

**What you already have**

- **Tenant context (ch07.it02):** the server works out the current tenant from a verified identity and a membership lookup, never from an unchecked request field.
- **SQL basics (ch00.it05):** `SELECT`, `WHERE`, `JOIN` and parameters such as `:tenant`, which keep input values from being read as SQL code.

**When this applies:** any statement that touches tenant-owned rows in a database that tenants share (pooled data).

**The invariant** (the rule that must always hold):

> A request acting for tenant T never reads, changes or links to another tenant's row.

A **predicate** is a true-or-false condition, such as `tenant_id = :tenant`, that decides which rows a statement may touch.

#### The running scene

Maria works for Acme. Her request carries this access token, already verified by the API:

```json
{ "iss": "https://login.example.com", "sub": "user-maria",
  "aud": "https://api.billing.example",
  "scope": "invoices:read invoices:write", "exp": 1798140780 }
```

```http
POST /tenants/t_acme/invoices HTTP/1.1
Authorization: Bearer <Maria's token>
Content-Type: application/json

{ "customer_id": 21, "total_cents": 100 }
```

The server confirms that Maria belongs to `t_acme` and sets `:tenant = 't_acme'`. The token proves who is calling, and the scope allows invoice writes. **Neither one says which database rows are safe to touch.** Authentication does not imply authorization.

| customers.id | tenant_id | name |
| --- | --- | --- |
| 11 | t_acme | Ana Reyes |
| 12 | t_acme | Ben Cruz |
| **21** | **t_globex** | **Gina Lim** |

| invoices.id | tenant_id | customer_id | total_cents |
| --- | --- | --- | --- |
| 501 | t_acme | 11 | 12000 |
| 502 | t_acme | 12 | 8000 |
| 601 | t_globex | 21 | 99000 |

Customers also have an `email` column. A `payments` table holds `id, tenant_id, invoice_id, amount_cents`: row `901` (Acme, invoice 501, 5000) and row `902` (Globex, invoice 601, 40000). For now, each foreign key checks only the ID, for example `customer_id REFERENCES customers(id)`.

---

> [!question] Entry Prediction  
> The server handles Maria's `POST` with the first statement below. It takes the tenant from verified context. Later, she lists invoices with the second.
>
> 
>
```sql
INSERT INTO invoices (tenant_id, customer_id, total_cents, status)
VALUES (:tenant, :customer_id, :total_cents, 'open');

SELECT i.id, i.total_cents, c.name, c.email
FROM invoices AS i
JOIN customers AS c ON c.id = i.customer_id
WHERE i.tenant_id = :tenant;
```
>
> Does the insert succeed? What does the list show?

> [!check]- Answer & Why  
> **The insert succeeds**, creating invoice 602. Customer 21 exists, so the ID-only foreign key is satisfied.
>
> **The list returns 501, 502 and 602, and row 602 shows Gina Lim's name and email.** Gina is Globex's customer.
>
> The `WHERE` clause checks the *invoice's* tenant. It says nothing about the *customer* joined to it. A trusted `:tenant` value helps only where you actually apply it.

---

### Conceptual Why + Worked Example

#### Why one filter is not enough

A `JOIN` builds each result row from rows in several tables. `i.tenant_id = :tenant` restricts only the table called `i`. The join condition `c.id = i.customer_id` accepts **whatever customer has that number**.

**Join leakage** means a joined table contributes another tenant's data because nothing restricted that table's tenant.

The fix is the **tenant predicate on every access**: every place a statement names a tenant-owned table must be tied to `:tenant`, either directly or by equality with a table that already is.

#### The procedure

1. Take `:tenant` only from tenant context.
2. Mark every table the statement names, including those inside subqueries.
3. Give each one a tenant predicate.
4. For writes, also prove that every **referenced ID** supplied by the caller belongs to the tenant.
5. Check how many rows were affected. Zero is not success.
6. Make the schema reject cross-tenant links.

#### Worked example A: the join

```sql
SELECT i.id, i.total_cents, c.name, c.email
FROM invoices AS i
JOIN customers AS c
  ON c.id = i.customer_id
 AND c.tenant_id = i.tenant_id   -- ties c to i's tenant
WHERE i.tenant_id = :tenant;     -- ties i to the caller's tenant
```

Read the two conditions as a chain: `c.tenant_id` equals `i.tenant_id`, which equals `:tenant`. Break either link and something leaks.

```mermaid
flowchart LR
    T[":tenant = t_acme<br/>(from tenant context)"] -->|"WHERE i.tenant_id = :tenant"| I["invoice 602<br/>t_acme, customer_id 21"]
    I -->|"c.id = i.customer_id<br/>(matches the number only)"| C["customer 21<br/>t_globex, Gina Lim"]
    I -.->|"c.tenant_id = i.tenant_id<br/>t_globex ≠ t_acme: BLOCKS"| C
```

#### Predict the leak by dropping one link

| Predicates kept | Clean data returns | With bad row 602 present |
| --- | --- | --- |
| Both | 501, 502 | 501, 502 (602 hidden) |
| Drop `c.tenant_id = i.tenant_id` | 501, 502 | **602 exposes Gina's name and email** |
| Drop `WHERE i.tenant_id = :tenant` | **501, 502, 601** (Gina, 99000) | **601 also leaks**, and 602 stays hidden |
| Drop both | **501, 502, 601** | **601 and 602 both leak** |

Notice row two. On clean data, the broken query returns exactly the right answer. Looking at normal output will not reveal the missing predicate.

#### Worked example B: insert

An `INSERT` has no existing target row to filter, but it can create a **link** to someone else's row. Use `INSERT ... SELECT`, which inserts one row for each row the `SELECT` finds.

```sql
INSERT INTO invoices (tenant_id, customer_id, total_cents, status)
SELECT :tenant,            -- owner comes from context, never the body
       c.id, :total_cents, 'open'
FROM customers AS c
WHERE c.id = :customer_id  -- the caller's choice
  AND c.tenant_id = :tenant; -- allowed only inside this tenant
```

For customer 21, the `SELECT` finds nothing, so **zero rows** are inserted. The handler must check that count:

```http
HTTP/1.1 404 Not Found
Content-Type: application/json

{ "error": "customer not found" }
```

Use the same response for a nonexistent ID and another tenant's ID, so the reply does not reveal which IDs exist. Because the ownership check is part of the write itself, no code path can run the insert and skip the check.

#### Worked example C: update

`UPDATE` changes existing rows. Moving an invoice to another customer involves **two** IDs, so it needs two proofs. `EXISTS (...)` is true when the inner query finds at least one row.

```sql
UPDATE invoices
SET customer_id = :new_customer_id
WHERE id = :invoice_id
  AND tenant_id = :tenant              -- proof 1: the row being changed
  AND EXISTS (
    SELECT 1 FROM customers AS c
    WHERE c.id = :new_customer_id
      AND c.tenant_id = :tenant        -- proof 2: the row being linked to
  );
```

- Drop proof 1, send `invoice_id=601, new_customer_id=11`: Globex's invoice is repointed to Acme's Ana.
- Drop proof 2, send `invoice_id=501, new_customer_id=21`: Acme's invoice now points at Gina.

`DELETE` follows the same target rule: `WHERE id = :invoice_id AND tenant_id = :tenant`.

#### Worked example D: make the schema refuse

A **composite tenant foreign key** is a foreign key made of two columns, the tenant and the ID, checked together.

```sql
CREATE TABLE customers (
  id        INTEGER PRIMARY KEY,
  tenant_id TEXT NOT NULL,
  name      TEXT NOT NULL,
  email     TEXT NOT NULL,
  UNIQUE (tenant_id, id)        -- gives the foreign key a target
);

CREATE TABLE invoices (
  id          INTEGER PRIMARY KEY,
  tenant_id   TEXT NOT NULL,
  customer_id INTEGER NOT NULL,
  total_cents INTEGER NOT NULL,
  status      TEXT NOT NULL,
  UNIQUE (tenant_id, id),       -- lets payments reference invoices this way
  FOREIGN KEY (tenant_id, customer_id)
    REFERENCES customers (tenant_id, id)
);
```

The naive insert now asks for a customer `('t_acme', 21)`. No such pair exists, so the database raises a foreign key error.

This protects **links**, even when a developer forgets the check. It does **not** filter reads or stop an unscoped `UPDATE` from voiding invoice 601. You still need the predicates.

---

### Faded Example

A reconciliation agent (a non-human identity) records payments for Maria. It uses a short-lived delegated token:

```json
{ "sub": "user-maria", "act": { "sub": "svc-reconciler" },
  "aud": "https://api.billing.example",
  "scope": "invoices:read payments:write", "exp": 1798140780 }
```

Only the relevant claims are shown. The agent reads `invoice_id` from an uploaded bank statement, which is attacker-controlled input. A hidden instruction there could make it send `601`.

A `LEFT JOIN`, used below, keeps each row from the first table even when the second has no match, leaving those columns empty.

> [!question] Fill in blanks A to E
>
> 
>
```sql
-- Record a payment
INSERT INTO payments (tenant_id, invoice_id, amount_cents)
SELECT __A__, i.id, :amount_cents
FROM invoices AS i
WHERE i.id = :invoice_id
  AND __B__;

-- Show the invoice and its payments, if any
SELECT i.id, p.id, p.amount_cents
FROM invoices AS i
LEFT JOIN payments AS p
  ON p.invoice_id = i.id
 AND __C__
WHERE i.id = :invoice_id
  AND __D__;

-- Schema rule inside CREATE TABLE payments
FOREIGN KEY (__E__) REFERENCES invoices (tenant_id, id)
```
>
> Then predict: if D is dropped and the agent asks for 601, what returns?

> [!check]- Answer & Why
>
> - **A:** `:tenant`. The new row's owner comes from verified context.
> - **B:** `i.tenant_id = :tenant`. For invoice 601, zero rows are inserted.
> - **C:** `p.tenant_id = i.tenant_id`. Each joined payment must share the invoice's tenant.
> - **D:** `i.tenant_id = :tenant`. This ties the start of the chain to the caller.
> - **E:** `tenant_id, invoice_id`. The column order matches `(tenant_id, id)`.
>
> **Without D**, asking for 601 returns invoice 601 with payment 902 (40000). C still "works", but it only keeps the two Globex rows consistent *with each other*.
>
> The predicates hold even if the model is fooled, because authorization is enforced outside the model. They limit it to Acme's rows. They do not guarantee it picks the *correct* Acme invoice.

---

### Boundary Conditions & Failure Modes

#### `OR` can escape the tenant filter

`AND` groups before `OR`, so this returns every tenant's overdue invoices:

```sql
WHERE tenant_id = :tenant AND status = 'open' OR status = 'overdue'
```

Write `tenant_id = :tenant AND (status = 'open' OR status = 'overdue')`.

#### `ON` does not filter the left side of a `LEFT JOIN`

```sql
FROM customers AS c
LEFT JOIN invoices AS i
  ON i.customer_id = c.id AND c.tenant_id = :tenant
```

Gina **still appears**, with empty invoice columns, because a left join keeps every customer. Put `c.tenant_id = :tenant` in `WHERE`, and `i.tenant_id = c.tenant_id` in `ON`.

#### Limits of the schema rule

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| A column in the composite key is empty (`NULL`) | By default, the database skips that foreign key check | Mark `tenant_id` and required references `NOT NULL` |
| SQLite connection with foreign keys off | Constraints are declared but not enforced | Enable `PRAGMA foreign_keys = ON` |
| Shared reference data, such as currency codes | A tenant predicate would be meaningless | Record that the table is deliberately global |
| Service token with no end user | There is no user membership to look up | Bind the service to allowed tenants on the server, then apply the same predicates |
| Two users inside one tenant | The tenant predicate permits both | Keep the object-level ownership predicate or policy check (ch02.it03) |

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] 1. Unassisted: move a payment  
> Maria sends:
>
> 
>
```http
PATCH /tenants/t_acme/payments/901
Content-Type: application/json

{ "invoice_id": 502 }
```
>
> Write the statement. For each tenant predicate, give a request that causes harm if that predicate is removed. Assume the ID-only foreign keys.

> [!check]- Answer & Why
>
> 
>
```sql
UPDATE payments
SET invoice_id = :new_invoice_id
WHERE id = :payment_id
  AND tenant_id = :tenant
  AND EXISTS (
    SELECT 1 FROM invoices AS i
    WHERE i.id = :new_invoice_id
      AND i.tenant_id = :tenant
  );
```
>
> Zero affected rows should produce `404`.
>
> - **Without `tenant_id = :tenant`:** payment `902` with `invoice_id: 502` moves Globex's payment off invoice 601. Globex's records are corrupted, even if Maria never sees them.
> - **Without `i.tenant_id = :tenant`:** payment `901` with `invoice_id: 601` links an Acme payment to a Globex invoice.
>
> Composite foreign keys would reject both resulting links. The predicates still matter, since the schema cannot stop every unscoped change to another tenant's row.

> [!question] 2. Transfer: a help desk summarizer  
> Ticket numbers start at 1 **within each tenant**. `tickets` has primary key `(tenant_id, number)`. `notes` has `tenant_id, ticket_number, body`.
>
| tenant | ticket number | subject | note |
| --- | --- | --- | --- |
| t_acme | 7 | Printer offline | Restarted spooler |
| t_globex | 7 | Merger paperwork | Buyer is Initech |
>
> An agent acting for an Acme user runs this and summarizes the result:
>
> 
>
```sql
SELECT t.subject, n.body
FROM tickets AS t
JOIN notes AS n ON n.ticket_number = t.number
WHERE t.tenant_id = :tenant AND t.number = :number;
```
>
> Every write was legitimate. What leaks for ticket 7? Fix both the query and the schema.

> [!check]- Answer & Why  
> **Two rows return:**
>
> - `Printer offline | Restarted spooler`
> - `Printer offline | Buyer is Initech`
>
> Globex's confidential note appears under Acme's subject. No forged ID or malicious write is needed, because both tenants have a ticket 7.
>
> **Query:**
>
> 
>
```sql
JOIN notes AS n
  ON n.ticket_number = t.number
 AND n.tenant_id = t.tenant_id
```
>
> **Schema:** make `notes.tenant_id` and `notes.ticket_number` `NOT NULL`, and add:
>
> 
>
```sql
FOREIGN KEY (tenant_id, ticket_number)
  REFERENCES tickets (tenant_id, number)
```
>
> The schema rule alone would **not** fix this leak: both notes are validly linked to their own tickets. The faulty part is the read, which matched only the number. Telling the agent "only mention Acme" is no control either, since the other tenant's data has already reached it.

---

### Retention Anchors

**Decision triggers**

- **You type `JOIN`:** ask which predicate ties *this* table to the tenant.
- **A request supplies an ID:** ask whether it names a row to change, a row to link to, or both. Prove ownership of each.
- **A write affects zero rows:** do not report success.
- **You review a query:** delete one predicate in your head, then name the row that escapes.

**Invariants**

- Every tenant-owned table access is tied to the trusted tenant.
- Every stored reference stays within one tenant.
- Predicates guard reads and changes; composite keys guard links.

**Common traps**

| Tempting belief | Correction |
| --- | --- |
| "I filtered the main table, so the join is safe." | Each joined table needs its own tie to the tenant. |
| "The token is valid and has the scope." | That admits the request; it does not choose safe rows. |
| "The query is parameterized." | That prevents input from becoming SQL, not from naming another tenant's row. |
| "Normal results look right." | A missing join predicate can stay invisible until data collides or a bad link exists. |

When threat modeling a query, do not stop at "tenant filter: yes". Look for a sequence of requests or a data state that makes it break the invariant.
