## Make the Database Refuse Bad History

### Advance Organizer

**A failure to start from.** A buyer pays USD 100.00. The seller should get 90.00 and the platform keeps 10.00. A new release forgets the fee line:

| Account | Amount (cents) |
| --- | --- |
| provider_receivable (money the payment provider holds for you) | +10000 |
| seller_payable (money you owe the seller) | −9000 |
| *fee line missing* |  |
| **Sum** | **+1000, should be 0** |

Each line is legal by itself: the account exists, the currency matches, the amount is a non-zero integer. The transaction is atomic, so the database faithfully saves **all** of the wrong entry.

In *Transactions from Your Program*, "all or nothing" protected you from half-written data. It does not know what *correct* data is. In *Journal Entries Whose Postings Sum to Zero*, you learned the rule. Now you make the database enforce it.

**Goal.** Build three protections:

1. A **commit-time balance check**, so an unbalanced entry cannot be saved.
2. **Append-only privileges**, so your application cannot edit or delete history.
3. A **single posting function**, the one door through which the application writes.

**Use this procedure when** rows must be correct *as a group* and, once saved, must not be changed by the application.

**You need** transactions, `GROUP BY`, and your accounts, entries and postings tables. This unit uses PostgreSQL, and the core SQL was tested on version 16. Signed amounts mean debit positive, credit negative. The application's login and how it is protected are taken as given.

---

> [!question] Entry Prediction  
> A developer proposes: "Add a `CHECK` constraint so each entry's lines sum to zero." Suppose some rule did run **immediately after each inserted line**.
>
> 1. What happens to a *correct* three-line charge?
> 2. At which statement *should* an unbalanced entry fail?

> [!check]- Answer & Why
>
> 1. It is rejected at the first line. After inserting `+10000`, the sum is `+10000`. A correct entry is unbalanced while it is being built.
> 2. At `COMMIT`, the first moment the program declares the entry finished.
>
> A `CHECK` constraint also cannot do this job. It is meant to test **the one row being written**. PostgreSQL rejects a subquery inside it (`cannot use subquery in check constraint`), so it cannot add up the other lines.

---

### Conceptual Why + Worked Example

#### Three new ideas

**Commit-time balance check.** A *trigger* is a function the database runs by itself when rows change. A *constraint trigger* marked `DEFERRABLE INITIALLY DEFERRED` waits: it is queued at each insert and runs at `COMMIT`. If it raises an error, the whole transaction is rolled back.

**Append-only privileges.** A *role* is a database identity. A *privilege* is a permission given to a role, such as reading or updating one table. Your application's role gets permission to read, and no permission to insert, update or delete directly.

**Single posting function.** A function marked `SECURITY DEFINER` runs with the permissions of its **owner**, not of the caller. The application may call it, and only the function writes to the tables.

```mermaid
sequenceDiagram
    participant A as App role
    participant F as post_entry function
    participant T as Ledger tables
    participant C as Balance check
    A->>F: BEGIN, then call post_entry
    F->>T: insert 1 header and its lines
    Note over C: checks are queued, not yet run
    F-->>A: entry_id (not yet permanent)
    A->>T: COMMIT
    T->>C: run queued checks
    alt at least 2 lines and every currency sums to 0
        C-->>A: COMMIT succeeds
    else any rule is broken
        C-->>A: error, everything rolled back
    end
    A--xT: direct INSERT, UPDATE, DELETE refused
```

#### Step 1: Separate the owner from the application

Run the setup as a database administrator.

```sql
CREATE ROLE ledger_owner NOLOGIN;  -- owns everything; nobody logs in as it
CREATE ROLE ledger_app LOGIN;      -- what your program connects as
CREATE SCHEMA ledger AUTHORIZATION ledger_owner;  -- a schema is a named folder
SET ROLE ledger_owner;             -- create the objects as the owner
```

**Why:** a table's owner controls it. If the application owned the tables, it could give itself any permission back.

#### Step 2: The tables (recap)

```sql
CREATE TABLE ledger.accounts (
  account_id   bigint PRIMARY KEY,
  name         text    NOT NULL UNIQUE,
  account_type text    NOT NULL CHECK (account_type IN
                 ('asset','liability','equity','revenue','expense')),
  currency     char(3) NOT NULL,
  UNIQUE (account_id, currency)
);
CREATE TABLE ledger.entries (
  entry_id     bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  business_ref text        NOT NULL UNIQUE,  -- e.g. 'charge:ch_1'
  created_at   timestamptz NOT NULL DEFAULT now()
);
CREATE TABLE ledger.postings (
  posting_id   bigint  GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  entry_id     bigint  NOT NULL REFERENCES ledger.entries,
  account_id   bigint  NOT NULL,
  currency     char(3) NOT NULL,
  amount_minor bigint  NOT NULL CHECK (amount_minor <> 0),
  FOREIGN KEY (account_id, currency)
    REFERENCES ledger.accounts (account_id, currency)
);
INSERT INTO ledger.accounts VALUES
  (1,'provider_receivable','asset','USD'),
  (2,'seller_payable','liability','USD'),
  (3,'platform_fee_revenue','revenue','USD');
```

These line-level constraints stay. They check each row; the next step checks the group.

#### Step 3: The commit-time balance check

The code is in PL/pgSQL, PostgreSQL's language for functions. `NEW` means the row just inserted.

```sql
CREATE FUNCTION ledger.check_entry_balanced() RETURNS trigger
LANGUAGE plpgsql
SET search_path = pg_catalog, pg_temp
AS $$
BEGIN
  IF (SELECT count(*) FROM ledger.postings
      WHERE entry_id = NEW.entry_id) < 2 THEN
    RAISE EXCEPTION 'entry % has fewer than 2 postings', NEW.entry_id;
  END IF;

  IF EXISTS (SELECT 1 FROM ledger.postings
             WHERE entry_id = NEW.entry_id
             GROUP BY currency
             HAVING SUM(amount_minor) <> 0) THEN
    RAISE EXCEPTION 'entry % is unbalanced', NEW.entry_id;
  END IF;

  RETURN NULL;  -- ignored for triggers that run after the insert
END $$;

CREATE CONSTRAINT TRIGGER entry_must_balance
  AFTER INSERT ON ledger.entries
  DEFERRABLE INITIALLY DEFERRED
  FOR EACH ROW EXECUTE FUNCTION ledger.check_entry_balanced();

CREATE CONSTRAINT TRIGGER posting_must_balance
  AFTER INSERT ON ledger.postings
  DEFERRABLE INITIALLY DEFERRED
  FOR EACH ROW EXECUTE FUNCTION ledger.check_entry_balanced();
```

**Why each choice:**

- `GROUP BY currency`: `+100 USD` and `−100 EUR` add to zero as bare numbers but balance nothing.
- Trigger on **entries** too: a header with no lines never fires the postings trigger.
- `search_path` is the list of schemas searched for unqualified names. Fixing it, and writing `ledger.` in front of tables, stops a caller from substituting look-alike objects.

#### Step 4: The single door

`jsonb` is PostgreSQL's type for JSON data. `jsonb_to_recordset` turns a JSON list into rows.

```sql
CREATE FUNCTION ledger.post_entry(p_business_ref text, p_lines jsonb)
RETURNS bigint
LANGUAGE plpgsql
SECURITY DEFINER
SET search_path = pg_catalog, pg_temp
AS $$
DECLARE
  v_entry bigint;
BEGIN
  INSERT INTO ledger.entries (business_ref)
  VALUES (p_business_ref)
  RETURNING entry_id INTO v_entry;   -- keep the new id

  INSERT INTO ledger.postings (entry_id, account_id, currency, amount_minor)
  SELECT v_entry, l.account_id, l.currency, l.amount_minor
  FROM jsonb_to_recordset(p_lines)
       AS l(account_id bigint, currency char(3), amount_minor bigint);

  RETURN v_entry;
END $$;
```

**Why:** the caller cannot choose an existing `entry_id`. Every call creates a **new** entry, so the application cannot slip extra lines into an old one. A repeated `business_ref` (a webhook delivered twice) hits the unique constraint and the second call fails.

#### Step 5: Hand out permissions

```sql
REVOKE ALL ON ALL TABLES IN SCHEMA ledger FROM PUBLIC, ledger_app;
REVOKE ALL ON FUNCTION ledger.post_entry(text, jsonb) FROM PUBLIC;
GRANT USAGE ON SCHEMA ledger TO ledger_app;
GRANT SELECT ON ledger.accounts, ledger.entries, ledger.postings TO ledger_app;
GRANT EXECUTE ON FUNCTION ledger.post_entry(text, jsonb) TO ledger_app;
RESET ROLE;
```

`PUBLIC` means every role. By default, everyone may execute a new function, which is dangerous for one running with the owner's permissions. So revoke first, then grant by name.

#### Step 6: Prove it by trying to break it

```sql
SET ROLE ledger_app;
BEGIN;
SELECT ledger.post_entry('charge:ch_2', '[
  {"account_id":1,"currency":"USD","amount_minor":10000},
  {"account_id":2,"currency":"USD","amount_minor":-9000}]');
-- returns an id: no error yet
COMMIT;
-- ERROR: entry ... is unbalanced

UPDATE ledger.postings SET amount_minor = 1;
-- ERROR: permission denied for table postings
RESET ROLE;
```

**Why this matters to your program:** a returned `entry_id` is not success. Only a successful `COMMIT` is. Do not tell a user or another system that money was recorded before then.

#### What the protections do not cover

Now run this **as the administrator**, after a good charge has been committed:

```sql
UPDATE ledger.postings SET amount_minor = amount_minor * 2;
```

It **succeeds**. The entries still sum to zero, and history now says something else. Revoking `UPDATE` from the application restricts the application only. A *superuser* (an all-powerful administrator role) bypasses permission checks. A table owner can grant permissions back or disable triggers.

| Layer | Stops | Does not stop |
| --- | --- | --- |
| Line constraints | A zero amount, a wrong currency for the account | An unbalanced group |
| Balance check | Unbalanced or one-sided **new** entries | A balanced but wrong entry |
| Privileges | Application edits and deletes | Owner or superuser changes |
| Posting function | Application adding lines to old entries | A balanced posting to the wrong account |

So the accurate claim is "**the application role** cannot rewrite history", not "history cannot be rewritten". Detecting administrator changes needs a separate mechanism with evidence kept outside their control.

---

### Faded Example

A wallet service needs the same protection. These already exist, owned by `wallet_owner`:

- `wallet.entries(entry_id, business_ref)`
- `wallet.lines(entry_id, account_id, currency, amount_minor)`
- `wallet.check_entry()`, a copy of the check function that reads `wallet.lines`
- `wallet.post_entry(text, jsonb)`, a copy of the posting function body

> [!question] Fill in blanks ① to ⑥
>
> 
>
```sql
-- inside wallet.check_entry()
IF EXISTS (SELECT 1 FROM wallet.lines
           WHERE entry_id = NEW.entry_id
           ①______________________________) THEN
  RAISE EXCEPTION 'unbalanced';
END IF;

CREATE CONSTRAINT TRIGGER line_check
  AFTER INSERT ON wallet.lines
  ②______________________________
  FOR EACH ROW EXECUTE FUNCTION wallet.check_entry();

CREATE CONSTRAINT TRIGGER header_check
  AFTER INSERT ON ③______________
  DEFERRABLE INITIALLY DEFERRED
  FOR EACH ROW EXECUTE FUNCTION wallet.check_entry();

ALTER FUNCTION wallet.post_entry(text, jsonb) ④______________;

REVOKE ALL ON wallet.entries, wallet.lines FROM PUBLIC, wallet_app;
REVOKE ALL ON FUNCTION wallet.post_entry(text, jsonb) FROM ⑤________;
GRANT USAGE ON SCHEMA wallet TO wallet_app;
GRANT SELECT ON wallet.entries, wallet.lines TO wallet_app;
GRANT ⑥________ ON FUNCTION wallet.post_entry(text, jsonb) TO wallet_app;
```

> [!check]- Answer & Why
>
> 1. `GROUP BY currency HAVING SUM(amount_minor) <> 0`: finds any currency that fails to balance.
> 2. `DEFERRABLE INITIALLY DEFERRED`: without it, a correct entry is rejected partway through.
> 3. `wallet.entries`: catches an entry with no lines.
> 4. `SECURITY DEFINER`: lets the function write although the caller cannot. Its `search_path` must already be fixed, as in the worked example.
> 5. `PUBLIC`: removes the default permission to execute.
> 6. `EXECUTE`: the application's only way to write.

---

### Boundary Conditions & Failure Modes

- **Balanced is not correct.** A fee of 1.00 instead of 10.00, with the seller given 99.00, passes every check here.
- **It does not stop a double-spend.** Two payouts can each check the same available amount, then each post a balanced entry. Both pass. This is the check-then-act gap, and it needs its own protection.
- **Inserts are what is checked.** These triggers do not run on `UPDATE` or `DELETE`. For the application, privileges cover those.
- **Rounding is still your job.** The function rejects `100.5` as a `bigint` amount. Your code must apply the declared rounding mode and allocate any remainder first. Never calculate money with floating-point types.
- **Do not add an editable `balance` column beside this.** It would be a second record of the money that none of these protections covers. Derive balances from postings.
- **The database cannot include the payment provider in your `COMMIT`.** The provider may charge a card while your transaction rolls back. A refused entry then leaves an orphaned charge, so surface the error and keep the event available to process again. Never "fix" it by dropping a line.
- **Gaps in `entry_id` are normal.** A rolled-back insert can still use up a number.
- **Existing data is not rechecked.** Adding these triggers to an old ledger validates only new inserts. Query the old rows for violations.
- **Other databases differ.** Deferred constraint triggers and these role commands are PostgreSQL features or syntax. Check what yours offers before copying the design.

---

### Exit Check (Unassisted Problem & Transfer)

Close the worked example before you start.

> [!question] Problem 1: Build the protection  
> A ticketing system records entitlements. Each event's tickets must net to zero within every batch. `tix_owner` owns these tables, and `box_office` is the application role:
>
> - `tix.batches(batch_id identity, business_ref unique)`
> - `tix.moves(move_id identity, batch_id, holder text, event_code text, units bigint)`
>
> Write the check function, triggers, posting function `record_batch` and permissions.

> [!check]- Answer & Why
>
> 
>
```sql
CREATE FUNCTION tix.check_batch() RETURNS trigger
LANGUAGE plpgsql SET search_path = pg_catalog, pg_temp AS $$
BEGIN
  IF (SELECT count(*) FROM tix.moves WHERE batch_id = NEW.batch_id) < 2 THEN
    RAISE EXCEPTION 'batch \% has fewer than 2 moves', NEW.batch_id;
  END IF;
  IF EXISTS (SELECT 1 FROM tix.moves WHERE batch_id = NEW.batch_id
             GROUP BY event_code HAVING sum(units) <> 0) THEN
    RAISE EXCEPTION 'batch \% is unbalanced', NEW.batch_id;
  END IF;
  RETURN NULL;
END $$;

CREATE CONSTRAINT TRIGGER batch_must_balance AFTER INSERT ON tix.batches
  DEFERRABLE INITIALLY DEFERRED
  FOR EACH ROW EXECUTE FUNCTION tix.check_batch();
CREATE CONSTRAINT TRIGGER move_must_balance AFTER INSERT ON tix.moves
  DEFERRABLE INITIALLY DEFERRED
  FOR EACH ROW EXECUTE FUNCTION tix.check_batch();

CREATE FUNCTION tix.record_batch(p_business_ref text, p_moves jsonb)
RETURNS bigint
LANGUAGE plpgsql SECURITY DEFINER SET search_path = pg_catalog, pg_temp AS $$
DECLARE v_batch bigint;
BEGIN
  INSERT INTO tix.batches (business_ref) VALUES (p_business_ref)
  RETURNING batch_id INTO v_batch;
  INSERT INTO tix.moves (batch_id, holder, event_code, units)
  SELECT v_batch, m.holder, m.event_code, m.units
  FROM jsonb_to_recordset(p_moves)
       AS m(holder text, event_code text, units bigint);
  RETURN v_batch;
END $$;

REVOKE ALL ON tix.batches, tix.moves FROM PUBLIC, box_office;
REVOKE ALL ON FUNCTION tix.record_batch(text, jsonb) FROM PUBLIC;
GRANT USAGE ON SCHEMA tix TO box_office;
GRANT SELECT ON tix.batches, tix.moves TO box_office;
GRANT EXECUTE ON FUNCTION tix.record_batch(text, jsonb) TO box_office;
```
>
> The key transfer is that `event_code` plays the role of currency: it is the unit that must balance on its own.

> [!question] Problem 2: Predict each outcome
>
> 1. `box_office` begins a transaction, records `−2` for event A and `+2` for event B, then commits.
> 2. `box_office` runs `UPDATE tix.moves SET units = 1`.
> 3. A superuser runs `UPDATE tix.moves SET units = units * 3`.

> [!check]- Answer & Why
>
> 1. The call returns an id and **`COMMIT` fails**. The total is zero, but neither event balances.
> 2. **Fails immediately** with permission denied. No commit-time check is involved.
> 3. **Succeeds.** Every batch still balances, the superuser bypasses permissions, and the triggers cover inserts only.

> [!question] Transfer: Review a teammate's design  
> The application role has `SELECT` and `INSERT` on `entries` and `postings`, with no `UPDATE` or `DELETE`. There is one deferred per-currency sum trigger, on `postings` only. The teammate says, "History is now append-only and valid."
>
> Find two kinds of bad history that still get in.

> [!check]- Answer & Why
>
> 1. **An empty header.** No posting is inserted, so no check runs. If it takes `business_ref = 'charge:ch_9'`, the real posting for that charge is later rejected as a duplicate, and the value is never recorded.
> 2. **New lines on an old entry.** Adding `+500` and `−500` to last month's entry keeps the sum at zero but changes what that entry says, without any `UPDATE`.
>
> **Fix:** remove direct `INSERT`, expose only the posting function, and check headers as well as lines. "No rows were edited" does not mean "no entry changed".

---

### Retention Anchors

**Decision triggers**

- Rule about **one row** → line-level constraint.
- Rule about a **group of new rows** → deferred constraint trigger.
- "Who may change this?" → privileges.
- "What shape may a write take?" → single posting function.

**Invariants**

- Every committed entry has at least two postings and sums to zero **in each currency**.
- The application creates whole new entries and cannot update or delete postings.

**Error traps**

| Tempting thought | Correction |
| --- | --- |
| "A `CHECK` can sum the entry." | It tests a row. The group is checked at `COMMIT`. |
| "The function returned an id, so it saved." | Wait for `COMMIT` to succeed. |
| "No `UPDATE` privilege means immutable." | Only for that role. Administrators can still change history. |
| "It balances, so it is right." | Balance does not prove the amounts or accounts are correct. |

**Say it from memory:** *Check the group at commit, give the app one door, and name exactly who can still get around it.*
