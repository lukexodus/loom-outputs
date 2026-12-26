## Timeouts That Match the Phases

**[Inference] This label covers the whole unit.** The timeout-setting rules and safety margins are my own engineering judgement. All traces and latency figures are invented for teaching. Only the cited statements about specific software were checked against a source.

### Advance Organizer

**Where you are.** In ch06.it01 you made the gateway the control point that every model request passes through. In ch02.it08 you predicted a request's latency from its phases. Now the gateway uses that prediction to decide when to **give up**.

**What you need first**, because each timeout watches one of these:

| Term | Meaning |
| --- | --- |
| TTFT (time to first token) | Wait from sending the request to the first token |
| TPOT (time per output token) | **Average** time per token after the first, within one request |
| E2E (end-to-end time) | $\text{TTFT} + (n-1) \times \text{TPOT}$, for $n$ output tokens |
| p99 | Value that 99% of sorted samples are at or below |

Quick check: with TTFT = 0.5 s, TPOT = 0.02 s and 101 tokens, E2E = 0.5 + 100 × 0.02 = **2.5 s**.

**The problem.** A streaming request can go wrong while waiting to start, halfway through, or by crawling for far too long. One stopwatch cannot watch all three well.

> [!question] Entry Prediction  
> A gateway has one 60 s total timeout. A stream delivers 40 tokens in the first 1.3 s, then goes silent.
>
> 1. When does the gateway notice?
> 2. If the gateway gives up on its side but leaves its connection to the model server open, what happens on the server?

> [!check]- Answer & Why
>
> 1. At 60 s. A total timer only measures age, so it cannot see that tokens stopped at 1.3 s.
> 2. The server has received no signal to stop. If the request is still alive there, it keeps its KV cache and may keep generating tokens that nobody reads. Giving up and cancelling are **two separate actions**.

---

### Concrete-to-Abstract Model

#### Three bad requests

Think of a phone call. You hang up if nobody answers, if the other person goes silent mid-call, or if the call runs past your next meeting. These are three different clocks.

[Unverified] Here are three invented requests from a gateway log:

| Request | What the gateway sees |
| --- | --- |
| A | No token at all |
| B | First token at 0.6 s, one every 20 ms up to token 120, then silence |
| C | First token at 1 s, then one token every 2 s |

#### Three timers

| Timer | Starts | Resets? | Catches |
| --- | --- | --- | --- |
| **First-token timeout** | Request sent | No, it stops at the first token | A: stuck queue, stuck prefill, dead replica |
| **Inter-token idle timeout** | First token | Yes, on **every token** | B: mid-stream silence |
| **Overall deadline** | Request sent | Never | C: slow drip, runaway request |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 210" width="100%" role="img" aria-label="Timeline showing three timers over a token stream" fill="currentColor" font-family="sans-serif" font-size="13">  
<title>Three timers on one stream (svg_diagram)</title>  
<text x="10" y="18" font-weight="bold">Three timers on one stream (svg_diagram)</text>  
<text x="10" y="55">Tokens</text>  
<line x1="140" y1="50" x2="620" y2="50" stroke="currentColor" stroke-width="1" />  
<circle cx="260" cy="50" r="5" /><circle cx="300" cy="50" r="5" /><circle cx="340" cy="50" r="5" /><circle cx="380" cy="50" r="5" />  
<text x="440" y="42">silence</text>  
<text x="10" y="95">First-token</text>  
<rect x="140" y="83" width="120" height="14" opacity="0.45" />  
<text x="268" y="95">stops at token 1</text>  
<text x="10" y="135">Idle</text>  
<rect x="260" y="123" width="38" height="14" opacity="0.45" /><rect x="300" y="123" width="38" height="14" opacity="0.45" /><rect x="340" y="123" width="38" height="14" opacity="0.45" /><rect x="380" y="123" width="150" height="14" opacity="0.45" />  
<text x="538" y="135">fires</text>  
<text x="10" y="175">Overall</text>  
<rect x="140" y="163" width="470" height="14" opacity="0.25" />  
<text x="140" y="198">Request sent</text>  
<text x="500" y="198">Hard ceiling</text>  
</svg>

**Invariant:** at every moment of a live stream, one timer asks "has progress started or continued?" and another asks "has this taken too long altogether?"

#### Where the numbers come from

Set each limit beyond what **healthy** requests do. Use the nearest-rank percentile from ch01.it05: sort the samples and take position $\lceil p/100 \times N \rceil$, where $\lceil\,\rceil$ means round up. For p99.9 of 10,000 requests, that is the 9,990th value.

One trap comes first. **TPOT is an average, but the idle timer sees single gaps.** Suppose a request has 101 tokens, with 99 gaps of 20 ms and one gap of 800 ms:

$$
\text{TPOT} = \frac{99 \times 20 + 800}{100} = 27.8 \text{ ms}
$$

TPOT looks healthy, yet the stream was silent for 800 ms. A long prefill from another request, or a preemption, can cause such a gap. So also log each request's **largest gap**.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: a chat route

[Unverified] Invented telemetry from 10,000 healthy requests, with `max_tokens` = 1,000:

| Metric | p50 | p99 | p99.9 |
| --- | --- | --- | --- |
| TTFT | 0.4 s | 1.6 s | 2.5 s |
| TPOT | 20 ms | 35 ms | 50 ms |
| Largest gap per request | 45 ms | 400 ms | 900 ms |

**Step 1: first-token timeout.** Take TTFT p99.9 and double it: 2.5 × 2 = **5 s**.  
*Why:* a limit at p99 would cancel about 1 healthy request in 100. The margin allows for moderate load spikes.

**Step 2: idle timeout.** Take the largest-gap p99.9 and triple it: 0.9 × 3 = 2.7, rounded up to **3 s**.  
*Why not TPOT?* Ten times TPOT p99 is 350 ms. The p99 largest gap is 400 ms, so that limit would cancel at least 1% of healthy requests. TPOT still tells you the normal pace, but the gap data sets the limit.

**Step 3: overall deadline.** Price the longest allowed answer at a slow pace, then add 25%:

$$
2.5 + 999 \times 0.050 = 52.45 \text{ s}, \qquad 52.45 \times 1.25 \approx 66 \text{ s}
$$

*Why:* a full-length answer must be allowed to finish. Adding two percentiles does **not** give the p99.9 of E2E. It is only a generous ceiling.

**Step 4: replay the three requests.**

- A is cancelled at **5 s**.
- B's token 120 arrives at 0.6 + 119 × 0.02 = 2.98 s, so the idle timer fires at **5.98 s**.
- C's 2 s gaps never trip the 3 s idle timer. The overall deadline fires at **66 s**, after only 33 tokens.

#### Misconception: "One total timeout is enough"

From the numbers above, a single limit $T$ would have to satisfy both of these:

- $T \ge 52.45$ s, so that long healthy answers survive.
- $T \le 5$ s, so that request A is caught promptly.

No number does both. A large $T$ leaves users staring at dead requests, while a small $T$ kills good long answers.

Two related traps:

- **A timeout is not the SLO (service level objective, your latency target).** If the target is "p95 TTFT ≤ 1 s", cancelling at 1 s throws away slow requests that would still have succeeded.
- **Average tokens/sec cannot set these limits.** It hides both the wait for the first token and individual stalls.

Also check what a tool's "timeout" actually measures. For example, nginx's `proxy_read_timeout` applies between two read operations, not to the whole response. It behaves like an idle timer. [oreilly](https://www.oreilly.com/library/view/nginx-http-server/9781788623551/7e2d50c6-192a-4924-9d37-4097483b940a.xhtml)

#### Cancellation propagation

**Cancellation propagation** means that the "stop" signal travels through every hop until the model server aborts the work. This applies when a timer fires **and** when the user closes the page.

```mermaid
sequenceDiagram
    participant C as Client
    participant G as Gateway
    participant M as Model server
    C->>G: Streaming request
    G->>M: Forward, start first-token and overall timers
    M-->>G: First token
    Note over G: Stop first-token timer, start idle timer
    M-->>G: More tokens, idle timer resets each time
    Note over M: Stream stalls
    Note over G: Idle timer fires
    G->>M: Close the upstream connection
    Note over M: Detect disconnect, abort request, free KV blocks
    G-->>C: Error, stream ends
```

As one concrete implementation, vLLM's server code has a wrapper that lets a request handler be cancelled by client disconnections. I cannot verify that your gateway, proxies and server version pass the signal through. Test it: start a long stream, disconnect, and confirm that the server's running-requests gauge drops. [docs.vllm.ai](https://docs.vllm.ai/en/v0.24.0/api/vllm/entrypoints/serve/utils/api_utils/)

#### What a missed cancellation costs

Example model: 32 layers, 8 key/value heads, head dimension 128, 2 bytes per element.

$$
\text{KV bytes per token} = 2 \times 32 \times 8 \times 128 \times 2 = 131{,}072
$$

A request has a 2,000-token prompt and `max_tokens` = 4,000. The gateway gives up after 100 output tokens but does not cancel.

- KV held at that moment: 2,100 × 131,072 ≈ **0.28 GB**.
- KV if it runs to the limit: 6,000 × 131,072 ≈ **0.79 GB**.
- Wasted time at 20 ms per token: 3,900 × 0.020 = **78 s**.

Now suppose 0.5 such requests are abandoned per second. By Little's Law:

$$
L = \lambda \times W = 0.5 \times 78 = 39 \text{ abandoned requests running at once}
$$

On average each is halfway, at 4,050 tokens or about 0.53 GB. Together they hold 39 × 0.53 ≈ **21 GB** of KV cache serving nobody. This assumes each one runs to `max_tokens` at a steady pace.

#### Faded practice: a summarization route

The telemetry shows TTFT p99.9 = 6 s, largest-gap p99.9 = 1.5 s, TPOT p99.9 = 40 ms and `max_tokens` = 501. Use the same margins (×2, ×3, ×1.25).

> [!question] Your turn
>
> 1. First-token timeout = 6 × 2 = ____
> 2. Idle timeout = ____
> 3. Overall deadline = (____ + 500 × ____) × 1.25 = ____
> 4. A request gets its first token at 9 s, then one every 50 ms. Which timer fires, and after how many tokens?
> 5. Its prompt is 8,000 tokens. Using the example model, how much KV cache does a successful cancel release?

> [!check]- Answer & Why
>
> 1. **12 s.**
> 2. 1.5 × 3 = **4.5 s**, based on gaps rather than the TPOT average.
> 3. (6 + 500 × 0.040) × 1.25 = **32.5 s**.
> 4. The **overall deadline**. The first token beat 12 s, and 50 ms gaps never approach 4.5 s. Finishing would take 9 + 500 × 0.05 = 34 s. Tokens delivered: 1 + (32.5 − 9) / 0.05 = **471**.
> 5. (8,000 + 471) × 131,072 ≈ **1.11 GB**.

#### Boundary conditions

- **Count tokens, not bytes.** Streams can carry empty keep-alive lines to hold a connection open. If those reset your idle timer, a stalled model looks alive.
- **Without streaming**, the gateway sees nothing until the answer is complete, so the first-token and idle timers have nothing to watch.
- **Set limits per workflow and prompt-length class.** Long prompts need longer prefill, and batch jobs may queue far longer than chat.
- **Keep timed-out requests in your statistics.** If you compute percentiles only from completed requests, the slow ones vanish. Your next limits then shrink and cancel even more.

---

### Exit Check (Production & Transfer)

> [!question] Diagnose and design  
> A code-review agent streams through nginx with `proxy_read_timeout` = 60 s. The team calls this "our 60 s total timeout". The server sends a keep-alive line every 15 s. The gateway also gives up on requests after 60 s, yet the server's running-requests gauge keeps climbing.
>
> Healthy traffic shows TTFT p99.9 = 4 s, TPOT p99.9 = 30 ms and `max_tokens` = 2,001.
>
> 1. Why is the team's description wrong, and what happens to a stalled stream at nginx?
> 2. What is the likely reason the gauge climbs, and how would you confirm it?
> 3. Using a 1.25 margin, what overall deadline would you set? What does this imply about 60 s?

> [!check]- Answer & Why
>
> 1. That setting limits the time **between reads**, not total age. Keep-alive lines arrive every 15 s, which is under 60 s, so the timer keeps resetting and may never fire on a stalled model. You need an idle timer that resets only on tokens.
> 2. [Inference] The gateway probably stops waiting without the cancel reaching the server. Other causes, such as rising arrival rate, could also raise the gauge. Confirm by disconnecting one test request and watching whether the server's count drops. Check each hop.
> 3. (4 + 2,000 × 0.030) × 1.25 = 64 × 1.25 = **80 s**. A true 60 s deadline would cancel legitimate full-length answers running at the slow pace, since those need about 64 s.
>
> You would still need a first-token timeout from TTFT and an idle timeout from **largest-gap** data, which the scenario does not give. Collect it before choosing that number.

---

### Retention Anchors

**Core primitives**

- First-token timeout: "has it started?"
- Inter-token idle timeout: "is it still moving?"
- Overall deadline: "has it taken too long altogether?"
- Cancellation propagation: "has the server actually stopped?"

**Causal edges**

- TTFT percentiles → first-token limit.
- Largest-gap percentiles, with TPOT as the pace reference → idle limit.
- TTFT + (`max_tokens` − 1) × TPOT → overall deadline.
- Missed cancel → held KV cache and wasted decode → less room for live requests.

**Boundaries**

- TPOT is an average and can hide a long stall.
- Margins are starting choices. Check how many healthy requests each limit would cancel.
- A timer that fires proves only that you stopped waiting. Server telemetry shows whether the work stopped.
