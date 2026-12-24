## SLOs for Model Serving

### Advance Organizer

**Where you are:** Chapter 8 is about keeping GPU model serving reliable. Before you can monitor, scale or repair a service, you must write down what "working" means.

**What you bring:**

- **SLIs, SLOs and error budgets (ch06.it06):** an SLI (indicator) is a measured fraction of good events, an SLO (objective) is the target for that fraction over a time window, and the error budget is the share allowed to be bad.
- **Batching, latency and throughput (ch07.it04):** processing more requests together usually raises total tokens per second but makes each request's tokens arrive more slowly.

**The problem:** a language model answers one token (a word or piece of a word) at a time. A web-style objective such as "the request returned 200 reasonably fast" misses most of what can go wrong.

**Three new ideas:** streaming latency indicators, success as a completed response, and goodput.

> [!question] Entry Prediction  
> One team runs a chat app and a nightly job that summarizes documents. Both share one objective: "95% of requests finish within 60 s, and fewer than 1% return a non-200 status."
>
> Today each chat reply takes 2.6 s to start, types out at 10 tokens per second, and finishes at 32.5 s. Every status is 200. One nightly request took 90 s, but the whole job finished at 04:00, well before anyone needed it.
>
> Is the objective a fair judge of the chat app? Of the nightly job? Commit to an answer before reading on.

> [!check]- Answer & Why  
> It is a poor judge of both. Chat passes (32.5 s is under 60 s) although a person waits 2.6 s for anything to appear and then reads slowly arriving text. The nightly job is penalized for a slow single request that harmed nobody, because its real promise is "all results by morning."
>
> An objective must measure **what the consumer of the output experiences**, and these two consumers experience different things.

---

### Concrete-to-Abstract Model

#### One request, on a timeline

**Streaming** means the server sends the answer in pieces while still generating it. A common format is *server-sent events*: one HTTP response that stays open and carries a series of lines beginning with `data:`.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Model service
    C->>S: Prompt, streaming on (t = 0)
    S-->>C: HTTP 200 and headers (t = 0.05 s)
    Note over C,S: Status is sent before any token exists
    S-->>C: First token (t = 0.80 s)
    Note over C,S: TTFT = 0.80 s
    S-->>C: 200 more tokens, one after another
    S-->>C: finish_reason stop, then DONE (t = 8.80 s)
    Note over C,S: TPOT = (8.80 - 0.80) / 200 = 0.040 s
```

`finish_reason` is a field saying why generation ended. `DONE` is the closing line (written `data: [DONE]`) used by OpenAI-style APIs.

#### New idea 1: streaming latency indicators

One total duration hides two different experiences, so measure them separately:

| Indicator | What the person feels | How to compute it per request |
| --- | --- | --- |
| Time to first token (TTFT) | "Is it doing anything?" | first token time − send time |
| Time per output token (TPOT) | "How fast is it typing?" | (total time − TTFT) / (output tokens − 1) |
| Longest gap between tokens | "Did it freeze?" | largest pause between consecutive tokens |

The third matters because TPOT is an **average**. Suppose a reply has 200 gaps: 199 last 30 ms and one lasts 2 s.

$$
\text{TPOT}=\frac{199\times0.030+2}{200}\approx0.040\text{ s}
$$

That looks identical to a smooth 40 ms reply, yet the person watched a 2-second freeze.

Turn each measurement into an SLI by asking a yes/no question per request: "Was TTFT at most 1.0 s?" The SLI is the fraction answering yes. "At least 95% of requests have TTFT ≤ 1.0 s" says the same thing as "p95 TTFT ≤ 1.0 s." If your histogram has a bucket boundary exactly at 1.0 s, you can count this without estimating.

**Say where the clock is.** A timer inside the model server misses network time and any waiting before the server accepts the request. The default in this unit is to measure at the **gateway**, the front-door server that receives client requests and passes them on.

#### New idea 2: success is a completed response

Look at the timeline again. The `200` left at 0.05 s, before the model produced anything. It cannot report what happens later. For example, OpenRouter, a hosted model API, documents that once the first token has gone out, the status and headers can no longer be changed, so later errors arrive as events inside the stream. A stream can also simply stop. [openrouter](https://openrouter.ai/docs/api/errors)[openrouter](https://openrouter.ai/docs/api/reference/streaming%20%20)

See it yourself on your lab VM. Save this as `cut_stream.py`:

```python
from http.server import BaseHTTPRequestHandler, HTTPServer

class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        self.send_response(200)
        self.send_header("Content-Type", "text/event-stream")
        self.end_headers()
        for word in ["Delete", "the", "folder"]:
            self.wfile.write(f"data: {word}\n\n".encode())
            self.wfile.flush()
        # Simulated fault: we return before "only after backing it up"
        # and never send the end marker, data: [DONE]

HTTPServer(("127.0.0.1", 8000), Handler).serve_forever()
```

Run `python3 cut_stream.py` in one terminal. In a second terminal:

```bash
curl -sS -i http://127.0.0.1:8000/; echo "curl exit status: $?"
curl -sS http://127.0.0.1:8000/ | grep -qx 'data: \[DONE\]' && echo complete || echo TRUNCATED
```

Abridged output:

```text
HTTP/1.0 200 OK
data: Delete
data: the
data: folder
curl exit status: 0
TRUNCATED
```

The status is 200 and `curl` exits with 0, yet the answer is cut off and its meaning has changed. In this small server, closing the connection is how every response ends, so only the missing end marker reveals the fault. Stop the server with Ctrl+C.

So define success from the **content of the stream**:

```python
def completed(r):
    if r["status"] != 200 or r["error_event"] or not r["saw_done"]:
        return False
    if r["output_tokens"] == 0:
        return False
    if r["finish_reason"] == "length":        # stopped at a token limit
        return r["hit_callers_own_limit"]     # fine only if the caller chose it
    return r["finish_reason"] == "stop"       # the model finished naturally
```

Also write down who counts. Defaults used here:

- A malformed request that is the caller's mistake is **excluded** from the count.
- A request your admission limit rejects is **bad**, because your capacity caused it.
- A user who cancels after the TTFT limit has passed with no token is **bad**. A user who cancels before that limit is excluded.

#### New idea 3: goodput

A request is **good** only if it completed *and* met every latency limit. **Goodput** is the rate of good requests: completed requests that meet the SLOs, per second. [arxiv](https://arxiv.org/html/2410.14257v2)

```mermaid
flowchart TD
    R["Request arrives"] --> E{"Eligible to be counted?"}
    E -- no --> X["Excluded"]
    E -- yes --> C{"Response completed?"}
    C -- no --> B["Bad: spends error budget"]
    C -- yes --> T{"TTFT within limit?"}
    T -- no --> B
    T -- yes --> P{"TPOT within limit?"}
    P -- no --> B
    P -- yes --> G["Good: counts toward goodput"]
```

Throughput counts all the work done. Goodput counts only the work that kept the promise.

You will also meet a capacity version of the word. The DistServe research paper uses per-GPU goodput to mean the highest request rate that can be served while still meeting the attainment goal (*attainment* is the fraction of requests that meet the limits). When someone quotes a goodput number, ask which meaning they use. [arxiv](https://arxiv.org/html/2401.09670v3)

**The invariant:**

$$
\text{good}=\text{completed}\ \wedge\ \text{on time},\qquad \text{goodput}=\frac{\text{good requests}}{\text{seconds}}
$$

Here $\wedge$ means "and". "On time" is defined by **each workload**: per token for a person watching, or by a deadline for a job nobody watches.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example A: interactive chat, from objective to capacity

**Workload:** at peak, 6 requests arrive per second. A typical request has 1,000 prompt tokens and 300 output tokens.

**Step 1: write the objectives.** *Why:* a person watches the reply, so start time, typing speed and completeness all matter. All are measured at the gateway over 28 days.

| SLI (fraction of eligible requests that...) | SLO | Budget if 5,000,000 requests arrive |
| --- | --- | --- |
| complete successfully | ≥ 99.5% | 25,000 may fail |
| have TTFT ≤ 1.0 s | ≥ 95% | 250,000 may be slow |
| have TPOT ≤ 50 ms | ≥ 95% | 250,000 may be slow |

A request with no token counts as failing TTFT. A one-token reply has no TPOT, so it passes that check by default.

Passing each line separately does not mean 95% of requests are fully good. If the failures never overlap, the good fraction could be as low as 100 − 0.5 − 5 − 5 = 89.5%.

**Step 2: measure one replica** (one running copy of the server on one GPU). *Why:* arithmetic cannot tell you how fast your model runs. These are illustrative measurements using this prompt and output size:

| Requests processed together | Output tokens/s | TPOT | p95 TTFT |
| --- | --- | --- | --- |
| 16 | 640 | 25 ms | 0.4 s |
| 32 | 800 | 40 ms | 0.7 s |
| 128 | 1,280 | 100 ms | 2.6 s |

**Step 3: discard settings that break the objectives.** *Why:* throughput from a setting that misses the limits produces no goodput. The 128 setting fails both TTFT and TPOT. Of the two that pass, 32 does more work.

**Step 4: compute the demand.** *Why:* two things must fit, token speed and requests in progress at once.

- Output speed needed: $6\times300=1{,}800$ tokens/s.
- Time each request stays in the system: about $0.5$ s to first token (typical, not p95) $+\ 299\times0.040$ s $\approx 12.5$ s.
- Requests in progress, by Little's law: $L=\lambda W=6\times12.5=75$.

**Step 5: add headroom and round up.** *Why:* running at the tested edge lets small bursts build a queue. Plan to use 80%.

- By tokens: $1800/(800\times0.8)=2.81$
- By requests in progress: $75/(32\times0.8)=2.93$

**Result: 3 replicas.** The 32-per-replica figure must also fit in GPU memory, including each request's KV cache (the stored working data that grows with its tokens).

This is an estimate from averages. Confirm it with a load test at 6 requests/s that checks the actual p95 values. It also assumes nothing breaks.

#### Faded example B: the nightly batch job

**Workload:** 180,000 documents arrive at 22:00 and results are needed by 06:00. Each has 2,000 prompt tokens and 200 output tokens. You want to finish within 6 hours, leaving 2 hours to rerun failures.

Measured with *this* document size, one replica produces 800 output tokens/s at 32 together, or 1,280 at 128 together.

> [!question] Faded step
>
> 1. Write the objective. What is the unit of "good," and is there a TPOT limit?
> 2. Required tokens/s = (______ × ______) / ______ seconds.
> 3. Which setting do you choose, and how many replicas?

> [!check]- Answer & Why
>
> 1. "Each night, at least 99.9% of documents have a complete, successful result by 06:00," with for example at least 27 of every 28 nights meeting it. The unit is a document, judged against the job's deadline. No TPOT or TTFT limit is needed because nobody watches tokens arrive. Up to 180 documents may miss on a given night.
> 2. $180{,}000\times200/21{,}600\approx1{,}667$ output tokens/s.
> 3. The 128 setting: $1667/1280=1.30$, so **2 replicas**. The 32 setting needs $1667/800=2.08$, so 3.
>
> With 2 replicas the job takes about 3.9 hours. With 1 it takes about 7.8 hours, which technically meets 06:00 but breaks the 6-hour plan and leaves only 11 minutes to recover. The 6-hour plan is where this job's headroom comes from.

#### Worked, then faded: scoring a log

Limits: TTFT ≤ 1.0 s and TPOT ≤ 50 ms. These ten requests were observed in a 20-second window.

| # | Status | How it ended | TTFT | TPOT | Verdict |
| --- | --- | --- | --- | --- | --- |
| r1 | 200 | stop + DONE | 0.6 s | 40 ms | **Good:** passes all checks |
| r2 | 200 | cut off, no DONE | 0.5 s | 38 ms | **Bad:** fast but incomplete |
| r3 | 200 | stop + DONE | 1.8 s | 35 ms | **Bad:** late start |
| r4 | 400 | caller sent bad input | none | none | **Excluded:** caller's mistake |
| r5 | 200 | error event mid-stream | 0.7 s | 41 ms | ? |
| r6 | 429 | admission limit rejected it | none | none | ? |
| r7 | 200 | stop + DONE | 0.9 s | 72 ms | ? |
| r8 | 200 | caller's own length limit + DONE | 0.7 s | 44 ms | ? |
| r9 | 200 | stop + DONE | 0.8 s | 48 ms | ? |
| r10 | 200 | stop + DONE | 1.0 s | 50 ms | ? |

> [!question] Faded step  
> Judge r5 to r10. Then compute: (a) the fraction of eligible requests with status 200, (b) the fraction that completed, (c) the fraction that were good, and (d) goodput.

> [!check]- Answer & Why
>
> - r5 is **bad**: the error arrived after the 200.
> - r6 is **bad**: your own capacity limit turned the user away.
> - r7 is **bad**: it completed but typed too slowly.
> - r8 is **good**: the caller asked for that limit and got what was asked.
> - r9 is **good**.
> - r10 is **good**: "≤" includes the boundary value.
>
> (a) 8/9 = 88.9%. (b) 6/9 = 66.7%. (c) 4/9 = 44.4%. (d) 4 good / 20 s = 0.2 good requests/s.
>
> A status-code dashboard reports about 89% while only 44% of users got what was promised.

#### Misconception repair

**"One latency target suits both interactive and batch traffic."** It fails in both directions:

- **Chat limits applied to batch:** requiring TPOT ≤ 50 ms rules out the 128 setting. You buy 3 replicas where 2 would do.
- **Batch-style limits applied to chat:** "p95 request time ≤ 60 s" passes the 128 setting, since $2.6+299\times0.1=32.5$ s. People wait and then watch slow text while the dashboard stays green.

In example A, the 128 setting has the highest throughput and almost no goodput, because nearly every request misses the 50 ms limit.

**"HTTP 200 on a streamed response proves the request succeeded."** A 200 shows that the server *started* a response. Your experiment produced a 200 and a successful `curl` exit for a truncated answer. Success requires an end marker, an acceptable finish reason and no error event.

#### Where this model breaks

- **The whole answer is needed before it is useful** (for example, a program parses it): TTFT and TPOT stop describing the experience. Use total request time and completion.
- **One network chunk can hold several tokens:** counting chunks gives a wrong TPOT. Use the server's reported token count.
- **Prompt or output lengths change a lot:** the replica measurements no longer apply. Measure again, or set separate objectives for short and long requests.
- **Completed is not the same as correct:** these indicators cannot tell you whether the answer is true or useful.

---

### Exit Check (Production & Transfer)

Answer without looking back.

> [!question] 1. Explain the cause  
> A dashboard shows 99.98% HTTP 200 and a healthy p95 TPOT. Users report that answers stop mid-sentence. Explain how both can be true, and name the SLI that would expose it.

> [!check]- Answer & Why  
> The status is sent before generation, so a later failure does not change it. A truncated reply can also have perfectly normal speed for the tokens it did deliver, so TPOT stays healthy. Neither measurement asks whether the response *finished*.
>
> Add a completion SLI: the fraction of eligible requests with an end marker, an acceptable finish reason and no error event.

> [!question] 2. Apply it to a new system  
> A billing company runs two workloads on the same model.
>
> - **"Explain this charge" assistant:** peak 4 requests/s, 150 output tokens, typical TTFT 0.5 s. Users need TTFT ≤ 1.5 s and TPOT ≤ 60 ms.
> - **Invoice notes:** 90,000 invoices, 500 output tokens each, submitted at 20:00, due at 07:00. Plan to finish within 9 hours.
>
> For both prompt shapes, one replica measures: 24 together gives 600 tokens/s, TPOT 40 ms, p95 TTFT 0.9 s. 96 together gives 1,200 tokens/s, TPOT 80 ms, p95 TTFT 2.4 s.
>
> Write an objective for each workload and find the replicas needed if both must be able to run at once. Use 80% planning headroom for the assistant.

> [!check]- Answer & Why  
> **Assistant objectives** (example targets over 28 days): at least 99.5% complete, at least 95% with TTFT ≤ 1.5 s, at least 95% with TPOT ≤ 60 ms.
>
> Only the 24 setting passes, because 96 breaks both latency limits.
>
> - Tokens: $4\times150=600$ tokens/s, and $600/(600\times0.8)=1.25$.
> - In progress: $W=0.5+149\times0.04\approx6.5$ s, $L=4\times6.5=26$, and $26/(24\times0.8)=1.35$.
> - **2 replicas.**
>
> **Batch objective:** at least 99.9% of invoices have a successful note by 07:00 each night, with a stated fraction of nights that must meet this.
>
> - $90{,}000\times500/32{,}400\approx1{,}389$ tokens/s.
> - At 1,200 per replica this is 1.16, so **2 replicas** (about 5.2 hours).
>
> **Total: 4 replicas.** Each workload gets its own setting. The batch's 80 ms TPOT harms nobody, while the same setting would ruin the assistant's goodput.

> [!question] 3. Find the boundary  
> The assistant changes so that it shows nothing until the full answer has passed a formatting check. Which objective do you change, and why?

> [!check]- Answer & Why  
> Replace the TTFT and TPOT objectives with one on the time until the checked answer appears, and keep completion (now including passing the check). The user no longer experiences the first token or the typing speed. The server may still record them to help engineers, but they are no longer promises to the user.

---

### Retention Anchors

**Core primitives**

- **TTFT:** wait before anything appears.
- **TPOT:** average typing speed, which can hide a freeze.
- **Completed response:** end marker, acceptable finish reason, no error.
- **Good request:** completed and on time.
- **Goodput:** good requests per second.

**Causal edges**

- The status is sent before generation, so 200 cannot prove success.
- Larger batches raise throughput and also slow each request, so goodput can fall while throughput rises.
- A person watching leads to per-token limits. A job with a deadline leads to a required average speed: total tokens / usable seconds.
- Capacity comes from measured replica performance **at settings that meet the SLO**, checked against both token speed and requests in progress, plus headroom.

**Boundary conditions**

- Buffered answers need total-time objectives.
- Replica measurements hold only for similar request sizes.
- Little's law sizing uses averages, so verify percentiles with a load test.

**Next:** ch08.it02 covers the telemetry that records these indicators from a running GPU service.
