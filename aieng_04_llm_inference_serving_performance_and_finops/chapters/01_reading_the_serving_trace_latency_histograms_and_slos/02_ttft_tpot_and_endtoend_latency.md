## TTFT, TPOT, and End-to-End Latency

### Advance Organizer

**Where you are:** Chapter 1, Reading the Serving Trace, unit ch01.it02.

**What you already have:**

- From ch01.it01, one request passes through **queue wait**, then **prefill** (the model reads the prompt and produces the first output token), then **decode** (it produces the remaining tokens one at a time).
- To rearrange an equation, do the same operation to both sides until the unknown stands alone.

**The problem this unit solves:** "The request took 13 seconds" does not say how long the user stared at a blank screen, how fast the text then flowed, or which part to fix. You will split that one duration into parts you can measure, predict and set limits on.

> [!question] Entry Prediction  
> Two servers stream their replies, sending each token as soon as it exists. (1 ms, a millisecond, is 0.001 s.)
>
> - **Server A:** first token after 0.4 s, then one token every 40 ms.
> - **Server B:** first token after 2.0 s, then one token every 10 ms.
>
> Which server shows text first? Which **finishes** first for a 20-token reply, and for a 500-token reply? Commit to all three answers and say why.

> [!check]- Answer & Why
>
> - **Shows text first:** A, at 0.4 s against 2.0 s. Reply length does not enter into it.
> - **20 tokens:** A finishes first. After the first token there are 19 more waits: A takes 0.4 + 19 × 0.040 = **1.16 s**, and B takes 2.0 + 19 × 0.010 = **2.19 s**.
> - **500 tokens:** B finishes first. A takes 0.4 + 499 × 0.040 = **20.36 s**, and B takes 2.0 + 499 × 0.010 = **6.99 s**.
>
> **Why:** the initial wait is paid once, while the per-token wait is paid again for each further token. Short replies are dominated by the first cost, long replies by the second.

### Concrete-to-Abstract Model

#### 1. One trace

A **trace** is a timestamped list of what happened to one request. The **gateway** is the front-door program that receives requests and passes them to model servers.

```text
t (s)   where     event
0.000   gateway   request arrived (prompt: 1200 tokens)
0.500   server    left the queue, prefill started
0.800   gateway   sent output token 1
0.822   gateway   sent output token 2
0.851   gateway   sent output token 3
0.874   gateway   sent output token 4
0.900   gateway   sent output token 5 (last)
```

Three numbers summarize it:

| Name | Plain meaning | From this trace |
| --- | --- | --- |
| **TTFT**, time to first token | Arrival until the first output token | 0.800 s |
| **TPOT**, time per output token | **Average** wait for each token *after* the first | (0.900 − 0.800) ÷ 4 = 0.025 s = 25 ms |
| **E2E**, end-to-end latency | Arrival until the last token | 0.900 s |

These are measured at the gateway. The user's screen receives each token somewhat later because of network travel.

#### 2. The picture

```mermaid
flowchart LR
    A["Request arrives<br/>t = 0.000 s"] -->|"queue wait 500 ms"| B["Prefill starts<br/>t = 0.500 s"]
    B -->|"prefill 300 ms"| C["Token 1<br/>t = 0.800 s"]
    C -->|"gap 22 ms"| D["Token 2"]
    D -->|"gap 29 ms"| E["Token 3"]
    E -->|"gap 23 ms"| F["Token 4"]
    F -->|"gap 26 ms"| G["Token 5, last<br/>t = 0.900 s"]
```

Everything up to token 1 is TTFT. Everything after it is a set of gaps.

Notice that **5 tokens have only 4 gaps**, just as 5 fence posts have 4 spaces between them. The gaps are uneven (22, 29, 23, 26 ms), and TPOT is their average: 100 ms ÷ 4 = 25 ms.

#### 3. The identity

Let $N$ be the number of output tokens. The reply takes the first wait, plus $N-1$ gaps of average size TPOT:

$$
\text{E2E} = \text{TTFT} + (N-1)\times \text{TPOT}
$$

Check it on the trace: $0.800 + 4 \times 0.025 = 0.900$ s.

This holds **exactly** for a completed reply with at least two tokens, because TPOT is defined as $(\text{E2E}-\text{TTFT})/(N-1)$. When you plug in a TPOT measured on *other* requests to forecast a new one, the result is an **estimate**.

#### 4. What moves each part

| Change | Main effect |
| --- | --- |
| Longer queue wait before the first token | TTFT rises |
| Longer prompt, so more prefill work | TTFT rises |
| Slower decode steps | TPOT rises |
| A pause in the middle of the reply | TPOT rises |
| Longer reply | More gaps, so E2E rises |

These are the direct effects. On a busy server, one change can spill into another.

Two cautions:

- **An average hides a single stall.** One 2 s freeze spread over 499 gaps adds only about 4 ms to TPOT, although the user sees the text stop.
- **Tool definitions differ.** A tool may report "time per token" as E2E ÷ $N$, which mixes the first wait back in. Read the definition before comparing numbers.

### Worked -> Faded Practice + Misconception Repair

#### Worked example 1: predict E2E

**Given:** TTFT = 0.8 s, TPOT = 25 ms, reply of 500 tokens.

| Step | Work | Why |
| --- | --- | --- |
| 1. Match units | 25 ms = 0.025 s | Seconds cannot be added to milliseconds. |
| 2. Count gaps | 500 − 1 = 499 | Token 1 is already covered by TTFT. |
| 3. Time after token 1 | 499 × 0.025 = 12.475 s | Each gap costs TPOT on average. |
| 4. Add the first wait | 0.8 + 12.475 = **13.275 s ≈ 13.3 s** | E2E starts at arrival, not at token 1. |

#### Worked example 2: solve for the largest TPOT

**Given:** the same request must finish within 10 s. How slow may each token be?

| Step | Work | Why |
| --- | --- | --- |
| 1. Write the limit | 0.8 + 499 × TPOT ≤ 10 | E2E must not pass the deadline. |
| 2. Remove TTFT | 499 × TPOT ≤ 9.2 | The first wait uses up part of the deadline. |
| 3. Share among gaps | TPOT ≤ 9.2 ÷ 499 = 0.018437… s | Only 499 waits remain to be paid for. |
| 4. Round **down** | TPOT ≤ **18.4 ms** | Rounding up to 18.5 ms gives 10.03 s, which is late. |

So at 25 ms this request misses the deadline. If TTFT alone were 10 s or more, no positive TPOT could meet it.

> [!question] Faded Step: finish the analysis  
> A trace shows arrival at t = 2.000 s, token 1 at t = 3.200 s, and token 201 (the last) at t = 9.200 s.
>
> Given: TTFT = 3.200 − 2.000 = 1.200 s.
>
> Find:
>
> 1. The number of gaps.
> 2. TPOT.
> 3. E2E.
> 4. The largest TPOT that would meet a 5 s E2E deadline, with the same TTFT and length.

> [!check]- Answer & Why
>
> 1. **200 gaps**, because 201 tokens have one fewer space between them.
> 2. **TPOT = (9.200 − 3.200) ÷ 200 = 30 ms.** Only time after token 1 counts.
> 3. **E2E = 9.200 − 2.000 = 7.200 s.** It is not 9.2 s, because this request's clock starts at its arrival, t = 2.000.
> 4. **TPOT ≤ (5 − 1.2) ÷ 200 = 19 ms.** Subtract the wait already spent, then divide what is left among the gaps.

#### Misconception 1: "TPOT includes the wait for the first token"

It does not. Using the first trace, the correct value is 100 ms ÷ 4 = **25 ms**. Dividing all 900 ms by 5 tokens gives 180 ms.

Keep TTFT at 0.8 s and every gap at 25 ms, then change only the reply length:

| Output tokens | Correct TPOT | E2E ÷ N |
| --- | --- | --- |
| 5 | 25 ms | 180 ms |
| 50 | 25 ms | 40.5 ms |
| 500 | 25 ms | 26.55 ms |

The server behaves the same after token 1 in all three rows. The wrong figure changes only because the first wait is spread over more tokens.

#### Misconception 2: "Fast token generation means the user sees text quickly"

Two 200-token replies both finish at 8 s:

|  | Request P | Request Q |
| --- | --- | --- |
| TTFT (blank screen) | 0.5 s | 6.0 s |
| TPOT | 7.5 ÷ 199 ≈ 37.7 ms | 2.0 ÷ 199 ≈ 10.1 ms |
| E2E | 8 s | 8 s |
| Tokens ÷ E2E | 25 per second | 25 per second |

Q generates far faster once it starts, yet its user waits **12 times longer** to see anything. The identical average of 25 tokens per second cannot tell these two experiences apart.

TTFT and TPOT describe different waits, so report and limit both. If streaming is turned off, the user sees nothing until E2E, however small TTFT is inside the server.

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> A team cuts its replies from 500 tokens to 250. Later, the queue wait grows by 1 s. For each change separately, say what happens to TTFT, TPOT and E2E, and why. Assume everything else stays fixed.

> [!check]- Answer & Why
>
> - **Shorter reply:** TTFT and TPOT stay the same. E2E falls by 250 × TPOT, because 250 gaps disappear. The first token is produced before the reply's final length matters.
> - **Longer queue wait:** TTFT rises by 1 s and E2E rises by 1 s. TPOT stays the same, because the added wait happens before token 1 and so lies in none of the gaps.

> [!question] Novel application: the support chat  
> A support chat must show its first token within **1.5 s** and finish a **301-token** reply within **9 s**. You measure a queue wait of 0.9 s, prefill of 0.4 s and TPOT of 30 ms.
>
> 1. Which limits are met?
> 2. Would removing the queue wait entirely fix any failure?
> 3. Keeping TTFT as measured, find the largest TPOT that works.
> 4. Alternatively, keeping TPOT at 30 ms, find the longest reply that works.

> [!check]- Answer & Why
>
> 1. TTFT = 0.9 + 0.4 = **1.3 s**, which passes. E2E = 1.3 + 300 × 0.030 = **10.3 s**, which fails.
> 2. **No.** E2E would be 0.4 + 9.0 = **9.4 s**, still late. Most of the time is in the gaps, so fixing only the queue is not enough.
> 3. TPOT ≤ (9 − 1.3) ÷ 300 = 25.67 ms, so **25.6 ms** when rounded down to one decimal.
> 4. Gaps ≤ 7.7 ÷ 0.030 = 256.7, so 256 whole gaps, which is **257 tokens**. Add 1 to turn gaps back into tokens.

### Retention Anchors

**Core primitives**

- **TTFT:** arrival to first token. It includes queue wait and prefill.
- **TPOT:** average gap between output tokens after the first.
- **Identity:** E2E = TTFT + (N − 1) × TPOT.

**Causal edges**

- Longer wait or prefill → higher TTFT → higher E2E.
- Slower decode or mid-reply pauses → higher TPOT → higher E2E.
- Longer reply → more gaps → higher E2E.

**Solving for a limit**

- Largest TPOT = (deadline − TTFT) ÷ (N − 1). Round down.

**Boundary conditions**

- With N = 1, E2E = TTFT and TPOT is undefined.
- If TTFT already exceeds the deadline, faster decoding cannot rescue the request.
- An average TPOT can hide a visible stall.
- Always check where the timing was taken and how the tool defines each name.

**Next:** ch01.it03 turns these definitions into a trace parser.
