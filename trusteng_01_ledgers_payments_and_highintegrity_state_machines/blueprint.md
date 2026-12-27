# Course Blueprint: TrustEng 01 — Ledgers, Payments and High-Integrity State Machines

- **Expertise Level:** `novice`
- **Learning Goal:** Given an unseen multi-party financial or entitlement workflow with asynchronous external payment/webhook providers, design and implement an immutable double-entry ledger, transactional outbox, idempotent state-machine transitions, automated three-way reconciliation, and tamper-evident audit trail that cannot silently lose or duplicate value under retries, concurrency, or partial failure unaided.
- **Assumed Prerequisites:** Whole-number arithmetic, including division with a remainder, Rearranging one simple equation, such as solving a = b + c for c, Writing a short program with variables, if-statements, loops and functions in one general-purpose language (syntax may be looked up), Editing text files and running commands in a terminal
- **Detected Pre-Training Gaps:** Money as integer minor units paired with a currency code, Why binary floating point cannot hold decimal amounts exactly, Relational tables, keys and constraints, Basic SQL reads, aggregates and writes, Database transactions driven from a program, Interleaved execution and the lost update anomaly, Write skew and SQL isolation levels, The accounting balance equation, Debit, credit and signed-amount conventions

## Learner Baseline

Target Expertise Level: novice
Do NOT Assume (teach from scratch if needed): Any domain's foundations or prerequisites — teach and reinforce fundamentals explicitly from first principles in every topic, Syntax-level code recall — require the learner to produce code in the course rather than supplying it for them, Manual derivation of formulas — derive every formula in-place instead of skipping to the result, Algebraic manipulation beyond rearranging a single equation, Calculus as an active tool (limits, derivatives, integrals), Probability and statistics formalism (distributions, estimators, hypothesis tests), Formal proof technique and abstraction hierarchies, Tutorial-style step-following that never requires unaided production
Domain [Machine Learning | novice]: known=none specified (Teach from first principles; assume no prior exposure in this domain.)

## Prerequisite Flow

```mermaid
flowchart TD
    ch00_it01["ch00.it01: Money as a Count of Minor Units"]
    ch00_it02["ch00.it02: Why Binary Floating Point Corrupts Money"]
    ch00_it01 --> ch00_it02
    ch00_it03["ch00.it03: Tables, Keys and Constraints"]
    ch00_it04["ch00.it04: Reading and Changing Rows with SQL"]
    ch00_it03 --> ch00_it04
    ch00_it05["ch00.it05: Transactions from Your Program: All or Nothing"]
    ch00_it04 --> ch00_it05
    ch00_it06["ch00.it06: Two Sessions at Once: The Lost Update"]
    ch00_it05 --> ch00_it06
    ch00_it07["ch00.it07: Write Skew and Isolation Levels"]
    ch00_it06 --> ch00_it07
    ch00_it08["ch00.it08: The Balance Equation: What We Hold and Whom We Owe"]
    ch00_it01 --> ch00_it08
    ch00_it09["ch00.it09: Debits, Credits and Signed Amounts"]
    ch00_it08 --> ch00_it09
    ch01_it01["ch01.it01: The Running Case: One Marketplace Order, Many Parties"]
    ch00_it01 --> ch01_it01
    ch00_it08 --> ch01_it01
    ch01_it02["ch01.it02: Requests, Responses and Webhooks at a Payment Provider"]
    ch01_it01 --> ch01_it02
    ch01_it03["ch01.it03: Crime Scene 1: The Double-Spend under READ COMMITTED"]
    ch00_it06 --> ch01_it03
    ch01_it01 --> ch01_it03
    ch01_it04["ch01.it04: Crime Scene 2: Penny Drift across Splits and Currencies"]
    ch00_it02 --> ch01_it04
    ch01_it01 --> ch01_it04
    ch01_it05["ch01.it05: Crime Scene 3: The Repeated Webhook and the Orphaned Charge"]
    ch00_it05 --> ch01_it05
    ch01_it02 --> ch01_it05
    ch01_it06["ch01.it06: Crime Scene 4: Saved but Never Announced"]
    ch00_it05 --> ch01_it06
    ch01_it01 --> ch01_it06
    ch01_it07["ch01.it07: Turn Each Crime into an Executable Invariant Check"]
    ch00_it04 --> ch01_it07
    ch01_it03 --> ch01_it07
    ch01_it04 --> ch01_it07
    ch01_it05 --> ch01_it07
    ch01_it06 --> ch01_it07
    ch02_it01["ch02.it01: The Balance That Forgot Its History"]
    ch00_it04 --> ch02_it01
    ch01_it07 --> ch02_it01
    ch02_it02["ch02.it02: Chart of Accounts: Whose Value Is It?"]
    ch00_it09 --> ch02_it02
    ch02_it01 --> ch02_it02
    ch02_it03["ch02.it03: Journal Entries Whose Postings Sum to Zero"]
    ch00_it09 --> ch02_it03
    ch02_it02 --> ch02_it03
    ch02_it04["ch02.it04: Posting a Multi-Party Sale through Its Whole Life"]
    ch01_it02 --> ch02_it04
    ch02_it03 --> ch02_it04
    ch02_it05["ch02.it05: Split without Creating or Destroying a Cent"]
    ch01_it04 --> ch02_it05
    ch02_it04 --> ch02_it05
    ch02_it06["ch02.it06: Cross Currencies without Mixing Them"]
    ch02_it05 --> ch02_it06
    ch02_it07["ch02.it07: Build the Ledger Schema from a Blank File"]
    ch00_it03 --> ch02_it07
    ch02_it03 --> ch02_it07
    ch02_it08["ch02.it08: Make the Database Refuse Bad History"]
    ch00_it05 --> ch02_it08
    ch02_it07 --> ch02_it08
    ch02_it09["ch02.it09: Correct by Adding, Never by Editing"]
    ch02_it04 --> ch02_it09
    ch02_it08 --> ch02_it09
    ch02_it10["ch02.it10: Fast Balances as a Verified Cache"]
    ch01_it07 --> ch02_it10
    ch02_it08 --> ch02_it10
    ch03_it01["ch03.it01: One Statement That Checks and Spends"]
    ch01_it03 --> ch03_it01
    ch02_it10 --> ch03_it01
    ch03_it02["ch03.it02: Queue at the Account: Row Locks and Lock Order"]
    ch03_it01 --> ch03_it02
    ch03_it03["ch03.it03: Optimistic Concurrency: Write Only If Unchanged"]
    ch03_it01 --> ch03_it03
    ch03_it04["ch03.it04: Write Skew in Money: Separate Rows, Shared Limit"]
    ch00_it07 --> ch03_it04
    ch03_it02 --> ch03_it04
    ch03_it05["ch03.it05: SERIALIZABLE and the Whole-Transaction Retry Loop"]
    ch03_it03 --> ch03_it05
    ch03_it04 --> ch03_it05
    ch03_it06["ch03.it06: Balance Holds: Reserve, Capture, Release"]
    ch02_it09 --> ch03_it06
    ch03_it04 --> ch03_it06
    ch03_it07["ch03.it07: The Capture That Races the Expiry"]
    ch03_it05 --> ch03_it07
    ch03_it06 --> ch03_it07
    ch03_it08["ch03.it08: Build a Concurrency Harness and Try to Break Your Holds"]
    ch01_it07 --> ch03_it08
    ch03_it07 --> ch03_it08
    ch04_it01["ch04.it01: Three Outcomes, Not Two"]
    ch01_it05 --> ch04_it01
    ch04_it02["ch04.it02: Idempotency Keys on Outbound Calls"]
    ch02_it07 --> ch04_it02
    ch04_it01 --> ch04_it02
    ch04_it03["ch04.it03: Be the Idempotent Server"]
    ch03_it01 --> ch04_it03
    ch04_it02 --> ch04_it03
    ch04_it04["ch04.it04: Who Sent This? The Fixed Auth Boundary and Signed Webhooks"]
    ch01_it02 --> ch04_it04
    ch04_it03 --> ch04_it04
    ch04_it05["ch04.it05: The Webhook Inbox: Store First, Apply Once"]
    ch02_it08 --> ch04_it05
    ch04_it03 --> ch04_it05
    ch04_it04 --> ch04_it05
    ch04_it06["ch04.it06: Missing and Out-of-Order Events: The Recovery Sweeper"]
    ch04_it01 --> ch04_it06
    ch04_it05 --> ch04_it06
    ch04_it07["ch04.it07: Retry Discipline: Backoff, Jitter and Escalation"]
    ch04_it02 --> ch04_it07
    ch04_it06 --> ch04_it07
    ch05_it01["ch05.it01: From Scattered Flags to Explicit States"]
    ch02_it09 --> ch05_it01
    ch04_it01 --> ch05_it01
    ch05_it02["ch05.it02: Guarded Transitions with Compare-and-Set"]
    ch03_it03 --> ch05_it02
    ch05_it01 --> ch05_it02
    ch05_it03["ch05.it03: State Change and Money Move Together"]
    ch02_it08 --> ch05_it03
    ch05_it02 --> ch05_it03
    ch05_it04["ch05.it04: Waiting States, Late Events and Contradictions"]
    ch04_it06 --> ch05_it04
    ch05_it03 --> ch05_it04
    ch05_it05["ch05.it05: Reserve, Call, Confirm: Paying Money Out"]
    ch03_it06 --> ch05_it05
    ch04_it02 --> ch05_it05
    ch05_it04 --> ch05_it05
    ch05_it06["ch05.it06: Partial Captures, Refunds and Disputes"]
    ch02_it09 --> ch05_it06
    ch03_it04 --> ch05_it06
    ch05_it03 --> ch05_it06
    ch05_it07["ch05.it07: Replay Testing: Shuffle, Duplicate, Assert"]
    ch01_it07 --> ch05_it07
    ch05_it04 --> ch05_it07
    ch05_it06 --> ch05_it07
    ch06_it01["ch06.it01: The Transactional Outbox"]
    ch01_it06 --> ch06_it01
    ch05_it03 --> ch06_it01
    ch06_it02["ch06.it02: Build the Relay: Claim, Publish, Mark"]
    ch03_it02 --> ch06_it02
    ch04_it07 --> ch06_it02
    ch06_it01 --> ch06_it02
    ch06_it03["ch06.it03: Idempotent Consumers and Per-Order Sequencing"]
    ch04_it05 --> ch06_it03
    ch06_it02 --> ch06_it03
    ch06_it04["ch06.it04: Why Two-Phase Commit Cannot Cover a Payment API"]
    ch01_it06 --> ch06_it04
    ch04_it01 --> ch06_it04
    ch05_it01 --> ch06_it04
    ch06_it05["ch06.it05: Sagas: Local Commits plus Compensations"]
    ch02_it09 --> ch06_it05
    ch06_it01 --> ch06_it05
    ch06_it04 --> ch06_it05
    ch06_it06["ch06.it06: Implement an Orchestrated Saga"]
    ch05_it02 --> ch06_it06
    ch06_it03 --> ch06_it06
    ch06_it05 --> ch06_it06
    ch06_it07["ch06.it07: When the Compensation Fails"]
    ch04_it07 --> ch06_it07
    ch06_it06 --> ch06_it07
    ch06_it08["ch06.it08: Crash-Injection Drill across the Workflow"]
    ch05_it07 --> ch06_it08
    ch06_it07 --> ch06_it08
    ch07_it01["ch07.it01: Three Witnesses to the Same Money"]
    ch02_it04 --> ch07_it01
    ch07_it02["ch07.it02: Parse a Settlement File without Corrupting It"]
    ch00_it02 --> ch07_it02
    ch07_it01 --> ch07_it02
    ch07_it03["ch07.it03: Ingest the Same File Twice, Safely"]
    ch04_it03 --> ch07_it03
    ch07_it02 --> ch07_it03
    ch07_it04["ch07.it04: Matching: References First, Then Batch Payouts"]
    ch02_it05 --> ch07_it04
    ch07_it03 --> ch07_it04
    ch07_it05["ch07.it05: Classify the Breaks"]
    ch07_it04 --> ch07_it05
    ch07_it06["ch07.it06: Reconciliation Items as a State Machine"]
    ch05_it02 --> ch07_it06
    ch07_it05 --> ch07_it06
    ch07_it07["ch07.it07: Resolve Breaks with Entries, Not Edits"]
    ch02_it09 --> ch07_it07
    ch05_it03 --> ch07_it07
    ch07_it06 --> ch07_it07
    ch07_it08["ch07.it08: Automate the Three-Way Run"]
    ch01_it07 --> ch07_it08
    ch07_it07 --> ch07_it08
    ch08_it01["ch08.it01: What an Audit Trail Must Answer"]
    ch05_it03 --> ch08_it01
    ch07_it07 --> ch08_it01
    ch08_it02["ch08.it02: Hash Chains That Expose Edits"]
    ch04_it03 --> ch08_it02
    ch08_it01 --> ch08_it02
    ch08_it03["ch08.it03: Anchors and Independent Verification"]
    ch02_it08 --> ch08_it03
    ch08_it02 --> ch08_it03
    ch08_it04["ch08.it04: Append to a Chain under Concurrency"]
    ch03_it02 --> ch08_it04
    ch06_it01 --> ch08_it04
    ch08_it03 --> ch08_it04
    ch08_it05["ch08.it05: Entitlements as Ledger Units"]
    ch02_it07 --> ch08_it05
    ch03_it06 --> ch08_it05
    ch05_it03 --> ch08_it05
    ch08_it06["ch08.it06: Transfer Drill 1: From Story to Invariants and Failure Points"]
    ch01_it07 --> ch08_it06
    ch06_it05 --> ch08_it06
    ch07_it01 --> ch08_it06
    ch08_it05 --> ch08_it06
    ch08_it07["ch08.it07: Transfer Drill 2: Choose and Defend Each Control"]
    ch06_it08 --> ch08_it07
    ch07_it08 --> ch08_it07
    ch08_it04 --> ch08_it07
    ch08_it06 --> ch08_it07
    ch08_it08["ch08.it08: Capstone: Build and Attack an Unseen System"]
    ch08_it07 --> ch08_it08
```

## Chapter 0: Pre-training: Exact Money, Transactions and Accounting Signs *(Pre-Training)*

The smallest toolkit needed before any money system can be reasoned about: exact amounts, all-or-nothing writes, what goes wrong with two writers, and how value is signed.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch00.it01` | Money as a Count of Minor Units | `conceptual` | Minor unit stored as an integer, Currency exponent, Amount paired with currency code | Whole-number arithmetic, including division with a remainder | Every currency has 100 minor units per major unit; An amount is meaningful without its currency code | - |
| `ch00.it02` | Why Binary Floating Point Corrupts Money | `mixed` | Binary fraction approximation, Accumulating representation error, Exact integer and decimal types | ch00.it01, Writing a short program with variables, if-statements, loops and functions in one general-purpose language (syntax may be looked up) | Floating-point types are safe for currency math if you round for display; A double has so many digits that errors never reach a cent | - |
| `ch00.it03` | Tables, Keys and Constraints | `factual` | Table, row and primary key, Foreign key reference, Uniqueness and check constraints | Editing text files and running commands in a terminal | Constraints are unnecessary when the application already validates input | - |
| `ch00.it04` | Reading and Changing Rows with SQL | `procedural` | SELECT with WHERE, SUM with GROUP BY, INSERT and UPDATE with rows-affected count | ch00.it03 | An UPDATE without a WHERE clause changes only one row; An UPDATE that matches no rows raises an error | - |
| `ch00.it05` | Transactions from Your Program: All or Nothing | `procedural` | Commit and rollback, Atomicity and durability, Parameterized statements run from code | ch00.it04, Writing a short program with variables, if-statements, loops and functions in one general-purpose language (syntax may be looked up) | Consecutive statements in one function are automatically atomic; A COMMIT can never fail | - |
| `ch00.it06` | Two Sessions at Once: The Lost Update | `conceptual` | Interleaved sessions, READ COMMITTED visibility, Lost update | ch00.it05 | Being inside a transaction stops others from changing a value I have read; Concurrency bugs need thousands of users to appear | - |
| `ch00.it07` | Write Skew and Isolation Levels | `conceptual` | Transaction snapshot, Isolation levels, Write skew | ch00.it06 | REPEATABLE READ rules out every anomaly; Isolation level names behave identically in every database | - |
| `ch00.it08` | The Balance Equation: What We Hold and Whom We Owe | `conceptual` | Assets and liabilities, Equity, revenue and expense, Accounting equation | ch00.it01, Rearranging one simple equation, such as solving a = b + c for c | Any money received is income; A liability is a sign that something went wrong | - |
| `ch00.it09` | Debits, Credits and Signed Amounts | `procedural` | Debit and credit sides, Normal balance side, Signed convention: debit positive, credit negative | ch00.it08 | Debit means money out and credit means money in; A credit on our bank statement is also a credit in our own books | - |

## Chapter 1: Crime Scenes: How Correct-Looking Code Loses or Duplicates Value

Reproduce four failure patterns before learning any fix, then turn each into a check that can catch it.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch01.it01` | The Running Case: One Marketplace Order, Many Parties | `conceptual` | Multi-party value flow, Records versus real money, Value-integrity invariant | ch00.it01, ch00.it08 | Our database is where the money actually is; If every function passes its test, the money is safe | `metaphor_illustration`: A shopkeeper's notebook on a counter and the actual cash in a vault in another building: the database is a record about value held and moved elsewhere, and the two can disagree. |
| `ch01.it02` | Requests, Responses and Webhooks at a Payment Provider | `factual` | HTTP API request and response, JSON payload, Webhook callback | ch01.it01, Writing a short program with variables, if-statements, loops and functions in one general-purpose language (syntax may be looked up) | The API response is always the final outcome of a payment; A webhook arrives exactly once and in order | - |
| `ch01.it03` | Crime Scene 1: The Double-Spend under READ COMMITTED | `mixed` | Check-then-act gap, Double-spend, Reproducible interleaving | ch00.it06, ch01.it01 | Putting the check and the write in one transaction is enough at the default isolation level; The timing window is too small to matter in production | `scene`: Two checkout counters, each clerk holding a private photocopy of the same wallet card reading 100.00, both handing over 80.00 of goods at once. |
| `ch01.it04` | Crime Scene 2: Penny Drift across Splits and Currencies | `procedural` | Independent-rounding drift, Unallocated remainder, Currency conversion rounding | ch00.it02, ch01.it01 | Switching to integers removes every rounding problem; One-cent differences cancel out over time | - |
| `ch01.it05` | Crime Scene 3: The Repeated Webhook and the Orphaned Charge | `mixed` | Duplicate delivery, Crash window, Orphaned charge | ch00.it05, ch01.it02 | Error handling around the provider call also covers a process crash; A provider resends a webhook only if my handler did nothing | - |
| `ch01.it06` | Crime Scene 4: Saved but Never Announced | `conceptual` | Message queue, Dual write, Partial failure | ch00.it05, ch01.it01 | Publishing immediately after COMMIT is as good as atomic; Publishing before COMMIT solves the problem | - |
| `ch01.it07` | Turn Each Crime into an Executable Invariant Check | `procedural` | Invariant written as a query, Detection versus prevention, Violation report | ch00.it04, ch01.it03, ch01.it04, ch01.it05, ch01.it06 | No exception raised means no value was lost; Detecting a violation is the same as preventing it | - |

## Chapter 2: The Immutable Double-Entry Ledger

Replace an editable balance with append-only entries that must balance, so every unit of value has a source, a destination and a reason.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch02.it01` | The Balance That Forgot Its History | `conceptual` | Destructive update, Append-only journal, Derived balance | ch00.it04, ch01.it07 | A mutable balance column is safe for money as long as updates are transactional; Application logs can reconstruct financial history well enough | `comparison`: Left: a whiteboard total repeatedly wiped and rewritten. Right: a bound, page-numbered journal with each movement in ink and the total computed at the foot. |
| `ch02.it02` | Chart of Accounts: Whose Value Is It? | `conceptual` | Chart of accounts, Account type assignment, User wallet as platform liability | ch00.it09, ch02.it01 | A customer's wallet balance is the platform's asset; One account per user is all a ledger needs | `concept_diagram`: A two-pan balance with labelled containers: what the platform holds on one pan, whom it owes and what it has earned on the other. |
| `ch02.it03` | Journal Entries Whose Postings Sum to Zero | `mixed` | Journal entry, Posting line, Zero-sum per currency invariant | ch00.it09, ch02.it02 | One business event is one row on one account; Amounts in different currencies can offset one another | - |
| `ch02.it04` | Posting a Multi-Party Sale through Its Whole Life | `procedural` | Provider receivable (clearing) account, Seller payable, Platform fee revenue and provider cost | ch01.it02, ch02.it03 | A successful card charge means the cash is already in our bank; The platform's revenue is the whole amount the buyer paid | - |
| `ch02.it05` | Split without Creating or Destroying a Cent | `procedural` | Declared rounding mode, Remainder allocation, Conservation by construction | ch01.it04, ch02.it04 | Rounding each share independently will add back to the total; The language's default rounding is a safe money policy | - |
| `ch02.it06` | Cross Currencies without Mixing Them | `mixed` | Foreign-exchange position account, Rate captured on the entry, Explicit rounding-residual account | ch02.it05 | Convert at report time using today's rate; A two-currency entry is balanced if the converted values look equal | - |
| `ch02.it07` | Build the Ledger Schema from a Blank File | `procedural` | Accounts, entries and postings tables, Line-level integrity constraints, Unique business reference | ch00.it03, ch02.it03 | Validation in application code is sufficient; An auto-generated ID is enough to detect a duplicated business event | - |
| `ch02.it08` | Make the Database Refuse Bad History | `procedural` | Commit-time balance check, Append-only privileges, Single posting function | ch00.it05, ch02.it07 | A per-row CHECK constraint can verify that an entry's lines sum to zero; Revoking UPDATE means even an administrator cannot alter history | - |
| `ch02.it09` | Correct by Adding, Never by Editing | `mixed` | Reversing entry, Refund as a new event, Effective time versus recorded time | ch02.it04, ch02.it08 | Deleting a wrong entry keeps the books cleaner; A refund rolls the original sale back | - |
| `ch02.it10` | Fast Balances as a Verified Cache | `mixed` | Materialized balance, Same-transaction maintenance, Trial balance and recomputation check | ch01.it07, ch02.it08 | Having a ledger means a stored balance is always forbidden; A background job can update the cached balance later without risk | - |

## Chapter 3: Race-Free Spending and Balance Holds

Make each spend decision and its write indivisible, then reserve value with holds that only one outcome can consume.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch03.it01` | One Statement That Checks and Spends | `procedural` | Atomic conditional update, Rows-affected as the decision result, Non-negative balance constraint | ch01.it03, ch02.it10 | Any UPDATE is race-free, even one writing a value computed earlier in code; READ COMMITTED makes double-spending unavoidable | - |
| `ch03.it02` | Queue at the Account: Row Locks and Lock Order | `procedural` | Row lock with SELECT FOR UPDATE, Deadlock, Consistent lock ordering | ch03.it01 | A row lock also blocks ordinary reads of that row; A deadlock leaves data half-written | - |
| `ch03.it03` | Optimistic Concurrency: Write Only If Unchanged | `procedural` | Version column, Compare-and-swap write, Re-read and retry | ch03.it01 | Optimistic locking takes a database lock when the row is read; After a conflict, it is fine to resend the same computed write | - |
| `ch03.it04` | Write Skew in Money: Separate Rows, Shared Limit | `conceptual` | Multi-row limit invariant, Insert that existing-row locks miss, Forcing contenders through one shared row | ch00.it07, ch03.it02 | Locking the existing hold rows also stops a new hold being inserted; REPEATABLE READ protects a limit computed with SUM | `metaphor_illustration`: One envelope holding 100.00 and two people who each glance at it, then write their own separate 80.00 promise slip; neither touches the other's slip. |
| `ch03.it05` | SERIALIZABLE and the Whole-Transaction Retry Loop | `procedural` | As-if-one-at-a-time execution, Serialization failure, Retry wrapper free of external side effects | ch03.it03, ch03.it04 | SERIALIZABLE runs transactions one at a time so they never fail; Retrying only the failed statement or the COMMIT is enough | - |
| `ch03.it06` | Balance Holds: Reserve, Capture, Release | `mixed` | Posted versus available balance, Hold record, Capture and release | ch02.it09, ch03.it04 | Placing a hold moves the money; Releasing a hold means deleting its record | `annotated_object`: A wallet with one pocket clipped shut and tagged for an order: the notes are still inside the wallet but cannot be spent. |
| `ch03.it07` | The Capture That Races the Expiry | `procedural` | Hold expiry, Single-winner status change, Expiry condition inside the write | ch03.it05, ch03.it06 | Checking the expiry time in code just before capturing is enough; The expiry job and a capture will never run at the same moment | - |
| `ch03.it08` | Build a Concurrency Harness and Try to Break Your Holds | `procedural` | Barrier-synchronized concurrent test, Post-run invariant assertions, Contention-based choice of control | ch01.it07, ch03.it07 | A concurrency test that passes once shows the race is gone | - |

## Chapter 4: Unreliable Messengers: Idempotency and Webhooks

Treat every external call as succeeded, failed or unknown, and make sending or receiving anything twice harmless.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch04.it01` | Three Outcomes, Not Two | `conceptual` | Unknown outcome, Definitive versus ambiguous failure, Query before deciding | ch01.it05 | A timeout means the charge did not happen; Any error response guarantees nothing happened at the provider | `metaphor_illustration`: A phone call to a bank clerk that cuts out just after 'please send the money': the caller holds a dead handset and cannot see whether the clerk acted. |
| `ch04.it02` | Idempotency Keys on Outbound Calls | `procedural` | Idempotent operation, One key per business intent, Persist intent before calling | ch02.it07, ch04.it01 | Generate a new key for every attempt; A provider remembers an idempotency key forever | - |
| `ch04.it03` | Be the Idempotent Server | `procedural` | Claim a key by unique insert, Request fingerprint (hash), Stored response replay | ch03.it01, ch04.it02 | Looking up the key and then inserting it if absent is safe; A reused key with different parameters should simply be processed | - |
| `ch04.it04` | Who Sent This? The Fixed Auth Boundary and Signed Webhooks | `factual` | Authenticated-caller boundary (brief OAuth/OIDC recap), Keyed-hash (HMAC) webhook signature, Replay time window | ch01.it02, ch04.it03 | A valid signature means the event has not been seen before; Parsing and re-serializing the body keeps the signature valid | - |
| `ch04.it05` | The Webhook Inbox: Store First, Apply Once | `procedural` | Durable inbox table, Deduplication by provider event ID, Effect and processed mark in one transaction | ch02.it08, ch04.it03, ch04.it04 | Remembering seen IDs in memory is enough; Acknowledging before the event is durably stored is harmless | - |
| `ch04.it06` | Missing and Out-of-Order Events: The Recovery Sweeper | `mixed` | Out-of-order delivery, Authoritative state fetch, Recovery sweeper | ch04.it01, ch04.it05 | Events arrive in the order things happened; No webhook means nothing happened | - |
| `ch04.it07` | Retry Discipline: Backoff, Jitter and Escalation | `procedural` | Exponential backoff, Random jitter, Escalation queue for exhausted retries | ch04.it02, ch04.it06 | Retrying immediately and often gets through faster; Running out of retries means the operation failed | - |

## Chapter 5: Idempotent State Machines for Money

Give each payment an explicit lifecycle whose transitions take effect at most once and carry their ledger postings with them.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch05.it01` | From Scattered Flags to Explicit States | `conceptual` | State and event, Legal transition, Terminal state, Authorize versus capture | ch02.it09, ch04.it01 | A few boolean columns are simpler and just as safe; A state diagram is documentation that the code need not enforce | `comparison`: Left: independent toggle switches for paid, refunded and failed, all on at once. Right: one selector dial that can rest in only one labelled position, with one-way notches. |
| `ch05.it02` | Guarded Transitions with Compare-and-Set | `procedural` | Transition table, Guarded state update, Already-applied versus illegal | ch03.it03, ch05.it01 | Read the state, check it in code, then write the new state; Zero rows updated always signals an error | - |
| `ch05.it03` | State Change and Money Move Together | `procedural` | Atomic transition with posting, Posting keyed to its transition, Idempotent effect | ch02.it08, ch05.it02 | Change the state now and post to the ledger in a later job; Idempotent means the second call must fail | - |
| `ch05.it04` | Waiting States, Late Events and Contradictions | `mixed` | In-flight state with a named resolver, Complete state-by-event table, Contradiction escalation | ch04.it06, ch05.it03 | Unexpected events can be discarded safely; After a timeout, mark the payment failed so the user can try again | - |
| `ch05.it05` | Reserve, Call, Confirm: Paying Money Out | `procedural` | Reserve-before-call ordering, Confirm only on evidence, Release only on definitive failure | ch03.it06, ch04.it02, ch05.it04 | Call the provider first and deduct the balance after it succeeds; Release the reservation whenever the call raises an error | - |
| `ch05.it06` | Partial Captures, Refunds and Disputes | `mixed` | Cumulative amount limits, Partial refund, Chargeback path | ch02.it09, ch03.it04, ch05.it03 | A captured payment can no longer lose money; Two individually valid partial refunds can be approved independently | - |
| `ch05.it07` | Replay Testing: Shuffle, Duplicate, Assert | `procedural` | Event-order permutation, Duplicate injection, Per-step invariant assertion | ch01.it07, ch05.it04, ch05.it06 | Testing the successful path in its natural order is sufficient | - |

## Chapter 6: Transactional Outbox and Sagas

Make saving a change and intending to announce it one atomic fact, then coordinate multi-step work with compensations instead of a distributed transaction.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch06.it01` | The Transactional Outbox | `conceptual` | Outbox table, Message recorded in the same commit, Separate relay process | ch01.it06, ch05.it03 | The outbox sends the message during the database transaction; A retry loop around publish is as safe as an outbox | `metaphor_illustration`: A clerk who writes in the ledger and drops a sealed letter into the desk's out-tray in one motion; a courier collects from the tray later and may deliver a copy twice. |
| `ch06.it02` | Build the Relay: Claim, Publish, Mark | `procedural` | Polling relay, Claiming rows with SKIP LOCKED, At-least-once delivery | ch03.it02, ch04.it07, ch06.it01 | Marking sent after publishing gives exactly-once delivery; Marking sent before publishing is the safer order | - |
| `ch06.it03` | Idempotent Consumers and Per-Order Sequencing | `procedural` | Consumer inbox, Effectively-once processing, Per-entity sequence number | ch04.it05, ch06.it02 | The message broker's guarantees make consumer checks unnecessary; Messages arrive in the order their outbox rows were created | - |
| `ch06.it04` | Why Two-Phase Commit Cannot Cover a Payment API | `conceptual` | Prepare and commit phases, In-doubt blocking, Participant support requirement | ch01.it06, ch04.it01, ch05.it01 | Distributed two-phase commit is practical across external payment APIs; Authorize-then-capture is the same as prepare-then-commit | `comparison`: Left: two offices with drawers locked mid-transaction, waiting for a coordinator who has walked away. Right: each office closes its own books at once and sends a correction slip if the deal falls through. |
| `ch06.it05` | Sagas: Local Commits plus Compensations | `conceptual` | Saga, Compensating action, Point of no return | ch02.it09, ch06.it01, ch06.it04 | A compensation erases the original step the way a rollback does; A saga hides its intermediate states from others like a transaction does | - |
| `ch06.it06` | Implement an Orchestrated Saga | `procedural` | Persisted saga state, Orchestration versus choreography, Resume after crash | ch05.it02, ch06.it03, ch06.it05 | The orchestrator can track progress in memory; Choreography removes the need to know where a workflow stands | - |
| `ch06.it07` | When the Compensation Fails | `mixed` | Retriable idempotent compensation, Stuck-saga state, Human intervention runbook | ch04.it07, ch06.it06 | Compensating actions always succeed; A saga that has exhausted retries can be logged and dropped | - |
| `ch06.it08` | Crash-Injection Drill across the Workflow | `procedural` | Injected crash points, Recovery assertion, End-to-end value conservation | ch05.it07, ch06.it07 | Unit tests with fake dependencies exercise partial failure adequately | - |

## Chapter 7: Automated Three-Way Reconciliation

Assume something still slipped through, and asynchronously compare ledger, provider and bank until every item is matched or explained.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch07.it01` | Three Witnesses to the Same Money | `conceptual` | Independent sources: ledger, provider report, bank statement, Three-way match, Settlement lag | ch02.it04 | If our ledger balances, reality agrees with it; The provider's report shows what actually reached our bank | `scene`: Three witnesses to one sale holding differently shaped slips: the platform's journal line today, the provider's report line net of fee tomorrow, and the bank's single larger deposit days later. |
| `ch07.it02` | Parse a Settlement File without Corrupting It | `procedural` | Settlement file (CSV) layout, Exact amount parsing, Control totals | ch00.it02, ch07.it01 | Parse amounts as floating point and round at the end; A file that parses without errors is complete | - |
| `ch07.it03` | Ingest the Same File Twice, Safely | `procedural` | File fingerprint, Line-level natural key, Immutable raw staging | ch04.it03, ch07.it02 | A filename identifies a file's content; Delete and reload is a safe way to rerun | - |
| `ch07.it04` | Matching: References First, Then Batch Payouts | `procedural` | Reference-key matching, Batch decomposition: gross - fees - refunds = net, Match each item at most once | ch02.it05, ch07.it03 | Matching on amount and date is reliable; One bank deposit corresponds to one charge | `annotated_object`: One bank deposit envelope opened on a table: many charge slips inside, with fee and refund slips set against them, netting to the figure on the envelope. |
| `ch07.it05` | Classify the Breaks | `factual` | Item missing on one side, Amount or currency mismatch, Timing difference | ch07.it04 | Every unmatched line is a bug; A tolerance can safely absorb small differences | - |
| `ch07.it06` | Reconciliation Items as a State Machine | `procedural` | Item lifecycle: unmatched, matched, break, resolved, Aging window, Rerunnable matching | ch05.it02, ch07.it05 | Reconciliation is a report regenerated from scratch each day | - |
| `ch07.it07` | Resolve Breaks with Entries, Not Edits | `procedural` | Suspense account, Adjusting entry linked to its break, Approval before write-off | ch02.it09, ch05.it03, ch07.it06 | Edit the ledger row so it agrees with the bank; External data is always right, so auto-correct to match it | - |
| `ch07.it08` | Automate the Three-Way Run | `procedural` | Scheduled reconciliation job, Completeness accounting, Alert thresholds | ch01.it07, ch07.it07 | A job that reports no breaks must be working; No alert means the job ran successfully | - |

## Chapter 8: Tamper Evidence and Unaided Transfer

Chain history so that alteration shows, then design, build and attack a complete system for a workflow never seen before.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch08.it01` | What an Audit Trail Must Answer | `conceptual` | Audit record: actor, action, time, reason, Correlation ID, Audit trail versus debug log | ch05.it03, ch07.it07 | Application debug logs already are an audit trail; Auditing can be bolted on after launch | - |
| `ch08.it02` | Hash Chains That Expose Edits | `procedural` | Cryptographic hash properties, Hash chain, Canonical serialization | ch04.it03, ch08.it01 | Hashing each row on its own is enough to detect a deleted row; Hashing a record encrypts it | `metaphor_illustration`: Journal pages whose wax seals each carry an imprint of the previous page's seal; a swapped or removed page leaves a seal that no longer fits its neighbour. |
| `ch08.it03` | Anchors and Independent Verification | `conceptual` | External anchor of the latest hash, Independent verifier, Tamper-evident versus tamper-proof | ch02.it08, ch08.it02 | A hash chain makes tampering impossible; An anchor stored beside the chain is enough | - |
| `ch08.it04` | Append to a Chain under Concurrency | `procedural` | Serialized chain head, Batched chaining, Gap detection | ch03.it02, ch06.it01, ch08.it03 | Database sequence numbers are gap-free and follow commit order; Concurrent writers can each read the head and safely append | - |
| `ch08.it05` | Entitlements as Ledger Units | `conceptual` | Non-money unit of account, Grant, reserve, consume, revoke lifecycle, Entitlement conservation | ch02.it07, ch03.it06, ch05.it03 | Double-entry applies only to money; An entitlement is just a flag on the user record | - |
| `ch08.it06` | Transfer Drill 1: From Story to Invariants and Failure Points | `procedural` | Workflow decomposition, Invariant inventory, Failure-point inventory | ch01.it07, ch06.it05, ch07.it01, ch08.it05 | Design should start from tables and endpoints rather than from who owes whom; A familiar-looking workflow needs no fresh failure analysis | - |
| `ch08.it07` | Transfer Drill 2: Choose and Defend Each Control | `mixed` | Layered preventive and detective controls, Invariant-to-control map, Residual risk statement | ch06.it08, ch07.it08, ch08.it04, ch08.it06 | One strong mechanism such as SERIALIZABLE covers every failure; Good reconciliation makes prevention optional | - |
| `ch08.it08` | Capstone: Build and Attack an Unseen System | `procedural` | End-to-end integration, Adversarial fault suite, Integrity evidence report | ch08.it07 | A working demo shows that integrity holds | - |
