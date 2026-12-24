# Course Blueprint: TypeScript, Next.js & Production Web Architecture

- **Expertise Level:** `novice`
- **Learning Goal:** Design and build a type-safe, secure full-stack web application in TypeScript and Next.js (App Router, server/client boundaries, auth/session modeling, Postgres/Redis integration, caching, and API contracts) from scratch — unaided.
- **Assumed Prerequisites:** Basic computer literacy: managing files and folders and installing software, Reading-level familiarity with code: recognizing variables, conditionals, loops, and function calls, Everyday arithmetic and boolean logic (AND, OR, NOT)
- **Detected Pre-Training Gaps:** Running code from a terminal, reading errors, and writing tests, Writing JavaScript unaided: values, control flow, functions, closures, Reference semantics and immutable updates of objects and arrays, Modules, packages, and project tooling, Asynchronous execution: event loop, promises, async/await, and interleaving, HTTP messages, JSON serialization, statelessness, and the untrusted client, Browser runtime: HTML, DOM, events, and forms, Relational tables, keys, joins, and basic SQL

## Learner Baseline

Target Expertise Level: novice
General Background: Computer Science student and software engineer with broad, mostly reading-level exposure across software engineering, computer systems, mathematics, natural sciences, economics, accounting, political science, history, and systems thinking. I have just started using constitutional Loom Weave; there may still be gaps in my foundations, so treat me as a novice in every domain and explicitly teach and reinforce prerequisites and fundamentals from first principles rather than assuming mastery.
Do NOT Assume (teach from scratch if needed): Mastery of any domain's foundations or prerequisites — reinforce fundamentals explicitly even if I have encountered the domain before, Syntax-level code recall — I audit code but cannot write it unaided; make me produce it, never assume it, Manual derivation of formulas, Algebraic manipulation beyond rearranging a single equation, Calculus as an active tool (limits, derivatives, integrals), Probability and statistics formalism (distributions, estimators, hypothesis tests), Formal proof technique and abstraction hierarchies, Tutorial-style step-following that never requires unaided production

## Prerequisite Flow

```mermaid
flowchart TD
    ch00_it01["ch00.it01: Run It, Read It: Terminal, Node.js, and Error Messages"]
    ch00_it02["ch00.it02: Values, Bindings, and Control Flow as a State Trace"]
    ch00_it01 --> ch00_it02
    ch00_it03["ch00.it03: Functions, Scope, and Closures"]
    ch00_it02 --> ch00_it03
    ch00_it04["ch00.it04: Objects, Arrays, and References"]
    ch00_it03 --> ch00_it04
    ch00_it05["ch00.it05: Exceptions and Executable Predictions (Tests)"]
    ch00_it03 --> ch00_it05
    ch00_it04 --> ch00_it05
    ch00_it06["ch00.it06: Modules, Packages, and Project Setup"]
    ch00_it05 --> ch00_it06
    ch00_it07["ch00.it07: Async I: Call Stack, Event Loop, and Promises"]
    ch00_it03 --> ch00_it07
    ch00_it05 --> ch00_it07
    ch00_it08["ch00.it08: Async II: async/await, Failure, and Interleaving"]
    ch00_it07 --> ch00_it08
    ch00_it09["ch00.it09: HTTP on the Wire and the Untrusted Client"]
    ch00_it06 --> ch00_it09
    ch00_it08 --> ch00_it09
    ch00_it10["ch00.it10: The Browser Runtime: DOM, Events, and Forms"]
    ch00_it07 --> ch00_it10
    ch00_it09 --> ch00_it10
    ch00_it11["ch00.it11: Tables, Keys, and Queries"]
    ch00_it04 --> ch00_it11
    ch00_it06 --> ch00_it11
    ch01_it01["ch01.it01: Checker vs Runtime: Type Erasure"]
    ch00_it02 --> ch01_it01
    ch00_it06 --> ch01_it01
    ch01_it02["ch01.it02: Literals, Unions, and Assignability"]
    ch01_it01 --> ch01_it02
    ch01_it03["ch01.it03: Structural Typing and Object Shapes"]
    ch01_it02 --> ch01_it03
    ch00_it04 --> ch01_it03
    ch01_it04["ch01.it04: Typing Functions and Async Results"]
    ch01_it03 --> ch01_it04
    ch00_it08 --> ch01_it04
    ch01_it05["ch01.it05: Narrowing Along Control Flow"]
    ch01_it02 --> ch01_it05
    ch01_it03 --> ch01_it05
    ch01_it06["ch01.it06: Discriminated Unions and Exhaustiveness"]
    ch01_it05 --> ch01_it06
    ch01_it07["ch01.it07: Escape Hatches: any, unknown, and Assertions"]
    ch01_it05 --> ch01_it07
    ch00_it09 --> ch01_it07
    ch02_it01["ch02.it01: Generic Functions Keep Relationships"]
    ch01_it04 --> ch02_it01
    ch01_it06 --> ch02_it01
    ch02_it02["ch02.it02: keyof, Indexed Access, and Mapped Types"]
    ch02_it01 --> ch02_it02
    ch01_it03 --> ch02_it02
    ch02_it03["ch02.it03: Conditional Types and infer"]
    ch02_it02 --> ch02_it03
    ch02_it04["ch02.it04: Hand-Written Parsers: From unknown to Trusted"]
    ch02_it01 --> ch02_it04
    ch01_it07 --> ch02_it04
    ch00_it09 --> ch02_it04
    ch02_it05["ch02.it05: Schema-First Contracts"]
    ch02_it03 --> ch02_it05
    ch02_it04 --> ch02_it05
    ch00_it06 --> ch02_it05
    ch02_it06["ch02.it06: Branded Types and Smart Constructors"]
    ch02_it05 --> ch02_it06
    ch03_it01["ch03.it01: Elements and Components: UI as Data"]
    ch00_it10 --> ch03_it01
    ch01_it03 --> ch03_it01
    ch01_it04 --> ch03_it01
    ch03_it02["ch03.it02: State, Snapshots, and Re-rendering"]
    ch03_it01 --> ch03_it02
    ch00_it03 --> ch03_it02
    ch00_it04 --> ch03_it02
    ch03_it03["ch03.it03: Events and Forms in React"]
    ch03_it02 --> ch03_it03
    ch02_it05 --> ch03_it03
    ch03_it04["ch03.it04: Lists, Keys, and Identity"]
    ch03_it02 --> ch03_it04
    ch03_it05["ch03.it05: Effects: Synchronizing with the Outside World"]
    ch03_it02 --> ch03_it05
    ch00_it08 --> ch03_it05
    ch04_it01["ch04.it01: CSR, SSR, Static Rendering, and Hydration"]
    ch03_it02 --> ch04_it01
    ch03_it05 --> ch04_it01
    ch00_it09 --> ch04_it01
    ch04_it02["ch04.it02: File-System Routing: Segments, Layouts, and Params"]
    ch04_it01 --> ch04_it02
    ch00_it06 --> ch04_it02
    ch04_it03["ch04.it03: Server Components: Rendering Next to the Data"]
    ch04_it02 --> ch04_it03
    ch00_it08 --> ch04_it03
    ch04_it04["ch04.it04: Streaming, Suspense, and Request Waterfalls"]
    ch04_it03 --> ch04_it04
    ch00_it08 --> ch04_it04
    ch04_it05["ch04.it05: The 'use client' Boundary and Serializable Props"]
    ch04_it03 --> ch04_it05
    ch03_it02 --> ch04_it05
    ch02_it02 --> ch04_it05
    ch04_it06["ch04.it06: Tracing the Data Flow: HTML, RSC Payload, and Bundle"]
    ch04_it04 --> ch04_it06
    ch04_it05 --> ch04_it06
    ch04_it07["ch04.it07: Secrets and Server-Only Code"]
    ch04_it06 --> ch04_it07
    ch02_it05 --> ch04_it07
    ch04_it08["ch04.it08: Failure Paths: error, not-found, and Expected Outcomes"]
    ch04_it04 --> ch04_it08
    ch04_it05 --> ch04_it08
    ch00_it05 --> ch04_it08
    ch05_it01["ch05.it01: Schemas That Enforce Rules"]
    ch00_it11 --> ch05_it01
    ch00_it06 --> ch05_it01
    ch05_it02["ch05.it02: Parameterized Queries and a Typed Data Access Layer"]
    ch05_it01 --> ch05_it02
    ch02_it04 --> ch05_it02
    ch04_it07 --> ch05_it02
    ch05_it03["ch05.it03: Migrations Without Breaking Running Code"]
    ch05_it02 --> ch05_it03
    ch05_it04["ch05.it04: Connections and Pooling"]
    ch05_it02 --> ch05_it04
    ch00_it08 --> ch05_it04
    ch05_it05["ch05.it05: Transactions and Concurrent Writes"]
    ch05_it02 --> ch05_it05
    ch00_it08 --> ch05_it05
    ch05_it06["ch05.it06: Indexes, Query Plans, and N+1"]
    ch05_it02 --> ch05_it06
    ch06_it01["ch06.it01: Route Handlers as HTTP Contracts"]
    ch04_it02 --> ch06_it01
    ch02_it05 --> ch06_it01
    ch05_it02 --> ch06_it01
    ch06_it02["ch06.it02: Server Actions Are Public Endpoints"]
    ch06_it01 --> ch06_it02
    ch04_it05 --> ch06_it02
    ch06_it03["ch06.it03: Forms, Pending State, and Typed Results"]
    ch06_it02 --> ch06_it03
    ch03_it03 --> ch06_it03
    ch03_it04 --> ch06_it03
    ch01_it06 --> ch06_it03
    ch04_it08 --> ch06_it03
    ch06_it04["ch06.it04: Shared Contracts and Version Skew"]
    ch06_it02 --> ch06_it04
    ch05_it03 --> ch06_it04
    ch06_it05["ch06.it05: Idempotency and Safe Retries"]
    ch06_it02 --> ch06_it05
    ch05_it05 --> ch06_it05
    ch06_it06["ch06.it06: Cursor Pagination Contracts"]
    ch06_it01 --> ch06_it06
    ch05_it06 --> ch06_it06
    ch07_it01["ch07.it01: Storing Passwords: Salted, Slow Hashes"]
    ch05_it02 --> ch07_it01
    ch00_it08 --> ch07_it01
    ch07_it02["ch07.it02: Cookies: State the Browser Sends Back"]
    ch00_it09 --> ch07_it02
    ch06_it01 --> ch07_it02
    ch07_it03["ch07.it03: Server-Side Sessions: Issue, Verify, Expire, Revoke"]
    ch07_it01 --> ch07_it03
    ch07_it02 --> ch07_it03
    ch05_it05 --> ch07_it03
    ch07_it04["ch07.it04: Signed Tokens (JWT) and the Revocation Trade-off"]
    ch07_it03 --> ch07_it04
    ch07_it05["ch07.it05: Authorization in the Data Access Layer"]
    ch07_it03 --> ch07_it05
    ch05_it02 --> ch07_it05
    ch02_it06 --> ch07_it05
    ch07_it06["ch07.it06: Why Proxy and Layout Checks Are Not Enough"]
    ch07_it05 --> ch07_it06
    ch04_it02 --> ch07_it06
    ch06_it02 --> ch07_it06
    ch07_it07["ch07.it07: Browser-Mediated Threats: XSS and CSRF Defenses"]
    ch07_it02 --> ch07_it07
    ch03_it01 --> ch07_it07
    ch06_it02 --> ch07_it07
    ch07_it08["ch07.it08: Signup, Login, and Logout End to End"]
    ch07_it04 --> ch07_it08
    ch07_it06 --> ch07_it08
    ch07_it07 --> ch07_it08
    ch06_it03 --> ch07_it08
    ch07_it09["ch07.it09: Proving the Rules: Integration and Negative Tests"]
    ch07_it08 --> ch07_it09
    ch00_it05 --> ch07_it09
    ch08_it01["ch08.it01: Cache Fundamentals: Keys, Freshness, and Layers"]
    ch00_it09 --> ch08_it01
    ch04_it06 --> ch08_it01
    ch08_it02["ch08.it02: Cache Components: Static Shells and 'use cache'"]
    ch08_it01 --> ch08_it02
    ch04_it04 --> ch08_it02
    ch07_it05 --> ch08_it02
    ch08_it03["ch08.it03: Invalidation and Read-Your-Writes"]
    ch08_it02 --> ch08_it03
    ch06_it03 --> ch08_it03
    ch08_it04["ch08.it04: Redis: Expiry and Atomicity"]
    ch08_it01 --> ch08_it04
    ch05_it01 --> ch08_it04
    ch05_it05 --> ch08_it04
    ch08_it05["ch08.it05: Cache-Aside, Races, and Shared Caches"]
    ch08_it03 --> ch08_it05
    ch08_it04 --> ch08_it05
    ch08_it06["ch08.it06: Rate Limiting with Atomic Counters"]
    ch08_it04 --> ch08_it06
    ch07_it08 --> ch08_it06
    ch08_it07["ch08.it07: Designing for Failure: Timeouts, Retries, Degradation"]
    ch05_it04 --> ch08_it07
    ch06_it05 --> ch08_it07
    ch08_it05 --> ch08_it07
    ch08_it08["ch08.it08: Observability: Structured Logs, Request IDs, Redaction"]
    ch08_it07 --> ch08_it08
    ch04_it08 --> ch08_it08
    ch08_it09["ch08.it09: Hardening and Shipping"]
    ch08_it08 --> ch08_it09
    ch07_it07 --> ch08_it09
    ch05_it03 --> ch08_it09
    ch04_it07 --> ch08_it09
    ch08_it10["ch08.it10: Capstone I: Design the System on Paper"]
    ch06_it04 --> ch08_it10
    ch06_it06 --> ch08_it10
    ch07_it09 --> ch08_it10
    ch08_it06 --> ch08_it10
    ch08_it09 --> ch08_it10
    ch08_it11["ch08.it11: Capstone II: Build and Defend from an Empty Folder"]
    ch08_it10 --> ch08_it11
```

## Chapter 0: Pre-training: Code, Runtime, Wire, and Tables *(Pre-Training)*

Rebuild the executable models every later chapter simulates: how JavaScript evaluates, how references and async work behave, what crosses an HTTP wire, and how tables relate.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch00.it01` | Run It, Read It: Terminal, Node.js, and Error Messages | `procedural` | Working directory and terminal commands, Running a file with Node.js, Error messages and stack traces | Basic computer literacy: managing files and folders and installing software, Reading-level familiarity with code: recognizing variables, conditionals, loops, and function calls | Error text is noise; rerun until it goes away; Node runs whatever is open in the editor, even if it is unsaved or in another folder |
| `ch00.it02` | Values, Bindings, and Control Flow as a State Trace | `procedural` | Primitive values, const and let bindings, Conditionals and loops as state changes | ch00.it01, Everyday arithmetic and boolean logic (AND, OR, NOT) | A binding defined from an expression recalculates when its inputs change; == and === compare the same way |
| `ch00.it03` | Functions, Scope, and Closures | `conceptual` | Parameters and return values, Lexical scope, Closures, Functions passed as values | ch00.it02 | A closure copies a variable's value when the function is created; Printing a result is the same as returning it |
| `ch00.it04` | Objects, Arrays, and References | `conceptual` | References vs primitive copies, Immutable updates with spread, map, filter, and reduce | ch00.it03 | const makes an object's contents unchangeable; Spreading an object makes a deep copy |
| `ch00.it05` | Exceptions and Executable Predictions (Tests) | `procedural` | throw and try/catch propagation, Assertions, Test cases with node:test | ch00.it03, ch00.it04 | Logging a caught error means it is handled; Passing tests prove the code is correct |
| `ch00.it06` | Modules, Packages, and Project Setup | `mixed` | import and export, package.json and the lockfile, npm scripts | ch00.it05 | The lockfile can be deleted without changing what gets installed; Each import re-runs the module's code |
| `ch00.it07` | Async I: Call Stack, Event Loop, and Promises | `conceptual` | Call stack and run-to-completion, Task and microtask queues, Promise states | ch00.it03, ch00.it05 | setTimeout with 0 ms runs the callback immediately; Promises run your functions in parallel |
| `ch00.it08` | Async II: async/await, Failure, and Interleaving | `procedural` | await as a suspension point, Rejection handling, Sequential vs concurrent awaits, Interleaving of tasks | ch00.it07 | await freezes the whole program; Single-threaded code cannot have race conditions |
| `ch00.it09` | HTTP on the Wire and the Untrusted Client | `mixed` | Request and response anatomy, Status code classes, JSON serialization, Statelessness and the client trust boundary | ch00.it06, ch00.it08 | Only my web page can send requests to my server; The server automatically remembers who I am between requests |
| `ch00.it10` | The Browser Runtime: DOM, Events, and Forms | `mixed` | HTML parsed into a DOM tree, Event handlers and default actions, Form submission as an HTTP request | ch00.it07, ch00.it09 | Editing the DOM changes data on the server; The required or disabled attributes protect the server |
| `ch00.it11` | Tables, Keys, and Queries | `procedural` | Rows, columns, and primary keys, Foreign keys and joins, Filtering with WHERE, INSERT, UPDATE, and DELETE | ch00.it04, ch00.it06, Everyday arithmetic and boolean logic (AND, OR, NOT) | Rows always come back in insertion order; UPDATE or DELETE without WHERE affects only one row |

## Chapter 1: TypeScript I: Types as Sets of Values

A type describes a set of runtime values, and the checker asks, before anything runs, whether every value reaching a spot belongs to the set allowed there.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch01.it01` | Checker vs Runtime: Type Erasure | `conceptual` | Static checking with tsc, Annotations and inference, Type erasure, Strict compiler settings | ch00.it02, ch00.it06 | Annotations validate values while the program runs; If code runs, it passed the type checker |
| `ch01.it02` | Literals, Unions, and Assignability | `conceptual` | Type as a set of values, Literal and union types, Assignability as subset | ch01.it01, Everyday arithmetic and boolean logic (AND, OR, NOT) | A value typed A | B offers the members of both without a check; A wider type fits wherever a narrower one is expected |
| `ch01.it03` | Structural Typing and Object Shapes | `conceptual` | Structural compatibility, Optional and readonly properties, Excess property checks on literals | ch01.it02, ch00.it04 | Types with different names are always incompatible; A value typed PublicUser holds only PublicUser's fields |
| `ch01.it04` | Typing Functions and Async Results | `mixed` | Function type expressions, Callback compatibility, Promise<T> results | ch01.it03, ch00.it08 | A callback must declare every parameter it is offered; An async function hands its caller a plain T |
| `ch01.it05` | Narrowing Along Control Flow | `procedural` | null and undefined under strictNullChecks, typeof, in, and equality guards, Control-flow analysis | ch01.it02, ch01.it03 | A truthiness check is a safe null check even when 0 or an empty string is valid; The ! operator checks for null at runtime |
| `ch01.it06` | Discriminated Unions and Exhaustiveness | `mixed` | Discriminant fields, never and exhaustive switches, Making illegal states unrepresentable | ch01.it05 | Independent isLoading and isError flags model state safely; A default branch proves every variant is handled |
| `ch01.it07` | Escape Hatches: any, unknown, and Assertions | `conceptual` | unknown as the safe top type, any as checking switched off, Assertions (as) vs satisfies | ch01.it05, ch00.it09 | Writing as User converts or verifies the data; any and unknown are interchangeable |

## Chapter 2: TypeScript II: Generics and Runtime Contracts

Generics preserve relationships between types, and runtime parsers are the bridge from untrusted data to trusted types.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch02.it01` | Generic Functions Keep Relationships | `mixed` | Type parameters, Inference from arguments, Constraints with extends | ch01.it04, ch01.it06 | A generic T behaves like any; The function can inspect T at runtime |
| `ch02.it02` | keyof, Indexed Access, and Mapped Types | `conceptual` | keyof and indexed access T[K], Mapped types, Utility types (Pick, Omit, Partial) | ch02.it01, ch01.it03 | Omit<User, 'passwordHash'> removes the hash from the object; Partial makes nested objects optional too |
| `ch02.it03` | Conditional Types and infer | `conceptual` | Conditional types, infer, Distribution over unions | ch02.it02 | Conditional types branch at runtime; A union input is always tested as one whole |
| `ch02.it04` | Hand-Written Parsers: From unknown to Trusted | `procedural` | Type predicates, Parsing at the trust boundary, Result values for expected failure | ch02.it01, ch01.it07, ch00.it09 | Annotating JSON.parse output guarantees its shape; Client-side validation makes server validation redundant |
| `ch02.it05` | Schema-First Contracts | `mixed` | Runtime schema libraries (e.g. Zod), Types inferred from schema values with typeof, Safe parsing and error mapping | ch02.it03, ch02.it04, ch00.it06 | Input that passes the schema is therefore authorized; Unknown extra keys are always rejected by default |
| `ch02.it06` | Branded Types and Smart Constructors | `mixed` | Branded types, Smart constructors, Invariants carried by types | ch02.it05 | A brand adds a field to the runtime value; An Email brand proves the address exists or belongs to the user |

## Chapter 3: React: UI as a Function of State

React calls component functions to compute a description of the UI, compares it with the previous one, and commits only the differences to the DOM.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch03.it01` | Elements and Components: UI as Data | `conceptual` | JSX as element objects, Components as functions of typed props, Render, then commit | ch00.it10, ch01.it03, ch01.it04 | JSX is HTML pasted into JavaScript; Writing <Card /> creates DOM nodes immediately |
| `ch03.it02` | State, Snapshots, and Re-rendering | `conceptual` | State as a per-render snapshot, Updates queue a re-render, Immutable state updates | ch03.it01, ch00.it03, ch00.it04 | Calling the setter changes the variable immediately; Mutating an object and setting it again re-renders |
| `ch03.it03` | Events and Forms in React | `procedural` | Passing handlers vs calling them, Controlled and uncontrolled inputs, Reading submitted FormData | ch03.it02, ch02.it05 | onClick={save()} registers save as the handler; Every input needs its own state variable |
| `ch03.it04` | Lists, Keys, and Identity | `conceptual` | Reconciliation by type and position, Keys as identity, Preserving vs resetting state | ch03.it02 | Keys only silence a console warning; Toggling a condition always resets a component's state |
| `ch03.it05` | Effects: Synchronizing with the Outside World | `mixed` | Effects run after commit, Dependencies and cleanup, Deriving instead of syncing | ch03.it02, ch00.it08 | Effects are where derived values should be computed; An empty dependency array means exactly one run in every environment |

## Chapter 4: Next.js App Router: Server and Client Boundaries

In the Next.js 16 App Router, code runs on the server, the client, or both, and data crosses that line only as serialized output you can inspect.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch04.it01` | CSR, SSR, Static Rendering, and Hydration | `conceptual` | Server-rendered vs client-rendered HTML, Hydration, Build time vs request time | ch03.it02, ch03.it05, ch00.it09 | Server-rendered pages need no JavaScript to be interactive; Request-time server rendering and build-time prerendering are the same thing |
| `ch04.it02` | File-System Routing: Segments, Layouts, and Params | `procedural` | Folder segments and page files, Nested layouts, Dynamic segments with async params | ch04.it01, ch00.it06 | Every file inside app/ is reachable by URL; Layouts re-render on every navigation |
| `ch04.it03` | Server Components: Rendering Next to the Data | `mixed` | Server Components by default, Async data access during render, No state or event handlers on the server | ch04.it02, ch00.it08 | Server Components can use useState and onClick; Server-side rendering and Server Components are the same thing |
| `ch04.it04` | Streaming, Suspense, and Request Waterfalls | `mixed` | Suspense fallbacks and loading.tsx, Streamed HTML, Sequential vs parallel data loading | ch04.it03, ch00.it08 | Suspense makes the slow query faster; Awaits in parent and child components automatically run in parallel |
| `ch04.it05` | The 'use client' Boundary and Serializable Props | `conceptual` | 'use client' as a module-graph boundary, Serializable props, Server content passed as children | ch04.it03, ch03.it02, ch02.it02 | 'use client' means the component renders only in the browser; Components imported into a client module remain Server Components |
| `ch04.it06` | Tracing the Data Flow: HTML, RSC Payload, and Bundle | `procedural` | Initial HTML vs RSC payload, Client navigation requests, Inspecting shipped client code | ch04.it04, ch04.it05 | Client navigation downloads a whole new HTML document; Data not shown on screen never left the server |
| `ch04.it07` | Secrets and Server-Only Code | `mixed` | Server variables vs NEXT_PUBLIC_, The server-only import guard, Validating configuration at startup | ch04.it06, ch02.it05 | A variable in a .env file is secret whatever its name; A module is server-only because of the folder it sits in |
| `ch04.it08` | Failure Paths: error, not-found, and Expected Outcomes | `procedural` | error.tsx boundaries, notFound() and not-found UI, Expected outcomes vs unexpected exceptions | ch04.it04, ch04.it05, ch00.it05 | error.tsx catches every error in the app; Server error messages reach production browsers unchanged |

## Chapter 5: Postgres: Invariants Live with the Data

Every writer, whether your code, a script, or a concurrent request, goes through the database, so constraints and transactions are the last line of defense for invariants.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch05.it01` | Schemas That Enforce Rules | `mixed` | Local Postgres in a container, NOT NULL, UNIQUE, and CHECK constraints, Foreign keys and ON DELETE | ch00.it11, ch00.it06 | Checking in code that an email is unused guarantees uniqueness; NULL = NULL evaluates to true |
| `ch05.it02` | Parameterized Queries and a Typed Data Access Layer | `procedural` | Parameters keep data out of SQL code, Row types are claims until checked, Data access functions returning DTOs | ch05.it01, ch02.it04, ch04.it07 | Building SQL from strings is fine once input is validated; query<User>() verifies that rows are Users |
| `ch05.it03` | Migrations Without Breaking Running Code | `procedural` | Versioned migrations, Expand, migrate, contract, Backfills | ch05.it02 | Editing an applied migration updates existing databases; Code and schema change at the same instant on deploy |
| `ch05.it04` | Connections and Pooling | `conceptual` | Connection cost and server limits, Pools and exhaustion, Processes multiplying pools | ch05.it02, ch00.it08 | Each request should open its own new connection; A bigger pool always raises throughput |
| `ch05.it05` | Transactions and Concurrent Writes | `mixed` | Atomic commit and rollback, Lost updates under Read Committed, Atomic updates and row locks | ch05.it02, ch00.it08 | Wrapping read-then-write in a transaction by itself prevents lost updates; Conflicting transactions are retried automatically |
| `ch05.it06` | Indexes, Query Plans, and N+1 | `mixed` | B-tree indexes, EXPLAIN ANALYZE, The N+1 query pattern | ch05.it02 | Postgres indexes referencing foreign-key columns automatically; Adding indexes only makes things faster |

## Chapter 6: Mutations and API Contracts

Treat every write as reachable by anyone who can send HTTP: parse its input, mutate atomically, and answer with a contract callers can rely on.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch06.it01` | Route Handlers as HTTP Contracts | `procedural` | Route handlers per method, Status codes as contract, A consistent error body (Problem Details) | ch04.it02, ch02.it05, ch05.it02 | Returning 200 with an error field is a fine contract; TypeScript types stop malformed requests |
| `ch06.it02` | Server Actions Are Public Endpoints | `mixed` | 'use server' functions, Invocation as HTTP POST, Treating every argument as untrusted | ch06.it01, ch04.it05 | Only my UI can invoke a Server Action; Parameter types are enforced when the action runs |
| `ch06.it03` | Forms, Pending State, and Typed Results | `procedural` | Form actions with useActionState, Pending and optimistic UI, Expected errors as return values | ch06.it02, ch03.it03, ch03.it04, ch01.it06, ch04.it08 | Validation failures should be thrown as exceptions; Disabling the button prevents duplicate writes |
| `ch06.it04` | Shared Contracts and Version Skew | `conceptual` | Contract types separate from row types, Backward-compatible changes, Version skew during deploys | ch06.it02, ch05.it03 | Shared types keep client and server permanently in sync; Database row types make good API responses |
| `ch06.it05` | Idempotency and Safe Retries | `mixed` | Safe and idempotent methods, Idempotency keys, Unique constraints for deduplication | ch06.it02, ch05.it05 | A timed-out request did not happen; Retrying a POST is harmless |
| `ch06.it06` | Cursor Pagination Contracts | `procedural` | Offset vs cursor pagination, Stable ordering with a tie-breaker, Opaque, validated cursors | ch06.it01, ch05.it06 | Ordering by created_at alone is always stable; A server-issued cursor can be trusted when it comes back |

## Chapter 7: Identity, Sessions, and Authorization

Authentication establishes who is asking, a session carries that fact across stateless requests, and authorization is checked wherever data is read or written.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch07.it01` | Storing Passwords: Salted, Slow Hashes | `mixed` | Hashing vs encryption, Per-user salts, Slow memory-hard hashing (Argon2id, scrypt) | ch05.it02, ch00.it08 | A fast hash such as SHA-256 is fine for passwords; Encrypting passwords is as safe as hashing them |
| `ch07.it02` | Cookies: State the Browser Sends Back | `mixed` | Set-Cookie and automatic sending, HttpOnly and Secure, SameSite, scope, and lifetime | ch00.it09, ch06.it01 | HttpOnly neutralizes cross-site scripting; SameSite=Lax blocks every cross-site request |
| `ch07.it03` | Server-Side Sessions: Issue, Verify, Expire, Revoke | `mixed` | Random opaque tokens, Storing only a token hash, Expiry and renewal, Revocation | ch07.it01, ch07.it02, ch05.it05 | Deleting the browser cookie fully logs a user out; A user ID or counter can serve as a session token |
| `ch07.it04` | Signed Tokens (JWT) and the Revocation Trade-off | `conceptual` | Signature vs encryption, Verifying claims and expiry, Stateless vs stateful sessions | ch07.it03 | A signed JWT's payload is secret; Logout immediately invalidates a stateless token |
| `ch07.it05` | Authorization in the Data Access Layer | `mixed` | Authentication vs authorization, Object-level ownership checks, Role permissions, Data access layer as enforcement point | ch07.it03, ch05.it02, ch02.it06 | Hiding a button secures the action behind it; Being logged in entitles a user to any record ID they send |
| `ch07.it06` | Why Proxy and Layout Checks Are Not Enough | `conceptual` | Optimistic redirects in proxy.ts, Layouts persisting across navigation, Defense in depth at the data | ch07.it05, ch04.it02, ch06.it02 | A proxy (formerly middleware) check protects every route and action; A layout check re-runs on each navigation beneath it |
| `ch07.it07` | Browser-Mediated Threats: XSS and CSRF Defenses | `conceptual` | Escaping and unsafe HTML sinks, CSRF and origin verification, Content Security Policy as a backstop | ch07.it02, ch03.it01, ch06.it02 | React makes cross-site scripting impossible; CORS by itself prevents CSRF |
| `ch07.it08` | Signup, Login, and Logout End to End | `procedural` | Auth flow as a state machine, Fresh session on login, Uniform responses against account enumeration | ch07.it04, ch07.it06, ch07.it07, ch06.it03 | A distinct 'no such email' login message is harmless; Reusing the pre-login session after login is safe |
| `ch07.it09` | Proving the Rules: Integration and Negative Tests | `procedural` | Integration tests with a real database, Negative authorization tests, End-to-end browser tests | ch07.it08, ch00.it05 | Passing happy-path tests show the app is secure; A mocked database exercises the real constraints |

## Chapter 8: Caching, Redis, and Production Reliability

Every cache trades freshness for speed and every dependency eventually fails, so a design must state when answers go stale and what happens when parts break.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch08.it01` | Cache Fundamentals: Keys, Freshness, and Layers | `conceptual` | Cache keys, TTL and staleness, Browser, CDN, server, and database layers | ch00.it09, ch04.it06 | Caching changes speed but never correctness; Clearing the server cache clears every layer |
| `ch08.it02` | Cache Components: Static Shells and 'use cache' | `mixed` | Prerendered shell vs request-time content, 'use cache' keys from arguments and captured values, cacheLife profiles | ch08.it01, ch04.it04, ch07.it05 | Next.js caches every fetch by default; Caching a personalized component is safe because each user sees their own page |
| `ch08.it03` | Invalidation and Read-Your-Writes | `mixed` | Cache tags, updateTag vs revalidateTag, Invalidate after commit | ch08.it02, ch06.it03 | Revalidating a tag updates every open browser instantly; Invalidating before the commit is equivalent to invalidating after it |
| `ch08.it04` | Redis: Expiry and Atomicity | `mixed` | Key-value data types, TTL expiry, Atomic commands and scripts | ch08.it01, ch05.it01, ch05.it05 | GET followed by SET is atomic; Redis stores every acknowledged write as durably as Postgres does |
| `ch08.it05` | Cache-Aside, Races, and Shared Caches | `mixed` | Cache-aside reads, Stale-fill race, Stampede protection, Per-instance vs shared caches | ch08.it03, ch08.it04 | Delete-on-write guarantees fresh reads; One server's in-memory cache is visible to the others |
| `ch08.it06` | Rate Limiting with Atomic Counters | `procedural` | Window and token-bucket limits, Choosing the limit key, Fail-open vs fail-closed | ch08.it04, ch07.it08 | An in-process counter limits a user across all instances; Limiting by IP address alone stops credential stuffing |
| `ch08.it07` | Designing for Failure: Timeouts, Retries, Degradation | `conceptual` | Timeouts and cancellation, Backoff with jitter, Graceful degradation, Health checks | ch05.it04, ch06.it05, ch08.it05 | Retrying immediately until success improves reliability; A dependency is always either fully up or fully down |
| `ch08.it08` | Observability: Structured Logs, Request IDs, Redaction | `procedural` | Structured log events, Correlation IDs, Redacting secrets and personal data | ch08.it07, ch04.it08 | Logging full request bodies is harmless; Scattered console.log lines suffice in production |
| `ch08.it09` | Hardening and Shipping | `mixed` | Security headers and HTTPS, Secret management and rotation, Migrate-then-deploy pipeline, Patching dependencies and frameworks | ch08.it08, ch07.it07, ch05.it03, ch04.it07 | A successful build means the app is production-safe; Framework updates matter only for new features |
| `ch08.it10` | Capstone I: Design the System on Paper | `mixed` | Trust-boundary data-flow diagram, Invariants with enforcement points, Decision records with trade-offs | ch06.it04, ch06.it06, ch07.it09, ch08.it06, ch08.it09 | Security can be added after features work; One architecture is right for every app |
| `ch08.it11` | Capstone II: Build and Defend from an Empty Folder | `procedural` | Vertical-slice delivery, Invariant verification pass | ch08.it10 | Following the design removes the need to test it; Working locally means it works in production |
