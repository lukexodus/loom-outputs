## Build the Ledger Schema from a Blank File

### Advance Organizer

**Goal.** Starting from an empty file, write the tables of a double-entry ledger, then predict which bad rows and repeated business events the database will refuse.

**Refresher on the prerequisites**

- **Tables, keys and constraints (ch00.it03):** a primary key identifies a row, a foreign key must point to an existing row, and unique and check constraints refuse rows that break a stated rule.
- **Journal entries (ch02.it03):** one journal entry records one business event as posting lines that sum to zero in each currency, with debits positive and credits negative.

**When this procedure applies.** Use it when you create the place where value movements are recorded, such as payments, payouts, fees or prepaid credits, and more than one request or process can write to it.

**Terms used below**

| Term | Plain meaning |
| --- | --- |
| Schema | The definitions of your tables and their rules |
| Constraint | A rule the database checks on every write, whichever program sends it |
| `NULL` | SQL's marker for "no value" |
| Business event | Something that happened once in the real world, such as "charge `ch_8841` was captured" |
| Business reference | Columns whose values name that event, so a second copy of it has the same values |

This unit uses PostgreSQL. It assumes the webhook has already been verified as coming from the real provider.

> [!question] Entry Prediction  
> A table `entries` has an auto-generated `entry_id` as its primary key, plus an unconstrained `charge_id` column. The application does this for each payment webhook:
>
> 1. `SELECT` the entry with this `charge_id`.
> 2. If none is found, `INSERT` the entry and its postings, then commit.
>
> The provider delivers the webhook for `ch_8841` twice at nearly the same moment. The database runs at READ COMMITTED. What ends up in the ledger?

> [!check]- Answer & Why  
> **Two entries can be recorded, so the seller is credited twice.**
>
> Both sessions can run the `SELECT` before either commits. Each sees no row, so each inserts. This is the check-then-act gap you met in ch01.it05.
>
> The generated ID does not help. The first row gets one number and the second gets another, so both are "unique". The ID names the **row**, not the **payment**.
>
> Application validation is not enough either. The check was correct when it ran and out of date when the code acted on it. The database has to be told what makes two events the same.

### Conceptual Why + Worked Example

**The scenario.** A buyer pays 100.00 USD to a marketplace through a payment provider called `acmepay`.

- The marketplace keeps a 10.00 fee, so it owes the seller 90.00.
- The provider charges the marketplace 3.20, so it will send 96.80.

All amounts are stored as whole minor units (here, cents).

#### Step 1: List what must be refused

Write the refusals before the tables. Each one becomes a rule.

| Bad input | Rule that refuses it |
| --- | --- |
| A posting for an entry that does not exist | Foreign key to `entries` |
| A posting to an account that does not exist | Foreign key to `accounts` |
| A EUR amount posted to a USD account | Two-column foreign key |
| A line that moves zero | Check constraint |
| The same line number twice in one entry | Unique constraint |
| A missing value | `NOT NULL` |
| The same business event recorded twice | Unique business reference |

The first six are **line-level integrity** rules: they guard each individual row and its links. The last one guards the event.

#### Step 2: Know the shape

```mermaid
erDiagram
    ACCOUNTS ||--o{ POSTINGS : "account_id and currency"
    ENTRIES ||--o{ POSTINGS : "entry_id"
    ACCOUNTS {
        bigint account_id PK
        text code UK
        text account_type
        text currency
    }
    ENTRIES {
        bigint entry_id PK
        text source_system UK
        text source_reference UK
        text event_type UK
    }
    POSTINGS {
        bigint posting_id PK
        bigint entry_id FK
        bigint account_id FK
        bigint amount_minor
        text currency FK
    }
```

The three `UK` columns in `ENTRIES` form **one** combined unique key. An **account** is a named bucket, an **entry** is one event, and a **posting** is one line of that event.

There is deliberately **no `balance` column**. Overwriting a balance destroys the previous value and invites lost updates. Here the balance is derived by adding up postings.

#### Step 3: Write `ledger.sql`

```sql
CREATE TABLE accounts (
    account_id    bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    code          text NOT NULL,
    account_type  text NOT NULL,
    currency      text NOT NULL,
    CONSTRAINT accounts_code_uq UNIQUE (code),
    CONSTRAINT accounts_type_ck CHECK (account_type IN
        ('asset', 'liability', 'equity', 'revenue', 'expense')),
    CONSTRAINT accounts_currency_ck CHECK (currency ~ '^[A-Z]{3}$'),
    -- lets postings point at the pair (account, currency)
    CONSTRAINT accounts_id_currency_uq UNIQUE (account_id, currency)
);
```

- `GENERATED ALWAYS AS IDENTITY` means the database numbers the rows itself.
- `~ '^[A-Z]{3}$'` means "exactly three capital letters".
- One account holds one currency, so sums never mix currencies within an account.

```sql
CREATE TABLE entries (
    entry_id          bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    source_system     text NOT NULL,
    source_reference  text NOT NULL,
    event_type        text NOT NULL,
    description       text NOT NULL,
    created_at        timestamptz NOT NULL DEFAULT now(),
    CONSTRAINT entries_business_ref_uq
        UNIQUE (source_system, source_reference, event_type),
    CONSTRAINT entries_source_ck
        CHECK (source_system ~ '^[a-z0-9_]+$'),
    CONSTRAINT entries_reference_ck
        CHECK (source_reference <> ''
               AND source_reference = btrim(source_reference)),
    CONSTRAINT entries_event_type_ck
        CHECK (event_type IN ('payment_captured', 'payout_sent'))
);
```

Why three columns form the business reference:

- `source_system` says **who** issued the reference, because two providers may reuse the same text.
- `source_reference` says **which thing**. Use the charge's ID, not a delivery attempt number or your request's timestamp.
- `event_type` says **what happened** to it. It is your own closed list, so two spellings cannot sneak past the key.

`btrim` removes leading and trailing spaces, so the check refuses a padded reference such as `'ch_8841 '`.

```sql
CREATE TABLE postings (
    posting_id    bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    entry_id      bigint  NOT NULL,
    line_no       integer NOT NULL,
    account_id    bigint  NOT NULL,
    amount_minor  bigint  NOT NULL,
    currency      text    NOT NULL,
    CONSTRAINT postings_entry_fk
        FOREIGN KEY (entry_id) REFERENCES entries (entry_id),
    CONSTRAINT postings_account_currency_fk
        FOREIGN KEY (account_id, currency)
        REFERENCES accounts (account_id, currency),
    CONSTRAINT postings_line_uq UNIQUE (entry_id, line_no),
    CONSTRAINT postings_line_no_ck CHECK (line_no > 0),
    CONSTRAINT postings_nonzero_ck CHECK (amount_minor <> 0)
);
```

The two-column foreign key asks, "Is there an account with this ID **and** this currency?" A single-column key would accept euros into a dollar account.

#### Step 4: Record one event, all or nothing

Add this to the same file.

```sql
INSERT INTO accounts (code, account_type, currency) VALUES
    ('provider_receivable_usd', 'asset',     'USD'),  -- id 1
    ('provider_cost_usd',       'expense',   'USD'),  -- id 2
    ('seller_payable_42_usd',   'liability', 'USD'),  -- id 3
    ('fee_revenue_usd',         'revenue',   'USD');  -- id 4

BEGIN;
INSERT INTO entries (source_system, source_reference, event_type, description)
VALUES ('acmepay', 'ch_8841', 'payment_captured', 'Order 5012')
RETURNING entry_id \gset

INSERT INTO postings (entry_id, line_no, account_id, amount_minor, currency)
VALUES (:entry_id, 1, 1,  9680, 'USD'),
       (:entry_id, 2, 2,   320, 'USD'),
       (:entry_id, 3, 3, -9000, 'USD'),
       (:entry_id, 4, 4, -1000, 'USD');
COMMIT;
```

`\gset` is a command of `psql`, PostgreSQL's terminal client. It saves the returned `entry_id` in a variable used as `:entry_id`.

The lines sum to $9680 + 320 - 9000 - 1000 = 0$. The entry and its lines share one transaction, so a failure leaves neither behind.

Run it on a new database:

```bash
createdb ledger_lab
psql -d ledger_lab -v ON_ERROR_STOP=1 -f ledger.sql
```

Then derive the balances:

```sql
SELECT account_id, currency, SUM(amount_minor) AS balance_minor
FROM postings
GROUP BY account_id, currency
ORDER BY account_id;
```

The result is `9680`, `320`, `-9000` and `-1000` for accounts 1 to 4.

#### Step 5: Try to break it

> [!question] Predict each probe  
> Each probe runs on its own after the file above. Is it refused (by which constraint) or accepted?
>
| Probe | Attempt |
| --- | --- |
| P1 | Posting `(1, 5, 1, 0, 'USD')` |
| P2 | Posting `(1, 5, 999, 100, 'USD')` |
| P3 | Posting `(1, 5, 1, 100, 'EUR')` |
| P4 | Posting `(999, 1, 1, 100, 'USD')` |
| P5 | Posting `(1, 1, 1, 100, 'USD')` |
| P6 | Entry `acmepay`, `ch_8841`, `payment_captured`, new description |
| P7 | Entry `otherpay`, `ch_8841`, `payment_captured` |
| P8 | Entry `acmepay`, `ch_8841`, `PaymentCaptured` |
| P9 | Posting `(1, 5, 1, 500, 'USD')` |
>
> Posting values are listed as `(entry_id, line_no, account_id, amount_minor, currency)`.

> [!check]- Answer & Why
>
| Probe | Result | Why |
| --- | --- | --- |
| P1 | Refused: `postings_nonzero_ck` | The line moves nothing |
| P2 | Refused: `postings_account_currency_fk` | No account 999 |
| P3 | Refused: `postings_account_currency_fk` | Account 1 is USD, not EUR |
| P4 | Refused: `postings_entry_fk` | No entry 999 |
| P5 | Refused: `postings_line_uq` | Entry 1 already has line 1 |
| P6 | Refused: `entries_business_ref_uq` | Same event; the description is not part of the key |
| P7 | **Accepted** | A different source issued the reference |
| P8 | Refused: `entries_event_type_ck` | Not in the closed list |
| P9 | **Accepted** | The row is valid on its own, although entry 1 now sums to +500 |
>
> P9 is the important surprise. These constraints cannot check a total across several rows.
>
> To reset, run `dropdb ledger_lab`, then create it and load the file again.

#### Step 6: Handle the refused duplicate

Now replay the race from the Entry Prediction.

```mermaid
sequenceDiagram
    participant A as Delivery A
    participant DB as Database
    participant B as Delivery B
    A->>DB: BEGIN, insert entry for ch_8841
    B->>DB: BEGIN, insert entry for ch_8841
    Note over DB,B: B waits because A has not finished
    A->>DB: insert postings, COMMIT
    DB-->>A: committed
    DB-->>B: unique violation
    B->>DB: ROLLBACK
    Note over B: report already recorded
```

If A rolls back instead, B's insert goes through, so the event is not lost. The unique constraint closes the gap even at READ COMMITTED.

The application catches **that one** violation and treats it as "already recorded".

```python
from psycopg import errors

def record_capture(conn, charge_id, order_no, gross, fee, cost):
    # conn: a psycopg 3 connection opened with autocommit=True
    if any(type(v) is not int for v in (gross, fee, cost)):
        raise TypeError("money must arrive as whole minor units")

    lines = [(1, gross - cost), (2, cost),
             (3, -(gross - fee)), (4, -fee)]      # (account_id, amount)
    lines = [(a, amt) for a, amt in lines if amt != 0]

    try:
        with conn.transaction():                  # commit or roll back together
            entry_id = conn.execute(
                "INSERT INTO entries (source_system, source_reference,"
                " event_type, description)"
                " VALUES (%s, %s, %s, %s) RETURNING entry_id",
                ("acmepay", charge_id, "payment_captured", f"Order {order_no}"),
            ).fetchone()[0]
            for line_no, (account_id, amount) in enumerate(lines, start=1):
                conn.execute(
                    "INSERT INTO postings (entry_id, line_no, account_id,"
                    " amount_minor, currency) VALUES (%s, %s, %s, %s, 'USD')",
                    (entry_id, line_no, account_id, amount),
                )
    except errors.UniqueViolation as e:
        if e.diag.constraint_name != "entries_business_ref_uq":
            raise                                 # a different bug: surface it
        return "already recorded"
    return "recorded"
```

Application checks and database constraints work together. The code rejects a non-integer early, and the database settles the race that the code cannot.

### Faded Example

**New situation.** A tutoring business uses a provider, `quickpay`, through two merchant accounts: `ph` (PHP) and `jp` (JPY). Each merchant account numbers its payments separately, so both can issue `pay_1001`.

PHP has two decimal places (1,500.00 PHP is `150000`). JPY has none (5,000 JPY is `5000`).

> [!question] Fill blanks A to E  
> The `accounts` table is the same as before.
>
> 
>
```sql
CREATE TABLE entries (
    entry_id          bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    source_system     text NOT NULL,
    merchant_account  text NOT NULL,
    source_reference  text NOT NULL,
    event_type        text NOT NULL
        CHECK (event_type IN ('lesson_paid', 'tutor_paid_out')),
    UNIQUE ( __A__ )
);

CREATE TABLE postings (
    entry_id      bigint  NOT NULL REFERENCES entries (entry_id),
    line_no       integer NOT NULL CHECK (line_no > 0),
    account_id    bigint  NOT NULL,
    amount_minor  __B__   NOT NULL CHECK ( __C__ ),
    currency      text    NOT NULL,
    PRIMARY KEY (entry_id, line_no),
    FOREIGN KEY ( __D__ ) REFERENCES __E__
);
```

> [!check]- Answer & Why
>
> - **A:** `source_system, merchant_account, source_reference, event_type`. Without `merchant_account`, a real Japanese payment would be refused as a copy of a Philippine one.
> - **B:** `bigint`. Money is a whole number of minor units. Binary floating-point types cannot hold many decimal fractions exactly.
> - **C:** `amount_minor <> 0`.
> - **D:** `account_id, currency`.
> - **E:** `accounts (account_id, currency)`.

> [!question] Predict the outcomes  
> Account 1 is a PHP account. Entry 1 is `quickpay`, `ph`, `pay_1001`, `lesson_paid`.
>
> 1. Insert the same four values with `jp` in place of `ph`.
> 2. Insert entry 1's four values again.
> 3. Post `5000`, `'JPY'` to account 1.
> 4. A developer means 1,500.50 PHP and writes `1500.50`, unquoted, as `amount_minor` for account 1.

> [!check]- Answer & Why
>
> 1. **Accepted.** The merchant account differs, so it is a different event.
> 2. **Refused** by the unique constraint.
> 3. **Refused** by the two-column foreign key.
> 4. **Accepted and stored as `1501`**, which means 15.01 PHP. PostgreSQL rounds a decimal value when assigning it to a `bigint` column. The intended value was `150050`.
>
> An integer column controls what is **stored**, not whether the input was right. Convert and validate amounts before they reach SQL.

### Boundary Conditions & Failure Modes

#### What the schema cannot see

| Failure | Why it gets through |
| --- | --- |
| Entry with no lines, one line, or a non-zero total | Line-level rules inspect one row at a time |
| An existing posting is changed or deleted | These constraints do not forbid `UPDATE` or `DELETE` |
| Two payouts together exceed what the seller is owed | They have different references; this is a double-spend |
| `100` sent when 100.00 USD was meant | `100` is a valid integer meaning 1.00 USD |
| Currency `ZZZ` | It has the right shape but is not a real currency |
| Webhook uses the charge ID, nightly job uses the order number | Two keys, so the database sees two events |

For unbalanced entries, you can **detect** what you cannot yet prevent:

```sql
SELECT entry_id, currency, SUM(amount_minor) AS off_by
FROM postings
GROUP BY entry_id, currency
HAVING SUM(amount_minor) <> 0;
```

`HAVING` filters the groups, so only broken entries appear. An entry with no lines forms no group and needs a second query:

```sql
SELECT entry_id FROM entries
WHERE entry_id NOT IN (SELECT entry_id FROM postings);
```

#### Traps in the business reference

- **`NULL` slips through.** By default, a unique constraint treats `NULL` values as different from each other, and a check passes when its result is unknown. Keep every key column `NOT NULL`.
- **Same reference, different content.** If a repeat of `ch_8841` carries another amount, the key still refuses it. Compare it with the stored lines and raise an alert on a mismatch instead of silently accepting it.
- **Catching too much.** Treating every database error as "duplicate" tells the provider an event is safe when nothing was saved.

#### Where the database's reach ends

The provider can take the money and your program can crash before committing. No constraint can record a row that was never sent.

A distributed two-phase commit (every system promises first, then all commit together) is generally not offered by external payment APIs. You find such gaps later by comparing your ledger with the provider's settlement file, its list of what it actually moved. Storing the provider's reference makes that matching possible.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted: freelance platform  
> Close this page and open a blank file. Clients pay freelancers in EUR or GBP through a provider. The provider takes a cost and the platform takes a fee.
>
> Write `accounts`, `entries` and `postings`. Then predict:
>
> 1. The webhook for charge `pi_77` arrives twice.
> 2. Two differently named notifications report that same capture, and your handler maps both to `payment_captured` with `pi_77`.
> 3. A GBP line is posted to a EUR account.
> 4. An entry arrives with a `NULL` reference.
> 5. An entry has only its positive lines.
> 6. The handler records `pi_77`; a nightly job records the same payment as `invoice_310`.

> [!check]- Answer & Why  
> Your names may differ. These rules must be present.
>
| Table | Essential rules |
| --- | --- |
| `accounts` | Primary key; unique `code`; checked `account_type` and `currency`; unique `(account_id, currency)` |
| `entries` | Primary key; `NOT NULL` source, reference and event type; unique across all three; checked event type |
| `postings` | Primary key; foreign key to entry; two-column foreign key to account; `bigint` non-zero amount; unique `(entry_id, line_no)`; all `NOT NULL` |
>
> 1. **Second refused.** Same business reference.
> 2. **Second refused.** The key describes the event, not the notification's name.
> 3. **Refused** by the two-column foreign key.
> 4. **Refused** by `NOT NULL`.
> 5. **Accepted.** Balance spans several rows.
> 6. **Accepted, so the money is recorded twice.** Every code path must build the same reference for the same event.

> [!question] Transfer: co-working credits  
> A co-working space sells room-hour credits. Members buy packs, receive a monthly grant, and spend one credit per booked hour. The door scanner may report one booking twice.
>
> 1. What replaces the `currency` column and its check?
> 2. What business reference would you use for a redemption and for a monthly grant?
> 3. Two different bookings both try to spend the last credit. Does your schema stop this?

> [!check]- Answer & Why
>
> 1. Use an `asset_code` column in `accounts` and `postings`, limited to a closed list such as `'USD'` and `'ROOM_HOUR'`. The three-letter check would refuse `ROOM_HOUR`. Keep amounts as whole units, and make each entry sum to zero per asset. A counter-account such as `hours_issued` gives unit movements their other side, much like the foreign-exchange position account.
> 2. For a redemption: `('bookings', booking_id, 'credits_redeemed')`. For a grant: `('membership', member ID plus billing month, 'credits_granted')`, such as `m_17:2027-01`. A scan ID or timestamp changes on each repeat, so it would not catch duplicates. Add the new event types to the closed list.
> 3. **No.** The two bookings are different events, so both references are valid. Uniqueness answers "Has this happened already?", not "Is there enough left?"

### Retention Anchors

**Decision triggers**

- "This message might arrive twice" means you need a unique business reference.
- "This value must match something in another table" means you need a foreign key, possibly on two columns.
- "This rule spans several rows" means your line-level constraints do not cover it.

**Invariants**

- One business event has exactly one business reference, whichever code path records it.
- Every posting belongs to an existing entry and to an account in the same currency.
- Money is a whole number of minor units with a currency beside it.
- Balances are derived from postings.

**Error traps**

| Tempting belief | Correction |
| --- | --- |
| "My code checks first" | Two sessions can both pass the check |
| "Every row has a unique ID" | A duplicate event simply gets a new ID |
| "The column is `bigint`, so amounts are safe" | Fractions can be rounded on the way in |
| "All constraints pass, so the books balance" | A valid line can sit in an unbalanced entry |

**Next Steps:** In **ch02.it08, Make the Database Refuse Bad History**, you will tackle the bad history this schema still accepts. Keep your `ledger.sql` and rerun probe P9 as your starting failure.
