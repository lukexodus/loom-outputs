## Anatomy of One Request: From Arrival to Last Token

### Advance Organizer

An LLM server can feel slow for very different reasons. Before you can fix slowness, you have to find **where the time went**.

This unit opens Chapter 1, on reading serving telemetry. **Telemetry** means measurements that a running system records about itself. You will take the log lines for one request and split its total **latency** (how long it took) into stretches of time, each with a different cause.

You already know two things that matter here. A model writes its answer **one token at a time**, and an application sends a request over HTTP to **one address with server replicas behind it**. The program at that address, which receives each request and forwards it to a replica, is called the **gateway**.

> [!question] Entry Prediction  
> A user presses Enter. Nothing appears for **1.92 seconds**, then words start streaming. The prompt was 2,000 tokens long.
>
> How much of that silent stretch did the server spend processing *this user's prompt*?
>
> (a) Nearly all of it  
> (b) About half  
> (c) About a fifth
>
> Commit to a letter before opening the answer.

> [!check]- Answer & Why  
> **(c).** In the trace below, prompt processing took 0.4 s. Most of the silence (1.5 s) passed before the server started on the request at all. Silence on the screen does not tell you the model was working for you.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: A picture to hold on to

Think of a food counter. You join a line. When you reach the front, the cook reads your **whole order** in one go. The plates then come over **one at a time**.

<!-- tapestry-visual:start id=ch01.it01.v1 -->
![A food counter with a line of customers on the left, a cook reading a complete order slip in the middle, and plates being handed over one at a time on the right.](Attachments/ch01_it01_v1.png)
*One order: wait in line, the whole order is read at once, then plates arrive one at a time.*
<!-- tapestry-visual:end id=ch01.it01.v1 -->

| At the counter | In the server | Name |
| --- | --- | --- |
| Standing in line | Request has arrived, but no work on it has started | **Queue wait** |
| Cook reads the whole order | All prompt tokens are processed together | **Prefill** |
| Plates come one by one | Output tokens are generated one after another | **Decode** |

**Where the analogy breaks:**

- A real server usually works on several requests at the same time, not one customer at a time.
- Plates can be cooked independently. Tokens cannot, because each new token depends on the ones before it.
- Reading an order is nearly effortless. Prefill is real computation, and it takes longer for longer prompts.

#### Step 2: The real log lines (worked example)

A **log line** is one record a program writes when something happens. Here each one is a JSON record. The field `ts` is its **timestamp**: hours, minutes, seconds, and thousandths of a second (milliseconds). The field names are a teaching format, and real gateways and servers use their own names. Assume all timestamps here come from a shared clock.

```json
{"ts":"10:15:02.000","source":"gateway", "req":"r-41","event":"received"}
{"ts":"10:15:02.015","source":"gateway", "req":"r-41","event":"forwarded","replica":"B"}
{"ts":"10:15:02.020","source":"server-B","req":"r-41","event":"arrived","prompt_tokens":2000}
{"ts":"10:15:03.515","source":"server-B","req":"r-33","event":"last_token","output_tokens":400}
{"ts":"10:15:03.520","source":"server-B","req":"r-41","event":"prefill_start"}
{"ts":"10:15:03.920","source":"server-B","req":"r-41","event":"first_token"}
{"ts":"10:15:05.920","source":"server-B","req":"r-41","event":"last_token","output_tokens":51}
{"ts":"10:15:05.925","source":"gateway", "req":"r-41","event":"completed","status":200}
```

**1. Keep only one request's lines.** Logs mix many requests together. Filter on `req = r-41` and set the `r-33` line aside. *Why:* subtracting timestamps from two different requests gives a number that describes neither.

**2. Find the wait.** `arrived` → `prefill_start`: 03.520 − 02.020 = **1.500 s**. *Why:* the server had the request during this time but had not begun on it.

**3. Find the prompt processing.** `prefill_start` → `first_token`: 03.920 − 03.520 = **0.400 s**. *Why:* the first output token appears when the prompt has been processed, so it marks the end of prefill.

**4. Find the generation.** `first_token` → `last_token`: 05.920 − 03.920 = **2.000 s**. *Why:* the remaining 50 of the 51 tokens were produced here, one step each.

**5. Account for the rest.** The gateway held the request for 0.015 s, the hand-off to server B took 0.005 s, and the return took 0.005 s.

**6. Check the sum.** 0.015 + 0.005 + 1.500 + 0.400 + 2.000 + 0.005 = **3.925 s**, which equals 05.925 − 02.000. ✔

#### Step 3: The same request as a diagram

```mermaid
sequenceDiagram
    participant U as User app
    participant G as Gateway
    participant S as Server B scheduler
    participant P as Server B GPU
    U->>G: received 02.000
    G->>S: forwarded 02.015, arrived 02.020
    Note over S: QUEUE WAIT 1.500 s
    S->>P: prefill_start 03.520
    Note over P: PREFILL 0.400 s for 2000 prompt tokens
    P-->>U: first_token 03.920, streamed via gateway
    loop 50 decode steps, 2.000 s in total
        P-->>U: one more token
    end
    Note over U,P: last_token 05.920, completed 05.925
```

The **scheduler** is the part of the server that decides when each request starts.

| Interval | From → to | Duration | Share of total |
| --- | --- | --- | --- |
| Gateway hold | `received` → `forwarded` | 0.015 s | 0.4% |
| Hand-off | `forwarded` → `arrived` | 0.005 s | 0.1% |
| **Queue wait** | `arrived` → `prefill_start` | 1.500 s | 38.2% |
| **Prefill** | `prefill_start` → `first_token` | 0.400 s | 10.2% |
| **Decode** | `first_token` → `last_token` | 2.000 s | 51.0% |
| Return | `last_token` → `completed` | 0.005 s | 0.1% |

#### Step 4: The general rule

The **request lifecycle timestamps** are the moments a request passes from one stage to the next. Each interval is *later timestamp − earlier timestamp*. The intervals sit end to end with no overlap, so they add up to the **time in system** $W$:

$$
W = \text{gateway hold} + \text{hand-off} + \text{queue wait} + \text{prefill} + \text{decode} + \text{return}
$$

To read any request, mark three things: **where it waited**, **where the prompt was processed**, and **where tokens streamed out**.

#### Step 5: Your turn (faded example)

```json
{"ts":"14:03:10.100","source":"gateway", "req":"r-57","event":"received"}
{"ts":"14:03:10.110","source":"gateway", "req":"r-57","event":"forwarded","replica":"A"}
{"ts":"14:03:10.112","source":"server-A","req":"r-57","event":"arrived","prompt_tokens":6000}
{"ts":"14:03:10.912","source":"server-A","req":"r-57","event":"prefill_start"}
{"ts":"14:03:12.112","source":"server-A","req":"r-57","event":"first_token"}
{"ts":"14:03:13.312","source":"server-A","req":"r-57","event":"last_token","output_tokens":31}
{"ts":"14:03:13.315","source":"gateway", "req":"r-57","event":"completed","status":200}
```

Queue wait is done for you: 10.912 − 10.112 = **0.800 s**.

> [!question] Faded step A  
> Find the prefill and decode durations. How many decode steps happened after the first token?

> [!check]- Answer & Why  
> Prefill = 12.112 − 10.912 = **1.200 s**. Decode = 13.312 − 12.112 = **1.200 s**, covering **30 steps**. There are 31 output tokens, and the first one came out at the end of prefill.

> [!question] Faded step B  
> Check that all the intervals add up to the total. Is there one clear culprit?

> [!check]- Answer & Why  
> 0.010 + 0.002 + 0.800 + 1.200 + 1.200 + 0.003 = **3.215 s**, which equals 13.315 − 10.100. There is no single culprit: waiting, prefill, and decode all matter. A trace does not have to have one dominant cause.

### First-Principles Mechanism & Misconceptions

#### Why these three stages exist

**Queue wait exists because a server is finite.** Each request in progress needs its own working space in VRAM, and all of them share the same compute and memory bandwidth. When the scheduler cannot or will not take on more, a new request waits.

**Prefill is one block because the whole prompt is already known.** The server can push all prompt tokens through the model's layers together. One such run of input through the layers is called a **forward pass**.

**Decode is a drip because of the generation loop.** Token 3 cannot be computed until token 2 has been chosen. Each step is another forward pass.

This explains something odd in trace r-41. Processing 2,000 prompt tokens took 0.4 s, while generating 50 more tokens took 2.0 s. Use arithmetic intensity, in a simplified view of one request that counts only weight reads:

- **Prefill:** each weight read from memory serves 2,000 tokens, giving 2 × 2,000 = 4,000 FLOPs per weight read.
- **Decode:** each weight read serves 1 token, giving 2 FLOPs per weight read.

So decode for a single request is usually limited by memory bandwidth, and more FLOP/s alone does little for it. Prefill is usually limited by compute.

#### Boundary conditions

- On an idle server, queue wait is close to zero, though rarely exactly zero.
- Waiting can also happen **at the gateway**, before any server sees the request.
- Some servers cut a very long prompt into pieces and fit other work between them. The prefill interval then includes more than your own prompt's computation.
- Because requests share a server, other people's work can stretch your decode interval too.
- Streaming changes what the user *sees* during decode. With streaming off, the stages still happen, but nothing appears until the end.

#### Misconception 1: "The GPU starts on a request the instant it arrives"

> [!question] Predict  
> Request r-41 arrived at server B at 02.020. If this belief were true, what timestamp would `prefill_start` have?

> [!check]- Answer & Why  
> **Refute:** the belief predicts about 02.020, but the log says **03.520**, which is 1.5 s later.
>
> **Repair:** *arrived* and *started* are separate events. Look for both.
>
> Request r-33 finished 5 ms before r-41 started. **[Inference]** r-41 may have been waiting for the room that r-33 freed. The timing suggests this, but no line states the reason.

#### Misconception 2: "All latency is model computation"

> [!question] Predict  
> Suppose r-41's own prefill and decode became twice as fast, and everything else stayed the same. Does 3.925 s become about 1.96 s?

> [!check]- Answer & Why  
> **Refute:** no. Prefill drops from 0.4 to 0.2 s and decode from 2.0 to 1.0 s, saving 1.2 s. The total becomes **2.725 s**. The 1.5 s of waiting and the 0.025 s of gateway and transfer time are untouched.
>
> **Repair:** split the latency before choosing a fix.
>
> Two cautions apply. In a real system, faster computation would probably also shorten the queue, because requests ahead would finish sooner. Also, buying twice the FLOP/s does not guarantee twice the speed, since the slower limit sets the runtime.

### Contrasting Cases

All three requests below take **exactly 3.600 s** from server arrival to last token.

|  | Case A | Case B | Case C |
| --- | --- | --- | --- |
| Prompt / output tokens | 500 / 13 | 15,000 / 15 | 500 / 88 |
| Queue wait | **3.020 s** | 0.040 s | 0.020 s |
| Prefill | 0.100 s | **3.000 s** | 0.100 s |
| Decode | 0.480 s | 0.560 s | **3.480 s** |
| What the user sees | Long silence, then a quick answer | Long silence, then a quick answer | Quick start, then a long stream |
| Where to look first | Why the server could not start it | Why the prompt is so long | Why the answer is so long, or each step so slow |

A and B **look identical to the user** but have different causes. Shortening the prompt would help B a great deal and do very little for A's own prefill.

**Non-example.** This log cannot be broken down:

```json
{"ts":"09:00:00.000","source":"gateway","req":"r-9","event":"received"}
{"ts":"09:00:03.600","source":"gateway","req":"r-9","event":"completed","status":200}
```

It gives the time in system (3.6 s) and nothing about the stages inside it. A, B, and C would all produce this same pair of lines. The `200` says the request succeeded, not that it was fast or why it was slow.

### Exit Check (Unassisted Production)

Answer from memory, without scrolling up.

> [!question] 1. Mechanism recall  
> Name the three main server-side intervals and the timestamps that bound each. Why is the prompt handled in a block but the output one token at a time?

> [!check]- Answer & Why
>
> - Queue wait: `arrived` → `prefill_start`
> - Prefill: `prefill_start` → `first_token`
> - Decode: `first_token` → `last_token`
>
> All prompt tokens are known in advance, so they can be processed together. Each output token depends on the previously chosen one, so output has to be sequential.

> [!question] 2. Discrimination  
> A log shows `arrived` at 00.100 and `first_token` at 02.700, with no `prefill_start` line. A teammate says, "Prompt processing took 2.6 s." Do you agree?

> [!check]- Answer & Why  
> **No.** The 2.6 s is queue wait **plus** prefill. It could be 2.5 s of waiting and 0.1 s of prefill, or the reverse. You need the start event to separate them.

> [!question] 3. Novel transfer  
> A request shows these events, in seconds: `received` 0.000, `forwarded` 2.400, `arrived` 2.405, `prefill_start` 2.420, `first_token` 2.620, `last_token` 3.420, `completed` 3.425.
>
> A teammate proposes a faster GPU. Where did the time go, and what do you say?

> [!check]- Answer & Why
>
| Gateway hold | Hand-off | Queue wait | Prefill | Decode | Return |
| --- | --- | --- | --- | --- | --- |
| 2.400 s | 0.005 s | 0.015 s | 0.200 s | 0.800 s | 0.005 s |
>
> Total: 3.425 s. About 70% passed **at the gateway**, before any server had the request. Prefill and decode total only 1.0 s, so investigate the gateway first. The log does not say why it held the request, so do not guess a cause as fact.

> [!question] 4. Connect back to Little's Law  
> Requests arrive at an average of 6 per second. Average time in system is 3.9 s, including 1.5 s of queue wait. If queue wait falls to 0.5 s and nothing else changes, what happens to the average number of requests in flight?

> [!check]- Answer & Why  
> Before: $L = 6 \times 3.9 = 23.4$. After: $L = 6 \times 2.9 = 17.4$. The average falls by **6 requests**. Shorter waiting means each request stays in the system for less time, so fewer are present at once.

### Retention Anchors

**Primitives**

- **Lifecycle timestamps:** the moments a request moves between stages.
- **Queue wait:** arrived, but not started.
- **Prefill:** the prompt is processed, ending at the first output token.
- **Decode:** the remaining tokens come out one step at a time.

**Causal edges**

- Finite server → requests can wait.
- Prompt fully known → processed together.
- Each token depends on the last → sequential output.
- Different dominant interval → different fix.

**Refuted beliefs**

- ~~Arrival means the GPU has started.~~ Find the start event.
- ~~All latency is model computation.~~ Waiting and hand-offs count too.
- ~~The same total means the same problem.~~ Split it first.

**One-line habit:** filter to one request, mark *waited → processed → streamed*, then check that the pieces add up.
