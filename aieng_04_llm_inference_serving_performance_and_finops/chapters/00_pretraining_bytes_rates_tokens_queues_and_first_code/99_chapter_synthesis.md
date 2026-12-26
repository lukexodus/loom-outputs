## Chapter 0 Synthesis: Pre-Training: Bytes, Rates, Tokens, Queues, and First Code

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    FMT["Number format: bytes per element"]
    SHAPE["Tensor shapes"]
    COUNT["Element count: multiply sizes, then add tensors"]
    CODE["Python: dictionary and function"]
    FOOT["Weight footprint in bytes"]
    FIT["VRAM fit check"]
    FLOPS["Matrix-vector work: 2 x weights per vector per pass"]
    MEMT["Memory time: bytes moved / bandwidth"]
    COMPT["Compute time: FLOPs / peak FLOP per second"]
    BIND["Pass time floor: the larger of the two"]
    TEXT["Text"]
    TOK["Tokenizer: token IDs"]
    LOOP["Loop: one pass per output token"]
    W["Time in system W"]
    ARR["Arrival rate lambda"]
    L["Requests in flight: L = lambda x W"]
    REP["Replicas: more capacity, more memory"]
    WIRE["Status codes, timeouts, streaming"]
    LOG["JSON Lines logs"]

    SHAPE --> COUNT
    COUNT --> FOOT
    FMT --> FOOT
    CODE -->|automates| FOOT
    FOOT --> FIT
    COUNT --> FLOPS
    FOOT --> MEMT
    FLOPS --> COMPT
    MEMT --> BIND
    COMPT --> BIND
    TEXT --> TOK
    TOK -->|prompt tokens| LOOP
    BIND -->|cost of each pass| LOOP
    LOOP -->|generation time, part of| W
    ARR --> L
    W --> L
    L -->|guides how many| REP
    REP -->|each holds a copy of| FOOT
    WIRE -->|outcomes recorded in| LOG
    LOG -->|measure| ARR
    LOG -->|measure| W
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure if swapped |
| --- | --- | --- | --- |
| **GB** vs **GiB** | Counting in $10^9$ bytes | Counting in $2^{30}$ bytes | A fit check near the limit gives the wrong verdict |
| **FP16** vs **BF16** | You need finer steps between values | You need a wider range of values | Precision is lost, or values overflow. Footprint is the same |
| **VRAM capacity** vs **bandwidth** | Asking "does it fit?" | Asking "how long to move it?" | Buying more VRAM and expecting faster passes |
| **Element count** vs **FLOPs** | Sizing storage (× bytes per element) | Sizing dense matrix–vector work (× 2) | A footprint off by a factor, or bytes treated as arithmetic |
| **Arithmetic intensity** vs **machine balance** | Describing the job (FLOPs ÷ bytes) | Describing the chip (FLOP/s ÷ bytes/s) | You cannot tell which limit binds |
| **Memory-bound** vs **compute-bound** | Intensity is below balance | Intensity is above balance | Upgrading the side that is already waiting |
| **Prompt tokens** vs **output tokens** | Counting what was supplied | Counting what was generated (one pass each) | Wrong work estimate |
| **429** vs **503** | The caller is over a limit | The service cannot take the request | Fixing the wrong side |
| **Total time limit** vs **silence limit** | Capping the whole wait | Detecting a stream that stopped sending | Healthy long answers get cut off, or slow ones run without a cap |
| **Streaming** vs **faster generation** | You want earlier first text | You want an earlier finish | Expecting streaming to shorten total time |
| **Replicas** vs **a faster GPU** | You need more requests served | You need one answer sooner | More memory spent with no gain in single-request speed |
| `.get("x", 0)` vs `.get("x") or 0` | The field may only be absent | The field may be absent or `null` | `None` reaches your addition and raises an error |
| **`return`** vs **`print`** | Code needs to reuse the value | A person needs to see it | The caller receives `None` |

### Interleaved Practice Set

> [!question] Problem 1: The upgrade request  
> A model has 6 billion parameters stored in BF16. The GPU has 16 GiB of VRAM, 400 GB/s of bandwidth, and 100 TFLOP/s of peak BF16 compute.
>
> Treat each pass as one matrix–vector product over all the weights, for one request. Ignore prompt processing.
>
> 1. Do the weights fit?
> 2. What is the time floor for 200 output tokens?
> 3. Which helps more: doubling peak FLOP/s, or storing the weights in INT8?

> [!check]- Answer & Why  
> **1. Fit:** $6 \times 10^9 \times 2 = 12$ GB $\approx 11.18$ GiB. The weights fit in 16 GiB. This does not show that everything needed at run time fits.
>
> **2. Time floor per pass:**
>
> - Memory: $12 \text{ GB} \div 400 \text{ GB/s} = 30$ ms
> - Compute: $12 \times 10^9 \text{ FLOP} \div 10^{14} \text{ FLOP/s} = 0.12$ ms
>
> The pass is memory-bound, so 200 tokens take at least $200 \times 30 \text{ ms} = 6$ s.
>
> **3. INT8.** It halves the bytes to 6 GB, so the floor falls to 15 ms per pass and 3 s in total. This assumes the chip can use INT8 weights this way. Answer quality must be checked separately.
>
> Doubling FLOP/s changes only the 0.12 ms side, so the floor stays at 6 s.
>
> **Why:** intensity is 1 FLOP/byte, while the chip's balance is 250 FLOP/byte.

> [!question] Problem 2: Write it unaided  
> These five requests arrived over 10 seconds. Assume the system is stable at this rate.
>
> 
>
```json
{"id":"a","status":200,"duration_s":6.0,"output_tokens":200}
{"id":"b","status":429,"duration_s":0.1,"output_tokens":null}
{"id":"c","status":200,"duration_s":4.0,"output_tokens":120}
{"id":"d","status":503,"duration_s":0.1}
{"id":"e","status":200,"duration_s":9.8,"output_tokens":300}
```
>
> First predict by hand: the average number of requests in flight, the total output tokens, and the number of records with no token count.
>
> Then write `summarize(path, window_s)` from a blank file. It must return those values and the count for each status.

> [!check]- Answer & Why  
> **By hand:**
>
> - $\lambda = 5 \div 10 = 0.5$ requests/s
> - $W = 20.0 \div 5 = 4.0$ s
> - $L = 0.5 \times 4.0 = 2.0$ requests
> - Output tokens: 620, with 2 records missing a count
>
> 
>
```python
import json

def summarize(path, window_s):
    count = 0
    total_duration_s = 0
    total_output_tokens = 0
    missing_tokens = 0
    by_status = {}

    with open(path) as file:
        for line in file:
            record = json.loads(line)
            count += 1
            total_duration_s += record["duration_s"]

            if record.get("output_tokens") is None:
                missing_tokens += 1
            total_output_tokens += record.get("output_tokens") or 0

            status = record["status"]
            by_status[status] = by_status.get(status, 0) + 1

    if count == 0:
        raise ValueError("no records in log")

    arrival_rate = count / window_s
    mean_duration_s = total_duration_s / count

    return {
        "in_flight": arrival_rate * mean_duration_s,
        "output_tokens": total_output_tokens,
        "missing_tokens": missing_tokens,
        "by_status": by_status,
    }
```
>
> **Why:** $\lambda$ and $W$ must describe the same set of requests. Using all arrivals (0.5/s) with only the successful durations (6.6 s) gives 3.3, which describes no real group. Successful requests alone give $0.3 \times 6.6 = 1.98$.

> [!question] Problem 3: The answer that vanished  
> A streaming request returns status 200. The first token arrives at 0.5 s, then one more arrives every 20 ms. The full answer is 300 tokens. The client has a **total** time limit of 5 s.
>
> 1. What does the user receive?
> 2. Would a 2 s **silence** limit, used instead, behave differently?
> 3. Would adding a replica fix the problem?

> [!check]- Answer & Why  
> **1.** The full answer needs $0.5 + 299 \times 0.02 = 6.48$ s. The client stops waiting at 5 s with about 225 tokens, despite the 200. The timeout does not show whether the server stopped generating.
>
> **2.** Yes. Gaps of 20 ms never reach 2 s, so the stream completes.
>
> **3.** No, if this request already runs without waiting. A replica adds capacity but does not shorten the gap between its tokens.
>
> **Why:** a 200 on a stream means it started. Output length and time per pass decide when it finishes.

> [!question] Problem 4: Size a repeated block  
> A block has two dense layers. Their weights have shape `(4096, 1024)` in BF16 and `(1024, 4096)` in INT8. The model repeats this block 24 times, with separate weights in each copy.
>
> Write a function that takes the layer list and repeat count, then returns weight bytes and FLOPs per input vector. Predict both results before running it. Then give the FLOPs for 100 passes with one vector each.

> [!check]- Answer & Why
>
> 
>
```python
import math

BYTES_PER_ELEMENT = {"fp32": 4, "fp16": 2, "bf16": 2, "int8": 1, "int4": 0.5}

def stack_report(layers, repeats):
    block_elements = 0
    block_bytes = 0
    for shape, format_name in layers:
        elements = math.prod(shape)
        block_elements += elements
        block_bytes += elements * BYTES_PER_ELEMENT[format_name]

    return {
        "bytes": block_bytes * repeats,
        "flops_per_vector": 2 * block_elements * repeats,
    }

layers = [((4096, 1024), "bf16"), ((1024, 4096), "int8")]
print(stack_report(layers, 24))
```
>
> - **Bytes:** 301,989,888 (about 0.302 GB, or 0.281 GiB)
> - **FLOPs per vector:** 402,653,184
> - **FLOPs for 100 passes:** 40,265,318,400 (about 40.3 GFLOP)
>
> **Why:** the format changes each layer's bytes but not its FLOP count. Repeats multiply both.

### Novel Transfer Challenge

> [!question] The ferry terminal help desk  
> A ferry operator runs a text assistant for delayed passengers.
>
> - Model: 2 billion parameters in BF16
> - Each GPU: 8 GiB VRAM, 200 GB/s bandwidth, 20 TFLOP/s peak
> - Demand during a storm: 3 requests per second
> - Average reply: 150 output tokens
>
> Treat each pass as one matrix–vector product per request. Ignore prompt processing, network delay, and memory other than weights.
>
> 1. If each GPU serves one request at a time, what is the minimum number of replicas?
> 2. What happens with only one such replica?
> 3. A colleague suggests a GPU with twice the FLOP/s. Does it help?
> 4. Another suggests software that fetches each weight once per pass and shares it across 10 requests. What changes on paper?

> [!check]- Answer & Why  
> **1. Nine replicas.**
>
> - Weights: 4 GB $\approx 3.73$ GiB, so they fit
> - Memory time: $4 \div 200 = 20$ ms per pass
> - Compute time: $4 \times 10^9 \div 2 \times 10^{13} = 0.2$ ms per pass
> - Reply floor: $150 \times 20$ ms $= 3$ s
> - In flight: $L = 3 \times 3 = 9$
>
> Nine is a theoretical minimum with no spare room. Real runs are slower and arrivals bunch, so plan for more.
>
> **2.** One replica finishes at most $1 \div 3 \approx 0.33$ requests/s while 3 arrive each second. The backlog grows by about 2.7 requests every second. The system is not stable, so a steady value of $L$ does not exist. Callers may time out, or receive 503 if the service rejects work.
>
> **3.** No. Each pass is memory-bound: intensity is 1 FLOP/byte and balance is 100 FLOP/byte.
>
> **4.** Ten vectors need 2 ms of compute and still 20 ms of weight fetching. Each reply's floor stays at 3 s, but the GPU can finish $10 \div 3 \approx 3.33$ replies/s. On paper, one GPU covers 3 requests/s.
>
> This depends on the software and chip achieving that reuse. It leaves little spare room and ignores the other memory each request needs.
>
> **Why:** replicas add copies of the weights and their bandwidth. Weight sharing gets more arithmetic from each byte moved.
