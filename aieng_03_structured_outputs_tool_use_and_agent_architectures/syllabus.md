## Table of Contents: AIEng 03 — Structured Outputs Tool Use and Agent Architectures

### Pre-Training: Code, Schemas, State Machines, Grammars, and Chance

- Code You Will Write: Values, Collections, and Functions
- Branches, Loops, and Errors
- APIs and Databases: Requests, Rows, and Side Effects
- The Model Call: A Next-Token Chooser With No Memory
- JSON and JSON Schema: Shapes Written as Rules
- Validating by Hand, Then in Code
- Finite-State Machines: Legal Moves Only
- Context-Free Grammar Notation: Rules That Nest
- Chances in a Chain: Counting Runs

### Watching Agents Fail: Traces Before Theory

- The Bare Tool Loop: The Model Proposes, Your Code Acts
- Reading a Trace: Where Did It First Go Wrong?
- Failure Trace 1: Malformed and Misleading Tool JSON
- Failure Trace 2: The Infinite Retry Loop
- Failure Trace 3: The Silent Duplicate Write
- Failure Trace 4: The Unpermissioned Tool-Server Call
- Failure Trace 5: Context-Window Rot
- Failure Trace 6: Compounding Step Errors
- Mixed Triage: Name the Failure and the Missing Mechanism

### Output Contracts: Validate, Repair, Constrain

- The Parse–Validate–Act Boundary
- Bounded Repair Loops
- CFG Token Masking: Making Illegal Tokens Impossible
- Build a Grammar-Guided Generator
- From Schema to Grammar: What the Mask Can and Cannot Enforce
- When Constraints Still Fail: Truncation, Refusal, and Forced Guesses
- Valid but Wrong: Semantic Checks Against Ground Truth
- Designing Decision Schemas

### Control Topology: Workflows, State Machines, and Bounded Loops

- Who Picks the Next Step?
- Chains, Gates, and Routers
- Finite-State Orchestration
- Budgets: Steps, Tokens, Money, and Time
- Detecting No Progress
- ReAct Versus a Fixed Workflow: Run Both
- Parallel Steps and Orchestrator–Worker Splits
- Self-Reflection Versus Grounded Verification
- Role-Playing Agents Versus One Modular State Machine
- Choosing the Simplest Sufficient Topology

### Tool Contracts Under Side Effects

- The Tool Contract
- Errors as Data
- Timeouts, Backoff, and Retry Budgets
- Idempotency Keys: Writes That Are Safe to Repeat
- Closing the Check-Then-Write Gap
- Partial Failure: Journals and Compensation
- Unknown Outcomes and Failing Closed
- Preview, Approve, Commit

### Tool Servers and Permission Tiers (MCP-Style)

- Why a Tool Protocol: Host, Client, Server
- Advertising Capabilities and Schemas
- Calls, Results, and Two Error Channels
- State Handles and Pausing for Input
- Read and Write Permission Tiers
- Annotations Are Claims, Not Guarantees
- Prompt Injection and the Confused Deputy
- Build and Attack Your Own Tool Server

### Observability: Traces You Can Interrogate

- From Print Statements to Spans
- Instrument the Harness
- What to Keep, Fingerprint, or Redact
- Per-Tool Latency: Where the Time Goes
- Token Efficiency and Cost per Success
- Failure Attribution
- Run-Level Metrics and Alerts

### Working Memory: Budgets, Compaction, and External State

- Budgeting the Context Window
- Anatomy of Context Rot
- Shrink Results at the Source
- State Lives Outside the Prompt
- Compaction That Preserves Commitments
- Testing Compaction With Probes
- Isolating Context With Scoped Calls

### Trajectory Replay, Evaluation, and the Unaided Build

- Trajectories as Test Cases
- Replay and Simulation Harnesses
- Assertions Over Trajectories
- Fault Injection
- Trials, Pass Rates, and Luck
- Model Judges and Their Limits
- Capstone I: Architect for an Unseen Workflow
- Capstone II: Build From a Blank File
- Capstone III: Break, Attribute, Fix, Defend
