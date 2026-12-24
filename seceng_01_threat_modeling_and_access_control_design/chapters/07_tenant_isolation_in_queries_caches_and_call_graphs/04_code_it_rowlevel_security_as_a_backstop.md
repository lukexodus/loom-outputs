## Code It: Row-Level Security as a Backstop

### Advance Organizer

**Goal.** Write a PostgreSQL row-level security policy, tell the database which tenant each transaction serves, and predict what different database logins will see.

**Refresher (Tenant-Scoped SQL).** Every query carries a tenant predicate such as `WHERE tenant_id = $1`, using a tenant ID the server has verified.

**When this applies.** Many tenants share the same tables (pooled data), and you want the database to limit the damage if one query forgets its predicate. Such a second barrier is called a **backstop**.

Terms used below:

| Term | Plain meaning |
| --- | --- |
| PostgreSQL | A widely used open-source database |
| Session | One open connection from a program to the database |
| Transaction | Statements between `BEGIN` and `COMMIT` that succeed or fail together |
| Database role | A database account that a person or program acts as |
| Table owner | The role that controls a table, by default the one that created it |
| Superuser | An administrator role that skips almost all database access checks |
| `GRANT` | The SQL statement that lets a role use a table at all |

> [!question] Entry Prediction  
> A developer connects as role `app`, creates `documents`, enables row-level security, and adds a rule saying "only rows of the current tenant". The web application also connects as `app`. The table holds two rows for tenant 7 and one for tenant 9.
>
> With the current tenant set to 7, how many rows does `SELECT * FROM documents;` return?

> [!check]- Answer & Why  
> **Three rows, including tenant 9's.** `app` created the table, so it owns it, and table owners skip row security by default. The statements all succeed and nothing warns you. A checklist item reading "row-level security enabled" would pass while tenant isolation is broken. What matters is whether some path can still violate the invariant.

### Conceptual Why + Worked Example

#### Start with the request

Alice has consented to let a summarizer agent read her company's documents. The agent calls the API:

```http
GET /v1/documents HTTP/1.1
Host: api.example.com
Authorization: Bearer eyJhbGciOi...
```

The token's decoded payload:

```json
{
  "iss": "https://auth.example.com",
  "sub": "user-alice",
  "act": { "sub": "agent-summarizer" },
  "aud": "https://api.example.com",
  "scope": "documents:read",
  "tenant_id": 7,
  "iat": 1798156800,
  "exp": 1798157400
}
```

This is a ten-minute token for one audience with a read-only scope. Verifying it **authenticates** the request. It does not by itself **authorize** access to tenant 7 now. If Alice is removed from the tenant two minutes after issue, the signature still verifies, so the API also does a membership lookup in server-side state.

```mermaid
flowchart LR
    AG["Agent acting for Alice"] -- "GET with short-lived token" --> V
    subgraph API["API service, logs in as app_rw"]
        V["Verify token and scope"] --> M["Membership lookup"]
        M --> S["Set tenant inside a transaction"]
    end
    S --> DB[("documents table with row security")]
    CI["CI schema-change job, logs in as app_owner"] -. "exempt unless forced" .-> DB
    ADM["Superuser or BYPASSRLS login"] -. "always exempt" .-> DB
```

The solid path is filtered. The dotted paths are the ones a threat model must not forget.

#### Step 0: State the invariant and the failure

- **Invariant:** work done for tenant T reads and writes only rows with `tenant_id = T`.
- **Counterexample trace:** Alice's verified request reaches a handler that runs `SELECT id, title FROM documents;` with no predicate. The response includes tenant 9's "Merger memo".

The application's predicate is the first control. Row-level security is there for the day someone omits it.

#### Step 1: Separate the owner from the application

```sql
-- Run once by a database administrator. Login credentials are configured separately.
CREATE ROLE app_owner LOGIN;   -- owns tables; used only for schema changes
CREATE ROLE app_rw    LOGIN;   -- used by the running web application
GRANT CREATE ON SCHEMA public TO app_owner;  -- "public" is the default namespace for tables
```

**Why:** the owner can change or switch off a table's protection. The application, which handles attacker-controlled input all day, should not hold that power. This is least privilege.

```sql
-- Run as app_owner.
CREATE TABLE documents (
  tenant_id bigint NOT NULL,
  id        bigint NOT NULL,
  title     text   NOT NULL,
  PRIMARY KEY (tenant_id, id)
);
INSERT INTO documents VALUES
  (7, 101, 'Q3 budget'), (7, 102, 'Hiring plan'), (9, 201, 'Merger memo');

GRANT SELECT, INSERT, UPDATE, DELETE ON documents TO app_rw;
```

**Why the `GRANT`:** it decides whether `app_rw` may touch the table at all. Row security then decides *which rows*. It never gives access that a `GRANT` did not.

#### Step 2: Turn row security on and write the policy

A **row-level security policy** is a true-or-false rule that the database applies to individual rows, whatever query the application sent.

```sql
-- Run as app_owner.
ALTER TABLE documents ENABLE ROW LEVEL SECURITY;

CREATE POLICY tenant_isolation ON documents
  USING      (tenant_id = NULLIF(current_setting('app.tenant_id', true), '')::bigint)
  WITH CHECK (tenant_id = NULLIF(current_setting('app.tenant_id', true), '')::bigint);
```

With no `FOR` or `TO` clause, the policy covers all four data commands and every role that is subject to row security.

The policy has two halves:

| Command | `USING`: which existing rows can be reached | `WITH CHECK`: which new row values are accepted |
| --- | --- | --- |
| `SELECT` | Applies | Not applicable |
| `INSERT` | Not applicable | Applies |
| `UPDATE` | Applies to the old row | Applies to the new row |
| `DELETE` | Applies | Not applicable |

A row failing `USING` is **silently invisible**. A new row failing `WITH CHECK` raises an **error**.

Read the expression from the inside out:

1. `current_setting('app.tenant_id', true)` reads a named value that we choose ourselves. The `true` means "if it was never defined, return NULL (no value) instead of an error".
2. `NULLIF(..., '')` turns an empty string into NULL. This is needed because after a transaction-local value expires, the same session can report it as `''`, and `''::bigint` is an error.
3. `::bigint` converts the text to a number.
4. `tenant_id = NULL` is never true, so a missing setting matches **no rows**. It fails closed.

#### Step 3: Set the tenant inside each transaction

A **transaction-local setting** is a named value that lasts only until `COMMIT` or `ROLLBACK`. The third argument of `set_config`, `true`, requests that lifetime.

```python
# Python-style code. `claims` come from an already verified token.
def list_documents(db, claims):
    if "documents:read" not in claims["scope"].split():
        return 403, None                      # agent lacks the consented scope
    tenant = claims["tenant_id"]
    with db.transaction():                    # BEGIN ... COMMIT
        if not is_member(db, claims["sub"], tenant):
            return 403, None                  # authentication was not enough
        db.execute("SELECT set_config('app.tenant_id', %s, true)", [str(tenant)])
        rows = db.execute(
            "SELECT id, title FROM documents WHERE tenant_id = %s", [tenant]
        ).fetchall()
    return 200, rows
```

**Why each choice:**

- The tenant is set only **after** the membership check, because the database will believe whatever value it receives.
- `set_config` accepts a query parameter (`%s`). The similar command `SET LOCAL` does not.
- Transaction-local scope ties the value to this unit of work. A session-wide value would stay in force for later work on the same connection.
- The `WHERE` clause stays. The policy backs it up and does not replace it.

#### Step 4: Predict who is filtered

Some database roles skip policies entirely. These are the **roles that bypass row security**:

- superusers and roles given the `BYPASSRLS` attribute, always;
- the table owner, and roles that inherit the owner's privileges, unless the table says `FORCE ROW LEVEL SECURITY`.

```mermaid
flowchart TD
    A{"Row security enabled on the table?"} -- "No" --> ALL["No row filtering"]
    A -- "Yes" --> B{"Superuser or BYPASSRLS?"}
    B -- "Yes" --> ALL
    B -- "No" --> C{"Has owner privileges and table not forced?"}
    C -- "Yes" --> ALL
    C -- "No" --> D{"Does a policy apply to this role and command?"}
    D -- "No" --> NONE["Deny by default: no rows reachable"]
    D -- "Yes" --> E["Only rows that pass the policy"]
```

Results for `SELECT id FROM documents ORDER BY id;`:

| Logged in as | Tenant setting | `ENABLE` only | `ENABLE` and `FORCE` |
| --- | --- | --- | --- |
| `app_rw` | 7 | 101, 102 | 101, 102 |
| `app_rw` | missing | none | none |
| `app_owner` | 7 | 101, 102, 201 | 101, 102 |
| `app_owner` | missing | 101, 102, 201 | none |
| superuser | any or missing | 101, 102, 201 | 101, 102, 201 |

Writes by `app_rw` with the tenant set to 7 (treat each as a separate transaction):

| Statement | Result | Reason |
| --- | --- | --- |
| `UPDATE documents SET title='x' WHERE id=201;` | `UPDATE 0` | `USING` hides tenant 9's row |
| `DELETE FROM documents WHERE id=201;` | `DELETE 0` | Same |
| `INSERT INTO documents VALUES (9,202,'planted');` | Row-security error | New row fails `WITH CHECK` |
| `UPDATE documents SET tenant_id=9 WHERE id=101;` | Row-security error | Old row passes, new row fails |
| `INSERT INTO documents VALUES (7,103,'Roadmap');` | `INSERT 0 1` (one row added) | New row passes |

#### Step 5: Force the owner, then protect its login

```sql
ALTER TABLE documents FORCE ROW LEVEL SECURITY;  -- run as app_owner
```

`FORCE` filters the owner's ordinary queries. It does not stop a stolen owner login, because the owner can run `NO FORCE` or `DISABLE`.

The continuous integration (CI) job that changes table structure is a non-human identity, and here it holds owner power over every tenant's data. A permanent database password stored in the pipeline gives a thief that power until someone notices and rotates it. Give the job a short-lived credential issued just in time, for example through workload identity federation where your platform supports it. Give it a named human owner and a stated purpose too.

### Faded Example

A `comments` table has been created by `app_owner`:

```sql
CREATE TABLE comments (
  tenant_id bigint NOT NULL,
  id        bigint NOT NULL,
  doc_id    bigint NOT NULL,
  body      text   NOT NULL,
  PRIMARY KEY (tenant_id, id),
  FOREIGN KEY (tenant_id, doc_id) REFERENCES documents (tenant_id, id)
);
INSERT INTO comments VALUES (7, 1, 101, 'Looks good'), (9, 2, 201, 'Keep quiet');
GRANT SELECT, INSERT ON comments TO app_rw;
```

The policy on `documents` does **not** protect this table.

> [!question] Fill the protection  
> Complete the blanks so that reads and writes are tenant-isolated, including the owner's ordinary queries.
>
> 
>
```sql
ALTER TABLE comments ______ ROW LEVEL SECURITY;
ALTER TABLE comments ______ ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON comments
  ______     (tenant_id = ______)
  ______     (tenant_id = ______);
```

> [!check]- Answer & Why
>
> 
>
```sql
ALTER TABLE comments ENABLE ROW LEVEL SECURITY;
ALTER TABLE comments FORCE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON comments
  USING      (tenant_id = NULLIF(current_setting('app.tenant_id', true), '')::bigint)
  WITH CHECK (tenant_id = NULLIF(current_setting('app.tenant_id', true), '')::bigint);
```
>
> `ENABLE` activates policies, and a policy on a table without it has no effect. `FORCE` covers the owner. `USING` limits reachable rows, and `WITH CHECK` limits what can be written.

> [!question] Fill and predict  
> Logged in as `app_rw`, fill the blank, then predict all three marked results.
>
> 
>
```sql
BEGIN;
SELECT set_config('app.tenant_id', '9', ______);
SELECT id FROM comments;                           -- (a)
INSERT INTO comments VALUES (7, 3, 101, 'hi');     -- (b)
COMMIT;
SELECT id FROM comments;                           -- (c)
```

> [!check]- Answer & Why  
> The blank is `true`, which makes the value transaction-local.
>
> - **(a)** Comment 2 only.
> - **(b)** A row-security error. The row says tenant 7 but the transaction serves tenant 9. A valid foreign key to document 101 does not change that.
> - **(c)** No rows. The setting has expired. The error in (b) also aborted the transaction, so the database answers `COMMIT` with `ROLLBACK`.

### Boundary Conditions & Failure Modes

"Row security is enabled" does **not** mean every role is constrained. Check each of these:

| Situation | What goes wrong | Response |
| --- | --- | --- |
| Application logs in as owner or superuser | Policies are skipped | Use a separate, limited application role |
| A view (a saved query used like a table) | By default it reaches tables with the **view owner's** rights | On PostgreSQL 15 or later, set `security_invoker = true` |
| A `SECURITY DEFINER` function (one that runs as its owner) | An exempt owner's function skips policies | Review its owner and its code |
| A second ordinary policy is added | Such policies combine with **OR**, so access widens | Review all policies on the table together |
| Attacker can inject arbitrary SQL | They can call `set_config` with another tenant | Keep using parameterized queries |
| API trusts a tenant ID from a request header | The database faithfully serves the wrong tenant | Verify membership before setting it |
| Tenant is set outside an explicit transaction, with each statement auto-committing | The value expires before the next query | Set and query inside one transaction |
| `TRUNCATE` (empty a whole table) | Row security does not filter it | Do not grant it to the application |
| Unique and foreign-key checks | They see all rows, so errors can reveal that a value exists | Include `tenant_id` in those keys |

**Row security here enforces only the tenant boundary.** Alice's agent has `documents:read`. If a write handler forgets the scope check and `app_rw` may update the table, this policy allows the agent to edit any tenant 7 document. Scope checks, object-level authorization, and membership lookups are still required.

To audit a live system, run these while logged in as the application:

```sql
SELECT rolname, rolsuper, rolbypassrls FROM pg_roles WHERE rolname = current_user;

SELECT pg_get_userbyid(relowner) AS owner, relrowsecurity, relforcerowsecurity
FROM pg_class WHERE oid = 'documents'::regclass;
```

Then keep a **negative test case** that logs in as the real application role and tries to reach another tenant's row. A test run as a superuser proves nothing about the policy.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Role `deployer` owns `tickets(tenant_id bigint, id bigint, subject text)`, which holds rows `(3,1)`, `(3,2)`, and `(4,1)`. Role `support_api` may read, create, and update tickets, but not delete them. The owner's ordinary queries must also be filtered.
>
> 1. Write the SQL for access and isolation.
> 2. Write the statements `support_api` runs to list tenant 3's tickets.
> 3. Predict: (a) `support_api` with no setting runs `SELECT`; (b) `deployer` with no setting runs `SELECT`; (c) a superuser runs `SELECT`; (d) `support_api` serving tenant 3 runs `UPDATE tickets SET subject='x';`; (e) the same session context runs `DELETE FROM tickets WHERE id=1;`.

> [!check]- Answer & Why
>
> 
>
```sql
-- As deployer
GRANT SELECT, INSERT, UPDATE ON tickets TO support_api;
ALTER TABLE tickets ENABLE ROW LEVEL SECURITY;
ALTER TABLE tickets FORCE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON tickets
  USING      (tenant_id = NULLIF(current_setting('app.tenant_id', true), '')::bigint)
  WITH CHECK (tenant_id = NULLIF(current_setting('app.tenant_id', true), '')::bigint);

-- As support_api, after verifying the token, scope, and membership
BEGIN;
SELECT set_config('app.tenant_id', '3', true);
SELECT id, subject FROM tickets WHERE tenant_id = 3;
COMMIT;
```
>
> In application code, pass the tenant as a query parameter.
>
> - **(a)** No rows: the comparison with NULL is never true.
> - **(b)** No rows: `FORCE` subjects the owner to the policy.
> - **(c)** All three: superusers always bypass.
> - **(d)** `UPDATE 2`: even without `WHERE`, only tenant 3's rows are reachable.
> - **(e)** A "permission denied" error: `DELETE` was never granted. The `GRANT` check is separate from row filtering.

> [!question] Transfer: the incident view  
> `tickets` has row security enabled and forced. During an incident, an administrator, logged in as a superuser, ran:
>
> 
>
```sql
CREATE VIEW open_tickets AS SELECT * FROM tickets;
GRANT SELECT ON open_tickets TO support_api;
```
>
> Later, an agent acting for a tenant 3 user calls an endpoint that reads `open_tickets` without a tenant predicate. Its token is valid, short-lived, and correctly scoped, and the API sets tenant 3. The response contains tenant 4's ticket. Explain the path and give the fix.

> [!check]- Answer & Why  
> By default, the view reaches `tickets` with its **owner's** rights. The owner is a superuser, so the policy is skipped even though `support_api` issued the query, and `FORCE` cannot override that.
>
> The token is not the flaw. It limits what the agent may ask for, but it cannot make an unfiltered query safe.
>
> Fix (PostgreSQL 15 or later):
>
> 
>
```sql
ALTER VIEW open_tickets SET (security_invoker = true);
```
>
> The view now applies the privileges and policies of the querying role. Also transfer the view to a non-superuser owner, add the tenant predicate to the endpoint's query, and add a negative test case that reads through the view as `support_api`.

### Retention Anchors

**Decision triggers**

- Shared table holding tenant data: `GRANT` narrowly, `ENABLE`, `FORCE`, and write a policy.
- New table, view, function, or database login: ask which role's rights apply and whether that role is exempt.

**Invariants**

- Work for tenant T reaches only tenant T's rows.
- The tenant value comes from server-verified facts and lasts one transaction.
- A missing value matches nothing.

**Error traps**

- "It is enabled, so everyone is filtered." Owners are exempt unless forced. Superusers and `BYPASSRLS` roles are always exempt.
- "No error means the write happened." A hidden row gives `UPDATE 0`.
- "The token verified, so access is allowed." Authentication is not authorization.
- "The database has a policy, so the application predicate can go." A backstop sits behind the first control.
