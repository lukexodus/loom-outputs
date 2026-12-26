## Chapter 8 Synthesis: Token Economics, Cost Circuit Breakers, and the Serving Plan

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    W["Workload: mix, peak rate, cache hit rate, SLO"] --> S["Load sweep: compliant rate per replica"]
    W --> M["Memory: KV bytes and requests in flight"]
    S --> R["Replicas: max of rate need and memory need, plus spare"]
    M --> R
    R --> B["Fleet bill: paid GPU-hours"]
    B --> C["Realized cost per token"]
    V["Tokens actually served"] --> C
    B --> P["Prefill and decode split: input and output cost"]
    B --> E["Self-host or API break-even"]
    P --> A["Cost per call, by call_id"]
    A --> T["Cost per successful task, by task_id"]
    A --> G["Budgets: reserve, call, settle"]
    L["Agent loop: retries and growing history"] --> G
    G -->|"within limit"| OK["Send the call"]
    G -->|"over limit"| X["Block, degrade or ask a human"]
    L --> K["Step cap and loop detection"]
    K --> X
    T --> Q["Serving plan: assumptions, failure rehearsals, breaking points"]
    E --> Q
    R --> Q
    X --> Q
    Q -->|"an input changes"| W
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | Failure if confused |
| --- | --- | --- | --- |
| **A:** floor cost per token **B:** realized cost per token | Asking how cheap the GPUs could be at full SLO-compliant load | Asking what each served token actually cost | A budget that ignores idle GPU-hours |
| **A:** peak tokens/s **B:** SLO-compliant rate | Describing raw hardware throughput | Sizing replicas and pricing usable capacity | Latency breaks at the "planned" load |
| **A:** average rate **B:** peak rate | Estimating monthly token volume | Sizing the fleet | Too few replicas at the busy hour |
| **A:** GPU phase cost ratio **B:** API input/output price ratio | Attributing your own GPU bill | Estimating an API invoice | The wrong feature looks expensive |
| **A:** cost per call **B:** cost per successful task | Debugging one model or one step | Judging what a useful result costs | Retries and failures disappear |
| **A:** `call_id` **B:** `task_id` | Removing duplicate log rows | Grouping retries, fallbacks and escalations | De-duplication deletes real attempts |
| **A:** attributed cost **B:** GPU bill | Comparing workflows | Reconciling money actually paid | Expecting totals to match when idle time is not allocated |
| **A:** tokens-per-minute limit **B:** spend budget | Protecting capacity from bursts | Capping total money | A slow loop spends forever under the speed limit |
| **A:** balance check **B:** reservation | Displaying the remaining budget | Admitting overlapping calls | Several callers spend the same remaining money |
| **A:** per-run budget **B:** per-window budget | One task may become expensive | Many ordinary tasks may add up | One runaway task, or an unbounded daily total |
| **A:** step or spend cap **B:** loop detection | You need a hard bound | You want to stop exact repetition early | Reworded loops slip past detection |
| **A:** rate need **B:** memory need | Requests arrive faster than replicas can finish them within the SLO | Too many sequences are in flight for the KV cache | Preemption despite enough compute, or the reverse |

### Interleaved Practice Set

> [!question] Problem 1: The vendor comparison  
> A chat service averages 2,000 input and 500 output tokens per request.
>
> - Each replica costs $5 per hour and handles 4 requests/s within the SLO.
> - Today's peak is 10 requests/s. Peak traffic is 7.5 times the average, and this ratio stays fixed as traffic grows.
> - The fleet keeps one spare replica and runs 730 hours per month.
> - Operating effort costs $3,400 per month.
> - The API charges $1 per million input tokens and $4 per million output tokens, with no caching.
>
> 1. What does self-hosting cost per month today?
> 2. Which option is cheaper today?
> 3. At what monthly token volume does self-hosting break even?

> [!check]- Answer & Why  
> **1. Today's fleet**
>
> - Replicas: $\lceil 10/4 \rceil + 1 = 4$
> - Fixed cost: $4 \times 5 \times 730 + 3400 = \$18{,}000$ per month
>
> **2. Today's volume**
>
> - Average rate: $10/7.5 = 1.333$ requests/s
> - Seconds per month: $730 \times 3600 = 2{,}628{,}000$
> - Tokens: $1.333 \times 2{,}628{,}000 \times 2500 = 8{,}760$ million
> - API price per request: $(2000 \times 1 + 500 \times 4)/10^6 = \$0.004$
> - Blended API price: $\$1.60$ per million total tokens
> - API bill: $8760 \times 1.60 = \$14{,}016$
>
> The **API is cheaper today**. Self-hosting's realized cost is $18000/8760 \approx \$2.05$ per million tokens.
>
> **3. Break-even**
>
> - First estimate: $18000/1.60 = 11{,}250$ million tokens
> - Check the fleet at that volume: the peak is about 12.8 requests/s, but three serving replicas handle only 12.
> - Resize to 4 serving + 1 spare: $F = 5 \times 5 \times 730 + 3400 = \$21{,}650$
> - New estimate: $21650/1.60 \approx 13{,}531$ million tokens
> - Check again: the peak is about 15.5 requests/s, within the 16 that four replicas handle.
>
> **Break-even is about 13.5 billion tokens per month.** The first crossing was false because the fleet grows in steps.

> [!question] Problem 2: Which feature costs more?  
> A replica costs $5 for one hour. In that hour it spends 600 s on prefill, 1,800 s on decode and 1,200 s idle. It handles 18 million input tokens and 3 million output tokens. Idle time is spread in proportion to busy time.
>
| Feature | Input tokens per request | Output tokens per request |
| --- | --- | --- |
| A: document lookup | 20,000 | 200 |
| B: report drafting | 1,000 | 2,000 |
>
> An API charges $1 per million input tokens and $4 per million output tokens. Which feature costs more per request on the API, and which on your GPUs? Assume your measured per-token costs apply to both features.

> [!check]- Answer & Why  
> **GPU phase costs**
>
> - Prefill share of busy time: $600/2400 = 1/4$, so prefill is charged $1.25.
> - Decode is charged $3.75.
> - Input: $1.25/18 \approx \$0.069$ per million tokens
> - Output: $3.75/3 = \$1.25$ per million tokens, **18 times** the input cost
>
| Feature | API cost per request | GPU cost per request |
| --- | --- | --- |
| A | $0.0208 | about $0.00164 |
| B | $0.0090 | about $0.00257 |
>
> **A is dearer on the API, while B is dearer on your GPUs.** The API ratio is 4, but your measured cost ratio is 18, so the ranking flips.
>
> The assumption matters. A different request mix changes the operating point, so measure again before relying on these prices. The per-request GPU gap between self-hosted and API figures also does not prove self-hosting is cheaper: fleet steps, spares and operating effort decide that.

> [!question] Problem 3: The log and the budget  
> Part A uses this log. Task `t1` and task `t2` succeeded. Task `t3` failed.
>
| `call_id` | `task_id` | Status | Cost |
| --- | --- | --- | --- |
| c1 | t1 | 200 | $0.02 |
| c2 | t2 | 500 | $0.01 |
| c3 | t2 | 200 | $0.06 |
| c3 | t2 | 200 | $0.06 |
| c4 | t3 | 200 | $0.03 |
| c5 | t3 | 200 | $0.05 |
>
> 1. What is the cost per successful task?
>
> Part B is task `t4`. It has a $0.20 per-run budget and has spent $0.12. Each new call needs a $0.05 worst-case hold. Two workers try to reserve at the same time.
>
> 2. What happens to each worker?
> 3. The admitted call times out and returns no usage. Can the other worker now proceed?

> [!check]- Answer & Why  
> **1. Cost per success**
>
> - Remove the duplicate `c3` by `call_id`.
> - Total cost: $0.02 + 0.01 + 0.06 + 0.03 + 0.05 = \$0.17$
> - Successful tasks: 2
> - Cost per successful task: $\$0.085$
>
> The failed call `c2` and the failed task `t3` stay in the numerator. A `200` status on `t3` did not make the task succeed.
>
> **2. Admission**
>
> - First worker: $0.12 + 0.05 = 0.17 \le 0.20$, so it is admitted.
> - Second worker: $0.17 + 0.05 = 0.22 > 0.20$, so it is rejected.
>
> This works only if check and hold happen as **one atomic operation** in storage that both workers share.
>
> **3. Timeout**  
> No. Unknown usage is not zero. Keep the $0.05 hold, or settle at that amount, until real usage is known. The second worker still does not fit. A retry also inherits the spending of `t4`.

> [!question] Problem 4: Longer answers  
> A replica has 48 GiB of VRAM, with 16 GiB for weights and 8 GiB of overhead. The model has 32 layers, 8 KV heads, head dimension 128 and 2 bytes per value.
>
> - Peak arrival rate: 10 requests/s
> - Mean time in the system: 8 s
> - Plan each sequence at 4,096 tokens
> - Compliant rate: 6 requests/s per replica
> - Spare: 1 replica
> - Price: $4 per replica-hour
>
> A new feature lengthens answers. Mean time becomes 12 s and each sequence must be planned at 6,144 tokens. How do the fleet and hourly cost change?

> [!check]- Answer & Why  
> **KV memory**
>
> - Bytes per token: $2 \times 32 \times 8 \times 128 \times 2 = 131{,}072$ (128 KiB)
> - KV budget: $48 - 16 - 8 = 24$ GiB
> - Cache capacity: 196,608 tokens per replica
>
| Quantity | Before | After |
| --- | --- | --- |
| Sequences per replica | 48 | 32 |
| Requests in flight, $L = \lambda W$ | 80 | 120 |
| Memory need | 2 | 4 |
| Rate need | 2 | re-measure |
| Replicas with spare | 3 | at least 5 |
| Hourly cost | $12 | at least $20 |
>
> Longer answers hurt twice: each sequence holds more cache, and more sequences are present at once.
>
> "At least" matters. The 6 requests/s result was measured with shorter outputs, so run the load sweep again. Little's Law also gives a mean concurrency, so it does not show that the latency percentile is met.

### Novel Transfer Challenge

> [!question] The museum's monthly catalogue run  
> A museum describes 60,000 scanned catalogue records **once a month**. The job must finish within an 8-hour window, and nobody waits on any single response.
>
> An agent drafts each description, then a validator accepts or rejects it. Rejections are retried.
>
> - A healthy run averages 2.5 calls per record.
> - Each healthy call averages 3,000 input and 500 output tokens.
> - 90% of records end successfully.
> - One self-hosted replica costs $4 per hour and handles 12 calls/s on this batch mix.
> - The replica is switched on only for the job. Ignore startup time.
> - Operating effort for self-hosting is $600 per month.
> - The API charges $0.50 per million input tokens and $2 per million output tokens.
>
> A validator bug could make 2% of records fail forever. A stuck record's call number $k$ sends $3000 + 1000(k-1)$ input tokens.
>
> 1. How would you size this fleet without a TTFT target?
> 2. Should the museum self-host or use the API?
> 3. Compare the stuck records' input tokens with a 5-step cap and with a 50-step cap.
> 4. What controls and checks belong in the plan?

> [!check]- Answer & Why  
> **1. Size by deadline**
>
> - Calls: $60{,}000 \times 2.5 = 150{,}000$
> - Required average rate: $150000/28800 \approx 5.2$ calls/s
> - One replica: $150000/12 = 12{,}500$ s, about 3.47 hours
>
> One replica fits, with about 4.5 hours of slack. The deadline replaces the latency target. Checkpoint completed records and rehearse a restart on a second machine. A cold spare works only if it can be obtained and started inside the slack.
>
> **2. Compare the whole monthly cost**
>
| Item | Self-host | API |
| --- | --- | --- |
| Compute or token cost | $3.47 \times 4 \approx \$13.89$ | $150000 \times \$0.0025 = \$375$ |
| Operating effort | $600 | none stated |
| Monthly total | about $614 | $375 |
| Per successful record (54,000) | about $0.0114 | about $0.0069 |
>
> **Use the API at this volume**, even though the GPU-only cost is far lower. Self-hosting would break even at $600/(375 - 13.89) \approx 1.66$ runs per month, so two or more runs would reverse the choice. This assumes equal success rates and quality on both options. Check that for each record type.
>
> **3. The runaway loop**
>
> Stuck records: $60{,}000 \times 0.02 = 1{,}200$
>
| Cap | Input tokens per stuck record | All stuck records | API input cost |
| --- | --- | --- | --- |
| 5 calls | 25,000 | 30 million | $15 |
| 50 calls | 1,375,000 | 1,650 million | $825 |
>
> Ten times the steps gives **55 times** the input tokens, because every call resends a longer history.
>
> On self-hosted hardware the same bug appears as longer runtime and a missed deadline, not as a per-token invoice. The longer prompts would also lower throughput below 12 calls/s.
>
> **4. Controls and checks**
>
> - A step cap and a per-record spend cap, with the reservation made before each call.
> - A per-run budget for the whole monthly job, shared atomically by all workers.
> - Loop detection on repeated (tool, arguments, result) fingerprints.
> - A trip action that sets the record aside for human review and keeps it counted as unsuccessful.
> - An alert when the rejection rate jumps, since this points to a validator bug across many records.
> - An assumption log for calls per record, token lengths, success rate, throughput, prices and runs per month.
