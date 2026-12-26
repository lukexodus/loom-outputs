## Table of Contents: AIEng 04 — LLM Inference Serving Performance and FinOps

### Pre-Training: Bytes, Rates, Tokens, Queues, and First Code

- Bytes per Number: FP32, FP16, BF16, INT8, INT4
- From Tensor Shapes to Model Footprints
- Write Your First Sizing Function in Python
- Matrix–Vector Products: What a Model Layer Computes
- Speed Limits and Capacity: Compute, Bandwidth, and VRAM
- Which Limit Binds? Compute-Bound vs Memory-Bound
- Tokens and the One-Token-at-a-Time Loop
- Requests on the Wire: Status Codes, Timeouts, Streaming, and Replicas
- Loops and Log Files: Reading JSON Lines
- Little's Law by Hand: Arrival Rate, Latency, and Requests in Flight

### Reading the Serving Trace: Latency, Histograms, and SLOs

- Anatomy of One Request: From Arrival to Last Token
- TTFT, TPOT, and End-to-End Latency
- Write a Trace Parser for Latency Metrics
- Latency Histograms: Seeing the Shape of Waiting
- Percentiles by Sorting: p50, p95, p99
- Why Average Tokens/sec Hides the User's Wait
- Server and GPU Metrics: Gauges, Counters, and Blind Spots
- SLOs: Turning User Expectations into Testable Targets
- Workload Profiles: Length Distributions, Spikes, and Concurrency

### Prefill vs Decode: Two Phases, Two Bottlenecks

- One Forward Pass: Layers, Weights, and Work per Token
- Prefill: Processing the Whole Prompt at Once
- Decode: Why One Token at a Time Is a Bandwidth Problem
- Choosing Hardware by Bottleneck: More FLOPS or More Bandwidth?
- Batched Decode: Sharing One Weight Read Across Requests
- Continuous Batching and Prefill–Decode Interference
- Separating Queue, Prefill, and Decode in Telemetry
- Latency Budgets: Predicting a Request Before Serving It

### KV-Cache Arithmetic and the GPU Memory Budget

- Attention's Look-Back: Why Each Token Reads the Past
- The KV Cache: Trading Memory for Not Recomputing
- Reading a Real Model Config: Layers, Heads, and Grouped-Query Attention
- Derive the Per-Token KV Footprint
- Per-Request and Per-Batch Cache: Write kv_bytes()
- The GPU Memory Budget: Weights, Cache, Overhead, Headroom
- Memory-Limited Concurrency Under Real Length Distributions

### Fitting More per GPU: Paged KV Memory and Quantization

- Contiguous Reservation and Fragmentation
- PagedAttention: Fixed Blocks and a Block Table
- Running Out of Blocks: Preemption and Admission Limits
- Quantization: Fewer Bytes per Weight
- What Quantization Speeds Up, and What It Doesn't
- Quality Loss Is Task-Specific: Measure It per Task
- Choosing a Precision: Memory, Speed, and Quality Together

### Prefix Caching: Reusing Prompt Work Across Requests

- Shared Prefixes: The Same Prompt Work Done Again and Again
- Exact Token Matching and Block Boundaries
- Restructuring Prompts for Cache Hits
- Hit Rate, TTFT, and the Arithmetic of Savings
- Cache Lifetime: Eviction, Expiry, and Memory Pressure
- Cache Affinity: Routing Requests to Where Their Prefix Lives
- Provider Prompt Caches, Pricing, and Tenant Isolation

### The LLM Gateway: Routing, Limits, and Fallback Cascades

- The Gateway as the Control Point
- Rate Limits: Token Buckets for Requests and Model Tokens
- Timeouts That Match the Phases
- Retries Without Retry Storms
- Load Balancing by Outstanding Work
- Model Routing: Matching Requests to Model Tiers
- Fallback Cascades and Graceful Degradation
- Circuit Breakers for Failing Backends

### Queues, Spikes, and Tail-Latency Diagnosis

- Why Queues Explode Near Capacity
- A Replica's Safe Throughput from a Load Sweep
- Sizing Replicas for a Concurrency Spike
- Spikes Faster Than Autoscaling: Cold Starts and Load Shedding
- Slicing the Tail: Which Requests Are Slow?
- Signatures of the Usual Suspects
- Diagnosis Drill: Hypothesis, Evidence, Fix

### Token Economics, Cost Circuit Breakers, and the Serving Plan

- Cost per Token from GPU Price and Real Throughput
- Input vs Output Tokens: Splitting GPU Cost by Phase
- Self-Host or API: The Break-Even Calculation
- Per-Workflow Cost Attribution
- Cost Circuit Breakers with Reserve-and-Settle Budgets
- Stopping Runaway Agent Workflows
- The Capacity Plan: From Workload to Fleet
- Capstone: Serving and FinOps Plan for an Unseen Workload
