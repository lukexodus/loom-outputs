# Course Blueprint: SecEng 01 — Threat Modeling and Access Control Design

- **Expertise Level:** `novice`
- **Learning Goal:** Given an unseen multi-service web architecture spec with a third-party IdP, non-human service/agent identities, and a multi-tenant database, produce a trust-boundary threat model and an authentication/authorization design (OAuth 2.1/OIDC flows, delegation chains, short-lived scoped tokens, tenant-isolated RBAC/ReBAC enforcement) that prevents privilege escalation and confused-deputy flaws unaided, without reference templates or checklists.
- **Assumed Prerequisites:** Everyday web use: browsing sites and logging into accounts, Basic computer literacy: editing text files and running a program, Whole-number arithmetic and rearranging a single equation
- **Detected Pre-Training Gaps:** HTTP request/response anatomy, JSON bodies, and what TLS does and does not protect, Cookies, cookie attributes, and server-side sessions, Origins versus sites, the same-origin policy, CORS, CSRF, and XSS, Writing small functions with conditions, loops, and lookups from scratch, SQL keys, filters, joins, and parameterized queries, Encoding versus encryption, hashes, MACs, and public-key signatures, State-machine notation: states, events, guards, and rejected transitions

## Learner Baseline

Target Expertise Level: novice
Do NOT Assume (teach from scratch if needed): Any domain's foundations or prerequisites — teach and reinforce fundamentals explicitly from first principles in every topic, Syntax-level code recall — require the learner to produce code in the course rather than supplying it for them, Manual derivation of formulas — derive every formula in-place instead of skipping to the result, Algebraic manipulation beyond rearranging a single equation, Calculus as an active tool (limits, derivatives, integrals), Probability and statistics formalism (distributions, estimators, hypothesis tests), Formal proof technique and abstraction hierarchies, Tutorial-style step-following that never requires unaided production

## Prerequisite Flow

```mermaid
flowchart TD
    ch00_it01["ch00.it01: Reading an HTTP Exchange over TLS"]
    ch00_it02["ch00.it02: Cookies and Server-Side Sessions"]
    ch00_it01 --> ch00_it02
    ch00_it03["ch00.it03: Origins, Sites, and Cross-Site Attacks"]
    ch00_it02 --> ch00_it03
    ch00_it04["ch00.it04: Code It: Small Decision Functions"]
    ch00_it05["ch00.it05: Code It: SQL Tables, Filters, Joins, and Parameters"]
    ch00_it04 --> ch00_it05
    ch00_it06["ch00.it06: Encoding, Hashes, MACs, and Signatures"]
    ch00_it01 --> ch00_it06
    ch00_it07["ch00.it07: State-Machine Notation for Protocols"]
    ch00_it04 --> ch00_it07
    ch01_it01["ch01.it01: Dissecting a Request: Who Acts on What, for Whom"]
    ch00_it01 --> ch01_it01
    ch00_it02 --> ch01_it01
    ch01_it02["ch01.it02: Claimed Versus Verified: What the Server Really Knows"]
    ch01_it01 --> ch01_it02
    ch00_it06 --> ch01_it02
    ch01_it03["ch01.it03: Call Graphs and Trust Boundaries"]
    ch01_it02 --> ch01_it03
    ch00_it05 --> ch01_it03
    ch01_it04["ch01.it04: Writing Security Invariants"]
    ch01_it01 --> ch01_it04
    ch01_it03 --> ch01_it04
    ch01_it05["ch01.it05: Counterexample Traces: Attacks as Request Sequences"]
    ch01_it02 --> ch01_it05
    ch01_it04 --> ch01_it05
    ch01_it06["ch01.it06: Why a Passing Checklist Can Still Be Breached"]
    ch01_it04 --> ch01_it06
    ch01_it05 --> ch01_it06
    ch01_it07["ch01.it07: Unaided: Threat-Model a Two-Service, Two-Tenant Spec"]
    ch01_it03 --> ch01_it07
    ch01_it05 --> ch01_it07
    ch01_it06 --> ch01_it07
    ch02_it01["ch02.it01: Authentication: Binding Requests to a Principal"]
    ch00_it02 --> ch02_it01
    ch00_it06 --> ch02_it01
    ch01_it01 --> ch02_it01
    ch02_it02["ch02.it02: Authorization: A Separate Decision Every Time"]
    ch02_it01 --> ch02_it02
    ch01_it04 --> ch02_it02
    ch02_it03["ch02.it03: Object-Level Authorization: IDOR in the Trace and the SQL"]
    ch02_it02 --> ch02_it03
    ch00_it05 --> ch02_it03
    ch01_it05 --> ch02_it03
    ch02_it04["ch02.it04: Privilege Escalation: Sideways and Upward"]
    ch02_it03 --> ch02_it04
    ch02_it05["ch02.it05: Where the Check Lives"]
    ch02_it02 --> ch02_it05
    ch01_it03 --> ch02_it05
    ch02_it06["ch02.it06: Code It: A Deny-by-Default Authorization Function"]
    ch00_it04 --> ch02_it06
    ch02_it04 --> ch02_it06
    ch02_it05 --> ch02_it06
    ch02_it07["ch02.it07: Unaided: Audit an Unseen API for Authorization Gaps"]
    ch02_it05 --> ch02_it07
    ch02_it06 --> ch02_it07
    ch01_it07 --> ch02_it07
    ch03_it01["ch03.it01: Bearer Tokens: Possession Is Authority"]
    ch00_it01 --> ch03_it01
    ch02_it01 --> ch03_it01
    ch03_it02["ch03.it02: Reading a JWT Payload"]
    ch03_it01 --> ch03_it02
    ch00_it06 --> ch03_it02
    ch03_it03["ch03.it03: Code It: Validating a Token"]
    ch03_it02 --> ch03_it03
    ch02_it06 --> ch03_it03
    ch03_it04["ch03.it04: Revocation: Where the State Hides"]
    ch03_it03 --> ch03_it04
    ch00_it07 --> ch03_it04
    ch03_it05["ch03.it05: Deriving the Exposure Window and Its Cost"]
    ch03_it04 --> ch03_it05
    ch03_it06["ch03.it06: Refresh Tokens, Rotation, and Reuse Detection"]
    ch03_it05 --> ch03_it06
    ch00_it07 --> ch03_it06
    ch03_it07["ch03.it07: Unaided: Design a Token Lifecycle for an Offboarding Deadline"]
    ch03_it03 --> ch03_it07
    ch03_it05 --> ch03_it07
    ch03_it06 --> ch03_it07
    ch04_it01["ch04.it01: Delegation Without Sharing Passwords: Four Roles"]
    ch02_it02 --> ch04_it01
    ch03_it01 --> ch04_it01
    ch04_it02["ch04.it02: Scopes and the Consent Grant"]
    ch04_it01 --> ch04_it02
    ch04_it03["ch04.it03: The Authorization Code Flow, Request by Request"]
    ch04_it02 --> ch04_it03
    ch00_it03 --> ch04_it03
    ch04_it04["ch04.it04: PKCE: Proving You Started the Flow"]
    ch04_it03 --> ch04_it04
    ch00_it06 --> ch04_it04
    ch00_it04 --> ch04_it04
    ch04_it05["ch04.it05: Redirect URIs, state, and Forged Callbacks"]
    ch04_it04 --> ch04_it05
    ch00_it03 --> ch04_it05
    ch04_it06["ch04.it06: Client Types, Browser Apps, and Retired Grants"]
    ch04_it05 --> ch04_it06
    ch03_it01 --> ch04_it06
    ch04_it07["ch04.it07: OpenID Connect: ID Tokens Are Not Access Tokens"]
    ch04_it03 --> ch04_it07
    ch03_it03 --> ch04_it07
    ch04_it08["ch04.it08: Trusting a Third-Party IdP Across Tenants"]
    ch04_it07 --> ch04_it08
    ch04_it05 --> ch04_it08
    ch01_it03 --> ch04_it08
    ch04_it09["ch04.it09: Unaided: Audit and Redesign a Broken Sign-In Integration"]
    ch04_it04 --> ch04_it09
    ch04_it05 --> ch04_it09
    ch04_it06 --> ch04_it09
    ch04_it08 --> ch04_it09
    ch05_it01["ch05.it01: Finding the Machines That Act"]
    ch01_it03 --> ch05_it01
    ch02_it02 --> ch05_it01
    ch05_it02["ch05.it02: Why Long-Lived API Keys Fail"]
    ch05_it01 --> ch05_it02
    ch03_it05 --> ch05_it02
    ch05_it03["ch05.it03: Client Credentials: A Service Gets Its Own Token"]
    ch05_it02 --> ch05_it03
    ch04_it01 --> ch05_it03
    ch03_it03 --> ch05_it03
    ch05_it04["ch05.it04: Workload Identity, Mutual TLS, and Secret Zero"]
    ch05_it03 --> ch05_it04
    ch00_it01 --> ch05_it04
    ch05_it05["ch05.it05: CI Tokens and Identity Federation"]
    ch05_it04 --> ch05_it05
    ch03_it03 --> ch05_it05
    ch04_it08 --> ch05_it05
    ch05_it06["ch05.it06: Just-in-Time, Task-Scoped Tokens"]
    ch05_it03 --> ch05_it06
    ch04_it02 --> ch05_it06
    ch05_it07["ch05.it07: Sender-Constrained Tokens: DPoP and mTLS Binding"]
    ch05_it04 --> ch05_it07
    ch05_it06 --> ch05_it07
    ch00_it06 --> ch05_it07
    ch05_it08["ch05.it08: Unaided: Eliminate Static Keys from a Service Graph"]
    ch05_it05 --> ch05_it08
    ch05_it06 --> ch05_it08
    ch05_it07 --> ch05_it08
    ch06_it01["ch06.it01: The Confused Deputy, Seen in Traces"]
    ch05_it04 --> ch06_it01
    ch02_it03 --> ch06_it01
    ch06_it02["ch06.it02: Token Passthrough Versus Token Exchange"]
    ch06_it01 --> ch06_it02
    ch03_it03 --> ch06_it02
    ch05_it06 --> ch06_it02
    ch06_it03["ch06.it03: Reading Who Acts for Whom in Claims"]
    ch06_it02 --> ch06_it03
    ch06_it04["ch06.it04: Attenuation: Effective Authority as an Intersection"]
    ch06_it03 --> ch06_it04
    ch02_it06 --> ch06_it04
    ch04_it02 --> ch06_it04
    ch06_it05["ch06.it05: AI Agents as Deputies: Untrusted Content Drives Tool Calls"]
    ch06_it04 --> ch06_it05
    ch01_it02 --> ch06_it05
    ch06_it06["ch06.it06: Consent-Grant Blast Radius"]
    ch04_it02 --> ch06_it06
    ch03_it06 --> ch06_it06
    ch06_it04 --> ch06_it06
    ch06_it07["ch06.it07: Step-Up and Human Approval for Risky Actions"]
    ch06_it05 --> ch06_it07
    ch00_it07 --> ch06_it07
    ch02_it01 --> ch06_it07
    ch06_it08["ch06.it08: Unaided: Design an Agent Delegation Chain End to End"]
    ch06_it02 --> ch06_it08
    ch06_it04 --> ch06_it08
    ch06_it06 --> ch06_it08
    ch06_it07 --> ch06_it08
    ch07_it01["ch07.it01: The Isolation Invariant and Where Tenant Data Lives"]
    ch01_it04 --> ch07_it01
    ch02_it03 --> ch07_it01
    ch07_it02["ch07.it02: Deriving Tenant Context from Verified Identity"]
    ch07_it01 --> ch07_it02
    ch03_it03 --> ch07_it02
    ch04_it08 --> ch07_it02
    ch07_it03["ch07.it03: Code It: Tenant-Scoped SQL"]
    ch07_it02 --> ch07_it03
    ch00_it05 --> ch07_it03
    ch07_it04["ch07.it04: Code It: Row-Level Security as a Backstop"]
    ch07_it03 --> ch07_it04
    ch07_it05["ch07.it05: Leaks Outside the Tables: Pools, Caches, Search, and Files"]
    ch07_it04 --> ch07_it05
    ch02_it05 --> ch07_it05
    ch07_it06["ch07.it06: Tenant and Authority Across Queues and Service Hops"]
    ch07_it02 --> ch07_it06
    ch06_it04 --> ch07_it06
    ch00_it07 --> ch07_it06
    ch07_it07["ch07.it07: Unaided: Hunt Cross-Tenant Paths in a Multi-Service Graph"]
    ch07_it04 --> ch07_it07
    ch07_it05 --> ch07_it07
    ch07_it06 --> ch07_it07
    ch08_it01["ch08.it01: From Scattered Checks to Tenant-Scoped RBAC"]
    ch07_it03 --> ch08_it01
    ch02_it06 --> ch08_it01
    ch08_it02["ch08.it02: ABAC: Conditions on Attributes"]
    ch08_it01 --> ch08_it02
    ch01_it02 --> ch08_it02
    ch08_it03["ch08.it03: ReBAC: Permission from Relationships"]
    ch08_it01 --> ch08_it03
    ch08_it04["ch08.it04: Code It: A Relationship Check"]
    ch08_it03 --> ch08_it04
    ch00_it04 --> ch08_it04
    ch07_it03 --> ch08_it04
    ch08_it05["ch08.it05: Stale Permissions and the New-Enemy Problem"]
    ch08_it04 --> ch08_it05
    ch03_it05 --> ch08_it05
    ch08_it06["ch08.it06: Escalation Through Administration"]
    ch08_it01 --> ch08_it06
    ch08_it03 --> ch08_it06
    ch08_it07["ch08.it07: Membership and Grant Lifecycles as State Machines"]
    ch08_it06 --> ch08_it07
    ch00_it07 --> ch08_it07
    ch04_it07 --> ch08_it07
    ch08_it08["ch08.it08: Unaided: Choose, Build, and Attack an Authorization Layer"]
    ch08_it02 --> ch08_it08
    ch08_it04 --> ch08_it08
    ch08_it05 --> ch08_it08
    ch08_it07 --> ch08_it08
    ch09_it01["ch09.it01: STRIDE I: Spoofing, Tampering, Repudiation"]
    ch01_it06 --> ch09_it01
    ch07_it07 --> ch09_it01
    ch08_it08 --> ch09_it01
    ch09_it02["ch09.it02: STRIDE II: Disclosure, Denial of Service, Elevation"]
    ch09_it01 --> ch09_it02
    ch09_it03["ch09.it03: Attack Trees: Working Backward from the Goal"]
    ch09_it02 --> ch09_it03
    ch09_it04["ch09.it04: Ranking Threats and Accepting Risk"]
    ch09_it03 --> ch09_it04
    ch05_it02 --> ch09_it04
    ch09_it05["ch09.it05: Auditing Composed State Machines"]
    ch09_it03 --> ch09_it05
    ch04_it09 --> ch09_it05
    ch06_it08 --> ch09_it05
    ch08_it07 --> ch09_it05
    ch09_it06["ch09.it06: Faded Practice: Complete and Correct a Half-Built Design"]
    ch09_it04 --> ch09_it06
    ch09_it05 --> ch09_it06
    ch09_it07["ch09.it07: Capstone: Unaided Threat Model and Access Control Design"]
    ch09_it06 --> ch09_it07
    ch05_it08 --> ch09_it07
```

## Chapter 0: Pre-training: Web, Data, Code, and Crypto Mechanics *(Pre-Training)*

Build the seven mechanisms that later attacks and defenses are made of, so that no trace, token, query, or diagram contains an unexplained part.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch00.it01` | Reading an HTTP Exchange over TLS | `mixed` | HTTP request: method, path, headers, body, Response status code, JSON body, TLS-protected channel | Everyday web use: browsing sites and logging into accounts, Basic computer literacy: editing text files and running a program | HTTPS means the request itself is legitimate; Only the official app can send requests to its API |
| `ch00.it02` | Cookies and Server-Side Sessions | `mixed` | Server-side session ID, HttpOnly and Secure attributes, SameSite, Domain, and Max-Age scoping, Ambient credential (sent automatically) | ch00.it01 | Deleting a cookie in the browser ends the session on the server |
| `ch00.it03` | Origins, Sites, and Cross-Site Attacks | `conceptual` | Origin versus site, Same-origin policy and CORS, Cross-site request forgery (CSRF), Cross-site scripting (XSS) | ch00.it02 | CORS or the same-origin policy is the API's access control; HttpOnly cookies make injected script harmless |
| `ch00.it04` | Code It: Small Decision Functions | `procedural` | Function inputs and return value, Conditional with early return, Loop over a collection, Set and dictionary lookup | Basic computer literacy: editing text files and running a program | Inputs the author did not think about will be handled sensibly by default |
| `ch00.it05` | Code It: SQL Tables, Filters, Joins, and Parameters | `procedural` | Primary and foreign keys, SELECT with WHERE, JOIN, Parameterized query | ch00.it04 | The database knows which end user the application is serving; A parameterized query is also a permission check |
| `ch00.it06` | Encoding, Hashes, MACs, and Signatures | `conceptual` | Base64url encoding versus encryption, Cryptographic hash, Message authentication code (shared key), Public-key signature | ch00.it01 | Unreadable-looking base64 data is encrypted; A service that can verify a shared-key MAC cannot forge one |
| `ch00.it07` | State-Machine Notation for Protocols | `mixed` | State, Event-triggered transition, Guard condition, Rejected transition | ch00.it04 | A protocol is fully described by its successful path |

## Chapter 1: Reading Traces for Trust: Boundaries and Invariants

Threat modeling means stating what must always be true and finding who can cross which boundary to make it false.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch01.it01` | Dissecting a Request: Who Acts on What, for Whom | `conceptual` | Principal, Asset, Action, Tenant | ch00.it01, ch00.it02 | A principal is always a human at a keyboard |
| `ch01.it02` | Claimed Versus Verified: What the Server Really Knows | `conceptual` | Attacker-controlled input, Server-verified fact, Source of authority | ch01.it01, ch00.it06 | Values set by our own frontend, such as hidden fields or custom headers, can be trusted |
| `ch01.it03` | Call Graphs and Trust Boundaries | `mixed` | Service call graph, Data flow, Trust boundary, Trust assumption | ch01.it02, ch00.it05 | Everything inside the private network is trusted |
| `ch01.it04` | Writing Security Invariants | `conceptual` | Security invariant, Every-path scope, Violation condition | ch01.it01, ch01.it03 | Naming a control such as encryption states what must be true |
| `ch01.it05` | Counterexample Traces: Attacks as Request Sequences | `procedural` | Threat as a reachable violation, Attacker capability, Attack precondition, Counterexample trace | ch01.it02, ch01.it04 | Attackers only send requests the user interface can produce |
| `ch01.it06` | Why a Passing Checklist Can Still Be Breached | `conceptual` | Control-to-invariant mapping, Coverage gap, False assurance | ch01.it04, ch01.it05 | Threat modeling is a compliance checklist rather than invariant violation analysis |
| `ch01.it07` | Unaided: Threat-Model a Two-Service, Two-Tenant Spec | `procedural` | Trust-boundary threat model, Mitigation, Residual risk, Assumption ledger | ch01.it03, ch01.it05, ch01.it06 | Blocking one attack trace proves the invariant holds |

## Chapter 2: Authentication Is Not Authorization

Knowing who sent a request settles nothing about what they may do, so each action on each object needs its own enforced decision.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch02.it01` | Authentication: Binding Requests to a Principal | `conceptual` | Credential, Authentication, Phishable versus phishing-resistant authenticator, Session rotation at login | ch00.it02, ch00.it06, ch01.it01 | Any form of multi-factor authentication defeats phishing |
| `ch02.it02` | Authorization: A Separate Decision Every Time | `conceptual` | Authorization decision (subject, action, resource, context), Policy, Deny by default, Least privilege | ch02.it01, ch01.it04 | Authentication implies authorization: a logged-in caller is an allowed caller |
| `ch02.it03` | Object-Level Authorization: IDOR in the Trace and the SQL | `mixed` | Object-level authorization, Insecure direct object reference (IDOR/BOLA), Ownership predicate | ch02.it02, ch00.it05, ch01.it05 | Unguessable IDs such as UUIDs are access control; A login check at the top of a handler protects every record it touches |
| `ch02.it04` | Privilege Escalation: Sideways and Upward | `mixed` | Horizontal versus vertical escalation, Function-level authorization, Mass assignment | ch02.it03 | Hiding the admin button secures the admin endpoint |
| `ch02.it05` | Where the Check Lives | `conceptual` | Policy enforcement point, Policy decision point, Complete mediation | ch02.it02, ch01.it03 | One check at the API gateway covers everything behind it |
| `ch02.it06` | Code It: A Deny-by-Default Authorization Function | `procedural` | Central check function, Fail closed, Negative test case | ch00.it04, ch02.it04, ch02.it05 | Tests showing that permitted users succeed demonstrate that authorization works |
| `ch02.it07` | Unaided: Audit an Unseen API for Authorization Gaps | `procedural` | Principal-by-endpoint access matrix, Enforcement gap | ch02.it05, ch02.it06, ch01.it07 | Authentication middleware on a router authorizes its endpoints |

## Chapter 3: Tokens: Signed Claims, Validation, and Revocation

A token is a signed set of claims that is only as safe as the receiver's checks and the state that can end it early.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch03.it01` | Bearer Tokens: Possession Is Authority | `conceptual` | Bearer access token, Token replay, Leakage surfaces (logs, URLs, browser storage) | ch00.it01, ch02.it01 | Presenting a valid token proves the sender is the person it names |
| `ch03.it02` | Reading a JWT Payload | `mixed` | JWT header, payload, and signature, Issuer and subject claims, Audience claim, Expiry claim | ch03.it01, ch00.it06 | A signed JWT payload is encrypted and safe for secrets |
| `ch03.it03` | Code It: Validating a Token | `procedural` | Pinned algorithm allowlist, Issuer key set (JWKS) and key ID, Claim checks with clock leeway, Token purpose confusion | ch03.it02, ch02.it06 | A good signature means the token is meant for this service; The token header may choose how the token is verified |
| `ch03.it04` | Revocation: Where the State Hides | `conceptual` | Opaque token with introspection, Denylist by token ID, Per-user token version | ch03.it03, ch00.it07 | Stateless JWTs eliminate the need for server-side revocation state |
| `ch03.it05` | Deriving the Exposure Window and Its Cost | `mixed` | Exposure window, Cache staleness, Denylist size bound | ch03.it04, Whole-number arithmetic and rearranging a single equation | A short expiry is the same as immediate revocation |
| `ch03.it06` | Refresh Tokens, Rotation, and Reuse Detection | `mixed` | Refresh token, One-time rotation, Reuse detection, Token family revocation | ch03.it05, ch00.it07 | A refresh token is just a longer-lived access token; Rotation exposes theft immediately even if the real client never returns |
| `ch03.it07` | Unaided: Design a Token Lifecycle for an Offboarding Deadline | `procedural` | Revocation latency requirement, Trade-off between latency, load, and availability | ch03.it03, ch03.it05, ch03.it06 | Deleting the user record instantly invalidates already issued tokens |

## Chapter 4: OAuth 2.1 and OpenID Connect from the Wire

OAuth delegates limited access and OIDC adds a verifiable login, and each protection in the flow exists to block a specific attack.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch04.it01` | Delegation Without Sharing Passwords: Four Roles | `conceptual` | Resource owner, Client application, Authorization server, Resource server | ch02.it02, ch03.it01 | OAuth on its own is a login protocol |
| `ch04.it02` | Scopes and the Consent Grant | `mixed` | Scope, Consent screen, Stored grant | ch04.it01 | A granted scope replaces the resource server's own permission check |
| `ch04.it03` | The Authorization Code Flow, Request by Request | `mixed` | Front channel (browser redirects), Back channel (direct server call), Authorization code, Redirect URI | ch04.it02, ch00.it03 | The authorization code is itself an access token |
| `ch04.it04` | PKCE: Proving You Started the Flow | `mixed` | Code verifier, Code challenge (base64url SHA-256 of the verifier), Code interception and injection | ch04.it03, ch00.it06, ch00.it04 | PKCE is only needed by mobile apps; PKCE replaces client authentication |
| `ch04.it05` | Redirect URIs, state, and Forged Callbacks | `mixed` | Exact redirect URI matching, state parameter bound to the browser session, Login CSRF, Open redirect | ch04.it04, ch00.it03 | Allowing any URL on our own domain as a redirect target is safe |
| `ch04.it06` | Client Types, Browser Apps, and Retired Grants | `mixed` | Public versus confidential client, Backend-for-frontend (BFF), Implicit and password grants (removed in OAuth 2.1) | ch04.it05, ch03.it01 | A client secret shipped inside a browser or mobile app stays secret; Moving tokens to a backend-for-frontend removes the need for CSRF defenses |
| `ch04.it07` | OpenID Connect: ID Tokens Are Not Access Tokens | `mixed` | ID token, Nonce, Stable identity key (issuer plus subject) | ch04.it03, ch03.it03 | An ID token can be sent to APIs as proof of access; An email address is a safe permanent user identifier |
| `ch04.it08` | Trusting a Third-Party IdP Across Tenants | `mixed` | Issuer pinning via discovery metadata, Mix-up defense (issuer in the response), Account linking, Tenant-to-IdP binding | ch04.it07, ch04.it05, ch01.it03 | Any token from a trusted identity provider belongs to the right tenant |
| `ch04.it09` | Unaided: Audit and Redesign a Broken Sign-In Integration | `procedural` | Protocol invariant, Flow state-machine audit | ch04.it04, ch04.it05, ch04.it06, ch04.it08 | Using a reputable OAuth library makes the integration secure |

## Chapter 5: Non-Human Identities and Short-Lived Credentials

Services, pipelines, and agents need their own verifiable identities with narrow, expiring authority instead of copyable standing secrets.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch05.it01` | Finding the Machines That Act | `conceptual` | Non-human identity (NHI), Service account, Identity owner and purpose | ch01.it03, ch02.it02 | Identity and access management is only about human users |
| `ch05.it02` | Why Long-Lived API Keys Fail | `conceptual` | Long-lived static secret, Secret sprawl, Blast radius | ch05.it01, ch03.it05 | Long-lived API keys are acceptable for internal services and agents |
| `ch05.it03` | Client Credentials: A Service Gets Its Own Token | `mixed` | Client credentials grant, Signed client assertion (private_key_jwt), Token with no end user | ch05.it02, ch04.it01, ch03.it03 | A client credentials token carries some user's permissions |
| `ch05.it04` | Workload Identity, Mutual TLS, and Secret Zero | `conceptual` | Secret-zero problem, Platform-attested workload identity, Mutual TLS, Service-to-service authorization | ch05.it03, ch00.it01 | Mutual TLS between services means every authenticated service is authorized; A secrets manager by itself removes the bootstrap secret |
| `ch05.it05` | CI Tokens and Identity Federation | `mixed` | Pipeline-issued identity token, Workload identity federation, Claim-constrained trust policy | ch05.it04, ch03.it03, ch04.it08 | Trusting the CI provider as issuer is enough to restrict who can deploy |
| `ch05.it06` | Just-in-Time, Task-Scoped Tokens | `mixed` | Just-in-time issuance, Resource indicator (target audience), Standing versus ephemeral privilege | ch05.it03, ch04.it02 | One broad token is safe as long as it eventually expires |
| `ch05.it07` | Sender-Constrained Tokens: DPoP and mTLS Binding | `mixed` | Proof of possession, DPoP proof, Certificate-bound token | ch05.it04, ch05.it06, ch00.it06 | Sender-constraining still protects when the workload holding the key is compromised |
| `ch05.it08` | Unaided: Eliminate Static Keys from a Service Graph | `procedural` | Key-to-identity migration plan, Rotation overlap window | ch05.it05, ch05.it06, ch05.it07 | Rotating a shared static key on a schedule is as good as ephemeral per-workload credentials |

## Chapter 6: Delegation Chains and the Confused Deputy

When software acts for someone else, every hop must preserve who asked, who is acting, and no more authority than the task needs.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch06.it01` | The Confused Deputy, Seen in Traces | `conceptual` | Confused deputy, Ambient authority, Server-side request forgery (SSRF), Per-tenant grant binding | ch05.it04, ch02.it03 | If the service making a call is authenticated, whatever it asks for is legitimate |
| `ch06.it02` | Token Passthrough Versus Token Exchange | `mixed` | Token passthrough, Token exchange (RFC 8693), Per-hop audience restriction | ch06.it01, ch03.it03, ch05.it06 | Forwarding the user's token downstream preserves least privilege |
| `ch06.it03` | Reading Who Acts for Whom in Claims | `mixed` | Impersonation, Delegation, Actor (act) claim | ch06.it02 | Every actor listed in the chain can contribute authority |
| `ch06.it04` | Attenuation: Effective Authority as an Intersection | `mixed` | Authority intersection, Attenuation at each hop, Escalation through delegation | ch06.it03, ch02.it06, ch04.it02 | An agent acting for an administrator should receive all administrator power; The delegate's own permissions add to the user's |
| `ch06.it05` | AI Agents as Deputies: Untrusted Content Drives Tool Calls | `conceptual` | Agent acting on a user's behalf, Indirect prompt injection, Authorization enforced outside the model | ch06.it04, ch01.it02 | Instructions in a system prompt act as access control |
| `ch06.it06` | Consent-Grant Blast Radius | `mixed` | Offline access, Organization-wide admin consent, Incremental authorization, Grant revocation | ch04.it02, ch03.it06, ch06.it04 | A password reset or logout automatically removes third-party grants; User approval on a consent screen makes a broad scope safe |
| `ch06.it07` | Step-Up and Human Approval for Risky Actions | `mixed` | Step-up authentication, Transaction-bound approval, Fine-grained authorization details | ch06.it05, ch00.it07, ch02.it01 | Approving a session or task approves every action the agent later takes |
| `ch06.it08` | Unaided: Design an Agent Delegation Chain End to End | `procedural` | Delegation-chain invariant, Chain-wide revocation, Chain audit record | ch06.it02, ch06.it04, ch06.it06, ch06.it07 | An internal agent can safely hold a long-lived API key |

## Chapter 7: Tenant Isolation in Queries, Caches, and Call Graphs

Tenant isolation is one invariant that every query, cache, file, job, and service hop must preserve using a verified tenant identity.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch07.it01` | The Isolation Invariant and Where Tenant Data Lives | `conceptual` | Tenant isolation invariant, Pooled versus siloed tenant data, Cross-tenant path | ch01.it04, ch02.it03 | A database per tenant removes the need for application authorization |
| `ch07.it02` | Deriving Tenant Context from Verified Identity | `mixed` | Tenant context, Membership lookup, Tenant switching | ch07.it01, ch03.it03, ch04.it08 | A tenant ID sent by an authenticated client must be a tenant they belong to |
| `ch07.it03` | Code It: Tenant-Scoped SQL | `procedural` | Tenant predicate on every access, Join leakage, Composite tenant foreign key | ch07.it02, ch00.it05 | Filtering one table in a join protects every joined table |
| `ch07.it04` | Code It: Row-Level Security as a Backstop | `procedural` | Row-level security policy, Read (USING) and write (WITH CHECK) rules, Roles that bypass row security, Transaction-local tenant setting | ch07.it03 | Enabling row-level security constrains every database role that touches the table |
| `ch07.it05` | Leaks Outside the Tables: Pools, Caches, Search, and Files | `mixed` | Connection-pool context bleed, Tenant-scoped cache key, Tenant-scoped search and object paths | ch07.it04, ch02.it05 | Database isolation automatically covers caches, search indexes, and files |
| `ch07.it06` | Tenant and Authority Across Queues and Service Hops | `mixed` | Job authorization context, Time-of-check to time-of-use gap, Re-authorization at execution | ch07.it02, ch06.it04, ch00.it07 | Messages on an internal queue can be trusted as written |
| `ch07.it07` | Unaided: Hunt Cross-Tenant Paths in a Multi-Service Graph | `procedural` | Isolation audit trace, Two-tenant negative test | ch07.it04, ch07.it05, ch07.it06 | Passing single-tenant tests shows that isolation works |

## Chapter 8: Authorization Models and Lifecycles: RBAC, ABAC, ReBAC

Three models compute the same allow-or-deny decision differently, and each must be guarded against escalation through its own administration.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch08.it01` | From Scattered Checks to Tenant-Scoped RBAC | `mixed` | Role, Permission, Tenant-scoped role assignment | ch07.it03, ch02.it06 | A user has a single global role |
| `ch08.it02` | ABAC: Conditions on Attributes | `mixed` | Attribute-based condition, Attribute source integrity, Role explosion | ch08.it01, ch01.it02 | Any attribute present in a token or profile is safe to decide on |
| `ch08.it03` | ReBAC: Permission from Relationships | `conceptual` | Relationship tuple, Userset (everyone holding a relation), Permission as a graph path | ch08.it01 | ReBAC is just RBAC with more roles |
| `ch08.it04` | Code It: A Relationship Check | `procedural` | Rewrite rule (editor implies viewer), Traversal with a visited set, Tenant-bounded traversal | ch08.it03, ch00.it04, ch07.it03 | Inherited access is safe whenever each individual tuple was valid when written |
| `ch08.it05` | Stale Permissions and the New-Enemy Problem | `conceptual` | Decision staleness, Ordering of permission and content changes, Consistency token | ch08.it04, ch03.it05 | Caching authorization data affects only performance |
| `ch08.it06` | Escalation Through Administration | `mixed` | Grant-authority rule, Transitive escalation path, Separation of duties, Time-boxed break-glass access | ch08.it01, ch08.it03 | Permission to manage users is low risk; A permanent global super-admin is an acceptable support tool |
| `ch08.it07` | Membership and Grant Lifecycles as State Machines | `mixed` | Invitation bound to a verified identity, Membership states, Orphaned grant, IdP-driven deprovisioning | ch08.it06, ch00.it07, ch04.it07 | Disabling a user at the IdP immediately ends their access in every connected app; Removing a member automatically removes everything that member created or delegated |
| `ch08.it08` | Unaided: Choose, Build, and Attack an Authorization Layer | `procedural` | Model selection by rule shape, Layered enforcement, Permission test matrix | ch08.it02, ch08.it04, ch08.it05, ch08.it07 | ReBAC is always a better choice than RBAC |

## Chapter 9: Formal Lenses and Unaided System Design

STRIDE and attack trees organize the hunt for invariant violations, and the capstone demands a full threat model and design without scaffolding.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch09.it01` | STRIDE I: Spoofing, Tampering, Repudiation | `conceptual` | Spoofing, Tampering, Repudiation | ch01.it06, ch07.it07, ch08.it08 | Threat modeling means filling every cell of a STRIDE table as a compliance checklist |
| `ch09.it02` | STRIDE II: Disclosure, Denial of Service, Elevation | `conceptual` | Information disclosure, Denial of service (including noisy tenants), Elevation of privilege | ch09.it01 | Each threat belongs to exactly one STRIDE category |
| `ch09.it03` | Attack Trees: Working Backward from the Goal | `mixed` | Attacker goal as root, AND and OR nodes, Cheapest complete path | ch09.it02 | Blocking one leaf secures the goal |
| `ch09.it04` | Ranking Threats and Accepting Risk | `conceptual` | Impact ranking, Attacker effort ranking, Explicit risk acceptance | ch09.it03, ch05.it02 | Multiplying ordinal scores yields a precise measure of risk |
| `ch09.it05` | Auditing Composed State Machines | `procedural` | Composed state machine, Seam between protocols, Bad-state reachability search | ch09.it03, ch04.it09, ch06.it08, ch08.it07 | If each protocol is implemented correctly, their combination is secure |
| `ch09.it06` | Faded Practice: Complete and Correct a Half-Built Design | `procedural` | Spec ambiguity resolution, Design decision record | ch09.it04, ch09.it05 | A design copied from a familiar reference architecture needs no adversarial review |
| `ch09.it07` | Capstone: Unaided Threat Model and Access Control Design | `mixed` | Invariant-to-test traceability, Design defense against new attacks | ch09.it06, ch05.it08 | Naming the right standards is the same as showing the invariants hold |
