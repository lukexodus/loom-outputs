## Table of Contents: SecEng 01 — Threat Modeling and Access Control Design

### Pre-training: Web, Data, Code, and Crypto Mechanics

- Reading an HTTP Exchange over TLS
- Cookies and Server-Side Sessions
- Origins, Sites, and Cross-Site Attacks
- Code It: Small Decision Functions
- Code It: SQL Tables, Filters, Joins, and Parameters
- Encoding, Hashes, MACs, and Signatures
- State-Machine Notation for Protocols

### Reading Traces for Trust: Boundaries and Invariants

- Dissecting a Request: Who Acts on What, for Whom
- Claimed Versus Verified: What the Server Really Knows
- Call Graphs and Trust Boundaries
- Writing Security Invariants
- Counterexample Traces: Attacks as Request Sequences
- Why a Passing Checklist Can Still Be Breached
- Unaided: Threat-Model a Two-Service, Two-Tenant Spec

### Authentication Is Not Authorization

- Authentication: Binding Requests to a Principal
- Authorization: A Separate Decision Every Time
- Object-Level Authorization: IDOR in the Trace and the SQL
- Privilege Escalation: Sideways and Upward
- Where the Check Lives
- Code It: A Deny-by-Default Authorization Function
- Unaided: Audit an Unseen API for Authorization Gaps

### Tokens: Signed Claims, Validation, and Revocation

- Bearer Tokens: Possession Is Authority
- Reading a JWT Payload
- Code It: Validating a Token
- Revocation: Where the State Hides
- Deriving the Exposure Window and Its Cost
- Refresh Tokens, Rotation, and Reuse Detection
- Unaided: Design a Token Lifecycle for an Offboarding Deadline

### OAuth 2.1 and OpenID Connect from the Wire

- Delegation Without Sharing Passwords: Four Roles
- Scopes and the Consent Grant
- The Authorization Code Flow, Request by Request
- PKCE: Proving You Started the Flow
- Redirect URIs, state, and Forged Callbacks
- Client Types, Browser Apps, and Retired Grants
- OpenID Connect: ID Tokens Are Not Access Tokens
- Trusting a Third-Party IdP Across Tenants
- Unaided: Audit and Redesign a Broken Sign-In Integration

### Non-Human Identities and Short-Lived Credentials

- Finding the Machines That Act
- Why Long-Lived API Keys Fail
- Client Credentials: A Service Gets Its Own Token
- Workload Identity, Mutual TLS, and Secret Zero
- CI Tokens and Identity Federation
- Just-in-Time, Task-Scoped Tokens
- Sender-Constrained Tokens: DPoP and mTLS Binding
- Unaided: Eliminate Static Keys from a Service Graph

### Delegation Chains and the Confused Deputy

- The Confused Deputy, Seen in Traces
- Token Passthrough Versus Token Exchange
- Reading Who Acts for Whom in Claims
- Attenuation: Effective Authority as an Intersection
- AI Agents as Deputies: Untrusted Content Drives Tool Calls
- Consent-Grant Blast Radius
- Step-Up and Human Approval for Risky Actions
- Unaided: Design an Agent Delegation Chain End to End

### Tenant Isolation in Queries, Caches, and Call Graphs

- The Isolation Invariant and Where Tenant Data Lives
- Deriving Tenant Context from Verified Identity
- Code It: Tenant-Scoped SQL
- Code It: Row-Level Security as a Backstop
- Leaks Outside the Tables: Pools, Caches, Search, and Files
- Tenant and Authority Across Queues and Service Hops
- Unaided: Hunt Cross-Tenant Paths in a Multi-Service Graph

### Authorization Models and Lifecycles: RBAC, ABAC, ReBAC

- From Scattered Checks to Tenant-Scoped RBAC
- ABAC: Conditions on Attributes
- ReBAC: Permission from Relationships
- Code It: A Relationship Check
- Stale Permissions and the New-Enemy Problem
- Escalation Through Administration
- Membership and Grant Lifecycles as State Machines
- Unaided: Choose, Build, and Attack an Authorization Layer

### Formal Lenses and Unaided System Design

- STRIDE I: Spoofing, Tampering, Repudiation
- STRIDE II: Disclosure, Denial of Service, Elevation
- Attack Trees: Working Backward from the Goal
- Ranking Threats and Accepting Risk
- Auditing Composed State Machines
- Faded Practice: Complete and Correct a Half-Built Design
- Capstone: Unaided Threat Model and Access Control Design
