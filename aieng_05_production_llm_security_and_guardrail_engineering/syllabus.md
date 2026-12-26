## Table of Contents: AIEng 05 — Production LLM Security and Guardrail Engineering

### Pretraining: The Moving Parts of an LLM Application

- Data in Motion: Strings, Lists, Dictionaries, and JSON
- Functions, Branches, Loops, and Assertions
- Requests, URLs, and Logs: How Text Leaves a Machine
- Anatomy of One LLM Call
- Retrieval-Augmented Generation End to End
- Tool Calling and the Agent Loop
- Identity, Permission, and Tenants
- Rows, Filters, and Parameterized Queries

### One Token Stream: Control Plane vs Data Plane

- Audit One Request: Every String and Who Can Write It
- Control Plane and Data Plane: The Line a RAG Agent Erases
- Why the Model Cannot Hold the Line: Roles Are Tokens, Not Privileges
- Indirect Injection: A Stranger Spends the User's Authority
- Refutation Lab: A Stricter System Prompt Is Not a Boundary
- Model Output Is Untrusted Input: Where Enforcement Can Live
- Sources, Sinks, and Blast Radius

### Exploit Traces I: From Poisoned Content to Exfiltration

- Build the Vulnerable Lab: Retriever, Tools, and Canaries
- Trace: Poisoned Document to Tool Exfiltration, Hop by Hop
- Winning Retrieval: Why the Poisoned Chunk Shows Up
- Trace: The Markdown-Image Leak with No Click
- Quieter Channels: Links, Tool Arguments, and Shared Writes
- Other Doors In: Poisoned Tool Descriptions and Memory
- The Lethal Trifecta and the Rule of Two
- Reconstruct an Unfamiliar Breach from Logs Alone

### Exploit Traces II: Tenant Bleed and Runaway Spend

- Build the Two-Tenant Lab
- Trace: Retrieval Bleed from One Missing Filter
- Trace: Bleed Through Memory and Semantic Cache
- Refutation Lab: Prompt Access Hints Do Not Isolate Tenants
- Trace: The Confused Deputy and the Service Account
- Trace: Wallet Exhaustion by Loops, Retries, and Fan-Out
- Derive the Bill: Why Spend Outgrows Step Count

### Threat-Modeling an Unseen Architecture

- Turn a Design Document into a Data-Flow Graph
- Trust Boundaries: Mark Where the Writer Changes
- Inventory Authority: The Tool Capability Manifest
- Enumerate Source-to-Sink Paths with Code
- Enumerate Tenant and Budget Paths
- Security Invariants for a Model You Assume Is Hijacked
- Rank and Record: An Unaided Threat Register

### Capability-Isolated Pipelines: Separate Who Reads from Who Acts

- Fix the Plan First: Control-Flow and Data-Flow Integrity
- Dual LLM: A Reader Without Powers, a Planner That Never Reads
- Opaque Handles: Move Untrusted Values Without Reading Them
- Narrow the Reader's Output: Closed Types and Schemas
- Tainted Data: Integrity and Confidentiality Labels
- Code-Then-Execute: Capabilities Tracked by an Interpreter
- Rebuild the Lab as an Isolated Pipeline and Replay the Traces
- Where Isolation Stops: Residual Attacks and Utility Cost

### Deterministic Policy Gates Outside the Model

- One Chokepoint: Complete Mediation and Default Deny
- Write the Gate: Allowlists, Argument Rules, Fail Closed
- Provenance-Aware Rules: Decide on Labels, Not Just Values
- Human Approval That Informs Instead of Rubber-Stamps
- Close the Egress: Renderers, Links, and Outbound Requests
- Tenant Isolation I: Identity Comes from the Session
- Tenant Isolation II: Row-Level Security in the Database
- Tenant Isolation III: Partition Vectors, Caches, and Memory
- Bound the Loop: Budgets, Quotas, and Circuit Breakers
- Test the Gates with a Hostile-Model Stub

### Probabilistic Guardrails: Recall, False Alarms, and Latency

- What a Guardrail Classifier Is and Where It Sits
- Count the Outcomes: Recall, False Positives, Precision
- Base Rates: Why Most Alarms Can Be False
- Pick Operating Points by Sweeping the Threshold
- Latency Budgets: Serial, Parallel, and Cascaded Checks
- Refutation Lab: A Classifier Alone Cannot Secure a Write-Capable Agent
- Detectors as Tripwires Inside a Deterministic Design

### Adaptive Red-Team Regression and Unaided Capstone

- Anatomy of a Security Test Case
- Oracles That Check Effects, Not Words
- The Harness: Reset, Run, Capture, Score
- Scoring Under Randomness: Attack Success Rate
- The Other Half of the Scorecard: Utility and Over-Blocking
- Generate Variants from Paths and Find the Gaps
- The Adaptive Attacker: Search That Learns from Failures
- Continuous Regression: Release Gates and Incident Replay
- Capstone I: Threat-Model and Isolate an Unseen Architecture
- Capstone II: Build the Suite and Defend the Residual Risk
