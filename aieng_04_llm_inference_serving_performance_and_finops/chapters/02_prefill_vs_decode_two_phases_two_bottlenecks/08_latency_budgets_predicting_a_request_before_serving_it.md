## Latency Budgets: Predicting a Request Before Serving It

### Advance Organizer

**Goal.** You will predict how long a request will take before anyone sends it. Then you will run the same math backward to find the longest prompt and longest answer you can allow.

**What you already have:**

- A **service level objective (SLO)** is a testable promise: a percentile, a time limit and a time window, such as "95% of requests get their first token within 2 s, measured over 7 days."
- Server logs (**telemetry**) let you split a request into **queue wait** (waiting to start), **prefill** (reading the prompt) and **decode** (writing the answer one token at a time).
- Earlier you *measured* **time to first token (TTFT)**, **time per output token (TPOT)** and **end-to-end time (E2E)**. Now you will *predict* them.

**Use this procedure** when you are about to launch a feature, lengthen a prompt template, or choose an output limit.

> [!question] Entry Prediction  
> Yesterday a request with a 2,400-token prompt and a 201-token answer took 6.78 s end to end. Of that, 0.15 s was queue wait, 0.60 s prefill, 0.03 s the step producing the first token, and 6.00 s the remaining decode.
>
> A teammate says: "The new feature sends 6,000-token prompts. That is 2.5 times longer, so it will take 2.5 × 6.78 ≈ 17 s."
>
> 1. What is wrong with this?
> 2. Can you know the new request's E2E exactly before sending it?

> [!check]- Answer & Why
>
> 1. Only the **prefill** part grows with prompt length. Prefill goes from 0.60 s to 1.50 s. If the queue wait, speeds and answer length stay the same, E2E is 0.15 + 1.50 + 0.03 + 6.00 = **7.68 s**, not 17 s. Scaling the total wrongly stretches the queue wait and decode too.
> 2. **No.** Decode time depends on how many tokens the model writes, and that number is not known until it stops.

---

### Conceptual Why + Worked Example

#### Start with one real trace

A **trace** is the logged record of one request. The `t_` fields are clock times in seconds, all from the same clock.

```json
{"prompt_tokens": 2400, "output_tokens": 201,
 "t_arrival": 10.000, "t_prefill_start": 10.150, "t_prefill_end": 10.750,
 "t_first_token": 10.780, "t_last_token": 16.780,
 "finish_reason": "stop"}
```

| Quantity | Subtraction or division | Value |
| --- | --- | --- |
| Queue wait $Q$ | 10.150 − 10.000 | 0.15 s |
| Prefill time | 10.750 − 10.150 | 0.60 s |
| Effective prefill speed $R$ | 2,400 tokens ÷ 0.60 s | 4,000 tokens/s |
| First token step $s$ | 10.780 − 10.750 | 0.03 s |
| TPOT | (16.780 − 10.780) ÷ 200 gaps | 0.030 s |

There are 200 gaps because 201 tokens have 200 spaces between them.

#### Why the pieces add

The stages of one request happen one after another, so their times add. Each stage is controlled by something different, so you estimate each one separately.

```mermaid
flowchart LR
    subgraph TTFT["TTFT"]
        A["Arrival"] -->|"Q: queue wait (load)"| B["Prefill starts"]
        B -->|"P ÷ R: read prompt"| C["Prefill ends"]
        C -->|"s: one step"| D["First token"]
    end
    D -->|"(N − 1) × TPOT: write the rest"| E["Last token"]
```

This gives the **latency budget equation**. A "budget" here means a time limit that the stages have to share.

$$
\text{TTFT} = Q + \frac{P}{R} + s
$$

$$
\text{E2E} = \text{TTFT} + (N - 1) \times \text{TPOT}
$$

$P$ is the number of prompt tokens and $N$ is the number of output tokens.

#### Why $N$ is different from the other inputs

You can count $P$ before sending, by running the prompt through the model's **tokenizer** (the tool that splits text into tokens). You cannot count $N$, because the model decides after each token whether to continue.

```mermaid
flowchart TD
    G["Generate one token"] --> E{"Is it the end-of-answer token?"}
    E -->|"yes"| S["Stop: finish_reason = stop"]
    E -->|"no"| M{"Output count reached max_tokens?"}
    M -->|"yes"| L["Cut off: finish_reason = length"]
    M -->|"no"| G
```

`max_tokens` is the request setting that limits output length. It gives you a **ceiling** on $N$, not a forecast. vLLM, a widely used model server, records which ending occurred in the `finish_reason` field. [mintlify](https://www.mintlify.com/vllm-project/vllm/api/rest/completions)

So predict E2E for stated scenarios: a typical answer, a long answer, and the ceiling.

#### Worked example, forward: will the new shape meet its SLOs?

**The feature:** document summaries with 6,000-token prompts. Past answers to similar tasks have a median (p50) of 200 tokens and a p95 of 400.

**The SLOs:** p95 TTFT ≤ 2.0 s and p95 E2E ≤ 15 s.

**Planning values** come from many peak-hour traces, not the single one above:

| Input | Pessimistic value used | Why this one |
| --- | --- | --- |
| $Q$ | p95 = 0.40 s | Long waits hurt |
| $R$ | p5 = 4,000 tokens/s | For a *speed*, the bad end is the **low** end |
| $s$ | 0.03 s | Measured |
| TPOT | p95 = 0.030 s | Slow steps hurt |

**Step 1: TTFT.**

$$
\text{TTFT} = 0.40 + \frac{6000}{4000} + 0.03 = 1.93\text{ s}
$$

This passes the 2.0 s limit, with only 0.07 s to spare.

**Step 2: E2E at several answer lengths.**

| Answer length $N$ | E2E calculation | Result | 15 s limit |
| --- | --- | --- | --- |
| 200 (typical) | 1.93 + 199 × 0.030 | 7.90 s | Pass |
| 400 (long) | 1.93 + 399 × 0.030 | 13.90 s | Pass |
| 2,000 (runaway) | 1.93 + 1999 × 0.030 | 61.90 s | Fail |

The third row is why a ceiling matters. Nothing about the prompt tells you a runaway answer is coming.

#### Worked example, backward: what caps keep the promise?

Now the time limit is known and a length is the unknown. These are **SLO-driven caps**: length limits calculated from the SLO rather than picked by habit.

**Step 3: Longest prompt.** Set TTFT equal to its limit and solve for $P$.

$$
2.0 = 0.40 + \frac{P}{4000} + 0.03
$$

Subtract the parts the prompt cannot change, then multiply by the speed:

$$
P_{\max} = (2.0 - 0.40 - 0.03) \times 4000 = 6{,}280 \text{ tokens}
$$

**Step 4: Longest answer.** Set E2E equal to its limit and solve for $N$. Use the TTFT of the **longest allowed prompt** (2.0 s), so that both caps hold together.

$$
N_{\max} = 1 + \frac{15 - 2.0}{0.030} = 434.3 \rightarrow 434 \text{ tokens}
$$

Always round **down**. A 435th token would push E2E past 15 s.

**Step 5: Apply and check.**

| Cap | Value | Who enforces it |
| --- | --- | --- |
| Prompt | 6,280 tokens | Your application or **gateway** (the front door that forwards requests to model servers): count tokens, then trim or reject |
| Output | `max_tokens` = 434 | The model server |

The p95 answer is 400 tokens, which is under 434. So at most about 5% of similar requests would be cut off.

---

### Faded Example

A coding assistant has these values:

- **SLOs:** p95 TTFT ≤ 1.2 s, p95 E2E ≤ 8 s
- **Telemetry:** $Q$ = 0.25 s, $R$ = 5,000 tokens/s, $s$ = 0.025 s, TPOT = 0.025 s
- **Request shape:** 3,500 prompt tokens; answers have p50 = 120 and p95 = 350 tokens

**Step 1 (done for you):** TTFT = 0.25 + 3500 ÷ 5000 + 0.025 = **0.975 s**, which passes.

> [!question] Complete Steps 2 to 5
>
> - **Step 2:** E2E at the p95 answer length = ______. Pass or fail?
> - **Step 3:** $P_{\max}$ = (______ − ______ − ______) × ______ = ______
> - **Step 4:** $N_{\max}$, using the TTFT at $P_{\max}$ = ______
> - **Step 5:** Would shortening prompts fix the problem? If not, what TPOT would allow 350 tokens?

> [!check]- Answer & Why
>
> - **Step 2:** 0.975 + 349 × 0.025 = **9.70 s, which fails** the 8 s limit. Meeting TTFT does not guarantee meeting E2E.
> - **Step 3:** (1.2 − 0.25 − 0.025) × 5000 = **4,625 tokens**.
> - **Step 4:** 1 + (8 − 1.2) ÷ 0.025 = **273 tokens**. This is below the p95 of 350, so more than 5% of answers would be cut off.
> - **Step 5:** Barely. Even at 3,500 prompt tokens (TTFT 0.975 s), the ceiling is only 1 + (8 − 0.975) ÷ 0.025 = **282 tokens**. Decode dominates this budget. To fit 350 tokens with TTFT at 1.2 s:
>
> $$
> \text{TPOT} \le \frac{8 - 1.2}{349} \approx 0.0195 \text{ s}
> $$
>
> Rounding down, you need **19.4 ms** or better. Before promising that, check the floor you learned earlier: weight bytes ÷ memory bandwidth. More FLOP/s (raw arithmetic speed) does not lower that floor. Your other options are asking for shorter answers or renegotiating the SLO.

---

### Boundary Conditions & Failure Modes

**1. Percentiles do not add exactly.** The p95 of each stage, added together, is not necessarily the p95 of the total, because the slow cases may not strike the same requests. The true value can be higher or lower. Treat your sum as a planning estimate and confirm it against measured TTFT and E2E after launch.

**2. Queue wait depends on load.** Suppose a traffic spike raises $Q$ to 2.1 s in the summary example:

$$
P_{\max} = (2.0 - 2.1 - 0.03) \times 4000 = -520
$$

A negative cap means **no prompt is short enough**. You have a capacity or traffic problem, which trimming prompts cannot solve.

**3. Requests affect their neighbors.** Long prefills can stall other users' decode, raising their TPOT. **Chunked prefill** (reading a long prompt in pieces) reduces the stall but can change the long request's own prefill time. Re-measure after changing either the traffic mix or this setting.

**4. Server-wide tokens/sec is the wrong input.** A dashboard's average throughput adds up work across many requests. It does not tell you how long one user waits for a first token. Take $R$ and TPOT from per-request traces.

**5. A cap cuts; it does not summarize.** `max_tokens` does not ask the model to be brief. It can stop an answer mid-sentence or leave structured output such as JSON unfinished. Ask for brevity in the prompt, and track how often `finish_reason` is `length`.

**6. Parameter names and counting differ between APIs.** OpenAI's Chat Completions reference directs you to `max_completion_tokens` rather than the older `max_tokens`, and charges hidden reasoning tokens against the same limit. (**Reasoning tokens** are working-out text a model writes before its visible answer.) A merged vLLM change also adopted the newer name for chat requests while still accepting the old one. Read your API's documentation, and include reasoning tokens in $N$ when timing a request. [developers.openai.com](https://developers.openai.com/api/reference/resources/chat/subresources/completions/methods/create/index.html)[app.semanticdiff.com](https://app.semanticdiff.com/gh/vllm-project/vllm/pull/9837/overview)

**7. Unfamiliar shapes need new measurements.** If your traces cover prompts up to 3,000 tokens, a prediction for 60,000 is a guess. Send test requests at the new size. Also check whether your logs already count $s$ inside prefill time, so you do not add it twice.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem: meeting notes
>
> - **SLOs:** p95 TTFT ≤ 3 s, p95 E2E ≤ 20 s
> - **Telemetry:** p95 queue wait 0.60 s. On a slow-end trace, prefill read 9,000 tokens in 2.5 s. First token step 0.04 s. p95 TPOT 40 ms.
> - **Request shape:** 7,200 prompt tokens; answers have p50 = 250 and p95 = 500 tokens
>
> Find (a) TTFT, (b) E2E at p50 and p95 answer lengths, (c) the prompt cap, (d) the output cap that works with that prompt cap, and (e) what the cap means for users.

> [!check]- Answer & Why  
> First, $R$ = 9000 ÷ 2.5 = 3,600 tokens/s, and 40 ms = 0.040 s.
>
> - **(a)** 0.60 + 7200 ÷ 3600 + 0.04 = **2.64 s**, which passes.
> - **(b)** p50: 2.64 + 249 × 0.040 = **12.60 s**, which passes. p95: 2.64 + 499 × 0.040 = **22.60 s**, which fails.
> - **(c)** (3 − 0.60 − 0.04) × 3600 = **8,496 tokens**.
> - **(d)** 1 + (20 − 3) ÷ 0.040 = **426 tokens**. You use 3 s because a prompt at the cap takes that long to produce its first token.
> - **(e)** The p95 answer (500) exceeds 426, so **more than 5%** of similar requests would be cut off. The cap protects the time limit at the cost of incomplete notes. Fixing this needs faster decode, shorter requested notes, or a longer E2E limit.

> [!question] Transfer: a multi-step agent  
> An agent answers one user task with **three LLM calls in a row**, with prompts of 1,000, 2,000 and 4,000 tokens. Between calls it runs two **tools** (non-model steps such as a database lookup), each taking 0.5 s.
>
> For every call, $Q$ = 0.2 s, $R$ = 4,000 tokens/s, $s$ = 0.02 s and TPOT = 0.02 s. The whole task must finish within 12 s.
>
> What single `max_tokens` value, applied to each call, keeps the task within budget?

> [!check]- Answer & Why  
> Add every stage in the chain:
>
> - Queue wait and first steps: 3 × (0.2 + 0.02) = 0.66 s
> - Prefill: (1000 + 2000 + 4000) ÷ 4000 = 1.75 s
> - Tools: 2 × 0.5 = 1.00 s
> - Decode: 3 × (N − 1) × 0.02 s
>
> $$
> 0.66 + 1.75 + 1.00 + 0.06 \times (N - 1) \le 12
> $$
>
>
>
> $$
> N \le 1 + \frac{8.59}{0.06} \approx 144.2 \rightarrow \mathbf{144}
> $$
>
> **Why it transfers:** the user waits for the whole chain, so queue wait and prefill are paid **once per call**. Calls that end early leave time unused. The 12 s is a planning bound under these values, so still verify the measured percentile for complete tasks.

---

### Retention Anchors

**The procedure**

1. Read $Q$, $R$, $s$ and TPOT from traces at realistic load, using the pessimistic end of each.
2. Count $P$. State scenarios for $N$.
3. Add the stages to predict TTFT, then E2E.
4. Solve TTFT for the prompt cap.
5. Solve E2E for the output cap, and round down.
6. Compare the cap with the answer-length distribution to see how many users get cut off.

**Decision triggers**

| What you see | What it points to |
| --- | --- |
| TTFT over limit, $P/R$ is large | Shorten the prompt or speed up prefill |
| TTFT over limit, $Q$ is large | Capacity or traffic problem |
| E2E over limit, TTFT fine | Answer length or TPOT |
| Computed cap is zero or negative | Fixed delays already use the whole budget |

**Invariants**

- Prompt length is countable before sending. Output length is **not**.
- `max_tokens` is a ceiling, not a prediction.
- Seconds ÷ seconds-per-token gives tokens. Seconds × tokens-per-second also gives tokens.

**Common error traps**

- Scaling total E2E by prompt length
- Mixing milliseconds with seconds
- Using a high percentile for speed when you meant the slow end
- Computing the output cap with a shorter TTFT than your longest allowed prompt produces
- Treating server-wide tokens/sec as one user's speed
