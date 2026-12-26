# Course Blueprint: PlatEng 01 — Platform Engineering, Observability and SRE

- **Expertise Level:** `novice`
- **Learning Goal:** Given an unseen distributed production service with failing SLOs, noisy alerts, and brittle deployments, instrument structured observability (traces, RED/USE metrics, high-cardinality logs), design error-budget policies and safe progressive rollouts (canary/blue-green with automated rollback), and diagnose a cascading outage from telemetry unaided, without vendor-specific APM playbooks.
- **Assumed Prerequisites:** percentage and ratio arithmetic, rearranging a single equation, basic program logic (variables, conditionals, loops, functions, lists, maps), running a program from a terminal
- **Detected Pre-Training Gaps:** Request latency percentiles (p50/p95/p99) versus the mean, Error-budget and burn-rate arithmetic, Message-queue buffering and backpressure, Liveness and readiness probe contracts, Zero-downtime expand/contract database schema migration

## Learner Baseline

Target Expertise Level: novice
Topic-Specific Background: Reinforce from first principles any operational prerequisites needed for production SRE work: basic message-queue buffering and backpressure, liveness/readiness probe contracts, and zero-downtime expand/contract database schema migrations.
Do NOT Assume (teach from scratch if needed): Any domain's foundations or prerequisites — teach and reinforce fundamentals explicitly from first principles in every topic, Syntax-level code recall — require the learner to produce code in the course rather than supplying it for them, Manual derivation of formulas — derive every formula in-place instead of skipping to the result, Algebraic manipulation beyond rearranging a single equation, Calculus as an active tool (limits, derivatives, integrals), Probability and statistics formalism (distributions, estimators, hypothesis tests), Formal proof technique and abstraction hierarchies, Tutorial-style step-following that never requires unaided production

## Prerequisite Flow

```mermaid
flowchart TD
    ch00_it01["ch00.it01: Worked Cases: Latency Percentiles and the Slow Tail"]
    ch00_it02["ch00.it02: Worked Cases: Error Budgets and Burn-Rate Arithmetic"]
    ch00_it01 --> ch00_it02
    ch00_it03["ch00.it03: Worked Cases: Message-Queue Buffering and Backpressure"]
    ch00_it01 --> ch00_it03
    ch00_it04["ch00.it04: Worked Cases: Liveness and Readiness Probe Contracts"]
    ch00_it01 --> ch00_it04
    ch00_it05["ch00.it05: Worked Cases: Expand/Contract Schema Migrations"]
    ch00_it04 --> ch00_it05
    ch01_it01["ch01.it01: One Checkout Request, Many Places to Fail"]
    ch00_it01 --> ch01_it01
    ch01_it02["ch01.it02: Trace 1: The Retry Storm"]
    ch01_it01 --> ch01_it02
    ch00_it03 --> ch01_it02
    ch01_it03["ch01.it03: Trace 2: The Thundering Herd"]
    ch01_it02 --> ch01_it03
    ch01_it04["ch01.it04: Trace 3: The Memory-Pressure OOM Loop"]
    ch00_it03 --> ch01_it04
    ch00_it04 --> ch01_it04
    ch01_it01 --> ch01_it04
    ch01_it05["ch01.it05: Trace 4: The Bad Canary"]
    ch00_it05 --> ch01_it05
    ch01_it01 --> ch01_it05
    ch01_it06["ch01.it06: Trace 5: The Missing Span"]
    ch01_it01 --> ch01_it06
    ch01_it07["ch01.it07: Worked → Faded: Rebuilding a Fault Timeline"]
    ch01_it02 --> ch01_it07
    ch01_it03 --> ch01_it07
    ch01_it04 --> ch01_it07
    ch01_it05 --> ch01_it07
    ch01_it06 --> ch01_it07
    ch01_it08["ch01.it08: Unaided: Name the Failure Mechanism from Raw Lines"]
    ch01_it07 --> ch01_it08
    ch02_it01["ch02.it01: From Printed Sentences to Structured Events"]
    ch01_it08 --> ch02_it01
    ch02_it02["ch02.it02: Request IDs: Stitching One Request Together"]
    ch02_it01 --> ch02_it02
    ch01_it01 --> ch02_it02
    ch02_it03["ch02.it03: High Cardinality: The Fields That Find the Needle"]
    ch02_it01 --> ch02_it03
    ch02_it04["ch02.it04: Why Logging Everything Backfires"]
    ch02_it03 --> ch02_it04
    ch00_it03 --> ch02_it04
    ch02_it05["ch02.it05: Levels, Sampling and What Never to Record"]
    ch02_it04 --> ch02_it05
    ch02_it06["ch02.it06: Worked → Faded: One Canonical Event per Request"]
    ch02_it02 --> ch02_it06
    ch02_it05 --> ch02_it06
    ch02_it07["ch02.it07: Unaided: Instrument a Blind Service and Answer the Question"]
    ch02_it06 --> ch02_it07
    ch03_it01["ch03.it01: Counters, Gauges and Rates"]
    ch02_it01 --> ch03_it01
    ch03_it02["ch03.it02: Latency Histograms and Why Percentiles Cannot Be Averaged"]
    ch03_it01 --> ch03_it02
    ch00_it01 --> ch03_it02
    ch03_it03["ch03.it03: Labels and the Cardinality Explosion"]
    ch03_it01 --> ch03_it03
    ch02_it03 --> ch03_it03
    ch03_it04["ch03.it04: RED: Rate, Errors and Duration"]
    ch03_it02 --> ch03_it04
    ch01_it01 --> ch03_it04
    ch03_it05["ch03.it05: USE: Utilization, Saturation and Errors"]
    ch03_it01 --> ch03_it05
    ch00_it03 --> ch03_it05
    ch03_it06["ch03.it06: Why CPU Utilization Does Not Predict Tail Latency"]
    ch03_it04 --> ch03_it06
    ch03_it05 --> ch03_it06
    ch03_it07["ch03.it07: Golden Signals and a Dashboard That Answers Questions"]
    ch03_it06 --> ch03_it07
    ch03_it08["ch03.it08: Worked → Faded: RED and USE for a Queue Worker"]
    ch03_it03 --> ch03_it08
    ch03_it07 --> ch03_it08
    ch00_it03 --> ch03_it08
    ch03_it09["ch03.it09: Unaided: Find the Saturated Resource"]
    ch03_it08 --> ch03_it09
    ch04_it01["ch04.it01: Spans and Traces: A Request as a Tree of Timed Work"]
    ch01_it06 --> ch04_it01
    ch02_it02 --> ch04_it01
    ch04_it02["ch04.it02: Reading a Waterfall: Critical Path and Gaps"]
    ch04_it01 --> ch04_it02
    ch00_it01 --> ch04_it02
    ch04_it03["ch04.it03: Context Propagation: Carrying the Trace Across the Wire"]
    ch04_it01 --> ch04_it03
    ch04_it04["ch04.it04: OpenTelemetry Semantics: Spans, Attributes and the Collector"]
    ch04_it03 --> ch04_it04
    ch04_it05["ch04.it05: Propagation Through Queues, Threads and Async Work"]
    ch04_it04 --> ch04_it05
    ch00_it03 --> ch04_it05
    ch04_it06["ch04.it06: Sampling and Joining Logs, Metrics and Traces"]
    ch04_it04 --> ch04_it06
    ch03_it02 --> ch04_it06
    ch02_it05 --> ch04_it06
    ch04_it07["ch04.it07: Worked → Faded: Wiring Trace Context Between Services"]
    ch04_it02 --> ch04_it07
    ch04_it05 --> ch04_it07
    ch04_it06 --> ch04_it07
    ch04_it08["ch04.it08: Unaided: Repair a Broken Trace and Account for the Latency"]
    ch04_it07 --> ch04_it08
    ch05_it01["ch05.it01: Choosing Indicators from User Journeys"]
    ch00_it02 --> ch05_it01
    ch03_it04 --> ch05_it01
    ch05_it02["ch05.it02: Setting a Target: What Each Extra Nine Costs"]
    ch05_it01 --> ch05_it02
    ch05_it03["ch05.it03: Dependency Chains and Achievable Targets"]
    ch05_it02 --> ch05_it03
    ch01_it01 --> ch05_it03
    ch05_it04["ch05.it04: Error-Budget Policy: Agreeing in Advance"]
    ch05_it02 --> ch05_it04
    ch05_it05["ch05.it05: Deriving Burn-Rate Alert Thresholds"]
    ch00_it02 --> ch05_it05
    ch05_it02 --> ch05_it05
    ch05_it06["ch05.it06: Multiwindow, Multi-Burn-Rate Alerts"]
    ch05_it05 --> ch05_it06
    ch05_it04 --> ch05_it06
    ch05_it07["ch05.it07: Taming Noisy Alerts: Page on Symptoms"]
    ch05_it06 --> ch05_it07
    ch03_it06 --> ch05_it07
    ch05_it08["ch05.it08: Low Traffic, Silence and Other Alert Traps"]
    ch05_it06 --> ch05_it08
    ch05_it09["ch05.it09: Worked → Faded: From User Journey to Alert Code"]
    ch05_it03 --> ch05_it09
    ch05_it07 --> ch05_it09
    ch05_it08 --> ch05_it09
    ch05_it10["ch05.it10: Unaided: Replace a Noisy Alert Set with SLOs"]
    ch05_it09 --> ch05_it10
    ch06_it01["ch06.it01: Timeouts and Deadline Propagation"]
    ch01_it01 --> ch06_it01
    ch04_it02 --> ch06_it01
    ch06_it02["ch06.it02: Retry Amplification Across Layers"]
    ch06_it01 --> ch06_it02
    ch01_it02 --> ch06_it02
    ch06_it03["ch06.it03: Backoff, Jitter and Retry Budgets"]
    ch06_it02 --> ch06_it03
    ch01_it03 --> ch06_it03
    ch06_it04["ch06.it04: Finding the Knee: Load Tests and Headroom"]
    ch03_it06 --> ch06_it04
    ch00_it03 --> ch06_it04
    ch06_it05["ch06.it05: Backpressure, Load Shedding and Bounded Queues"]
    ch06_it01 --> ch06_it05
    ch06_it04 --> ch06_it05
    ch06_it06["ch06.it06: Circuit Breakers, Bulkheads and Graceful Degradation"]
    ch06_it05 --> ch06_it06
    ch06_it07["ch06.it07: Cascades Driven by Probes and Memory"]
    ch00_it04 --> ch06_it07
    ch01_it04 --> ch06_it07
    ch06_it05 --> ch06_it07
    ch06_it08["ch06.it08: Metastable Failure: When Removing the Trigger Is Not Enough"]
    ch06_it03 --> ch06_it08
    ch06_it07 --> ch06_it08
    ch06_it09["ch06.it09: Worked → Faded: Defusing a Retry Storm from Telemetry"]
    ch06_it06 --> ch06_it09
    ch06_it08 --> ch06_it09
    ch03_it07 --> ch06_it09
    ch04_it06 --> ch06_it09
    ch06_it10["ch06.it10: Unaided: Stop a Saturation Cascade"]
    ch06_it09 --> ch06_it10
    ch07_it01["ch07.it01: Rolling Updates and Graceful Shutdown"]
    ch00_it04 --> ch07_it01
    ch00_it05 --> ch07_it01
    ch07_it02["ch07.it02: Blue-Green, Canary and Feature Flags"]
    ch07_it01 --> ch07_it02
    ch01_it05 --> ch07_it02
    ch07_it03["ch07.it03: Judging a Canary Against a Live Baseline"]
    ch07_it02 --> ch07_it03
    ch03_it04 --> ch07_it03
    ch05_it08 --> ch07_it03
    ch07_it04["ch07.it04: Automated Rollback Gates"]
    ch07_it03 --> ch07_it04
    ch05_it06 --> ch07_it04
    ch07_it05["ch07.it05: Schema and Message Changes Under Progressive Delivery"]
    ch00_it05 --> ch07_it05
    ch07_it02 --> ch07_it05
    ch07_it06["ch07.it06: Desired State and Reconciliation"]
    ch07_it01 --> ch07_it06
    ch07_it07["ch07.it07: Platform Golden Paths and Toil"]
    ch07_it04 --> ch07_it07
    ch07_it06 --> ch07_it07
    ch05_it09 --> ch07_it07
    ch07_it08["ch07.it08: Worked → Faded: Building a Canary Controller"]
    ch07_it05 --> ch07_it08
    ch07_it07 --> ch07_it08
    ch07_it09["ch07.it09: Unaided: Make a Brittle Deployment Safe"]
    ch07_it08 --> ch07_it09
    ch08_it01["ch08.it01: Running an Incident: Roles and Mitigate First"]
    ch05_it04 --> ch08_it01
    ch07_it04 --> ch08_it01
    ch08_it02["ch08.it02: A Search Method from Symptom to Cause"]
    ch08_it01 --> ch08_it02
    ch03_it07 --> ch08_it02
    ch04_it06 --> ch08_it02
    ch08_it03["ch08.it03: Change Events and Misleading Correlations"]
    ch08_it02 --> ch08_it03
    ch06_it08 --> ch08_it03
    ch08_it04["ch08.it04: Handing Off: Reliability Fault or Security Incident"]
    ch08_it02 --> ch08_it04
    ch01_it01 --> ch08_it04
    ch08_it05["ch08.it05: Postmortems That Change the System"]
    ch08_it03 --> ch08_it05
    ch08_it06["ch08.it06: Worked → Faded: A Full Cascading Outage"]
    ch08_it04 --> ch08_it06
    ch08_it05 --> ch08_it06
    ch06_it10 --> ch08_it06
    ch07_it09 --> ch08_it06
    ch08_it07["ch08.it07: Unaided Capstone: Rescue an Unseen Service"]
    ch08_it06 --> ch08_it07
    ch05_it10 --> ch08_it07
    ch04_it08 --> ch08_it07
```

## Chapter 0: Pre-Training: Operational Prerequisites from Worked Cases *(Pre-Training)*

Five small, concrete mechanisms from which every later failure trace, alert and rollout is built.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch00.it01` | Worked Cases: Latency Percentiles and the Slow Tail | `procedural` | Request, response and latency, Percentile as a position in a sorted list (p50/p95/p99), Mean versus tail | percentage and ratio arithmetic, basic program logic (variables, conditionals, loops, functions, lists, maps), running a program from a terminal | The mean latency describes what a typical user experiences; p99 is a rare edge case that few users ever meet | - |
| `ch00.it02` | Worked Cases: Error Budgets and Burn-Rate Arithmetic | `procedural` | Success ratio against a target, Error budget = (1 - target) × total requests, Burn rate, Time to exhaustion | ch00.it01, rearranging a single equation | A 1% error rate is small whatever the target; The error budget resets every day | - |
| `ch00.it03` | Worked Cases: Message-Queue Buffering and Backpressure | `conceptual` | Producer, queue and consumer, Arrival rate versus service rate, Bounded queue and backpressure | ch00.it01, basic program logic (variables, conditionals, loops, functions, lists, maps) | A bigger queue fixes a consumer that is too slow | - |
| `ch00.it04` | Worked Cases: Liveness and Readiness Probe Contracts | `mixed` | Service instance and health endpoint, Liveness failure means restart, Readiness failure means stop sending traffic, Probe period, timeout and failure threshold | ch00.it01 | Liveness and readiness can safely share one check; A liveness probe should fail when the database is down | - |
| `ch00.it05` | Worked Cases: Expand/Contract Schema Migrations | `procedural` | Table schema that running code depends on, Old and new code versions running together, Expand, backfill, contract order | ch00.it04 | A deploy replaces every instance at the same instant; Rolling back the code also rolls back the data | - |

## Chapter 1: Failure Traces First: Watching Distributed Services Break

Read raw traces of five failure shapes and learn to separate symptom, trigger and amplifier before any theory.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch01.it01` | One Checkout Request, Many Places to Fail | `conceptual` | Service call chain and dependency, Timeout and error response, Reliability fault versus security incident (IAM and breakout belong to SecEng 04, attacker timelines to SecEng 05) | ch00.it01 | If every service is running, every request succeeds; Hardening a service against attackers is the same job as keeping it reliable | - |
| `ch01.it02` | Trace 1: The Retry Storm | `conceptual` | Client retry, Load amplification, Self-feeding failure loop | ch01.it01, ch00.it03 | Retries can only help, because they hide temporary errors | - |
| `ch01.it03` | Trace 2: The Thundering Herd | `conceptual` | Synchronized clients, Cache and cache expiry, Stampede on expiry or recovery | ch01.it02 | If average traffic fits capacity, the backend is safe | `metaphor_illustration`: A crowd released at once through one shop door to a single cashier: the door opening is cache expiry or service recovery, the crowd is synchronized clients, the cashier is the database. A second panel shows the same crowd arriving in staggered groups. |
| `ch01.it04` | Trace 3: The Memory-Pressure OOM Loop | `conceptual` | Process memory and memory limit, Out-of-memory kill, Crash-restart loop | ch00.it03, ch00.it04, ch01.it01 | A restart fixes a memory problem; Every OOM kill means there is a memory leak | - |
| `ch01.it05` | Trace 4: The Bad Canary | `conceptual` | Deployment as a change event, Canary instance, Aggregate hiding a failing subset | ch00.it05, ch01.it01 | A healthy overall error rate proves the new version is healthy; Passing readiness means the release is good | - |
| `ch01.it06` | Trace 5: The Missing Span | `conceptual` | Timed record of one operation, Unaccounted gap in a request, Silent failure | ch01.it01 | No logged error means nothing went wrong there | - |
| `ch01.it07` | Worked → Faded: Rebuilding a Fault Timeline | `procedural` | Merged cross-service timeline, Symptom, trigger and amplifier labels, Evidence line citation | ch01.it02, ch01.it03, ch01.it04, ch01.it05, ch01.it06 | The first error in the logs is the root cause | - |
| `ch01.it08` | Unaided: Name the Failure Mechanism from Raw Lines | `mixed` | Mechanism hypothesis, Disconfirming observation | ch01.it07 | One matching symptom confirms a diagnosis | - |

## Chapter 2: Structured Logs: High-Cardinality Events Built to Be Queried

Replace prose log lines with wide structured events that answer named questions, and see why more volume is not more insight.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch02.it01` | From Printed Sentences to Structured Events | `conceptual` | Event as a key-value record, Stable field names and types, Filtering and grouping by field | ch01.it08 | A readable sentence is the best log format | - |
| `ch02.it02` | Request IDs: Stitching One Request Together | `procedural` | Request ID, Forwarding the ID in request headers, Request-scoped context | ch02.it01, ch01.it01 | Timestamps are enough to match lines across services | - |
| `ch02.it03` | High Cardinality: The Fields That Find the Needle | `conceptual` | Cardinality of a field, High-cardinality identifiers (user, request, build), Wide event | ch02.it01 | A field with millions of distinct values is too costly to record anywhere | `comparison`: The same incident recorded two ways: a heap of thousands of near-identical thin paper slips beside a small set of wide, labelled record cards from which one customer and build can be pulled at once. |
| `ch02.it04` | Why Logging Everything Backfires | `conceptual` | Signal versus noise, Log volume, cost and pipeline backlog, Question-driven instrumentation | ch02.it03, ch00.it03 | Logging everything improves debuggability; Adding log lines has no effect on the service itself | - |
| `ch02.it05` | Levels, Sampling and What Never to Record | `mixed` | Severity levels, Keep every error and sample successes, Sensitive-field exclusion (hardening deferred to SecEng 04) | ch02.it04 | Any sampling loses the errors that matter; Debug logging should stay on in production just in case | - |
| `ch02.it06` | Worked → Faded: One Canonical Event per Request | `procedural` | Canonical request event, Duration and outcome fields, Capturing failures and exceptions | ch02.it02, ch02.it05 | Logging at the start of a request is enough | - |
| `ch02.it07` | Unaided: Instrument a Blind Service and Answer the Question | `procedural` | Question-to-field design, Query-based verification | ch02.it06 | Instrumentation is finished once lines appear in the output | - |

## Chapter 3: Metrics and Golden Signals: RED for Users, USE for Resources

Compress millions of requests into a few honest numbers that show what users feel and which resource is full.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch03.it01` | Counters, Gauges and Rates | `conceptual` | Counter, Gauge, Rate from two counter readings | ch02.it01 | A counter's current value is the current request rate; A gauge read every 15 seconds shows every spike | - |
| `ch03.it02` | Latency Histograms and Why Percentiles Cannot Be Averaged | `procedural` | Histogram buckets, Percentile estimate from cumulative counts, Merging counts across instances | ch03.it01, ch00.it01 | Averaging each instance's p99 gives the fleet p99; A histogram percentile is an exact value | - |
| `ch03.it03` | Labels and the Cardinality Explosion | `conceptual` | Metric label, One time series per label combination, Division of labour between metrics and events | ch03.it01, ch02.it03 | Since high cardinality helps debugging, the user ID belongs in a metric label | `annotated_object`: A cabinet with one drawer per label combination: adding a status label doubles the drawers, adding route multiplies them again, and adding user ID turns the cabinet into an endless warehouse. |
| `ch03.it04` | RED: Rate, Errors and Duration | `conceptual` | Request rate, Error ratio, Duration split by success and failure | ch03.it02, ch01.it01 | Fast error responses lower latency, so they are good news | - |
| `ch03.it05` | USE: Utilization, Saturation and Errors | `conceptual` | Resource utilization, Saturation as work waiting, Resource errors | ch03.it01, ch00.it03 | CPU and memory are the only resources that can run out | - |
| `ch03.it06` | Why CPU Utilization Does Not Predict Tail Latency | `conceptual` | Queueing delay, Little's law: in-flight work = arrival rate × time in system, Hidden bottleneck resource | ch03.it04, ch03.it05 | CPU utilization predicts request tail latency; Low CPU means there is plenty of spare capacity | `comparison`: Two kitchens whose cooks look equally unhurried: in one, orders flow out; in the other, cooks wait on a single shared oven while order tickets pile to the door. Cooks map to CPU, the oven to a connection pool, tickets to waiting requests. |
| `ch03.it07` | Golden Signals and a Dashboard That Answers Questions | `mixed` | Four golden signals (latency, traffic, errors, saturation), Overview-to-detail layout, Deploy markers on graphs | ch03.it06 | More panels give better visibility | - |
| `ch03.it08` | Worked → Faded: RED and USE for a Queue Worker | `procedural` | Instrumentation points, Queue depth and oldest-message age, Bounded label choice | ch03.it03, ch03.it07, ch00.it03 | Queue depth alone shows how late the work is | - |
| `ch03.it09` | Unaided: Find the Saturated Resource | `mixed` | Saturation localization, Metric-backed claim | ch03.it08 | The busiest-looking graph marks the bottleneck | - |

## Chapter 4: Distributed Traces and Context Propagation

Give every request an identity that survives each hop so that all of its time can be accounted for.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch04.it01` | Spans and Traces: A Request as a Tree of Timed Work | `conceptual` | Span, Trace ID and parent span ID, Span tree | ch01.it06, ch02.it02 | A trace is just the logs sorted by time | - |
| `ch04.it02` | Reading a Waterfall: Critical Path and Gaps | `procedural` | Critical path, Self time versus child time, Sequential versus parallel calls | ch04.it01, ch00.it01 | Speeding up the longest span always speeds up the request | - |
| `ch04.it03` | Context Propagation: Carrying the Trace Across the Wire | `conceptual` | Inject and extract, W3C traceparent header, Sampled flag | ch04.it01 | The tracing backend works out parentage from timestamps; Every service should create its own trace ID | `metaphor_illustration`: A parcel passed between couriers: each copies the same tracking number onto a new slip and notes who handed it over. One courier who starts a fresh number leaves a visible break in the delivery history. |
| `ch04.it04` | OpenTelemetry Semantics: Spans, Attributes and the Collector | `mixed` | Tracer and span lifecycle, Semantic-convention attributes, Span kind and status, Exporter and collector | ch04.it03 | OpenTelemetry is a backend that stores and graphs telemetry | - |
| `ch04.it05` | Propagation Through Queues, Threads and Async Work | `procedural` | Context carried in message metadata, Context loss at async boundaries, Span links for batched work | ch04.it04, ch00.it03 | Auto-instrumentation propagates context everywhere | - |
| `ch04.it06` | Sampling and Joining Logs, Metrics and Traces | `conceptual` | Head sampling, Tail sampling, Trace ID in logs and metric exemplars | ch04.it04, ch03.it02, ch02.it05 | A 1% head sample will contain the failing request you need | - |
| `ch04.it07` | Worked → Faded: Wiring Trace Context Between Services | `procedural` | Manual inject and extract code, Child span creation, Propagation test | ch04.it02, ch04.it05, ch04.it06 | If both services emit spans, they are automatically in one trace | - |
| `ch04.it08` | Unaided: Repair a Broken Trace and Account for the Latency | `procedural` | Broken-link localization, End-to-end latency accounting | ch04.it07 | A gap in a waterfall is always network delay | - |

## Chapter 5: SLOs, Error Budgets and Burn-Rate Alerts

Turn user pain into a target, spend the gap deliberately and page only when the budget burns fast enough to matter.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch05.it01` | Choosing Indicators from User Journeys | `conceptual` | Service level indicator, Good events over valid events, Latency-threshold indicator | ch00.it02, ch03.it04 | Server uptime measures user experience | - |
| `ch05.it02` | Setting a Target: What Each Extra Nine Costs | `conceptual` | Service level objective and window, Allowed bad time per window, Cost of reliability versus benefit users can notice | ch05.it01 | A 99.99% uptime target is always optimal; The only good target is 100% | `comparison`: Side by side: a modest 99.9% setup with one site and a paged human (about 43 minutes of monthly budget) and a 99.99% setup with duplicated sites and automatic failover (about 4 minutes), both reached by users over the same patchy phone signal. |
| `ch05.it03` | Dependency Chains and Achievable Targets | `procedural` | Serial dependencies multiply, Redundancy and shared failure causes, Fan-out tail amplification | ch05.it02, ch01.it01 | A chain is as reliable as its weakest link; Two copies never fail at the same time | - |
| `ch05.it04` | Error-Budget Policy: Agreeing in Advance | `mixed` | Budget consumption tracking, Release slowdown and reliability-work triggers, Named owners and exceptions | ch05.it02 | The goal is to end every window with the budget untouched; An error-budget policy is a punishment for developers | `metaphor_illustration`: A shared fuel tank for a month-long journey: risky releases and outages both drain it, and marked gauge levels trigger agreed changes in how the crew drives. |
| `ch05.it05` | Deriving Burn-Rate Alert Thresholds | `procedural` | Budget share spent within an alert window, Burn-rate threshold = budget share × SLO window / alert window, Detection time | ch00.it02, ch05.it02 | The alert threshold should equal the SLO's allowed error ratio | - |
| `ch05.it06` | Multiwindow, Multi-Burn-Rate Alerts | `procedural` | Long window to confirm real spend, Short window to confirm it is still happening, Page tier versus ticket tier | ch05.it05, ch05.it04 | One short window catches every problem without noise | - |
| `ch05.it07` | Taming Noisy Alerts: Page on Symptoms | `conceptual` | Symptom alert versus cause alert, Actionability, Alert fatigue | ch05.it06, ch03.it06 | Paging on high CPU catches problems before users notice; More alerts mean fewer missed incidents | - |
| `ch05.it08` | Low Traffic, Silence and Other Alert Traps | `conceptual` | Small-count noise, Missing-data blindness, Minimum event count | ch05.it06 | No errors reported means the service is healthy | - |
| `ch05.it09` | Worked → Faded: From User Journey to Alert Code | `procedural` | Written SLO specification, Alert rule as code, Replay against recorded history | ch05.it03, ch05.it07, ch05.it08 | An alert rule is correct once it loads without errors | - |
| `ch05.it10` | Unaided: Replace a Noisy Alert Set with SLOs | `mixed` | Target justification, Alert-set redesign | ch05.it09 | Copying another team's targets is a safe default | - |

## Chapter 6: Overload and Cascading Failure

See how one slow dependency spreads through timeouts, retries, queues and restarts, and build the brakes that stop it.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch06.it01` | Timeouts and Deadline Propagation | `conceptual` | Timeout budget, Deadline passed downstream, Wasted work after the caller gave up | ch01.it01, ch04.it02 | Longer timeouts make a system more resilient | - |
| `ch06.it02` | Retry Amplification Across Layers | `procedural` | Attempts multiply per layer, Retryable versus final errors, Idempotency | ch06.it01, ch01.it02 | Three attempts per layer adds only a few extra calls; Any failed request is safe to send again | - |
| `ch06.it03` | Backoff, Jitter and Retry Budgets | `procedural` | Exponential backoff, Jitter, Retry budget as a share of traffic | ch06.it02, ch01.it03 | Exponential backoff alone spreads synchronized clients apart | - |
| `ch06.it04` | Finding the Knee: Load Tests and Headroom | `procedural` | Offered load versus completed throughput, Latency knee near capacity, Headroom after losing an instance | ch03.it06, ch00.it03 | Latency grows in a straight line until utilization reaches 100%; A tester that waits for each reply before sending the next reveals true overload | - |
| `ch06.it05` | Backpressure, Load Shedding and Bounded Queues | `conceptual` | Admission control, Load shedding, Queue-age limit, Goodput | ch06.it01, ch06.it04 | Rejecting any request always makes an outage worse | - |
| `ch06.it06` | Circuit Breakers, Bulkheads and Graceful Degradation | `conceptual` | Circuit breaker states, Bulkhead isolation, Fallback response | ch06.it05 | A circuit breaker repairs the failing dependency | `annotated_object`: A ship's hull cut away into watertight compartments, each labelled as one dependency's connection pool, beside an open hull where a single leak floods everything. |
| `ch06.it07` | Cascades Driven by Probes and Memory | `conceptual` | Shrinking-capacity spiral, Dependency-checking probe ejecting every instance, In-flight work growing until OOM | ch00.it04, ch01.it04, ch06.it05 | Removing unhealthy instances always helps the remaining ones | - |
| `ch06.it08` | Metastable Failure: When Removing the Trigger Is Not Enough | `conceptual` | Trigger versus sustaining loop, Stable bad state, Breaking the loop | ch06.it03, ch06.it07 | Fixing the original trigger ends the outage | `metaphor_illustration`: A ball knocked from a shallow healthy hollow into a deeper one: the knock is the trigger, the deep hollow is the retry loop holding it, and shedding load is the lift needed to get it back. |
| `ch06.it09` | Worked → Faded: Defusing a Retry Storm from Telemetry | `procedural` | Amplification measured from telemetry, Choosing the brake, Load-test verification | ch06.it06, ch06.it08, ch03.it07, ch04.it06 | Adding instances is the first fix for any overload | - |
| `ch06.it10` | Unaided: Stop a Saturation Cascade | `mixed` | Cascade path reconstruction, Mitigation ordering | ch06.it09 | The service that raises the alert is the one at fault | - |

## Chapter 7: Progressive Delivery and the Platform Paved Road

Make change a safe routine by exposing it gradually, judging it automatically and packaging that path for every team.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch07.it01` | Rolling Updates and Graceful Shutdown | `procedural` | Rolling replacement, Connection draining on shutdown, Readiness gating, Version skew | ch00.it04, ch00.it05 | Stopping an old instance is harmless once a new one has started | - |
| `ch07.it02` | Blue-Green, Canary and Feature Flags | `conceptual` | Blue-green traffic switch, Canary traffic share, Deploy versus release with a flag | ch07.it01, ch01.it05 | Blue-green limits how many users a bad release reaches; Rollback is instant for any change, including data changes | `comparison`: Three road scenes side by side: a second complete bridge with one switch that moves all traffic (blue-green), one narrow side lane carrying a few cars (canary), and the same road with a closed new exit that can be opened (flag). |
| `ch07.it03` | Judging a Canary Against a Live Baseline | `procedural` | Concurrent baseline comparison, Per-version metrics, Minimum traffic before a verdict | ch07.it02, ch03.it04, ch05.it08 | Comparing the canary with yesterday's numbers is a fair test; A few clean minutes prove a release safe | - |
| `ch07.it04` | Automated Rollback Gates | `procedural` | Promotion steps, Burn-rate abort condition, Halt when telemetry is missing | ch07.it03, ch05.it06 | Rollback should wait for a human to confirm; No data from the canary means it passed | - |
| `ch07.it05` | Schema and Message Changes Under Progressive Delivery | `procedural` | Rollback safety window, Dual write and batched backfill, Old and new message formats | ch00.it05, ch07.it02 | Automated rollback makes every release reversible; A backfill can run as one large update | - |
| `ch07.it06` | Desired State and Reconciliation | `conceptual` | Declarative configuration, Reconciliation loop, Configuration change as a deployment | ch07.it01 | Configuration changes are safer than code changes | - |
| `ch07.it07` | Platform Golden Paths and Toil | `conceptual` | Toil, Golden-path service template, Safe defaults with escape hatches | ch07.it04, ch07.it06, ch05.it09 | A platform is a mandatory tool list every team must use unchanged; Platform engineering is operations under a new name | `metaphor_illustration`: A paved road with guard rails, signs and service stations beside open rough ground: the road is the template, the rails are automated gates, and marked exits are supported ways to leave it. |
| `ch07.it08` | Worked → Faded: Building a Canary Controller | `procedural` | Step-and-observe loop, Rollback action, Rollout decision record | ch07.it05, ch07.it07 | A rollback path needs no testing until it is needed | - |
| `ch07.it09` | Unaided: Make a Brittle Deployment Safe | `mixed` | Rollout risk analysis, Strategy selection | ch07.it08 | One rollout strategy suits every kind of change | - |

## Chapter 8: Incident Response and the Cascading-Outage Capstone

Combine every signal and safeguard to mitigate first, then explain an unfamiliar cascading outage from evidence alone.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch08.it01` | Running an Incident: Roles and Mitigate First | `mixed` | Incident commander and roles, Mitigation before full explanation, Live incident log | ch05.it04, ch07.it04 | The root cause must be found before anything is changed; Everyone should investigate and change things at once | `scene`: A small on-call team mid-incident: one person coordinating, one making changes, one writing updates, with a shared timeline and one symptom graph visible to all. |
| `ch08.it02` | A Search Method from Symptom to Cause | `procedural` | SLO symptom as the entry point, Narrowing by service, version and resource, Hypothesis and disproof | ch08.it01, ch03.it07, ch04.it06 | Experts find causes by scrolling through all the logs | - |
| `ch08.it03` | Change Events and Misleading Correlations | `conceptual` | Change correlation, Cause versus downstream effect, Trigger and sustaining loop in telemetry | ch08.it02, ch06.it08 | Whatever changed most recently must be the cause | - |
| `ch08.it04` | Handing Off: Reliability Fault or Security Incident | `conceptual` | Escalation signals, Evidence preservation, SecEng 04 and SecEng 05 handoff boundary | ch08.it02, ch01.it01 | An SRE should reconstruct attacker behaviour alone; Any sudden traffic spike is an attack | - |
| `ch08.it05` | Postmortems That Change the System | `mixed` | Blameless narrative, Contributing factors, Verifiable action items | ch08.it03 | A postmortem should name one root cause and the person at fault | - |
| `ch08.it06` | Worked → Faded: A Full Cascading Outage | `procedural` | Cross-signal evidence chain, Cascade map, Recovery verification | ch08.it04, ch08.it05, ch06.it10, ch07.it09 | The incident is over as soon as the error rate first drops | - |
| `ch08.it07` | Unaided Capstone: Rescue an Unseen Service | `mixed` | Integrated reliability plan, Evidence-defended diagnosis | ch08.it06, ch05.it10, ch04.it08 | An unfamiliar system cannot be diagnosed without a vendor playbook | - |
