## Table of Contents: PlatEng 01 — Platform Engineering, Observability and SRE

### Pre-Training: Operational Prerequisites from Worked Cases

- Worked Cases: Latency Percentiles and the Slow Tail
- Worked Cases: Error Budgets and Burn-Rate Arithmetic
- Worked Cases: Message-Queue Buffering and Backpressure
- Worked Cases: Liveness and Readiness Probe Contracts
- Worked Cases: Expand/Contract Schema Migrations

### Failure Traces First: Watching Distributed Services Break

- One Checkout Request, Many Places to Fail
- Trace 1: The Retry Storm
- Trace 2: The Thundering Herd
- Trace 3: The Memory-Pressure OOM Loop
- Trace 4: The Bad Canary
- Trace 5: The Missing Span
- Worked → Faded: Rebuilding a Fault Timeline
- Unaided: Name the Failure Mechanism from Raw Lines

### Structured Logs: High-Cardinality Events Built to Be Queried

- From Printed Sentences to Structured Events
- Request IDs: Stitching One Request Together
- High Cardinality: The Fields That Find the Needle
- Why Logging Everything Backfires
- Levels, Sampling and What Never to Record
- Worked → Faded: One Canonical Event per Request
- Unaided: Instrument a Blind Service and Answer the Question

### Metrics and Golden Signals: RED for Users, USE for Resources

- Counters, Gauges and Rates
- Latency Histograms and Why Percentiles Cannot Be Averaged
- Labels and the Cardinality Explosion
- RED: Rate, Errors and Duration
- USE: Utilization, Saturation and Errors
- Why CPU Utilization Does Not Predict Tail Latency
- Golden Signals and a Dashboard That Answers Questions
- Worked → Faded: RED and USE for a Queue Worker
- Unaided: Find the Saturated Resource

### Distributed Traces and Context Propagation

- Spans and Traces: A Request as a Tree of Timed Work
- Reading a Waterfall: Critical Path and Gaps
- Context Propagation: Carrying the Trace Across the Wire
- OpenTelemetry Semantics: Spans, Attributes and the Collector
- Propagation Through Queues, Threads and Async Work
- Sampling and Joining Logs, Metrics and Traces
- Worked → Faded: Wiring Trace Context Between Services
- Unaided: Repair a Broken Trace and Account for the Latency

### SLOs, Error Budgets and Burn-Rate Alerts

- Choosing Indicators from User Journeys
- Setting a Target: What Each Extra Nine Costs
- Dependency Chains and Achievable Targets
- Error-Budget Policy: Agreeing in Advance
- Deriving Burn-Rate Alert Thresholds
- Multiwindow, Multi-Burn-Rate Alerts
- Taming Noisy Alerts: Page on Symptoms
- Low Traffic, Silence and Other Alert Traps
- Worked → Faded: From User Journey to Alert Code
- Unaided: Replace a Noisy Alert Set with SLOs

### Overload and Cascading Failure

- Timeouts and Deadline Propagation
- Retry Amplification Across Layers
- Backoff, Jitter and Retry Budgets
- Finding the Knee: Load Tests and Headroom
- Backpressure, Load Shedding and Bounded Queues
- Circuit Breakers, Bulkheads and Graceful Degradation
- Cascades Driven by Probes and Memory
- Metastable Failure: When Removing the Trigger Is Not Enough
- Worked → Faded: Defusing a Retry Storm from Telemetry
- Unaided: Stop a Saturation Cascade

### Progressive Delivery and the Platform Paved Road

- Rolling Updates and Graceful Shutdown
- Blue-Green, Canary and Feature Flags
- Judging a Canary Against a Live Baseline
- Automated Rollback Gates
- Schema and Message Changes Under Progressive Delivery
- Desired State and Reconciliation
- Platform Golden Paths and Toil
- Worked → Faded: Building a Canary Controller
- Unaided: Make a Brittle Deployment Safe

### Incident Response and the Cascading-Outage Capstone

- Running an Incident: Roles and Mitigate First
- A Search Method from Symptom to Cause
- Change Events and Misleading Correlations
- Handing Off: Reliability Fault or Security Incident
- Postmortems That Change the System
- Worked → Faded: A Full Cascading Outage
- Unaided Capstone: Rescue an Unseen Service
