## Table of Contents: TrustEng 01 — Ledgers, Payments and High-Integrity State Machines

### Pre-training: Exact Money, Transactions and Accounting Signs

- Money as a Count of Minor Units
- Why Binary Floating Point Corrupts Money
- Tables, Keys and Constraints
- Reading and Changing Rows with SQL
- Transactions from Your Program: All or Nothing
- Two Sessions at Once: The Lost Update
- Write Skew and Isolation Levels
- The Balance Equation: What We Hold and Whom We Owe
- Debits, Credits and Signed Amounts

### Crime Scenes: How Correct-Looking Code Loses or Duplicates Value

- The Running Case: One Marketplace Order, Many Parties
- Requests, Responses and Webhooks at a Payment Provider
- Crime Scene 1: The Double-Spend under READ COMMITTED
- Crime Scene 2: Penny Drift across Splits and Currencies
- Crime Scene 3: The Repeated Webhook and the Orphaned Charge
- Crime Scene 4: Saved but Never Announced
- Turn Each Crime into an Executable Invariant Check

### The Immutable Double-Entry Ledger

- The Balance That Forgot Its History
- Chart of Accounts: Whose Value Is It?
- Journal Entries Whose Postings Sum to Zero
- Posting a Multi-Party Sale through Its Whole Life
- Split without Creating or Destroying a Cent
- Cross Currencies without Mixing Them
- Build the Ledger Schema from a Blank File
- Make the Database Refuse Bad History
- Correct by Adding, Never by Editing
- Fast Balances as a Verified Cache

### Race-Free Spending and Balance Holds

- One Statement That Checks and Spends
- Queue at the Account: Row Locks and Lock Order
- Optimistic Concurrency: Write Only If Unchanged
- Write Skew in Money: Separate Rows, Shared Limit
- SERIALIZABLE and the Whole-Transaction Retry Loop
- Balance Holds: Reserve, Capture, Release
- The Capture That Races the Expiry
- Build a Concurrency Harness and Try to Break Your Holds

### Unreliable Messengers: Idempotency and Webhooks

- Three Outcomes, Not Two
- Idempotency Keys on Outbound Calls
- Be the Idempotent Server
- Who Sent This? The Fixed Auth Boundary and Signed Webhooks
- The Webhook Inbox: Store First, Apply Once
- Missing and Out-of-Order Events: The Recovery Sweeper
- Retry Discipline: Backoff, Jitter and Escalation

### Idempotent State Machines for Money

- From Scattered Flags to Explicit States
- Guarded Transitions with Compare-and-Set
- State Change and Money Move Together
- Waiting States, Late Events and Contradictions
- Reserve, Call, Confirm: Paying Money Out
- Partial Captures, Refunds and Disputes
- Replay Testing: Shuffle, Duplicate, Assert

### Transactional Outbox and Sagas

- The Transactional Outbox
- Build the Relay: Claim, Publish, Mark
- Idempotent Consumers and Per-Order Sequencing
- Why Two-Phase Commit Cannot Cover a Payment API
- Sagas: Local Commits plus Compensations
- Implement an Orchestrated Saga
- When the Compensation Fails
- Crash-Injection Drill across the Workflow

### Automated Three-Way Reconciliation

- Three Witnesses to the Same Money
- Parse a Settlement File without Corrupting It
- Ingest the Same File Twice, Safely
- Matching: References First, Then Batch Payouts
- Classify the Breaks
- Reconciliation Items as a State Machine
- Resolve Breaks with Entries, Not Edits
- Automate the Three-Way Run

### Tamper Evidence and Unaided Transfer

- What an Audit Trail Must Answer
- Hash Chains That Expose Edits
- Anchors and Independent Verification
- Append to a Chain under Concurrency
- Entitlements as Ledger Units
- Transfer Drill 1: From Story to Invariants and Failure Points
- Transfer Drill 2: Choose and Defend Each Control
- Capstone: Build and Attack an Unseen System
