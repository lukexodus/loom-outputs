## Why Logging Everything Backfires

### Advance Organizer

You can now write events as key-value records, tag them with a request ID, and find one bad request using fields with many distinct values, such as user or build IDs (high cardinality). This unit asks what it costs to write those events, and what happens when you write too many.

One refresher from the queue cases: when items arrive faster than a consumer can handle them, a queue grows, and a bounded queue (one with a size limit) must eventually make the producer wait or throw items away. **Your logs travel through exactly such a queue.**

Terms used below:

| Term | Plain meaning |
| --- | --- |
| **Log line** | One event written out. In this unit, one line = one event. |
| **Log pipeline** | The path from your program to the place where you search. |
| **Buffer** | A holding area for lines not yet sent on. It is a queue. |
| **Shipper** | A small program that picks lines out of the buffer and sends them to the store. |
| **Store** | The system that keeps lines and answers your searches. |
| **Backlog** | Lines waiting in the buffer. |
| **KB, MB, GB** | Thousand, million, billion bytes. |

> [!question] Entry Prediction  
> A service writes 8 log lines per request. After a confusing bug, the team raises this to 40. The pipeline can carry 15 MB per second, and the new setup produces only 10 MB per second, so the week goes smoothly. Then a retry storm hits.
>
> Will the team have **more** or **less** usable evidence than before the change? Write down your answer and one reason.

> [!check]- Answer & Why  
> **Less usable evidence.** The storm multiplies the number of attempts, and failing attempts often write extra lines. Output jumps far past 15 MB per second, so lines queue up, arrive late, and are eventually lost (or the service slows down while waiting to write them). The calm week tested only the calm rate.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the Friday night trace

A ticket checkout service handles 500 requests per second. After a hard-to-find bug, the team adds lines "at every step", going from 8 to 40 lines per request. Each line is about 500 bytes.

| Time | What happens |
| --- | --- |
| All week | 40 lines per request. Searches are instant. Nobody complains. |
| 20:00:00 | The payment dependency (a service that checkout calls) slows down. |
| 20:00:20 | Clients time out and retry. Arrivals reach 1,500 attempts per second. Each failing attempt writes 50 lines. |
| 20:02:20 | The log buffer is full. New lines are being thrown away. |
| 20:06:00 | An engineer searches for one customer's request ID. The newest lines on screen are about 3 minutes old, and many steps are missing. |

The engineer sees "calling payment" but no line saying what came back. Did the call hang, or was that line thrown away? **The screen cannot tell you.** A lost line looks exactly like a step that never happened.

#### Representational: where the lines go

```mermaid
flowchart LR
    R["Attempts arrive, retries included"] --> S["Service writes n lines of s bytes each"]
    S --> B["Buffer of size B"]
    B --> H["Shipper and store take at most C bytes per second"]
    H --> Q["Your search"]
    B -->|"full, writer waits"| W["Requests slow down"]
    B -->|"full, lines discarded"| D["Holes in the evidence"]
    B -->|"buffer has no size limit"| M["Memory grows until out-of-memory kill"]
    W -->|"client timeouts cause retries"| R
```

#### Worked example: do the arithmetic

**Step 1. Bytes per second.** Multiply the three things that create bytes. *Why multiply:* every request makes several lines, and every line has a size.

$$
500 \times 40 \times 500 = 10{,}000{,}000 \text{ bytes/s} = 10 \text{ MB/s}
$$

**Step 2. Bytes per day.** A day has 86,400 seconds. *Why:* storage and bills accumulate all day.

$$
10 \text{ MB/s} \times 86{,}400 = 864{,}000 \text{ MB} = 864 \text{ GB per day}
$$

The old 8-line version produced 172.8 GB per day. At a made-up price of $0.50 per GB, that is about $2,592 per 30 days before and $12,960 after.

**Step 3. The storm rate.** Redo Step 1 with storm values. *Why:* the pipeline must survive the moment you need it, and that is not the average moment.

$$
1{,}500 \times 50 \times 500 = 37.5 \text{ MB/s}
$$

**Step 4. Time until the buffer is full.** The buffer holds 2,700 MB. It fills only with the *excess* over what the pipeline carries away.

$$
\frac{2{,}700 \text{ MB}}{37.5 - 15 \text{ MB/s}} = 120 \text{ s}
$$

**Step 5. Delay.** A line that joins a full buffer waits for everything ahead of it (first in, first out).

$$
\frac{2{,}700 \text{ MB}}{15 \text{ MB/s}} = 180 \text{ s} = 3 \text{ minutes}
$$

**Step 6. Loss.** Once full, 37.5 MB arrive each second and only 15 MB leave.

$$
\frac{37.5 - 15}{37.5} = 60\% \text{ of new lines lost}
$$

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 290" role="img" aria-label="Log output rises above pipeline capacity during a storm, first filling the buffer and then overflowing it">  
<title>Excess above capacity becomes backlog, then loss (svg_diagram)</title>  
<text x="320" y="16" text-anchor="middle" fill="currentColor" font-size="13" font-weight="bold">Excess over capacity: backlog, then loss (svg_diagram)</text>  
<rect x="180" y="43.75" width="100" height="123.75" fill="`#e8a33d`" fill-opacity="0.35" />  
<rect x="280" y="43.75" width="200" height="123.75" fill="`#d9534f`" fill-opacity="0.35" />  
<path d="M60 30 V250 H610" fill="none" stroke="`#888888`" />  
<path d="M60 195 H180 V43.75 H480 V195 H610" fill="none" stroke="`#3b82c4`" stroke-width="3" />  
<path d="M60 167.5 H610" fill="none" stroke="`#888888`" stroke-width="2" stroke-dasharray="6 4" />  
<g fill="currentColor" font-size="12">  
<text x="54" y="48" text-anchor="end">37.5</text>  
<text x="54" y="170" text-anchor="end">15</text>  
<text x="54" y="199" text-anchor="end">10</text>  
<text x="54" y="254" text-anchor="end">0</text>  
<text x="14" y="30">MB/s</text>  
<text x="68" y="160">capacity C</text>  
<text x="68" y="214">output P (calm)</text>  
<text x="380" y="36" text-anchor="middle">output P (storm)</text>  
<text x="230" y="100" text-anchor="middle">buffer</text>  
<text x="230" y="116" text-anchor="middle">filling</text>  
<text x="380" y="100" text-anchor="middle">buffer full:</text>  
<text x="380" y="116" text-anchor="middle">excess is lost</text>  
<text x="548" y="134" text-anchor="middle">backlog still</text>  
<text x="548" y="150" text-anchor="middle">draining</text>  
<text x="180" y="270" text-anchor="middle">storm starts</text>  
<text x="280" y="270" text-anchor="middle">full (+120 s)</text>  
<text x="480" y="270" text-anchor="middle">storm ends</text>  
</g>  
</svg>

Even after the storm ends, trouble continues. Output returns to 10 MB/s, leaving only 5 MB/s of spare capacity to clear 2,700 MB. That takes 540 seconds, or **9 more minutes** of late evidence.

#### Abstract: the invariant

Let $\lambda$ be the arrival rate (attempts per second), $n$ the lines per attempt, $s$ the bytes per line, $C$ the pipeline capacity and $B$ the buffer size.

$$
P = \lambda \times n \times s \qquad \text{bytes per day} = P \times 86{,}400 \text{ (at a steady rate)}
$$

| Condition | What you get |
| --- | --- |
| $P \le C$ | No backlog builds. |
| $P > C$, buffer not yet full | Lines arrive late. An empty buffer fills after $B / (P - C)$ seconds. |
| $P > C$, buffer full, lines discarded | A fraction $(P - C)/P$ of new lines is lost. |
| $P > C$, buffer full, writers wait | Nothing is discarded, but requests slow down. |

> **Rule:** size your logging for the incident rate, because that is when $\lambda$ and $n$ both rise.

---

### First-Principles Mechanism & Misconceptions

#### Signal and noise

A line is **signal** if it helps answer a question you actually need answered. It is **noise** if it does not, yet you still pay to build it, move it, store it and read past it.

Filtering by field can hide noise from your screen. It cannot remove noise from the pipeline, because **you filter when reading, but you pay when writing.**

#### Misconception 1: "Logging everything improves debuggability"

**Predict.** "More lines means a better chance the answer is in there."

**Refute.** Compare the two designs during the same storm. Suppose the old 8-line design writes 10 lines per failing attempt:

| During the storm | 8-line design | 40-line design |
| --- | --- | --- |
| Output | $1{,}500 \times 10 \times 500 = 7.5$ MB/s | 37.5 MB/s |
| Lines lost once full | none | 60% |
| Delay at worst | no backlog | 3 minutes |
| Chance a given key line survives | 100% | 40% |
| Chance two given lines both survive | 100% | about 16% |

The last row assumes each line is lost independently; real losses often come in clumps. The verbose design does deliver more bytes, but each request's story is full of holes, and it is late.

**Repair.** Debuggability depends on whether the lines that answer your question **arrive, completely and in time**. The number written is not the measure.

#### Misconception 2: "Adding log lines has no effect on the service itself"

**Predict.** "Logging just records what happens. It is a bystander."

**Refute.** Writing a line uses processor time, memory and disk or network capacity. Some programs write **synchronously**: the request waits until the write finishes.

- Calm: 40 writes at 0.05 ms each add 2 ms.
- Buffer full: if each of 50 writes now waits 5 ms for room, they add 250 ms.
- A request that normally takes 120 ms now takes 370 ms, past a 300 ms client timeout. The client retries, which writes more lines. This is a self-feeding loop.

Writing **asynchronously** (putting the line in a memory queue and moving on) avoids the wait only while the queue has room. When it fills, the program must wait, discard lines, or keep growing until it hits its memory limit.

**Repair.** Logging is part of the service's workload. Budget it like any other work on the request path.

#### Question-driven instrumentation

**Instrumentation** is the code you add so a program reports what it is doing. **Question-driven instrumentation** means adding it only for a reason you can state. Before adding a line, answer three things:

1. **What question does it answer?** "In case we need it" is not a question.
2. **What would you do differently** depending on the answer?
3. **What does it cost at incident rate**, using $\lambda \times n \times s$?

**Boundary condition: you cannot foresee every question.** That is why identifiers such as request ID and build ID matter: they let you slice existing events in ways you did not plan. Keeping rich context is compatible with writing few lines.

**Boundary condition: high cardinality is not high volume.** Cardinality counts *distinct values*. Volume counts *bytes*. Adding a 20-byte `build_id` to each of 8 lines adds $500 \times 8 \times 20 = 0.08$ MB/s, a 4% increase. Adding 10 new lines of 500 bytes adds 2.5 MB/s, a 125% increase. (Some stores charge extra to index fields with many distinct values. That depends on the store's design.)

---

### Contrasting Cases

All use the checkout service at 500 requests per second.

| Proposed change | Question it answers | Added volume | Verdict |
| --- | --- | --- | --- |
| Add `build_id` to existing events | "Did this start with the new build?" | 0.08 MB/s | **Good.** Cheap, and useful for many questions. |
| One line per payment retry, with `request_id` and `attempt` | "Which requests retried, and how often?" | Small when calm, large in a storm | **Good, with a budget.** Calculate it at storm rate. |
| "Entering" and "leaving" lines for each of 30 cart items | None stated | $500 \times 60 \times 500 = 15$ MB/s | **Non-example.** It alone fills the whole pipeline. |
| Full 20 KB product catalogue response on every request | "What if the catalogue is wrong?" (vague) | $500 \times 1 \times 20{,}000 = 10$ MB/s | **Non-example.** Only one line, but a huge one. |
| A line for each health probe (20 instances, one probe every 5 s) | None, when probes pass | 4 lines/s, about 2 KB/s | **Noise, but cheap.** It clutters searches without threatening the pipeline. |

The last two rows show that line count, byte volume and usefulness are three different things. Check each one.

#### Faded example: your turn on the later steps

A search service handles 200 requests per second, writing 10 lines of 800 bytes each. The pipeline carries 8 MB/s and the buffer holds 1,200 MB, discarding new lines when full. In a storm, arrivals reach 600 per second and each attempt writes 25 lines.

- **Step 1 (done).** Calm output is $200 \times 10 \times 800 = 1.6$ MB/s.
- **Step 2 (done).** Per day that is $1.6 \times 86{,}400 = 138{,}240$ MB, about 138 GB.

> [!question] Complete steps 3 to 6  
> 3. What is the storm output?  
> 4. How long until the buffer is full?  
> 5. What delay and loss apply once it is full?  
> 6. If the storm lasts only 4 minutes, is anything lost?

> [!check]- Answer & Why  
> 3. $600 \times 25 \times 800 = 12$ MB/s. All inputs use storm values.  
> 4. $1{,}200 / (12 - 8) = 300$ s. Only the excess fills the buffer.  
> 5. Delay is $1{,}200 / 8 = 150$ s. Loss is $4 / 12$, about 33%. Delay depends on how much is ahead of you and how fast it leaves.  
> 6. **Nothing is lost**, because 240 s is less than 300 s. Lines are still late: the backlog reaches $4 \times 240 = 960$ MB, so a line written at that moment waits $960 / 8 = 120$ s. A buffer absorbs a short burst, but it cannot absorb a lasting excess.

---

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> Without looking back, explain why logging that works well all week can fail during an incident.

> [!check]- Answer & Why  
> Output is arrival rate × lines per attempt × bytes per line. In an incident, retries raise the arrival rate and failing paths often raise lines per attempt, so the two multiply. Once output exceeds capacity, a backlog grows and evidence is delayed. When the buffer fills, lines are discarded, writers wait, or memory grows. A calm week never exercises this.

> [!question] 2. Discrimination  
> Which of these meaningfully raises log volume on a busy service?  
> (a) Adding `user_id` (200,000 distinct values) to each existing event.  
> (b) Adding one line inside a loop that runs 100 times per request.  
> (c) Adding one line at startup that records the configuration version.

> [!check]- Answer & Why  
> **Only (b).** It adds 100 whole lines to every request. (a) has high cardinality but adds only a few bytes to lines that already exist. (c) is written once per process start, so it does not grow with traffic (unless the process is stuck restarting, and even then it is one line per restart).

> [!question] 3. Novel transfer  
> A thumbnail worker takes jobs from a queue at 50 jobs per second. Each job has 200 chunks, and the worker writes one 400-byte line per chunk. The pipeline carries 5 MB/s. Lines wait in an unlimited memory queue, and the process has 420 MB of free memory. After an outage, the worker catches up at 150 jobs per second.
>
> Find the normal bytes per day, predict what happens during catch-up, and propose a change.

> [!check]- Answer & Why  
> **Normal:** $50 \times 200 \times 400 = 4$ MB/s, or $4 \times 86{,}400 = 345{,}600$ MB (about 346 GB) per day. It is under capacity, so it looks healthy.
>
> **Catch-up:** output is 12 MB/s, an excess of 7 MB/s. Taking each waiting line to occupy about its own size, memory runs out in $420 / 7 = 60$ s. The process is out-of-memory killed, and the lines still in memory die with it, which includes the last moments before the crash. The job backlog remains after restart, so this becomes a crash-restart loop.
>
> **Change:** write one line per finished job with `job_id` and the number of chunks processed. At catch-up that is $150 \times 400 = 0.06$ MB/s. Add chunk lines only for a stated question, and give the memory queue a size limit so logging cannot kill the worker.

> [!question] 4. Spiral link: the retry storm  
> Checkout writes its logs synchronously. Label the trigger, the amplifiers and the symptom, cite lines as evidence, and name one observation that would disprove "logging amplified this".
>
| Line | Time | Observation |
| --- | --- | --- |
| L1 | 10:00:00 | Payment dependency latency rises |
| L2 | 10:00:20 | Checkout arrivals go from 500 to 1,500 per second |
| L3 | 10:01:10 | Log buffer about 40% full |
| L4 | 10:02:20 | Log buffer full; time per log write goes from 0.05 ms to 5 ms |
| L5 | 10:02:30 | Checkout p99 latency jumps from 280 ms to 600 ms (client timeout is 300 ms) |
| L6 | 10:02:40 | Arrivals go from 1,500 to 2,100 per second |

> [!check]- Answer & Why
>
> - **Trigger:** the payment slowdown (L1). It starts the chain.
> - **Amplifiers:** client retries (L2), then blocking log writes (L4), which push latency past the client timeout (L5) and draw further retries (L6).
> - **Symptom:** slow checkout requests (L5).
> - **Hypothesis:** the full buffer makes writers wait, and the waiting causes new timeouts.
> - **Disconfirming observation:** p99 rose to 600 ms *before* the buffer filled, or write time stayed near 0.05 ms while p99 rose. A canary instance writing far fewer lines, with room in its buffer, but showing the same latency jump would also count against it.
>
> Note that L3 was a warning about 70 seconds before the buffer filled.

---

### Retention Anchors

**Primitives**

- Output: $P = \lambda \times n \times s$
- Per day: $P \times 86{,}400$
- Time to fill an empty buffer: $B / (P - C)$
- Wait behind a backlog: backlog $/ C$
- Loss with a full, discarding buffer: $(P - C)/P$

**Causal edges**

- Retries raise $\lambda$ → output rises → backlog → late evidence.
- Full buffer → discarded lines (holes), waiting writers (latency) or memory growth (out-of-memory kill).
- Waiting writers → client timeouts → more retries → more lines.

**Refuted**

- ~~Logging everything improves debuggability.~~ What helps is the right lines arriving whole and on time.
- ~~Log lines have no effect on the service.~~ They are work, and they can become an amplifier.

**One habit:** before adding a line, state its question, the action it informs, and its cost at incident rate.
