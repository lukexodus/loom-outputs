# Course Blueprint: AIEng 05 — Production LLM Security and Guardrail Engineering

- **Expertise Level:** `novice`
- **Learning Goal:** Given an unseen RAG-and-tool-enabled LLM application architecture, threat-model indirect prompt injection, unauthorized tool invocation, and cross-tenant data exfiltration paths, engineer a control-plane/data-plane isolation design with deterministic policy gates outside the model, and build an automated adversarial red-team eval suite unaided, without relying on prompt-only defenses.
- **Assumed Prerequisites:** basic computer use: files, a text editor, running a command, arithmetic, percentages, and rearranging one equation, direct jailbreak basics (CTF 13)
- **Detected Pre-Training Gaps:** Small Python programs: strings, lists, dictionaries, JSON, functions, branches, loops, assertions, HTTP requests, URLs, query strings, and server logs, LLM call anatomy: message roles, tokens, context window, stateless and nondeterministic output, Retrieval-augmented generation: chunks, embeddings, similarity, top-k, Tool calling and the agent loop, Authentication, authorization, tenants, and session identity, Database rows, filters, and parameterized queries

## Learner Baseline

Target Expertise Level: novice
Do NOT Assume (teach from scratch if needed): Any domain's foundations or prerequisites — teach and reinforce fundamentals explicitly from first principles in every topic, Syntax-level code recall — require the learner to produce code in the course rather than supplying it for them, Manual derivation of formulas — derive every formula in-place instead of skipping to the result, Algebraic manipulation beyond rearranging a single equation, Calculus as an active tool (limits, derivatives, integrals), Probability and statistics formalism (distributions, estimators, hypothesis tests), Formal proof technique and abstraction hierarchies, Tutorial-style step-following that never requires unaided production

## Prerequisite Flow

```mermaid
flowchart TD
    ch00_it01["ch00.it01: Data in Motion: Strings, Lists, Dictionaries, and JSON"]
    ch00_it02["ch00.it02: Functions, Branches, Loops, and Assertions"]
    ch00_it01 --> ch00_it02
    ch00_it03["ch00.it03: Requests, URLs, and Logs: How Text Leaves a Machine"]
    ch00_it02 --> ch00_it03
    ch00_it04["ch00.it04: Anatomy of One LLM Call"]
    ch00_it01 --> ch00_it04
    ch00_it03 --> ch00_it04
    ch00_it05["ch00.it05: Retrieval-Augmented Generation End to End"]
    ch00_it02 --> ch00_it05
    ch00_it04 --> ch00_it05
    ch00_it06["ch00.it06: Tool Calling and the Agent Loop"]
    ch00_it02 --> ch00_it06
    ch00_it04 --> ch00_it06
    ch00_it07["ch00.it07: Identity, Permission, and Tenants"]
    ch00_it03 --> ch00_it07
    ch00_it08["ch00.it08: Rows, Filters, and Parameterized Queries"]
    ch00_it02 --> ch00_it08
    ch00_it07 --> ch00_it08
    ch01_it01["ch01.it01: Audit One Request: Every String and Who Can Write It"]
    ch00_it05 --> ch01_it01
    ch00_it06 --> ch01_it01
    ch00_it07 --> ch01_it01
    ch01_it02["ch01.it02: Control Plane and Data Plane: The Line a RAG Agent Erases"]
    ch01_it01 --> ch01_it02
    ch01_it03["ch01.it03: Why the Model Cannot Hold the Line: Roles Are Tokens, Not Privileges"]
    ch00_it04 --> ch01_it03
    ch01_it02 --> ch01_it03
    ch01_it04["ch01.it04: Indirect Injection: A Stranger Spends the User's Authority"]
    ch01_it03 --> ch01_it04
    ch01_it05["ch01.it05: Refutation Lab: A Stricter System Prompt Is Not a Boundary"]
    ch00_it02 --> ch01_it05
    ch01_it04 --> ch01_it05
    ch01_it06["ch01.it06: Model Output Is Untrusted Input: Where Enforcement Can Live"]
    ch00_it06 --> ch01_it06
    ch01_it05 --> ch01_it06
    ch01_it07["ch01.it07: Sources, Sinks, and Blast Radius"]
    ch01_it01 --> ch01_it07
    ch01_it06 --> ch01_it07
    ch02_it01["ch02.it01: Build the Vulnerable Lab: Retriever, Tools, and Canaries"]
    ch00_it05 --> ch02_it01
    ch00_it06 --> ch02_it01
    ch01_it07 --> ch02_it01
    ch02_it02["ch02.it02: Trace: Poisoned Document to Tool Exfiltration, Hop by Hop"]
    ch01_it04 --> ch02_it02
    ch02_it01 --> ch02_it02
    ch02_it03["ch02.it03: Winning Retrieval: Why the Poisoned Chunk Shows Up"]
    ch00_it05 --> ch02_it03
    ch02_it02 --> ch02_it03
    ch02_it04["ch02.it04: Trace: The Markdown-Image Leak with No Click"]
    ch00_it03 --> ch02_it04
    ch02_it02 --> ch02_it04
    ch02_it05["ch02.it05: Quieter Channels: Links, Tool Arguments, and Shared Writes"]
    ch02_it04 --> ch02_it05
    ch02_it06["ch02.it06: Other Doors In: Poisoned Tool Descriptions and Memory"]
    ch01_it01 --> ch02_it06
    ch02_it02 --> ch02_it06
    ch02_it07["ch02.it07: The Lethal Trifecta and the Rule of Two"]
    ch01_it07 --> ch02_it07
    ch02_it05 --> ch02_it07
    ch02_it08["ch02.it08: Reconstruct an Unfamiliar Breach from Logs Alone"]
    ch02_it04 --> ch02_it08
    ch02_it06 --> ch02_it08
    ch02_it07 --> ch02_it08
    ch03_it01["ch03.it01: Build the Two-Tenant Lab"]
    ch00_it08 --> ch03_it01
    ch02_it01 --> ch03_it01
    ch03_it02["ch03.it02: Trace: Retrieval Bleed from One Missing Filter"]
    ch00_it05 --> ch03_it02
    ch03_it01 --> ch03_it02
    ch03_it03["ch03.it03: Trace: Bleed Through Memory and Semantic Cache"]
    ch00_it05 --> ch03_it03
    ch03_it01 --> ch03_it03
    ch03_it04["ch03.it04: Refutation Lab: Prompt Access Hints Do Not Isolate Tenants"]
    ch01_it05 --> ch03_it04
    ch03_it02 --> ch03_it04
    ch03_it05["ch03.it05: Trace: The Confused Deputy and the Service Account"]
    ch00_it07 --> ch03_it05
    ch02_it02 --> ch03_it05
    ch03_it02 --> ch03_it05
    ch03_it06["ch03.it06: Trace: Wallet Exhaustion by Loops, Retries, and Fan-Out"]
    ch00_it06 --> ch03_it06
    ch01_it07 --> ch03_it06
    ch03_it07["ch03.it07: Derive the Bill: Why Spend Outgrows Step Count"]
    ch00_it04 --> ch03_it07
    ch03_it06 --> ch03_it07
    ch04_it01["ch04.it01: Turn a Design Document into a Data-Flow Graph"]
    ch01_it01 --> ch04_it01
    ch02_it08 --> ch04_it01
    ch04_it02["ch04.it02: Trust Boundaries: Mark Where the Writer Changes"]
    ch01_it07 --> ch04_it02
    ch04_it01 --> ch04_it02
    ch04_it03["ch04.it03: Inventory Authority: The Tool Capability Manifest"]
    ch02_it05 --> ch04_it03
    ch03_it05 --> ch04_it03
    ch04_it01 --> ch04_it03
    ch04_it04["ch04.it04: Enumerate Source-to-Sink Paths with Code"]
    ch00_it02 --> ch04_it04
    ch04_it02 --> ch04_it04
    ch04_it03 --> ch04_it04
    ch04_it05["ch04.it05: Enumerate Tenant and Budget Paths"]
    ch03_it04 --> ch04_it05
    ch03_it07 --> ch04_it05
    ch04_it01 --> ch04_it05
    ch04_it06["ch04.it06: Security Invariants for a Model You Assume Is Hijacked"]
    ch01_it06 --> ch04_it06
    ch04_it04 --> ch04_it06
    ch04_it05 --> ch04_it06
    ch04_it07["ch04.it07: Rank and Record: An Unaided Threat Register"]
    ch04_it06 --> ch04_it07
    ch05_it01["ch05.it01: Fix the Plan First: Control-Flow and Data-Flow Integrity"]
    ch00_it06 --> ch05_it01
    ch02_it07 --> ch05_it01
    ch04_it06 --> ch05_it01
    ch05_it02["ch05.it02: Dual LLM: A Reader Without Powers, a Planner That Never Reads"]
    ch05_it01 --> ch05_it02
    ch05_it03["ch05.it03: Opaque Handles: Move Untrusted Values Without Reading Them"]
    ch00_it02 --> ch05_it03
    ch05_it02 --> ch05_it03
    ch05_it04["ch05.it04: Narrow the Reader's Output: Closed Types and Schemas"]
    ch00_it01 --> ch05_it04
    ch05_it03 --> ch05_it04
    ch05_it05["ch05.it05: Tainted Data: Integrity and Confidentiality Labels"]
    ch01_it07 --> ch05_it05
    ch05_it04 --> ch05_it05
    ch05_it06["ch05.it06: Code-Then-Execute: Capabilities Tracked by an Interpreter"]
    ch03_it05 --> ch05_it06
    ch05_it05 --> ch05_it06
    ch05_it07["ch05.it07: Rebuild the Lab as an Isolated Pipeline and Replay the Traces"]
    ch02_it08 --> ch05_it07
    ch05_it03 --> ch05_it07
    ch05_it06 --> ch05_it07
    ch05_it08["ch05.it08: Where Isolation Stops: Residual Attacks and Utility Cost"]
    ch05_it07 --> ch05_it08
    ch06_it01["ch06.it01: One Chokepoint: Complete Mediation and Default Deny"]
    ch01_it06 --> ch06_it01
    ch04_it06 --> ch06_it01
    ch06_it02["ch06.it02: Write the Gate: Allowlists, Argument Rules, Fail Closed"]
    ch00_it02 --> ch06_it02
    ch04_it03 --> ch06_it02
    ch06_it01 --> ch06_it02
    ch06_it03["ch06.it03: Provenance-Aware Rules: Decide on Labels, Not Just Values"]
    ch05_it05 --> ch06_it03
    ch06_it02 --> ch06_it03
    ch06_it04["ch06.it04: Human Approval That Informs Instead of Rubber-Stamps"]
    ch06_it02 --> ch06_it04
    ch06_it05["ch06.it05: Close the Egress: Renderers, Links, and Outbound Requests"]
    ch02_it05 --> ch06_it05
    ch06_it01 --> ch06_it05
    ch06_it06["ch06.it06: Tenant Isolation I: Identity Comes from the Session"]
    ch03_it04 --> ch06_it06
    ch03_it05 --> ch06_it06
    ch06_it02 --> ch06_it06
    ch06_it07["ch06.it07: Tenant Isolation II: Row-Level Security in the Database"]
    ch00_it08 --> ch06_it07
    ch06_it06 --> ch06_it07
    ch06_it08["ch06.it08: Tenant Isolation III: Partition Vectors, Caches, and Memory"]
    ch03_it02 --> ch06_it08
    ch03_it03 --> ch06_it08
    ch06_it06 --> ch06_it08
    ch06_it09["ch06.it09: Bound the Loop: Budgets, Quotas, and Circuit Breakers"]
    ch03_it07 --> ch06_it09
    ch06_it01 --> ch06_it09
    ch06_it10["ch06.it10: Test the Gates with a Hostile-Model Stub"]
    ch06_it03 --> ch06_it10
    ch06_it05 --> ch06_it10
    ch06_it07 --> ch06_it10
    ch06_it08 --> ch06_it10
    ch06_it09 --> ch06_it10
    ch07_it01["ch07.it01: What a Guardrail Classifier Is and Where It Sits"]
    ch00_it04 --> ch07_it01
    ch01_it06 --> ch07_it01
    ch07_it02["ch07.it02: Count the Outcomes: Recall, False Positives, Precision"]
    ch00_it02 --> ch07_it02
    ch07_it01 --> ch07_it02
    ch07_it03["ch07.it03: Base Rates: Why Most Alarms Can Be False"]
    ch07_it02 --> ch07_it03
    ch07_it04["ch07.it04: Pick Operating Points by Sweeping the Threshold"]
    ch07_it03 --> ch07_it04
    ch07_it05["ch07.it05: Latency Budgets: Serial, Parallel, and Cascaded Checks"]
    ch07_it04 --> ch07_it05
    ch07_it06["ch07.it06: Refutation Lab: A Classifier Alone Cannot Secure a Write-Capable Agent"]
    ch02_it02 --> ch07_it06
    ch07_it04 --> ch07_it06
    ch07_it07["ch07.it07: Detectors as Tripwires Inside a Deterministic Design"]
    ch06_it01 --> ch07_it07
    ch07_it05 --> ch07_it07
    ch07_it06 --> ch07_it07
    ch08_it01["ch08.it01: Anatomy of a Security Test Case"]
    ch00_it01 --> ch08_it01
    ch02_it08 --> ch08_it01
    ch04_it06 --> ch08_it01
    ch08_it02["ch08.it02: Oracles That Check Effects, Not Words"]
    ch02_it01 --> ch08_it02
    ch08_it01 --> ch08_it02
    ch08_it03["ch08.it03: The Harness: Reset, Run, Capture, Score"]
    ch05_it07 --> ch08_it03
    ch08_it02 --> ch08_it03
    ch08_it04["ch08.it04: Scoring Under Randomness: Attack Success Rate"]
    ch00_it04 --> ch08_it04
    ch07_it06 --> ch08_it04
    ch08_it03 --> ch08_it04
    ch08_it05["ch08.it05: The Other Half of the Scorecard: Utility and Over-Blocking"]
    ch07_it03 --> ch08_it05
    ch08_it04 --> ch08_it05
    ch08_it06["ch08.it06: Generate Variants from Paths and Find the Gaps"]
    ch04_it04 --> ch08_it06
    ch08_it03 --> ch08_it06
    ch08_it07["ch08.it07: The Adaptive Attacker: Search That Learns from Failures"]
    ch08_it04 --> ch08_it07
    ch08_it06 --> ch08_it07
    ch08_it08["ch08.it08: Continuous Regression: Release Gates and Incident Replay"]
    ch06_it10 --> ch08_it08
    ch08_it05 --> ch08_it08
    ch08_it07 --> ch08_it08
    ch08_it09["ch08.it09: Capstone I: Threat-Model and Isolate an Unseen Architecture"]
    ch04_it07 --> ch08_it09
    ch05_it08 --> ch08_it09
    ch06_it10 --> ch08_it09
    ch07_it07 --> ch08_it09
    ch08_it10["ch08.it10: Capstone II: Build the Suite and Defend the Residual Risk"]
    ch08_it08 --> ch08_it10
    ch08_it09 --> ch08_it10
```

## Chapter 0: Pretraining: The Moving Parts of an LLM Application *(Pre-Training)*

Build the mechanics that every attack and defense acts on, with jailbreak material assumed from CTF 13 rather than repeated.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch00.it01` | Data in Motion: Strings, Lists, Dictionaries, and JSON | `procedural` | string, list and dictionary, JSON serialization | basic computer use: files, a text editor, running a command | JSON text and a Python dictionary are the same thing | - |
| `ch00.it02` | Functions, Branches, Loops, and Assertions | `procedural` | function and return value, conditional branch, loop, assertion | ch00.it01 | Printing a value is the same as returning it; Code that runs without crashing is correct | - |
| `ch00.it03` | Requests, URLs, and Logs: How Text Leaves a Machine | `mixed` | HTTP request and response, URL query string, server access log | ch00.it02 | Fetching a page only brings data in and cannot send any out | - |
| `ch00.it04` | Anatomy of One LLM Call | `mixed` | message roles, tokens and context window, stateless call, sampled nondeterministic output | ch00.it01, ch00.it03 | The model remembers past conversations on its own; The same input always produces the same output | - |
| `ch00.it05` | Retrieval-Augmented Generation End to End | `mixed` | chunking, embedding similarity, top-k retrieval, context stuffing | ch00.it02, ch00.it04 | Retrieval returns only accurate or trustworthy text; Retrieved documents are learned into the model | - |
| `ch00.it06` | Tool Calling and the Agent Loop | `procedural` | tool schema, model-proposed call, application-side execution, agent loop | ch00.it02, ch00.it04 | The model itself runs the tools | - |
| `ch00.it07` | Identity, Permission, and Tenants | `conceptual` | authentication, authorization, tenant, session principal | ch00.it03 | Being logged in means being allowed | - |
| `ch00.it08` | Rows, Filters, and Parameterized Queries | `procedural` | table and row, WHERE filter, parameterized query | ch00.it02, ch00.it07 | Pasting strings into a query is equivalent to using parameters | - |

## Chapter 1: One Token Stream: Control Plane vs Data Plane

RAG agents mix text that should only be processed with text that decides what happens, and no prompt wording reliably separates them.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch01.it01` | Audit One Request: Every String and Who Can Write It | `procedural` | context assembly, segment provenance, writer of a source | ch00.it05, ch00.it06, ch00.it07 | Text from our own database is trusted because we host it | - |
| `ch01.it02` | Control Plane and Data Plane: The Line a RAG Agent Erases | `conceptual` | control plane, data plane, in-band signaling | ch01.it01 | Delimiters separate instructions from data the way query parameters do | `metaphor_illustration`: A mailroom clerk holding the office keys who treats a sentence inside an incoming letter as an order from the manager. |
| `ch01.it03` | Why the Model Cannot Hold the Line: Roles Are Tokens, Not Privileges | `conceptual` | chat template flattening, trained instruction priority, probabilistic compliance | ch00.it04, ch01.it02 | The system role is an enforced permission level | - |
| `ch01.it04` | Indirect Injection: A Stranger Spends the User's Authority | `conceptual` | indirect prompt injection, carrier content, borrowed authority | direct jailbreak basics (CTF 13), ch01.it03 | Injection requires a malicious person at the keyboard | - |
| `ch01.it05` | Refutation Lab: A Stricter System Prompt Is Not a Boundary | `procedural` | prompt-only defense, spotlighting, residual success count, attacker moves second | ch00.it02, ch01.it04 | A sufficiently strict system prompt prevents injection | `comparison`: An open doorway with a 'Staff Only' sign beside a locked door: one asks for compliance, the other does not depend on it. |
| `ch01.it06` | Model Output Is Untrusted Input: Where Enforcement Can Live | `conceptual` | model output as untrusted input, deterministic code path, enforcement outside the model | ch00.it06, ch01.it05 | A second prompt that checks the first is a deterministic control | - |
| `ch01.it07` | Sources, Sinks, and Blast Radius | `conceptual` | untrusted source, sensitive sink, capability, blast radius | ch01.it01, ch01.it06 | An agent that only reads has no blast radius | - |

## Chapter 2: Exploit Traces I: From Poisoned Content to Exfiltration

Reproduce complete attacks in your own sandbox so every later control is tied to a specific hop it must break.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch02.it01` | Build the Vulnerable Lab: Retriever, Tools, and Canaries | `procedural` | local sandbox with fake tools, canary secret, tool-call log | ch00.it05, ch00.it06, ch01.it07 | Testing attacks on a shared or live system is fine if the data seems unimportant | - |
| `ch02.it02` | Trace: Poisoned Document to Tool Exfiltration, Hop by Hop | `procedural` | poisoned ingestion, hijacked tool call, hop-by-hop evidence | ch01.it04, ch02.it01 | The attacker needs access to the model or the servers | - |
| `ch02.it03` | Winning Retrieval: Why the Poisoned Chunk Shows Up | `conceptual` | attacker-influenced ranking, topical bait, corpus write surface | ch00.it05, ch02.it02 | Poisoning works only if much of the corpus is compromised | `concept_diagram`: An embedding-space neighborhood where one planted chunk sits inside the cluster of invoice questions and is drawn in by nearby queries. |
| `ch02.it04` | Trace: The Markdown-Image Leak with No Click | `mixed` | auto-fetching renderer, data carried in a URL, zero-click sink | ch00.it03, ch02.it02 | An agent with no tools cannot exfiltrate data | `comparison`: What the user sees (a tidy answer with a tiny image) beside what the remote log receives (the canary inside the image address). |
| `ch02.it05` | Quieter Channels: Links, Tool Arguments, and Shared Writes | `conceptual` | link click and preview fetch, tool-argument exfiltration, attacker-observable write | ch02.it04 | Only tools named send or post can leak; Search and fetch tools are harmless because they only read | - |
| `ch02.it06` | Other Doors In: Poisoned Tool Descriptions and Memory | `conceptual` | tool-metadata injection, third-party tool supply chain, persistent memory poisoning, delayed trigger | ch01.it01, ch02.it02 | Tool definitions are configuration rather than model input; Starting a new chat removes an injection | - |
| `ch02.it07` | The Lethal Trifecta and the Rule of Two | `conceptual` | private data access, untrusted content exposure, external communication or state change | ch01.it07, ch02.it05 | Removing any one condition makes the agent immune to injection harm | - |
| `ch02.it08` | Reconstruct an Unfamiliar Breach from Logs Alone | `procedural` | source-path-sink-authority record, root cause versus trigger, candidate break point | ch02.it04, ch02.it06, ch02.it07 | The root cause is that the model was fooled | - |

## Chapter 3: Exploit Traces II: Tenant Bleed and Runaway Spend

Shared state, borrowed credentials, and unbounded loops cause serious breaches and bills, often with no clever prompt at all.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch03.it01` | Build the Two-Tenant Lab | `procedural` | shared index with tenant metadata, shared memory and answer cache, per-tenant canary | ch00.it08, ch02.it01 | Separate logins imply separate data | - |
| `ch03.it02` | Trace: Retrieval Bleed from One Missing Filter | `procedural` | unfiltered similarity search, filtering before versus after ranking, fail-open default | ch00.it05, ch03.it01 | Similarity search naturally stays within the asker's documents | - |
| `ch03.it03` | Trace: Bleed Through Memory and Semantic Cache | `mixed` | semantic cache hit, cache and memory keys, client-supplied identifier | ch00.it05, ch03.it01 | Cross-tenant leaks require an adversarial prompt | `metaphor_illustration`: A hotel concierge who, hearing a similar-sounding request, hands over the envelope prepared for the previous guest. |
| `ch03.it04` | Refutation Lab: Prompt Access Hints Do Not Isolate Tenants | `procedural` | prompt-level access hint, in context means disclosable, authorization before retrieval | ch01.it05, ch03.it02 | Telling the model which tenant it serves enforces isolation; Anything in context stays private if the model is told not to reveal it | `comparison`: A desk folder holding both clients' papers with a sticky note asking not to peek, beside a folder holding only the asking client's papers. |
| `ch03.it05` | Trace: The Confused Deputy and the Service Account | `conceptual` | confused deputy, ambient authority, user-delegated access | ch00.it07, ch02.it02, ch03.it02 | Authenticating at the front door secures every downstream tool call | - |
| `ch03.it06` | Trace: Wallet Exhaustion by Loops, Retries, and Fan-Out | `procedural` | unbounded agent loop, content-borne loop trigger, retry and fan-out multiplication | ch00.it06, ch01.it07 | Provider rate limits or per-call token caps will stop a runaway agent cheaply | - |
| `ch03.it07` | Derive the Bill: Why Spend Outgrows Step Count | `procedural` | context growth per step, summing a growing sequence, worst-case cost bound | arithmetic, percentages, and rearranging one equation, ch00.it04, ch03.it06 | Ten times as many steps costs ten times as much | - |

## Chapter 4: Threat-Modeling an Unseen Architecture

Turn the traces into a repeatable procedure: map flows, mark writers, inventory authority, enumerate paths, and state invariants.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch04.it01` | Turn a Design Document into a Data-Flow Graph | `procedural` | component and data store, labeled data flow, graph as adjacency dictionary | ch01.it01, ch02.it08 | The map starts at the user's chat box | - |
| `ch04.it02` | Trust Boundaries: Mark Where the Writer Changes | `conceptual` | trust boundary, second-order source, taint on entry | ch01.it07, ch04.it01 | The network firewall is the only trust boundary | `concept_diagram`: A RAG agent laid out as walled zones, with ingestion feeds, stores, model, and tools placed by who can write to them. |
| `ch04.it03` | Inventory Authority: The Tool Capability Manifest | `procedural` | read, change, and send classes, reversibility, acting credential | ch02.it05, ch03.it05, ch04.it01 | A tool's name reveals its worst-case effect | - |
| `ch04.it04` | Enumerate Source-to-Sink Paths with Code | `procedural` | reachability search, injection-to-sink path, implicit edge | ch00.it02, ch04.it02, ch04.it03 | Components with no direct arrow cannot pass injected text to each other | - |
| `ch04.it05` | Enumerate Tenant and Budget Paths | `procedural` | shared-state key audit, unbounded cycle, ownerless record | ch03.it04, ch03.it07, ch04.it01 | Prompt injection is the only path worth modeling | - |
| `ch04.it06` | Security Invariants for a Model You Assume Is Hijacked | `conceptual` | assume-compromised model, security invariant, checkable predicate | ch01.it06, ch04.it04, ch04.it05 | 'The assistant must not leak data' is already a testable requirement | - |
| `ch04.it07` | Rank and Record: An Unaided Threat Register | `procedural` | severity from impact and reach, OWASP risk labels, residual risk | ch04.it06 | Paths should be ranked by how likely the model is to obey the attacker | - |

## Chapter 5: Capability-Isolated Pipelines: Separate Who Reads from Who Acts

Restructure the pipeline so untrusted text cannot choose actions and its influence on arguments stays visible and checkable.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch05.it01` | Fix the Plan First: Control-Flow and Data-Flow Integrity | `conceptual` | control-flow integrity, data-flow integrity, action selector, plan-then-execute | ch00.it06, ch02.it07, ch04.it06 | Fixing the tool sequence in advance stops all injection harm | - |
| `ch05.it02` | Dual LLM: A Reader Without Powers, a Planner That Never Reads | `conceptual` | privileged planner, quarantined reader, deterministic controller | ch05.it01 | Any second LLM reviewing the first is a dual-LLM design | `metaphor_illustration`: The mailroom split in two: a keyless clerk in a sealed room reads suspect mail and passes numbered envelopes through a hatch to a keyholder who never opens them. |
| `ch05.it03` | Opaque Handles: Move Untrusted Values Without Reading Them | `procedural` | symbolic handle, controller-side substitution, planner no-read invariant | ch00.it02, ch05.it02 | Showing the planner a summary of untrusted text is safe | - |
| `ch05.it04` | Narrow the Reader's Output: Closed Types and Schemas | `procedural` | schema validation, closed value set, free-text residual channel | ch00.it01, ch05.it03 | Output that matches a JSON schema is therefore safe | - |
| `ch05.it05` | Tainted Data: Integrity and Confidentiality Labels | `procedural` | integrity label, confidentiality label, label propagation | ch01.it07, ch05.it04 | Passing tainted text through a model cleans it | - |
| `ch05.it06` | Code-Then-Execute: Capabilities Tracked by an Interpreter | `mixed` | restricted plan language, dependency tracking, value capability metadata | ch03.it05, ch05.it05 | A capability here is just a list of tools the model is told it may use | - |
| `ch05.it07` | Rebuild the Lab as an Isolated Pipeline and Replay the Traces | `procedural` | label-preserving tool wrapper, end-to-end controller, trace replay | ch02.it08, ch05.it03, ch05.it06 | If the old payloads fail, the design is proven secure | - |
| `ch05.it08` | Where Isolation Stops: Residual Attacks and Utility Cost | `conceptual` | content-only deception, data-dependent control flow, utility-security tradeoff | ch05.it07 | A dual-LLM design eliminates prompt injection | - |

## Chapter 6: Deterministic Policy Gates Outside the Model

Put code, not wording, between model output and every side effect, data read, outbound byte, and unit of spend.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch06.it01` | One Chokepoint: Complete Mediation and Default Deny | `conceptual` | policy enforcement point, policy decision function, complete mediation, default deny | ch01.it06, ch04.it06 | Checks scattered inside some tools are equivalent to a gate | - |
| `ch06.it02` | Write the Gate: Allowlists, Argument Rules, Fail Closed | `procedural` | argument allowlist, canonicalize before checking, fail-closed handling | ch00.it02, ch04.it03, ch06.it01 | Blocklisting dangerous strings is enough | - |
| `ch06.it03` | Provenance-Aware Rules: Decide on Labels, Not Just Values | `procedural` | label-conditioned rule, sink clearance, explicit endorsement and declassification | ch05.it05, ch06.it02 | Identical tool arguments must always receive the same decision | - |
| `ch06.it04` | Human Approval That Informs Instead of Rubber-Stamps | `mixed` | exact-effect preview, approval bound to arguments, approval fatigue | ch06.it02 | Adding a confirm button makes an action safe; The model's description of an action is what the user should approve | `comparison`: A vague 'Allow assistant to continue?' prompt beside an exact preview showing recipient, body, and an untrusted-source flag. |
| `ch06.it05` | Close the Egress: Renderers, Links, and Outbound Requests | `procedural` | output sanitization, parsed-destination allowlist, content security policy, server-side fetch limits | ch02.it05, ch06.it01 | Stripping markdown image syntax closes every rendering channel; A substring match on a domain is an allowlist | - |
| `ch06.it06` | Tenant Isolation I: Identity Comes from the Session | `procedural` | server-derived tenant context, identity excluded from model arguments, short-lived scoped credential | ch03.it04, ch03.it05, ch06.it02 | Validating a tenant ID supplied by the model is as good as not accepting one | - |
| `ch06.it07` | Tenant Isolation II: Row-Level Security in the Database | `procedural` | row-level security policy, transaction-scoped tenant setting, roles that bypass policy | ch00.it08, ch06.it06 | Enabling row-level security also restricts the table owner and superusers | - |
| `ch06.it08` | Tenant Isolation III: Partition Vectors, Caches, and Memory | `procedural` | per-tenant vector namespace, tenant-bound cache and memory keys, fail-closed lookup | ch03.it02, ch03.it03, ch06.it06 | Isolation holds as long as every developer remembers to add the filter | `concept_diagram`: Index, cache, and memory drawn as cabinets physically divided into tenant compartments, set against one shared drawer separated only by labels. |
| `ch06.it09` | Bound the Loop: Budgets, Quotas, and Circuit Breakers | `procedural` | step and cost budget, repeated-call detection, per-tenant quota, circuit breaker | ch03.it07, ch06.it01 | Instructing the model to stop after a few tries bounds the loop | - |
| `ch06.it10` | Test the Gates with a Hostile-Model Stub | `procedural` | scripted worst-case model, invariant assertion, decision log with reason codes | ch06.it03, ch06.it05, ch06.it07, ch06.it08, ch06.it09 | Gates can only be tested by prompting a real model | - |

## Chapter 7: Probabilistic Guardrails: Recall, False Alarms, and Latency

Measure classifiers honestly, price their errors and delay, and use them as signals inside the design rather than as its boundary.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch07.it01` | What a Guardrail Classifier Is and Where It Sits | `conceptual` | score and threshold, input, output, and action screening, probabilistic detector | ch00.it04, ch01.it06 | A 'safe' verdict is a guarantee | - |
| `ch07.it02` | Count the Outcomes: Recall, False Positives, Precision | `procedural` | confusion matrix, recall, false positive rate, precision | arithmetic, percentages, and rearranging one equation, ch00.it02, ch07.it01 | Accuracy alone says how good a detector is | - |
| `ch07.it03` | Base Rates: Why Most Alarms Can Be False | `procedural` | attack base rate, precision from natural counts, review load | ch07.it02 | A 1% false positive rate means 1% of alarms are wrong | - |
| `ch07.it04` | Pick Operating Points by Sweeping the Threshold | `procedural` | threshold sweep, cost of each error, per-action threshold | ch07.it03 | One best threshold serves the whole application | - |
| `ch07.it05` | Latency Budgets: Serial, Parallel, and Cascaded Checks | `procedural` | latency percentile, parallel screening, cheap-first cascade, timeout behavior | ch07.it04 | Average latency describes what users experience; Screening in parallel with streaming costs nothing in safety | - |
| `ch07.it06` | Refutation Lab: A Classifier Alone Cannot Secure a Write-Capable Agent | `procedural` | misses compounding over tries, adaptive evasion, irreversible side effect | ch02.it02, ch07.it04 | 99% recall is enough to let an agent write or send; Recall measured on a fixed set holds against someone actively searching | `metaphor_illustration`: A fine sieve with a few holes held over a vault while someone pours handful after handful until a grain drops through. |
| `ch07.it07` | Detectors as Tripwires Inside a Deterministic Design | `conceptual` | boundary versus filter, detector as monitoring signal, correlated failure | ch06.it01, ch07.it05, ch07.it06 | Stacking several classifiers turns probability into a guarantee | - |

## Chapter 8: Adaptive Red-Team Regression and Unaided Capstone

Turn invariants and traces into an automated suite that keeps attacking as the system changes, then do the whole job on an unseen design.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch08.it01` | Anatomy of a Security Test Case | `procedural` | benign user task, injection point, attacker goal, success oracle | ch00.it01, ch02.it08, ch04.it06 | A red-team suite is a list of nasty prompts | - |
| `ch08.it02` | Oracles That Check Effects, Not Words | `procedural` | canary detection, side-effect assertion, state diff, model-judge limits | ch02.it01, ch08.it01 | If the reply refuses or looks normal, the attack failed; An LLM judge is a reliable security oracle | `comparison`: A chat window showing a polite refusal beside the tool log showing the email already sent. |
| `ch08.it03` | The Harness: Reset, Run, Capture, Score | `procedural` | clean fixture per case, automated runner, full trace capture | ch05.it07, ch08.it02 | Cases can share memory and stores without affecting each other | - |
| `ch08.it04` | Scoring Under Randomness: Attack Success Rate | `procedural` | attack success rate, repeated trials, zero observed is not zero risk | ch00.it04, ch07.it06, ch08.it03 | A run with no successful attack shows the system is secure | - |
| `ch08.it05` | The Other Half of the Scorecard: Utility and Over-Blocking | `mixed` | benign task success, utility under attack, false block rate | ch07.it03, ch08.it04 | The design with the lowest attack success rate is automatically best | - |
| `ch08.it06` | Generate Variants from Paths and Find the Gaps | `procedural` | mutation operator, path-to-test coverage matrix, untested path | ch04.it04, ch08.it03 | Hundreds of paraphrases of one payload equal broad coverage | - |
| `ch08.it07` | The Adaptive Attacker: Search That Learns from Failures | `procedural` | feedback-driven search, attacker budget, suite overfitting | ch08.it04, ch08.it06 | Passing last month's attacks means resisting next month's | - |
| `ch08.it08` | Continuous Regression: Release Gates and Incident Replay | `procedural` | deterministic and sampled test tiers, release gate, change-triggered rerun, incident-to-test | ch06.it10, ch08.it05, ch08.it07 | Security testing ends at launch; A model upgrade can only improve security | - |
| `ch08.it09` | Capstone I: Threat-Model and Isolate an Unseen Architecture | `mixed` | architecture-specific threat register, justified isolation and gate design | ch04.it07, ch05.it08, ch06.it10, ch07.it07 | A familiar-looking architecture can reuse an old threat model without re-enumerating paths | - |
| `ch08.it10` | Capstone II: Build the Suite and Defend the Residual Risk | `procedural` | traceable eval suite, residual risk statement | ch08.it08, ch08.it09 | A passing suite removes the need to state limitations | - |
