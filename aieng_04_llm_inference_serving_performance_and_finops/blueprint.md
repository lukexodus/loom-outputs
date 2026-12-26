# Course Blueprint: AIEng 04 — LLM Inference Serving Performance and FinOps

- **Expertise Level:** `novice`
- **Learning Goal:** Given an unseen LLM serving workload (prompt/output length distributions, concurrency spikes, TTFT/TPOT SLOs, cost budget), compute KV-cache and hardware memory budgets, design gateway routing/fallback and prefix-caching strategies, diagnose tail-latency bottlenecks from telemetry, and produce a capacity and per-workflow cost circuit-breaker plan unaided, without sizing calculators.
- **Assumed Prerequisites:** Basic arithmetic and percentages, Rearranging a single equation for one unknown, Creating and saving a text file on a computer
- **Detected Pre-Training Gaps:** Bytes per element for FP32, FP16, BF16, INT8 and INT4, and GB versus GiB, Tensor shapes, model weights, and footprint arithmetic, Writing small Python functions, loops, and JSON Lines parsing, Matrix–vector multiplication and FLOP counting, Compute throughput versus memory bandwidth versus VRAM capacity, and which limit binds, Tokens and autoregressive generation, HTTP status codes, timeouts, token streaming, and server replicas, Little's Law linking arrival rate, latency, and concurrency

## Learner Baseline

Target Expertise Level: novice
Do NOT Assume (teach from scratch if needed): Any domain's foundations or prerequisites — teach and reinforce fundamentals explicitly from first principles in every topic, Syntax-level code recall — require the learner to produce code in the course rather than supplying it for them, Manual derivation of formulas — derive every formula in-place instead of skipping to the result, Algebraic manipulation beyond rearranging a single equation, Calculus as an active tool (limits, derivatives, integrals), Probability and statistics formalism (distributions, estimators, hypothesis tests), Formal proof technique and abstraction hierarchies, Tutorial-style step-following that never requires unaided production

## Prerequisite Flow

```mermaid
flowchart TD
    ch00_it01["ch00.it01: Bytes per Number: FP32, FP16, BF16, INT8, INT4"]
    ch00_it02["ch00.it02: From Tensor Shapes to Model Footprints"]
    ch00_it01 --> ch00_it02
    ch00_it03["ch00.it03: Write Your First Sizing Function in Python"]
    ch00_it02 --> ch00_it03
    ch00_it04["ch00.it04: Matrix–Vector Products: What a Model Layer Computes"]
    ch00_it02 --> ch00_it04
    ch00_it05["ch00.it05: Speed Limits and Capacity: Compute, Bandwidth, and VRAM"]
    ch00_it01 --> ch00_it05
    ch00_it04 --> ch00_it05
    ch00_it06["ch00.it06: Which Limit Binds? Compute-Bound vs Memory-Bound"]
    ch00_it05 --> ch00_it06
    ch00_it07["ch00.it07: Tokens and the One-Token-at-a-Time Loop"]
    ch00_it04 --> ch00_it07
    ch00_it08["ch00.it08: Requests on the Wire: Status Codes, Timeouts, Streaming, and Replicas"]
    ch00_it07 --> ch00_it08
    ch00_it09["ch00.it09: Loops and Log Files: Reading JSON Lines"]
    ch00_it03 --> ch00_it09
    ch00_it10["ch00.it10: Little's Law by Hand: Arrival Rate, Latency, and Requests in Flight"]
    ch00_it08 --> ch00_it10
    ch00_it09 --> ch00_it10
    ch01_it01["ch01.it01: Anatomy of One Request: From Arrival to Last Token"]
    ch00_it07 --> ch01_it01
    ch00_it08 --> ch01_it01
    ch01_it02["ch01.it02: TTFT, TPOT, and End-to-End Latency"]
    ch01_it01 --> ch01_it02
    ch01_it03["ch01.it03: Write a Trace Parser for Latency Metrics"]
    ch00_it09 --> ch01_it03
    ch01_it02 --> ch01_it03
    ch01_it04["ch01.it04: Latency Histograms: Seeing the Shape of Waiting"]
    ch01_it03 --> ch01_it04
    ch01_it05["ch01.it05: Percentiles by Sorting: p50, p95, p99"]
    ch01_it04 --> ch01_it05
    ch01_it06["ch01.it06: Why Average Tokens/sec Hides the User's Wait"]
    ch01_it02 --> ch01_it06
    ch01_it05 --> ch01_it06
    ch01_it07["ch01.it07: Server and GPU Metrics: Gauges, Counters, and Blind Spots"]
    ch00_it05 --> ch01_it07
    ch01_it03 --> ch01_it07
    ch01_it08["ch01.it08: SLOs: Turning User Expectations into Testable Targets"]
    ch01_it05 --> ch01_it08
    ch01_it06 --> ch01_it08
    ch01_it09["ch01.it09: Workload Profiles: Length Distributions, Spikes, and Concurrency"]
    ch00_it10 --> ch01_it09
    ch01_it05 --> ch01_it09
    ch02_it01["ch02.it01: One Forward Pass: Layers, Weights, and Work per Token"]
    ch00_it06 --> ch02_it01
    ch00_it07 --> ch02_it01
    ch02_it02["ch02.it02: Prefill: Processing the Whole Prompt at Once"]
    ch02_it01 --> ch02_it02
    ch02_it03["ch02.it03: Decode: Why One Token at a Time Is a Bandwidth Problem"]
    ch02_it02 --> ch02_it03
    ch02_it04["ch02.it04: Choosing Hardware by Bottleneck: More FLOPS or More Bandwidth?"]
    ch01_it09 --> ch02_it04
    ch02_it03 --> ch02_it04
    ch02_it05["ch02.it05: Batched Decode: Sharing One Weight Read Across Requests"]
    ch02_it03 --> ch02_it05
    ch02_it06["ch02.it06: Continuous Batching and Prefill–Decode Interference"]
    ch02_it05 --> ch02_it06
    ch02_it07["ch02.it07: Separating Queue, Prefill, and Decode in Telemetry"]
    ch01_it03 --> ch02_it07
    ch02_it06 --> ch02_it07
    ch02_it08["ch02.it08: Latency Budgets: Predicting a Request Before Serving It"]
    ch01_it08 --> ch02_it08
    ch02_it07 --> ch02_it08
    ch03_it01["ch03.it01: Attention's Look-Back: Why Each Token Reads the Past"]
    ch02_it01 --> ch03_it01
    ch03_it02["ch03.it02: The KV Cache: Trading Memory for Not Recomputing"]
    ch02_it03 --> ch03_it02
    ch03_it01 --> ch03_it02
    ch03_it03["ch03.it03: Reading a Real Model Config: Layers, Heads, and Grouped-Query Attention"]
    ch03_it02 --> ch03_it03
    ch03_it04["ch03.it04: Derive the Per-Token KV Footprint"]
    ch00_it02 --> ch03_it04
    ch03_it03 --> ch03_it04
    ch03_it05["ch03.it05: Per-Request and Per-Batch Cache: Write kv_bytes()"]
    ch00_it03 --> ch03_it05
    ch03_it04 --> ch03_it05
    ch03_it06["ch03.it06: The GPU Memory Budget: Weights, Cache, Overhead, Headroom"]
    ch00_it05 --> ch03_it06
    ch03_it05 --> ch03_it06
    ch03_it07["ch03.it07: Memory-Limited Concurrency Under Real Length Distributions"]
    ch01_it09 --> ch03_it07
    ch03_it06 --> ch03_it07
    ch04_it01["ch04.it01: Contiguous Reservation and Fragmentation"]
    ch03_it07 --> ch04_it01
    ch04_it02["ch04.it02: PagedAttention: Fixed Blocks and a Block Table"]
    ch00_it09 --> ch04_it02
    ch04_it01 --> ch04_it02
    ch04_it03["ch04.it03: Running Out of Blocks: Preemption and Admission Limits"]
    ch01_it07 --> ch04_it03
    ch04_it02 --> ch04_it03
    ch04_it04["ch04.it04: Quantization: Fewer Bytes per Weight"]
    ch00_it02 --> ch04_it04
    ch03_it06 --> ch04_it04
    ch04_it05["ch04.it05: What Quantization Speeds Up, and What It Doesn't"]
    ch02_it03 --> ch04_it05
    ch03_it04 --> ch04_it05
    ch04_it04 --> ch04_it05
    ch04_it06["ch04.it06: Quality Loss Is Task-Specific: Measure It per Task"]
    ch04_it04 --> ch04_it06
    ch04_it07["ch04.it07: Choosing a Precision: Memory, Speed, and Quality Together"]
    ch04_it05 --> ch04_it07
    ch04_it06 --> ch04_it07
    ch05_it01["ch05.it01: Shared Prefixes: The Same Prompt Work Done Again and Again"]
    ch02_it02 --> ch05_it01
    ch04_it02 --> ch05_it01
    ch05_it02["ch05.it02: Exact Token Matching and Block Boundaries"]
    ch00_it09 --> ch05_it02
    ch05_it01 --> ch05_it02
    ch05_it03["ch05.it03: Restructuring Prompts for Cache Hits"]
    ch05_it02 --> ch05_it03
    ch05_it04["ch05.it04: Hit Rate, TTFT, and the Arithmetic of Savings"]
    ch02_it08 --> ch05_it04
    ch05_it02 --> ch05_it04
    ch05_it05["ch05.it05: Cache Lifetime: Eviction, Expiry, and Memory Pressure"]
    ch04_it03 --> ch05_it05
    ch05_it02 --> ch05_it05
    ch05_it06["ch05.it06: Cache Affinity: Routing Requests to Where Their Prefix Lives"]
    ch00_it08 --> ch05_it06
    ch05_it04 --> ch05_it06
    ch05_it07["ch05.it07: Provider Prompt Caches, Pricing, and Tenant Isolation"]
    ch05_it05 --> ch05_it07
    ch06_it01["ch06.it01: The Gateway as the Control Point"]
    ch00_it08 --> ch06_it01
    ch01_it07 --> ch06_it01
    ch06_it02["ch06.it02: Rate Limits: Token Buckets for Requests and Model Tokens"]
    ch00_it09 --> ch06_it02
    ch06_it01 --> ch06_it02
    ch06_it03["ch06.it03: Timeouts That Match the Phases"]
    ch02_it08 --> ch06_it03
    ch06_it01 --> ch06_it03
    ch06_it04["ch06.it04: Retries Without Retry Storms"]
    ch06_it02 --> ch06_it04
    ch06_it03 --> ch06_it04
    ch06_it05["ch06.it05: Load Balancing by Outstanding Work"]
    ch02_it08 --> ch06_it05
    ch06_it01 --> ch06_it05
    ch06_it06["ch06.it06: Model Routing: Matching Requests to Model Tiers"]
    ch04_it06 --> ch06_it06
    ch05_it07 --> ch06_it06
    ch06_it01 --> ch06_it06
    ch06_it07["ch06.it07: Fallback Cascades and Graceful Degradation"]
    ch06_it04 --> ch06_it07
    ch06_it06 --> ch06_it07
    ch06_it08["ch06.it08: Circuit Breakers for Failing Backends"]
    ch06_it07 --> ch06_it08
    ch07_it01["ch07.it01: Why Queues Explode Near Capacity"]
    ch00_it09 --> ch07_it01
    ch00_it10 --> ch07_it01
    ch01_it05 --> ch07_it01
    ch07_it02["ch07.it02: A Replica's Safe Throughput from a Load Sweep"]
    ch01_it08 --> ch07_it02
    ch02_it06 --> ch07_it02
    ch07_it01 --> ch07_it02
    ch07_it03["ch07.it03: Sizing Replicas for a Concurrency Spike"]
    ch03_it07 --> ch07_it03
    ch07_it02 --> ch07_it03
    ch07_it04["ch07.it04: Spikes Faster Than Autoscaling: Cold Starts and Load Shedding"]
    ch06_it02 --> ch07_it04
    ch06_it07 --> ch07_it04
    ch07_it03 --> ch07_it04
    ch07_it05["ch07.it05: Slicing the Tail: Which Requests Are Slow?"]
    ch02_it07 --> ch07_it05
    ch06_it01 --> ch07_it05
    ch07_it06["ch07.it06: Signatures of the Usual Suspects"]
    ch04_it03 --> ch07_it06
    ch05_it05 --> ch07_it06
    ch07_it01 --> ch07_it06
    ch07_it05 --> ch07_it06
    ch07_it07["ch07.it07: Diagnosis Drill: Hypothesis, Evidence, Fix"]
    ch06_it04 --> ch07_it07
    ch07_it06 --> ch07_it07
    ch08_it01["ch08.it01: Cost per Token from GPU Price and Real Throughput"]
    ch07_it02 --> ch08_it01
    ch08_it02["ch08.it02: Input vs Output Tokens: Splitting GPU Cost by Phase"]
    ch02_it08 --> ch08_it02
    ch08_it01 --> ch08_it02
    ch08_it03["ch08.it03: Self-Host or API: The Break-Even Calculation"]
    ch05_it07 --> ch08_it03
    ch07_it03 --> ch08_it03
    ch08_it02 --> ch08_it03
    ch08_it04["ch08.it04: Per-Workflow Cost Attribution"]
    ch06_it06 --> ch08_it04
    ch06_it07 --> ch08_it04
    ch08_it01 --> ch08_it04
    ch08_it05["ch08.it05: Cost Circuit Breakers with Reserve-and-Settle Budgets"]
    ch06_it08 --> ch08_it05
    ch08_it04 --> ch08_it05
    ch08_it06["ch08.it06: Stopping Runaway Agent Workflows"]
    ch01_it08 --> ch08_it06
    ch08_it05 --> ch08_it06
    ch08_it07["ch08.it07: The Capacity Plan: From Workload to Fleet"]
    ch02_it08 --> ch08_it07
    ch04_it07 --> ch08_it07
    ch05_it06 --> ch08_it07
    ch07_it04 --> ch08_it07
    ch08_it08["ch08.it08: Capstone: Serving and FinOps Plan for an Unseen Workload"]
    ch06_it08 --> ch08_it08
    ch07_it07 --> ch08_it08
    ch08_it03 --> ch08_it08
    ch08_it06 --> ch08_it08
    ch08_it07 --> ch08_it08
```

## Chapter 0: Pre-Training: Bytes, Rates, Tokens, Queues, and First Code *(Pre-Training)*

Build the byte, rate, queue, and code fluency that every later memory, latency, and cost calculation reuses.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch00.it01` | Bytes per Number: FP32, FP16, BF16, INT8, INT4 | `factual` | Bits and bytes, Bytes per element by numeric format, Decimal GB vs binary GiB | Basic arithmetic and percentages | BF16 takes a different amount of memory than FP16; GB and GiB are interchangeable when checking whether something fits | - |
| `ch00.it02` | From Tensor Shapes to Model Footprints | `procedural` | Tensor shape and element count, Model weights as tensors, Footprint = element count × bytes per element | ch00.it01 | An 8B model needs 8 GB of memory | - |
| `ch00.it03` | Write Your First Sizing Function in Python | `procedural` | Variables and expressions, Functions with parameters and return values, Dictionaries as lookup tables | ch00.it02, Creating and saving a text file on a computer | Printing a value is the same as returning it; Code that runs without errors must be using the right units | - |
| `ch00.it04` | Matrix–Vector Products: What a Model Layer Computes | `mixed` | Vectors and matrices, Matrix–vector product as one model layer, Two FLOPs per weight | ch00.it02 | A layer reads only the weights relevant to the current input | - |
| `ch00.it05` | Speed Limits and Capacity: Compute, Bandwidth, and VRAM | `conceptual` | Time = amount ÷ rate, Compute throughput (FLOP/s), Memory bandwidth (bytes/s), VRAM capacity | ch00.it01, ch00.it04, Rearranging a single equation for one unknown | A GPU's speed is a single number; More VRAM means faster data movement | - |
| `ch00.it06` | Which Limit Binds? Compute-Bound vs Memory-Bound | `mixed` | Arithmetic intensity (FLOPs per byte moved), Machine balance (peak FLOP/s ÷ bandwidth), The slower limit sets the runtime | ch00.it05 | Raising FLOP/s speeds up every job; The job with more FLOPs always takes longer | - |
| `ch00.it07` | Tokens and the One-Token-at-a-Time Loop | `conceptual` | Tokens and tokenizers, Autoregressive generation loop, Prompt tokens vs output tokens | ch00.it04 | One token equals one word; The model writes the whole answer in one step | - |
| `ch00.it08` | Requests on the Wire: Status Codes, Timeouts, Streaming, and Replicas | `factual` | HTTP requests and status codes (200, 429, 503), Timeouts, Token streaming, Server replicas behind one address | ch00.it07 | A streamed reply arrives all at once when generation finishes; A client giving up always stops the server from generating | - |
| `ch00.it09` | Loops and Log Files: Reading JSON Lines | `procedural` | Loops over lists, Reading a file line by line, Parsing JSON records into dictionaries | ch00.it03 | Every line of a real log contains every field | - |
| `ch00.it10` | Little's Law by Hand: Arrival Rate, Latency, and Requests in Flight | `mixed` | Arrival rate, Time in system, Requests in flight (concurrency), Little's Law L = λ × W | ch00.it08, ch00.it09, Rearranging a single equation for one unknown | Requests per second and concurrent requests are the same number; Little's Law only holds for evenly spaced arrivals | - |

## Chapter 1: Reading the Serving Trace: Latency, Histograms, and SLOs

Start from raw gateway and server telemetry and learn which numbers describe what users actually feel.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch01.it01` | Anatomy of One Request: From Arrival to Last Token | `conceptual` | Request lifecycle timestamps, Queue wait, Prefill and decode as visible intervals | ch00.it07, ch00.it08 | The GPU starts on a request the instant it arrives; All latency is model computation | `metaphor_illustration`: A food counter: customers waiting in line (queue wait), the cook reading a whole order at once (prefill), then plates handed over one at a time (decode). |
| `ch01.it02` | TTFT, TPOT, and End-to-End Latency | `mixed` | Time to first token (TTFT), Time per output token (TPOT), E2E = TTFT + (output tokens − 1) × TPOT | ch01.it01, Rearranging a single equation for one unknown | TPOT includes the wait for the first token; Fast token generation means the user sees text quickly | - |
| `ch01.it03` | Write a Trace Parser for Latency Metrics | `procedural` | Per-request metric extraction, Incomplete and cancelled requests, Single-clock timestamp differences | ch00.it09, ch01.it02 | Dropping timed-out requests does not change the latency picture; Client and server timestamps can be subtracted directly | - |
| `ch01.it04` | Latency Histograms: Seeing the Shape of Waiting | `mixed` | Histogram buckets and counts, Long tail, Two humps as two hidden populations | ch01.it03 | Latencies spread evenly around the average | - |
| `ch01.it05` | Percentiles by Sorting: p50, p95, p99 | `procedural` | Nearest-rank percentile, Tail percentiles, Merging histogram buckets across replicas | ch01.it04 | p99 means 99% of the maximum latency; The fleet p99 is the average of the replicas' p99s | - |
| `ch01.it06` | Why Average Tokens/sec Hides the User's Wait | `conceptual` | Aggregate throughput (tokens/sec), System throughput vs per-request experience | ch01.it02, ch01.it05 | Average tokens/sec captures user-perceived TTFT | `comparison`: Two counters serving the same number of plates per hour: one gives every customer a first bite quickly, the other finishes one enormous order while a line waits. |
| `ch01.it07` | Server and GPU Metrics: Gauges, Counters, and Blind Spots | `factual` | Gauges vs counters, Running vs waiting requests, GPU utilization vs achieved work | ch00.it05, ch01.it03 | 100% GPU utilization means the GPU is saturated | - |
| `ch01.it08` | SLOs: Turning User Expectations into Testable Targets | `mixed` | SLO as percentile, threshold, and window, Attainment and goodput, Workflow classes (interactive, multi-step agent, batch) | ch01.it05, ch01.it06 | An average-latency target protects users; One latency SLO fits every workflow | - |
| `ch01.it09` | Workload Profiles: Length Distributions, Spikes, and Concurrency | `procedural` | Prompt and output length distributions, Arrival rate over time, Concurrency over time | ch00.it10, ch01.it05 | The daily average arrival rate is enough to size capacity; One typical length describes a workload | - |

## Chapter 2: Prefill vs Decode: Two Phases, Two Bottlenecks

Reading a prompt is mostly a compute problem, while writing one token at a time is mostly a memory-bandwidth problem.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch02.it01` | One Forward Pass: Layers, Weights, and Work per Token | `conceptual` | Transformer as a stack of layers, Forward pass, Weight bytes and FLOPs per token | ch00.it06, ch00.it07 | Each new token needs only a small part of the model | - |
| `ch02.it02` | Prefill: Processing the Whole Prompt at Once | `mixed` | Prefill phase, Prompt tokens processed in parallel, Compute-bound time estimate (FLOPs ÷ FLOP/s) | ch02.it01 | Prompt tokens are processed one at a time, like output tokens | - |
| `ch02.it03` | Decode: Why One Token at a Time Is a Bandwidth Problem | `conceptual` | Decode phase, Per-token floor = weight bytes ÷ bandwidth, Single-stream tokens/sec ceiling | ch02.it02 | GPU FLOPS govern single-stream decode latency | `metaphor_illustration`: A very fast worker idle at a bench while an entire library must be carried through one narrow doorway for every single word written: compute starves while weights stream from memory. |
| `ch02.it04` | Choosing Hardware by Bottleneck: More FLOPS or More Bandwidth? | `procedural` | Prefill-heavy vs decode-heavy workloads, Bottleneck-driven hardware comparison | ch01.it09, ch02.it03 | The GPU with more TFLOPS is faster for every LLM workload | - |
| `ch02.it05` | Batched Decode: Sharing One Weight Read Across Requests | `mixed` | Batched decode step, Amortized weight reads, Throughput vs TPOT trade-off | ch02.it03 | Batching makes each request finish faster; Throughput grows in proportion to batch size forever | - |
| `ch02.it06` | Continuous Batching and Prefill–Decode Interference | `conceptual` | Continuous (per-step) batching, Long prefills stalling decode, Chunked prefill as a setting | ch02.it05 | New requests always wait for the current batch to finish; A long prompt slows only the request that sent it | - |
| `ch02.it07` | Separating Queue, Prefill, and Decode in Telemetry | `procedural` | TTFT = queue wait + prefill + first token step, Effective prefill speed from traces, Phase-level attribution | ch01.it03, ch02.it06 | A high TTFT always means prefill is slow | - |
| `ch02.it08` | Latency Budgets: Predicting a Request Before Serving It | `procedural` | Latency budget equation, SLO-driven caps on prompt and output length (max_tokens) | ch01.it08, ch02.it07 | Output length is known before generation starts | - |

## Chapter 3: KV-Cache Arithmetic and the GPU Memory Budget

Derive byte by byte, on one real model config, what each request occupies and how many requests fit on a GPU.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch03.it01` | Attention's Look-Back: Why Each Token Reads the Past | `conceptual` | Attention over earlier tokens, Query, key, and value vectors | ch02.it01 | The model stores the conversation inside its weights | - |
| `ch03.it02` | The KV Cache: Trading Memory for Not Recomputing | `conceptual` | KV cache, Recompute vs reuse, Growth with every prompt and output token | ch02.it03, ch03.it01 | The KV cache stores answers to repeated questions; Only prompt tokens occupy cache, not generated ones | `annotated_object`: A per-request cabinet with one drawer per layer, each drawer receiving a new key card and value card for every prompt and generated token. |
| `ch03.it03` | Reading a Real Model Config: Layers, Heads, and Grouped-Query Attention | `factual` | Layer count and head dimension, Query heads vs key/value heads, Grouped-query attention | ch03.it02 | KV-cache size is computed from the number of attention (query) heads | - |
| `ch03.it04` | Derive the Per-Token KV Footprint | `procedural` | Key and value tensors per layer, Per-token bytes = 2 × layers × KV heads × head dim × bytes per element | ch00.it02, ch03.it03 | The KV cache is negligible next to the weights | - |
| `ch03.it05` | Per-Request and Per-Batch Cache: Write kv_bytes() | `procedural` | Tokens held per sequence (prompt + output), Concurrent sequences, Total KV footprint | ch00.it03, ch03.it04 | Every concurrent request can use the model's full context length for free | - |
| `ch03.it06` | The GPU Memory Budget: Weights, Cache, Overhead, Headroom | `procedural` | VRAM budget equation, Runtime and activation overhead, Cache capacity in tokens | ch00.it05, ch03.it05 | All memory left after loading weights is usable as KV cache; A model that loads can serve its full context length | `annotated_object`: GPU memory as a fixed container divided into a large weights slab, per-request cache slices, runtime overhead, and headroom. |
| `ch03.it07` | Memory-Limited Concurrency Under Real Length Distributions | `procedural` | Memory-limited concurrency, Planning-length percentile, Worst-case vs typical reservation | ch01.it09, ch03.it06 | Sizing for the average length is safe; Maximum concurrency depends only on the model | - |

## Chapter 4: Fitting More per GPU: Paged KV Memory and Quantization

Generalize from byte arithmetic to two levers: waste less cache memory, and spend fewer bytes per number only where the task tolerates it.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch04.it01` | Contiguous Reservation and Fragmentation | `conceptual` | Maximum-length contiguous reservation, Internal fragmentation, External fragmentation | ch03.it07 | Free memory is always usable memory | - |
| `ch04.it02` | PagedAttention: Fixed Blocks and a Block Table | `mixed` | Fixed-size KV blocks, Block table (logical to physical), On-demand allocation | ch00.it09, ch04.it01 | PagedAttention compresses the cache so each token takes fewer bytes | `comparison`: The same three requests stored as contiguous maximum-length reservations with large empty gaps, versus scattered fixed-size blocks tracked by a block table. |
| `ch04.it03` | Running Out of Blocks: Preemption and Admission Limits | `mixed` | Preemption by swapping or recomputing, Limit on running sequences, Preemption count as a tail-latency signal | ch01.it07, ch04.it02 | Running out of KV blocks always crashes the server with out-of-memory | - |
| `ch04.it04` | Quantization: Fewer Bytes per Weight | `mixed` | Scale-and-round quantization, Weight-only vs weight-and-activation quantization, Overhead beyond nominal bits | ch00.it02, ch03.it06 | A 4-bit model takes exactly one quarter of the BF16 memory | - |
| `ch04.it05` | What Quantization Speeds Up, and What It Doesn't | `conceptual` | Faster decode from fewer weight bytes, KV-cache precision as a separate setting, Smaller gains in compute-bound phases | ch02.it03, ch03.it04, ch04.it04 | Quantizing the weights also shrinks the KV cache; INT4 makes every phase four times faster | - |
| `ch04.it06` | Quality Loss Is Task-Specific: Measure It per Task | `mixed` | Per-task evaluation slices, Paired comparison on identical inputs, Inspecting answers that flip | ch04.it04 | 4-bit quantization degrades all tasks uniformly; One benchmark average shows whether quantization is safe | `metaphor_illustration`: One picture compressed uniformly: the broad sky looks unchanged while the small lettering in the same image becomes unreadable. |
| `ch04.it07` | Choosing a Precision: Memory, Speed, and Quality Together | `procedural` | Precision decision record, Quality gate and rollback condition | ch04.it05, ch04.it06 | The smallest format that fits is the right choice | - |

## Chapter 5: Prefix Caching: Reusing Prompt Work Across Requests

Requests that begin with identical tokens can share prompt work, if prompts, routing, and isolation are designed for it.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch05.it01` | Shared Prefixes: The Same Prompt Work Done Again and Again | `conceptual` | Shared prompt prefix (e.g. a system prompt), Reuse of cached KV blocks, Prefill skipped for cached tokens | ch02.it02, ch04.it02 | Prefix caching returns a saved answer to a similar question | `annotated_object`: Several request ledgers that physically share one stack of opening pages, each continuing with its own distinct pages. |
| `ch05.it02` | Exact Token Matching and Block Boundaries | `procedural` | Exact token-sequence match, Chained block hashes, Only full blocks are reusable | ch00.it09, ch05.it01 | Prompts with the same meaning share cache entries; Any change anywhere in a prompt discards the whole cached prefix | - |
| `ch05.it03` | Restructuring Prompts for Cache Hits | `procedural` | Stable-first, variable-last ordering, Cache-busting content (timestamps, IDs, unstable ordering) | ch05.it02 | Where a timestamp sits in the prompt does not matter | - |
| `ch05.it04` | Hit Rate, TTFT, and the Arithmetic of Savings | `procedural` | Token-weighted hit rate, TTFT saved by cached tokens, Freed prefill capacity | ch02.it08, ch05.it02 | Prefix caching speeds up token generation; A 90% request hit rate saves 90% of prompt work | - |
| `ch05.it05` | Cache Lifetime: Eviction, Expiry, and Memory Pressure | `conceptual` | Least-recently-used eviction, Time-to-live, Hit-rate collapse under memory pressure | ch04.it03, ch05.it02 | Once cached, a system prompt stays cached | - |
| `ch05.it06` | Cache Affinity: Routing Requests to Where Their Prefix Lives | `mixed` | Separate cache per replica, Prefix-hash affinity routing, Affinity vs load balance | ch00.it08, ch05.it04 | Round-robin routing keeps cache hits high across replicas; Always routing to the cached replica is optimal | - |
| `ch05.it07` | Provider Prompt Caches, Pricing, and Tenant Isolation | `mixed` | Per-million-token pricing, Cache write premium and read discount, Tenant isolation with cache salts | ch05.it05 | Provider prompt caching always lowers the bill; A shared prefix cache cannot reveal anything across tenants | - |

## Chapter 6: The LLM Gateway: Routing, Limits, and Fallback Cascades

Put one controlled front door before every model so requests are routed, limited, retried, and degraded on purpose.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch06.it01` | The Gateway as the Control Point | `conceptual` | LLM gateway, Routing table of models and backends, Unified usage log | ch00.it08, ch01.it07 | A gateway is just a pass-through proxy | - |
| `ch06.it02` | Rate Limits: Token Buckets for Requests and Model Tokens | `procedural` | Requests-per-minute and tokens-per-minute limits, Token bucket refill, 429 with retry-after | ch00.it09, ch06.it01 | Limiting request count controls load regardless of request size; The tokens in a token bucket are always language-model tokens | - |
| `ch06.it03` | Timeouts That Match the Phases | `mixed` | First-token timeout, Inter-token idle timeout, Overall deadline, Cancellation propagation | ch02.it08, ch06.it01 | One total timeout is enough for streaming requests | - |
| `ch06.it04` | Retries Without Retry Storms | `procedural` | Retryable vs non-retryable errors, Exponential backoff with jitter, Retry budget | ch06.it02, ch06.it03 | Retrying immediately recovers fastest; Retries at every layer are harmless | `comparison`: A shop door after a brief closure: everyone turned away returns at the same instant and jams it, versus returning at staggered times. |
| `ch06.it05` | Load Balancing by Outstanding Work | `procedural` | Round-robin vs least-outstanding-requests, Token-weighted outstanding work | ch02.it08, ch06.it01 | Equal request counts mean equal load | - |
| `ch06.it06` | Model Routing: Matching Requests to Model Tiers | `mixed` | Model tiers by capability and price, Task-based routing rules, Escalation when a check fails | ch04.it06, ch05.it07, ch06.it01 | The largest model is the safe default for every request; A small-model-first cascade always saves money | - |
| `ch06.it07` | Fallback Cascades and Graceful Degradation | `procedural` | Ordered fallback chain, Degraded-mode response, Failure after streaming has started | ch06.it04, ch06.it06 | Any model can silently stand in as a fallback; A half-streamed answer can be swapped to a backup invisibly | - |
| `ch06.it08` | Circuit Breakers for Failing Backends | `procedural` | Closed, open, and half-open states, Failure-rate trip threshold, Probe requests | ch06.it07 | Retries alone protect users from a broken backend | - |

## Chapter 7: Queues, Spikes, and Tail-Latency Diagnosis

Waiting explodes near capacity, so size for spikes and work backwards from a bad p99 to its cause.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch07.it01` | Why Queues Explode Near Capacity | `conceptual` | Utilization (arrival rate ÷ service rate), Queues from uneven arrivals, Tail wait near saturation | ch00.it09, ch00.it10, ch01.it05 | An average load below capacity means no queue; A server at 90% utilization has a comfortable 10% margin | `metaphor_illustration`: A highway that flows freely at moderate traffic and locks into a jam when only a few more cars arrive near capacity. |
| `ch07.it02` | A Replica's Safe Throughput from a Load Sweep | `procedural` | Load sweep, Throughput–latency knee, Maximum SLO-compliant rate per replica | ch01.it08, ch02.it06, ch07.it01 | Peak throughput is the capacity to plan around | - |
| `ch07.it03` | Sizing Replicas for a Concurrency Spike | `procedural` | Binding constraint (memory vs throughput), Replica count at peak, Headroom for a lost replica | ch03.it07, ch07.it02 | Replicas can be sized from average load; If the KV cache fits the concurrency, latency SLOs will be met | - |
| `ch07.it04` | Spikes Faster Than Autoscaling: Cold Starts and Load Shedding | `mixed` | Autoscaling and cold-start delay, Admission control and load shedding, Priority classes | ch06.it02, ch06.it07, ch07.it03 | Autoscaling absorbs sudden spikes; Queueing every request is kinder than rejecting some | - |
| `ch07.it05` | Slicing the Tail: Which Requests Are Slow? | `procedural` | Percentiles segmented by dimension, Tail attribution by phase | ch02.it07, ch06.it01 | The global p99 shows where the problem is | - |
| `ch07.it06` | Signatures of the Usual Suspects | `conceptual` | Queueing signature, Prefill-interference signature, Preemption signature, Cache-miss signature | ch04.it03, ch05.it05, ch07.it01, ch07.it05 | Every latency spike means more GPUs are needed | `comparison`: The same food counter in four failure states: a line out the door (queueing), one giant order blocking the pass (prefill interference), a half-made dish shoved aside to be restarted (preemption), and prepared ingredients thrown out and chopped again (cache miss). |
| `ch07.it07` | Diagnosis Drill: Hypothesis, Evidence, Fix | `procedural` | Competing hypotheses, Discriminating evidence, Verification after the change | ch06.it04, ch07.it06 | The first metric that moves with latency is the cause; A retry surge is only ever a symptom | - |

## Chapter 8: Token Economics, Cost Circuit Breakers, and the Serving Plan

Convert capacity into money, attribute spend per workflow, stop runaway cost automatically, and assemble the whole plan unaided.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch08.it01` | Cost per Token from GPU Price and Real Throughput | `procedural` | GPU hourly price, Tokens per hour at SLO-compliant load, Cost per million tokens | ch07.it02 | Peak benchmark throughput sets your cost per token; Idle capacity is free | - |
| `ch08.it02` | Input vs Output Tokens: Splitting GPU Cost by Phase | `mixed` | GPU-seconds per input and per output token, Phase-based cost attribution | ch02.it08, ch08.it01 | Input and output tokens cost the same to produce | - |
| `ch08.it03` | Self-Host or API: The Break-Even Calculation | `procedural` | Fixed monthly fleet cost, Variable per-token API cost, Break-even token volume | ch05.it07, ch07.it03, ch08.it02 | Self-hosting is always cheaper at scale | - |
| `ch08.it04` | Per-Workflow Cost Attribution | `procedural` | Workflow and tenant tags, Usage-based cost per call, Cost per successful task | ch06.it06, ch06.it07, ch08.it01 | Only successful first attempts cost money | - |
| `ch08.it05` | Cost Circuit Breakers with Reserve-and-Settle Budgets | `procedural` | Per-run and per-window budgets, Reserve, then settle, Concurrent overspend race | ch06.it08, ch08.it04 | Checking the remaining budget before each call is enough | - |
| `ch08.it06` | Stopping Runaway Agent Workflows | `mixed` | Context growth across agent steps, Step and spend caps, Repeated-call loop detection, Trip actions (block, degrade, ask a human) | ch01.it08, ch08.it05 | A per-call max_tokens limit bounds the cost of an agent run; A monthly bill alert prevents overspend | `metaphor_illustration`: An agent walking a loop, its backpack of history heavier on every lap and the meter beside the path climbing faster each time. |
| `ch08.it07` | The Capacity Plan: From Workload to Fleet | `procedural` | Assumption log, Sensitivity check (what breaks the plan) | ch02.it08, ch04.it07, ch05.it06, ch07.it04 | Precise-looking numbers need no stated assumptions | - |
| `ch08.it08` | Capstone: Serving and FinOps Plan for an Unseen Workload | `mixed` | Integrated serving and cost plan, Failure-scenario walkthrough | ch06.it08, ch07.it07, ch08.it03, ch08.it06, ch08.it07 | Latency plans and cost plans can be designed independently | - |
