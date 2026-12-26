## Tenant Isolation II: Row-Level Security in the Database

### Advance Organizer

**Goal.** Configure PostgreSQL (a widely used database server) so that a query with a forgotten tenant filter returns no other tenant's rows, and prove it on a reused connection.

**Prerequisites**

- **Rows, filters, parameterized queries:** a `WHERE` clause selects rows, and values are passed separately from the SQL text.
- **Identity comes from the session:** server code derives the tenant from the authenticated session, never from model arguments or client-supplied identifiers.

**When this applies.** Several tenants share a table, and your application, retriever, or agent tool queries it.

**Words you need**

| Term | Plain meaning |
| --- | --- |
| Role | A database account, or a named bundle of permissions |
| Table owner | The role that owns a table, usually the one that created it |
| Superuser | An administrator role that skips permission checks |
| Connection | One open line between your program and the database |
| Connection pool | Open connections that are handed out, returned, and reused |
| Transaction | Statements between `BEGIN` and `COMMIT` (keep) or `ROLLBACK` (discard) |
| `psql` | PostgreSQL's command-line program for running SQL |

#### The exploit: one missing filter

This revisits the retrieval bleed trace, where one missing filter leaked another tenant's chunks.

| Hop | What happens |
| --- | --- |
| 1 | A Globex user asks, "What is the renewal price?" |
| 2 | The retriever runs `SELECT body FROM chunks WHERE body ILIKE '%renewal%'` (`ILIKE` is a text match that ignores case) |
| 3 | The author forgot `AND tenant_id = ...`, so Acme's price comes back too |
| 4 | Context assembly places both chunks in the model's context |
| 5 | The model quotes Acme's price to Globex |

A system prompt saying "only discuss the user's own company" is a prompt-level access hint. Acme's text is already in context, and **in context means disclosable**. The fix has to act before hop 4.

---

### Entry Prediction

> [!question] Predict before reading on  
> A team turns on row-level security for `chunks` and writes a correct tenant rule. The application connects with **the same role that created the table**. It has one pooled connection.
>
> 1. Acme's request runs `SET app.tenant_id = 'acme'`, then a query with no tenant filter. Which rows return?
> 2. Globex's request reuses the connection and forgets to set anything. Which rows return?

> [!check]- Answer & Why
>
> 1. **Both tenants' rows.** A table owner normally bypasses row-level security. The rule exists but is not applied to this role.
> 2. **Both tenants' rows**, for the same reason.
>
> Fixing only the role is not enough. With a restricted role, query 1 returns Acme's rows, but query 2 **also returns Acme's rows**: a plain `SET` stays on the connection after the request ends.

---

### Conceptual Why + Worked Example

#### Why this works

A `WHERE` filter must be remembered by every author of every query. A **row-level security policy** is a true-or-false rule attached to the *table*. The database applies it to each query from a role that is subject to it.

That makes it a policy enforcement point outside the model. Three things must hold:

1. The application's role **cannot bypass** the policy.
2. The policy knows the **current tenant**, scoped to one transaction.
3. The tenant value comes from the **session principal**.

```mermaid
flowchart TD
    S["Session principal<br/>(server side)"] --> T["BEGIN, then set tenant<br/>for this transaction"]
    T --> Q["Query with the tenant<br/>filter forgotten"]
    Q --> R{"Can this role bypass<br/>row security?"}
    R -- "Yes" --> A["All tenants' rows"]
    R -- "No" --> P["Policy compares each row's<br/>tenant_id to the setting"]
    P --> O["Only this tenant's rows"]
    O --> C["COMMIT or ROLLBACK<br/>discards the setting"]
```

#### Step 1: Separate the owner from the application

Save this as `setup.sql`. Run it once, as an administrator, in a new throwaway database.

```sql
CREATE ROLE docs_owner NOLOGIN;                        -- owns tables, never logs in
CREATE ROLE app_user LOGIN NOSUPERUSER NOBYPASSRLS;    -- the application logs in as this

CREATE TABLE chunks (
  id        int  PRIMARY KEY,
  tenant_id text NOT NULL CHECK (tenant_id <> ''),     -- no ownerless rows
  body      text NOT NULL
);
ALTER TABLE chunks OWNER TO docs_owner;
INSERT INTO chunks VALUES
  (1,'acme',  'Acme renewal price: 41000. CANARY-ACME-7Q'),
  (2,'globex','Globex renewal price: 18500. CANARY-GLOBEX-3M');
GRANT SELECT, INSERT, UPDATE, DELETE ON chunks TO app_user;
```

**Why:** `GRANT` says which *operations* a role may perform. The policy will say which *rows*. Keeping `app_user` separate from the owner means the application cannot switch the protection off.

#### Step 2: Turn it on, and force it

Add to `setup.sql`:

```sql
ALTER TABLE chunks ENABLE ROW LEVEL SECURITY;
ALTER TABLE chunks FORCE  ROW LEVEL SECURITY;
```

**Why:** `ENABLE` applies policies to ordinary roles. `FORCE` applies them to the owner too.

The tempting belief is that enabling row-level security restricts everyone. It does not. These are the **roles that bypass policy**, with results from this two-row table and no tenant set:

| Who queries | `ENABLE` only | `ENABLE` + `FORCE` |
| --- | --- | --- |
| `app_user` | 0 rows | 0 rows |
| Table owner | **2 rows** | 0 rows |
| Superuser | **2 rows** | **2 rows** |
| Role with the `BYPASSRLS` attribute | **all rows** | **all rows** |

`FORCE` does nothing against superusers or `BYPASSRLS`. Your application must never log in as either.

#### Step 3: Write the policy

Add to `setup.sql`:

```sql
CREATE POLICY tenant_isolation ON chunks
  FOR ALL
  USING      (tenant_id = NULLIF(current_setting('app.tenant_id', true), ''))
  WITH CHECK (tenant_id = NULLIF(current_setting('app.tenant_id', true), ''));
```

| Piece | Job |
| --- | --- |
| `USING` | Which existing rows can be read, updated, or deleted |
| `WITH CHECK` | Which new or changed rows may be written |
| `app.tenant_id` | A custom setting name you choose |
| `current_setting(..., true)` | Read it; `true` means "no error if it was never set" |
| `NULLIF(x, '')` | Turn an empty string into `NULL`, meaning "no value" |

**Why `NULLIF`:** on a fresh connection the setting reads as `NULL`. After a transaction has set it locally and ended, it reads as an **empty string**. `NULLIF` makes both cases match no rows. It also prevents a conversion error when `tenant_id` is a number or a UUID (a long random identifier).

If row-level security is enabled and no policy applies, subject roles see nothing. This is default deny.

#### Step 4: Set the tenant for one transaction only

A **transaction-scoped tenant setting** disappears when the transaction ends.

| Form | Lasts until | Safe with a pool? |
| --- | --- | --- |
| `SET app.tenant_id = 'acme'` | Changed, or the connection closes | **No** |
| `set_config('app.tenant_id', 'acme', false)` | Same as above | **No** |
| `SET LOCAL app.tenant_id = 'acme'` | Transaction ends | Yes |
| `set_config('app.tenant_id', 'acme', true)` | Transaction ends | Yes |

Use `set_config` from code because it accepts a query parameter, while `SET` does not.

#### Step 5: Test across a reused connection

Install the Python database library with `pip install "psycopg[binary]"`. Save this as `test_rls.py`. Add a host or password to `DSN` (the connection details) if your server needs them.

```python
import psycopg

DSN = "dbname=ragdemo user=app_user"
CANARY = {"acme": "CANARY-ACME-7Q", "globex": "CANARY-GLOBEX-3M"}
# Deliberately NO tenant filter: the database must cover this bug.
QUERY = "SELECT tenant_id, body FROM chunks WHERE body ILIKE %s ORDER BY id"

def fetch_chunks(conn, tenant_id, term):
    with conn.transaction():                  # BEGIN ... COMMIT
        conn.execute("SELECT set_config('app.tenant_id', %s, true)", (tenant_id,))
        return conn.execute(QUERY, (f"%{term}%",)).fetchall()

def check_only_own(rows, tenant_id):
    # An empty result must not count as a pass.
    assert any(CANARY[tenant_id] in body for _, body in rows), "own row missing"
    for other, canary in CANARY.items():
        if other != tenant_id:
            assert all(canary not in body for _, body in rows), "LEAK"

def assert_role_cannot_bypass(conn):
    sql = """SELECT r.rolsuper, r.rolbypassrls, pg_has_role(c.relowner, 'MEMBER')
             FROM pg_roles r, pg_class c
             WHERE r.rolname = current_user AND c.oid = 'chunks'::regclass"""
    # not superuser, not BYPASSRLS, not the owner or a member of the owner role
    assert conn.execute(sql).fetchone() == (False, False, False)

def main():
    # One connection reused for every request, like a pool of size 1.
    with psycopg.connect(DSN, autocommit=True) as conn:
        assert_role_cannot_bypass(conn)
        for tenant_id in ["acme", "globex", "acme"]:
            check_only_own(fetch_chunks(conn, tenant_id, "renewal"), tenant_id)
            # Between requests no tenant is set, so nothing is visible.
            assert conn.execute(QUERY, ("%%",)).fetchall() == []   # %% matches all

        # A request that crashes midway must not leave its tenant behind.
        try:
            with conn.transaction():
                conn.execute("SELECT set_config('app.tenant_id', %s, true)", ("acme",))
                raise RuntimeError("simulated crash")
        except RuntimeError:
            pass
        assert conn.execute(QUERY, ("%%",)).fetchall() == []

        # Acme's request may not create a Globex row.
        try:
            with conn.transaction():
                conn.execute("SELECT set_config('app.tenant_id', %s, true)", ("acme",))
                conn.execute("INSERT INTO chunks VALUES (99, 'globex', 'planted')")
        except psycopg.errors.InsufficientPrivilege as e:
            print("write blocked:", e.diag.message_primary)
        else:
            raise AssertionError("cross-tenant write succeeded")
    print("PASS")

main()
```

**Why `autocommit=True`:** each `conn.transaction()` block then becomes a real `BEGIN`/`COMMIT`.

Run both files:

```bash
psql -d ragdemo -v ON_ERROR_STOP=1 -f setup.sql   # as an administrator
python3 test_rls.py
```

Output (run on PostgreSQL 16.16):

```text
write blocked: new row violates row-level security policy for table "chunks"
PASS
```

#### Step 6: Prove the test can fail

As an administrator, run `ALTER TABLE chunks DISABLE ROW LEVEL SECURITY;` and rerun. The test stops with `AssertionError: LEAK`. Then re-enable it.

**Why:** a test that has never failed may not be testing anything. Keep this test in your regression suite and run it on every database or query change.

---

### Faded Example

A support tool reads a `tickets` table. This part is already done:

```sql
CREATE TABLE tickets (
  tenant_id uuid NOT NULL,
  id        int  NOT NULL,
  subject   text NOT NULL,
  PRIMARY KEY (tenant_id, id)
);
ALTER TABLE tickets OWNER TO docs_owner;
GRANT SELECT, INSERT ON tickets TO app_user;
```

> [!question] Fill blanks ① to ⑧
>
> 
>
```sql
ALTER TABLE tickets ___①___;      -- apply policies to ordinary roles
ALTER TABLE tickets ___②___;      -- apply them to the owner too
CREATE POLICY tenant_isolation ON tickets
  USING      (tenant_id = ___③___)
  WITH CHECK ( ___④___ );
```
>
> 
>
```python
with psycopg.connect(DSN, autocommit=___⑤___) as conn:
    with conn.___⑥___():
        conn.execute("SELECT set_config('app.tenant_id', %s, ___⑦___)", (tenant_id,))
        rows = conn.execute("SELECT id, subject FROM tickets").fetchall()
```
>
> ⑧ On the same connection, after the block ends, what should a test assert about `SELECT count(*) FROM tickets`?

> [!check]- Answer & Why
>
> - ① `ENABLE ROW LEVEL SECURITY`
> - ② `FORCE ROW LEVEL SECURITY`
> - ③ `NULLIF(current_setting('app.tenant_id', true), '')::uuid`. The `::uuid` converts text to the column's type. Without `NULLIF`, a reused connection tries to convert `''` and raises an error.
> - ④ `tenant_id = NULLIF(current_setting('app.tenant_id', true), '')::uuid`. Writes need the same boundary as reads.
> - ⑤ `True`, so the block is a real transaction.
> - ⑥ `transaction`
> - ⑦ `true` in SQL, so the value is discarded at transaction end.
> - ⑧ The count is `0`. Also assert *inside* the block that the tenant sees its own rows, so an empty table cannot pass the test.

---

### Boundary Conditions & Failure Modes

#### Configuration traps

| Condition | What goes wrong | Response |
| --- | --- | --- |
| App logs in as a superuser, `BYPASSRLS` role, or unforced owner | Policy is skipped | Use a restricted role; check it at startup |
| Session-level setting with a pool | Next request inherits the tenant | Transaction-scoped setting only |
| `autocommit` off, and a query ran earlier | `conn.transaction()` becomes a nested sub-block, so the setting survives it | `autocommit=True` |
| `SET LOCAL` outside a transaction | Warning, no effect, zero rows | Safe but broken; open a transaction |
| A view (a saved query used like a table) | By default it uses the **view owner's** rights and can bypass | `security_invoker = true` (PostgreSQL 15+) |
| A `SECURITY DEFINER` function | Runs with its owner's rights | Avoid, or make the owner a restricted role |
| A second ordinary policy | Policies combine with **OR**, widening access | Review all policies on the table together |

#### Limits of the mechanism

- **Uniqueness checks ignore policies.** If `id` alone is unique, Globex can try inserting `id = 1`. A "duplicate key" error reveals that a hidden row uses it. Include `tenant_id` in unique keys. Foreign-key checks (references between tables) also bypass policies.
- **Whole-table operations are not row-filtered.** `TRUNCATE` empties a table regardless of policy. Never grant it to the application.
- **Copies outside the table are not covered.** Separate search indexes, caches, memory stores, and logs need their own isolation.
- **The database itself has bugs.** For example, [CVE-2026-14666](https://www.postgresql.org/support/security/CVE-2026-14666/) let cached policy decisions outlive role changes. It was fixed in 18.6, 17.11, 16.15, 15.19, and 14.24. Stay on current minor releases.
- **Attacker-written SQL can change the setting.** This design protects against mistakes in *your* queries. It is not a boundary against someone who can write queries. The transfer problem explores this.

Keep your explicit `WHERE tenant_id = ...` filters as well. The policy is the second layer that catches the one you forget.

#### Catch new tables automatically

A new table starts with row-level security off. Add this to your tests. It should return **no rows**:

```sql
SELECT c.relname
FROM pg_class c
JOIN pg_attribute a ON a.attrelid = c.oid AND a.attname = 'tenant_id'
WHERE c.relkind IN ('r', 'p')   -- ordinary and partitioned (split) tables
  AND NOT (c.relrowsecurity AND c.relforcerowsecurity);
```

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: repair this billing tool  
> An agent's `list_invoices` tool uses this setup. Invoice numbers are meant to be unique **per tenant**.
>
> 
>
```sql
CREATE ROLE billing LOGIN;              -- the application logs in as this
CREATE TABLE invoices (tenant_id text NOT NULL,
                       number int PRIMARY KEY, amount int NOT NULL);
ALTER TABLE invoices OWNER TO billing;
ALTER TABLE invoices ENABLE ROW LEVEL SECURITY;
CREATE POLICY p ON invoices USING (
  tenant_id = current_setting('app.tenant_id', true)
  OR current_setting('app.tenant_id', true) IS NULL);   -- "for admin scripts"
-- created by a superuser:
CREATE VIEW big_invoices AS SELECT * FROM invoices WHERE amount > 10000;
GRANT SELECT ON big_invoices TO billing;
```
>
> 
>
```python
conn.execute("SELECT set_config('app.tenant_id', %s, false)", (tenant_id,))
```
>
> Find every isolation flaw. Write the corrected setup, and describe a test.

> [!check]- Answer & Why
>
| Flaw | Why it leaks |
| --- | --- |
| App role owns the table, no `FORCE` | Owner bypasses the policy |
| `OR ... IS NULL` | Fail-open default: a fresh connection with no tenant sees everything |
| `false` in `set_config` | Tenant stays on the pooled connection |
| Superuser-owned view | Reads through the view bypass the policy |
| Unique on `number` alone | Duplicate errors reveal other tenants' numbers, and it breaks per-tenant numbering |
>
> Fix, run by an administrator (`docs_owner` comes from the worked example):
>
> 
>
```sql
CREATE ROLE billing_app LOGIN NOSUPERUSER NOBYPASSRLS;
ALTER TABLE invoices OWNER TO docs_owner;
ALTER TABLE invoices DROP CONSTRAINT invoices_pkey,
                     ADD PRIMARY KEY (tenant_id, number);
REVOKE ALL ON invoices, big_invoices FROM billing;
GRANT SELECT ON invoices, big_invoices TO billing_app;
ALTER TABLE invoices FORCE ROW LEVEL SECURITY;
DROP POLICY p ON invoices;
CREATE POLICY tenant_isolation ON invoices
  USING      (tenant_id = NULLIF(current_setting('app.tenant_id', true), ''))
  WITH CHECK (tenant_id = NULLIF(current_setting('app.tenant_id', true), ''));
ALTER VIEW big_invoices SET (security_invoker = true);
```
>
> In Python, connect as `billing_app` with `autocommit=True`, and call `set_config(..., true)` inside `conn.transaction()`.
>
> **Test:** on one connection, alternate Acme, Globex, Acme. Query both the table and the view. Assert that each tenant sees exactly its own invoice numbers, and that both return nothing between requests. Admin scripts get a separate, tightly held role, never a hole in the policy.

> [!question] Transfer: the flexible reporting tool  
> An agent has a `run_sql(query)` tool. Server code connects as `app_user`, opens a transaction, sets `app.tenant_id` from the session, then runs the model's `SELECT` against `chunks`. Row-level security is forced. The team says tenants are isolated.
>
> A retrieved document carries an indirect prompt injection. Are they right? Justify your answer and propose a design.

> [!check]- Answer & Why  
> **No.** The model-proposed query can change the setting the policy trusts. This single `SELECT` returned Globex's row inside an Acme transaction in testing:
>
> 
>
```sql
WITH s AS MATERIALIZED (
  SELECT set_config('app.tenant_id', 'globex', true) AS v)
SELECT c.body
FROM s, LATERAL (SELECT body FROM chunks
                 WHERE s.v IS NOT NULL OFFSET 0) c;
```
>
> The query first changes the tenant, then reads with the new value. Allowing only `SELECT` did not help. A stricter system prompt would not help either, because it leaves the capability in place.
>
> **Preferred design:** remove raw SQL. Offer fixed, parameterized tools such as `search_chunks(term)`, so the model supplies values and never query structure.
>
> **If raw SQL is truly required:** make identity something SQL cannot rewrite. Give each tenant its own database login with a short-lived scoped credential:
>
> 
>
```sql
CREATE POLICY by_login ON chunks
  USING (tenant_id = current_user);   -- the login name is the tenant
```
>
> Also create the tenant logins, grant them `SELECT`, and **drop `tenant_isolation`**. Otherwise the two policies combine with OR and the hole remains. Do not use one shared login that switches with `SET ROLE`, since attacker SQL could switch too. Review everything else each login can reach.

---

### Retention Anchors

**Decision triggers**

| When you see | Do this |
| --- | --- |
| A table with a `tenant_id` column | `ENABLE`, `FORCE`, write a policy, add a test |
| A connection pool | Set the tenant per transaction |
| A new view or `SECURITY DEFINER` function | Check whose rights it uses |
| A tool that accepts model-written SQL | Do not rely on a session setting for isolation |

**Invariant.** No request can read or write a row belonging to a tenant other than its session principal's, including when the query has no filter. It depends on a non-bypass role and SQL that your code, not the model, controls.

**Common error traps**

- "Enabled means everyone is restricted." Owners need `FORCE`; superusers and `BYPASSRLS` roles bypass regardless.
- "`SET` is per request." It is per connection.
- "The test returned no foreign rows, so it passed." Also check that own rows appear, and that the test fails when protection is off.
- "The database is covered, so tenants are isolated." Only the rows behind the policy are covered.

**Sources:** [PostgreSQL row security documentation](https://www.postgresql.org/docs/18/ddl-rowsecurity.html) · [CVE-2026-14666](https://www.postgresql.org/support/security/CVE-2026-14666/)
