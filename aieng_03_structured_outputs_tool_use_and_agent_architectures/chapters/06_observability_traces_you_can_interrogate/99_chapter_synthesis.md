## Chapter 6 Synthesis: Observability: Traces You Can Interrogate

[Unverified] This label covers the whole sheet. The scenarios and numbers are invented for practice, and the links between units are my inferences from your anchors. I have not checked them against your course materials or a real system.

### Cross-Unit Mental Model Map

We need **spans** first because everything else reads them. We need **safe, complete records** next because you cannot measure or assign blame from data you never captured.

```mermaid
flowchart TD
    A["Span: one step with start, end, status"] --> B["Trace ID and parent links: one tree per run"]
    C["Instrumented harness: every attempt gets a span"] --> A
    B --> D["Records you can interrogate"]
    E["Recording policy: keep, fingerprint, drop plus verdict"] --> D
    D --> F["Replay: tests harness code"]
    D --> G["Latency: critical path"]
    D --> H["Tokens: re-sent blocks and cache"]
    I["Independent success check"] --> J["Cost per success"]
    H --> J
    I --> K["Task success, exhaustion, escalation"]
    K --> L["Alert: metric, window, threshold, first action"]
    L -->|"points you to traces"| M["Attribution: first broken rule and its owner"]
    D --> M
    M -->|"fix the origin and the missed barrier"| C
    F -->|"checks the harness fix"| M
```

**Read it as a loop:** record, measure, alert, attribute, fix, then record again.

### Side-by-Side Discrimination Table

Three terms first:

- **Idempotency key:** a label for one intended write, reused on every retry so a receiver that supports it applies the write only once.
- **Critical path:** the chain of steps that determines how long the whole run takes.
- **p95:** a duration that about 95% of calls are at or below.

| A vs B | Use A when | Use B when | Failure if confused |
| --- | --- | --- | --- |
| Trace ID vs parent link | Separating one run from another | Seeing what happened inside what | Runs get mixed, or order is mistaken for containment |
| Span `ok` vs verified success | Asking whether a step ended normally | Asking whether the task was achieved | Damage hides behind green spans |
| Idempotency key vs span ID | Identifying the intended write | Identifying one attempt | A retry looks like a new intent |
| `null` vs `0` | The value is unknown | The value was measured as zero | Missing cost data looks free |
| Keyed fingerprint vs drop plus verdict | You need to know whether two values match | You need only what code concluded | You lose comparison, or keep more than needed |
| Replay vs live rerun | Testing how harness code handles recorded replies | Sampling how the model and tools behave now (guard against real writes) | A passing replay is read as proof about the model |
| Median vs p95 | Describing a typical call | Describing the slow tail | The average hides both |
| Cost per call vs cost per success | Explaining where spend arises | Comparing designs or models | A cheap, failing option wins |
| Origin vs missed barrier | Finding where the rule first broke | Finding what should have stopped the damage | One gets fixed and the other stays open |
| Exhaustion vs escalation | A run stopped at a limit | A run was handed to a person | Different first actions get merged |

### Interleaved Practice Set

Answer each one before opening it. A good answer explains *why*, not only *what*.

> [!question] 1. The refund that happened twice  
> A trace shows two spans for `issue_refund`, both children of the same run.
>
> - Attempt 1: `error` (timeout), key `K1`
> - Attempt 2: `ok`, key `K2`
>
> The harness's retry code creates the keys. There is no lookup span between the attempts. The team's rule is: one key per intent, and check after an unknown outcome. The payment service shows two refunds. The final answer says "Your refund has been issued."
>
> Name the span, the component and the proof. Should this run count as a success?

> [!check]- Answer & Why
>
> - **Span:** attempt 2, where the break first shows as a retry with a new key.
> - **Component:** the harness's retry code.
> - **Proof:** keys `K1` and `K2` differ for one intent, no lookup was recorded between them, and the payment service shows two refunds.
> - **Attempt 1:** its red status reported a timeout correctly. It did not tell you that nothing changed.
> - **Success:** no, if the check requires exactly one refund. The final sentence is true, but the run did damage.
>
> **Fix:** reuse the key for the same intent and look up the outcome before retrying. If the outcome stays unresolved, escalate.

> [!question] 2. The tool that is usually harmless  
> Ten calls to `get_stock` took these times in seconds: `1, 1, 1, 1, 1, 1, 1, 1, 2, 30`. The 30 was a timeout.
>
> A run is: model call (2 s), then `get_stock` and `get_price` **in parallel**, then model call (3 s). `get_price` takes 5 s. The run waits for both tools, and there are no gaps.
>
> (a) Find the mean and median. (b) Would speeding up a normal 1 s `get_stock` call help? (c) What happens in the timeout run?

> [!check]- Answer & Why  
> **(a)** The mean is 40 / 10 = **4 s**, and the median is **1 s**. Using the nearest-rank method (take the 10th of 10 sorted values), p95 is **30 s**. Ten calls is a very small sample for a p95. Dropping the timeout would make the mean about 1.11 s and hide the problem.
>
> **(b)** No. A normal run takes 2 + max(1, 5) + 3 = **10 s**. `get_stock` is not on the critical path.
>
> **(c)** The run takes 2 + max(30, 5) + 3 = **35 s**. The critical path has moved to `get_stock`.
>
> **Why it matters:** a tool can be irrelevant in a typical run and dominant in a slow one. A shorter time limit could help the tail, but you must decide what the run does without the result.

> [!question] 3. The cheaper model  
> Two models handle the same 100 requests.
>
| Model | Total spend | Model said "done" | Verified successes |
| --- | --- | --- | --- |
| A | $20 | 90 | 80 |
| B | $12 | 92 | 40 |
>
> (a) Which costs less per success?  
> (b) After a release, recorded cached tokens drop to zero. The release put the current time at the top of the system prompt. What do you do?  
> (c) A run has 6 model calls. A 3,000-token block first enters the input at call 5. An 800-token block is there from call 1. Which adds more re-sent tokens?

> [!check]- Answer & Why  
> **(a)** A costs $20 / 80 = **$0.25** per success. B costs $12 / 40 = **$0.30**. B is cheaper per request but dearer per success. Counting "done" would have favored B.
>
> **(b)** [Inference] The changing time probably broke the unchanged prefix that the cache discount depends on. This is based on observed patterns of provider caching. Move the time later in the request, then confirm from recorded usage. Also record the time value, so replay takes the same branch.
>
> **(c)** Use s × (n − j), where s is the block's size, n is the number of model calls and j is the first call that includes the block.
>
> - Large block: 3,000 × (6 − 5) = **3,000**
> - Small block: 800 × (6 − 1) = **4,000**
>
> The small block ranks higher by re-sent tokens. Before changing it, price both designs, because some of those re-sends may already be discounted by the cache.

> [!question] 4. The quiet error dashboard  
> A harness validates tool arguments, then calls a wrapper that opens a span and sends the request. The log replaces every email with `[REDACTED]` and *then* computes a fingerprint of the arguments.
>
> Step errors are near zero. Task success has fallen and exhaustion has risen. Emails to different customers look like identical actions. Explain both oddities and write one alert.

> [!check]- Answer & Why
>
> - **Quiet errors:** [Inference] rejected calls may never reach the wrapper, so they leave no span. Put validation **inside** the span and open a new span for each attempt. Confirm the cause in the new records.
> - **Identical actions:** every email became the same text before fingerprinting. Compute a keyed fingerprint from the original value in memory, store it with the key version, and do not log the raw value.
> - **Sample alert:** *metric* exhaustion rate; *window* 1 hour; *threshold* above 5% with at least 50 runs; *first action* open exhausted traces and group their rejection verdicts. The numbers are placeholders that you would set from your own baseline.

### Novel Transfer Challenge

> [!question] The flooded greenhouse  
> A night-time agent waters plant beds. Its steps are:
>
> 1. `read_moisture`, which runs on a separate tool server
> 2. A harness formatter that prepares the reading
> 3. A model call that decides what to do
> 4. `open_valve(minutes)`
>
> **Documented rules**
>
> - The sensor tool returns a fraction from 0 to 1.
> - The model must receive moisture as a percent from 0 to 100.
> - The prompt says to water if moisture is below 30%.
>
> **What you find**
>
> - The `read_moisture` span recorded `0.42`.
> - The model call's recorded input says `moisture: 0.42%`.
> - The model requested 20 minutes of water. Every span is `ok`, and bed 4 is flooded.
> - The success check is the model saying "Watering complete."
> - The tool server's logs cannot be matched to agent runs.
>
> (a) Attribute the failure. (b) Name a missed barrier. (c) Fix the log matching. (d) Replace the success check. (e) Tonight there are no alerts and no new records. Are you safe?

> [!check]- Answer & Why  
> **(a)** The bad value first appears in the **model call span's input**. The **component is the harness formatter**, which added `%` without multiplying 0.42 by 100. The model received 0.42% under a clear rule to water below 30%, so this evidence does not support blaming its decision to water. Whether 20 minutes was a sensible duration depends on a duration rule that the scenario does not give.
>
> The records show the conversion rule was broken. To check that the sensor itself was accurate, compare it with an independent probe.
>
> **(b)** Nothing checked the watering request against the original reading before the valve opened. A code check could block watering when the sensor fraction is 0.30 or higher, and cap the duration. Place that check inside a span.
>
> **(c)** Send `traceparent` to the tool server so its records link to the run. The server still needs its own redaction policy.
>
> **(d)** Verify outcomes independently: for example, the post-watering moisture is within a target range and the valve ran for the intended time. Define how long to wait before measuring.
>
> **(e)** No. The agent may not have run, or recording may have failed. Alert when an expected run has no record by a set time. The first action is to check the valve's actual state, then the scheduler and logging.
>
> **The chapter in one chain:** complete records → compare values across spans → find the first broken rule → fix the origin and the barrier → verify the outcome.

**Final checkpoint:** without looking back, explain why a run can have all `ok` spans, a confident final answer and a failed task. Then apply your explanation to a system that is not in this sheet.
