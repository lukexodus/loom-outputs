## Table of Contents: TypeScript, Next.js & Production Web Architecture

### Pre-training: Code, Runtime, Wire, and Tables

- Run It, Read It: Terminal, Node.js, and Error Messages
- Values, Bindings, and Control Flow as a State Trace
- Functions, Scope, and Closures
- Objects, Arrays, and References
- Exceptions and Executable Predictions (Tests)
- Modules, Packages, and Project Setup
- Async I: Call Stack, Event Loop, and Promises
- Async II: async/await, Failure, and Interleaving
- HTTP on the Wire and the Untrusted Client
- The Browser Runtime: DOM, Events, and Forms
- Tables, Keys, and Queries

### TypeScript I: Types as Sets of Values

- Checker vs Runtime: Type Erasure
- Literals, Unions, and Assignability
- Structural Typing and Object Shapes
- Typing Functions and Async Results
- Narrowing Along Control Flow
- Discriminated Unions and Exhaustiveness
- Escape Hatches: any, unknown, and Assertions

### TypeScript II: Generics and Runtime Contracts

- Generic Functions Keep Relationships
- keyof, Indexed Access, and Mapped Types
- Conditional Types and infer
- Hand-Written Parsers: From unknown to Trusted
- Schema-First Contracts
- Branded Types and Smart Constructors

### React: UI as a Function of State

- Elements and Components: UI as Data
- State, Snapshots, and Re-rendering
- Events and Forms in React
- Lists, Keys, and Identity
- Effects: Synchronizing with the Outside World

### Next.js App Router: Server and Client Boundaries

- CSR, SSR, Static Rendering, and Hydration
- File-System Routing: Segments, Layouts, and Params
- Server Components: Rendering Next to the Data
- Streaming, Suspense, and Request Waterfalls
- The 'use client' Boundary and Serializable Props
- Tracing the Data Flow: HTML, RSC Payload, and Bundle
- Secrets and Server-Only Code
- Failure Paths: error, not-found, and Expected Outcomes

### Postgres: Invariants Live with the Data

- Schemas That Enforce Rules
- Parameterized Queries and a Typed Data Access Layer
- Migrations Without Breaking Running Code
- Connections and Pooling
- Transactions and Concurrent Writes
- Indexes, Query Plans, and N+1

### Mutations and API Contracts

- Route Handlers as HTTP Contracts
- Server Actions Are Public Endpoints
- Forms, Pending State, and Typed Results
- Shared Contracts and Version Skew
- Idempotency and Safe Retries
- Cursor Pagination Contracts

### Identity, Sessions, and Authorization

- Storing Passwords: Salted, Slow Hashes
- Cookies: State the Browser Sends Back
- Server-Side Sessions: Issue, Verify, Expire, Revoke
- Signed Tokens (JWT) and the Revocation Trade-off
- Authorization in the Data Access Layer
- Why Proxy and Layout Checks Are Not Enough
- Browser-Mediated Threats: XSS and CSRF Defenses
- Signup, Login, and Logout End to End
- Proving the Rules: Integration and Negative Tests

### Caching, Redis, and Production Reliability

- Cache Fundamentals: Keys, Freshness, and Layers
- Cache Components: Static Shells and 'use cache'
- Invalidation and Read-Your-Writes
- Redis: Expiry and Atomicity
- Cache-Aside, Races, and Shared Caches
- Rate Limiting with Atomic Counters
- Designing for Failure: Timeouts, Retries, Degradation
- Observability: Structured Logs, Request IDs, Redaction
- Hardening and Shipping
- Capstone I: Design the System on Paper
- Capstone II: Build and Defend from an Empty Folder
