## Derive Little's Law by Counting

### Advance Organizer

**Where you are:** Chapter 5 is about queues. This unit gives you one equation that connects how fast requests come in, how long each one stays, and how many are inside at once.

**Two refreshers:**

- **Rearranging an equation:** if $a = b \times c$, then $b = a / c$ and $c = a / b$.
- **ch05.it01, the OOM autopsy:** when arrival rate exceeds service rate, backlog accumulates, and each queued item costs memory until the process can be OOM-killed.

**From ch00.it01:** *latency* is the time one request takes, and *throughput* is the number of requests completed per unit of time. Here you connect the two.

**Problem solved:** a service's memory is climbing and requests are slow. You know two of the three numbers and need the third.

> [!question] Entry Prediction  
> Requests keep arriving at the same rate, but the service slows down, so each request now stays inside **twice as long** on average. What happens to the average number of requests inside?
>
> (a) Nothing, because it depends only on arrivals.  
> (b) It doubles.  
> (c) You cannot say without knowing the arrival pattern.
>
> Commit to one, with a reason.

> [!check]- Answer & Why  
> **(b).** Each request now occupies the service for twice as long, so the total "request time" piled into the same observation period doubles. Spread over that period, the average number present doubles.
>
> (a) misses that a request stays counted until it leaves. (c) is unnecessary because the counting below never uses the arrival pattern.

### Concrete-to-Abstract Model

#### Concrete: a slow handler

A handler takes one global mutex and holds it for 4 ms per request. Requests arrive 1 ms apart, and a convoy forms.

```text
t (ms)   event       lock
0        A arrives   A takes it
1        B arrives   B waits
2        C arrives   C waits
3        D arrives   D waits
4        A leaves    B takes it
8        B leaves    C takes it
12       C leaves    D takes it
16       D leaves    free
20       observation window closes
```

A request is **in the system** from the moment it arrives until it leaves, whether it is waiting or being worked on. The **system** is whatever box you choose to draw. Here it is the whole handler.

#### Representational: draw the time

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 350" role="img" font-family="sans-serif" font-size="12">  
<title>Request timeline and in-system count (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="350" fill="`#ffffff`" />  
<text x="80" y="22" font-size="14" fill="`#111111`">Rows: each request's time inside (svg_diagram)</text>  
<rect x="80" y="34" width="100" height="20" fill="`#b9d7f5`" stroke="`#1f4e79`" />  
<rect x="105" y="60" width="175" height="20" fill="`#b9d7f5`" stroke="`#1f4e79`" />  
<rect x="130" y="86" width="250" height="20" fill="`#b9d7f5`" stroke="`#1f4e79`" />  
<rect x="155" y="112" width="325" height="20" fill="`#b9d7f5`" stroke="`#1f4e79`" />  
<text x="88" y="48" fill="`#111111`">A: 4 ms</text>  
<text x="113" y="74" fill="`#111111`">B: 7 ms</text>  
<text x="138" y="100" fill="`#111111`">C: 10 ms</text>  
<text x="163" y="126" fill="`#111111`">D: 13 ms</text>  
<text x="80" y="160" font-size="14" fill="`#111111`">Columns: how many are inside at each moment</text>  
<polygon points="80,300 80,270 105,270 105,240 130,240 130,210 155,210 155,180 180,180 180,210 280,210 280,240 380,240 380,270 480,270 480,300" fill="`#b9d7f5`" stroke="`#1f4e79`" />  
<line x1="80" y1="300" x2="580" y2="300" stroke="`#111111`" />  
<line x1="80" y1="175" x2="80" y2="300" stroke="`#111111`" />  
<line x1="80" y1="249" x2="580" y2="249" stroke="`#b00020`" stroke-width="2" stroke-dasharray="6 4" />  
<text x="490" y="242" fill="`#b00020`">average = 1.7</text>  
<text x="300" y="205" fill="`#111111`">shaded area = 34 request·ms</text>  
<g fill="`#111111`" text-anchor="middle">  
<text x="66" y="274">1</text><text x="66" y="244">2</text><text x="66" y="214">3</text><text x="66" y="184">4</text>  
<text x="80" y="316">0</text><text x="180" y="316">4</text><text x="280" y="316">8</text><text x="380" y="316">12</text><text x="480" y="316">16</text><text x="580" y="316">20</text>  
<text x="330" y="338">time (ms)</text>  
</g>  
</svg>

One **request·ms** means one request spending one millisecond inside. Count the total two ways:

- **By rows:** $4 + 7 + 10 + 13 = 34$ request·ms.
- **By columns:** $(1+2+3+4)\times 1 + (3+2+1)\times 4 + 0 \times 4 = 34$ request·ms.

They must match, because both measure the same shaded time.

#### Abstract: name the averages

| Symbol | Name | Meaning | In the trace |
| --- | --- | --- | --- |
| $\lambda$ ("lambda") | arrival rate | arrivals ÷ window length | $4 / 20\text{ ms} = 200$ per second |
| $W$ | **average time in system** | total request time ÷ number of requests | $34 / 4 = 8.5$ ms |
| $L$ | **average items in system** | total request time ÷ window length | $34 / 20 = 1.7$ |

$L$ is an average **over time**: a count that lasts 4 ms weighs four times as much as one that lasts 1 ms.

Let $n$ be the number of requests, $T$ the window length and $S$ the total request time:

$$
L = \frac{S}{T} = \frac{n}{T} \times \frac{S}{n} = \lambda \times W
$$

This is **Little's Law: $L = \lambda W$**. Check it: $200\text{ per second} \times 0.0085\text{ s} = 1.7$.

```mermaid
flowchart TD
    S["Total request time S"]
    R["Count by rows: S = n times W"]
    C["Count by columns: S = L times T"]
    E["Same area: L times T = n times W"]
    F["Divide by T: L = (n / T) times W"]
    G["L = lambda times W"]
    S --> R
    S --> C
    R --> E
    C --> E
    E --> F
    F --> G
```

**The invariant:** for one box and one window that starts and ends empty, rows and columns add to the same total. The derivation used no assumption about arrival spacing, service order or number of threads.

### Worked → Faded Practice + Misconception Repair

#### Worked example: find the unknown, then estimate memory

A backend's metrics over five steady minutes show **600 requests in flight** on average (arrived, not yet finished) and **3,000 completions per second**, with no errors. Each in-flight request holds 256 KiB of buffers. How long does a request stay, on average?

| Step | Work | Why |
| --- | --- | --- |
| 1. Draw the box | Whole backend, arrival to response | All three quantities must describe the same box |
| 2. Check the window | In-flight count is level, not climbing | What arrives is then leaving, so completion rate can stand in for $\lambda$ |
| 3. List knowns | $L = 600$, $\lambda = 3000$ per second | Both must be averages over the same window |
| 4. Rearrange | $W = L/\lambda = 600/3000 = 0.2$ s | $W$ is the only unknown |
| 5. Interpret | $600 \times 256\text{ KiB} = 150$ MiB of buffers | $L$ times memory per item gives average memory held |

Now a database call slows and $W$ rises to 2 s. Suppose arrivals and completions both settle again at 3,000 per second. Then $L = 3000 \times 2 = 6000$, and buffers take $1500$ MiB. Traffic did not change, yet buffer memory grew tenfold.

#### Faded example: more connections against one lock

A server's throughput is lock-bound at **500 requests per second**. A closed-loop load generator holds 64 connections, and each sends its next request the instant a reply arrives.

- **Step 1 (given):** every connection always has one request outstanding, so $L \approx 64$, taking the box to include everything from send to reply.
- **Step 2 (given):** $\lambda = 500$ per second.

> [!question] Your steps  
> **Step 3:** find $W$.  
> **Step 4:** you raise the load to 256 connections and add worker threads. The lock still limits throughput to 500 per second. Find the new $W$. What did the extra concurrency buy?

> [!check]- Answer & Why  
> **Step 3:** $W = 64/500 = 0.128$ s $= 128$ ms.
>
> **Step 4:** $W = 256/500 = 0.512$ s $= 512$ ms. It bought no throughput. Only one thread can be inside the critical section at a time, so the extra requests just wait, and each stays four times as long.
>
> If added contention overhead lowered throughput below 500 per second, $W$ would be even larger.

#### Misconception 1: "Latency and in-flight count are unrelated"

They are tied together through $\lambda$. At a fixed rate, doubling average latency doubles the average number in flight, as the examples above show.

The equation does **not** say which one caused the other, or why. $L$ can rise because $W$ rose or because $\lambda$ rose. Finding the reason still takes evidence, such as an off-CPU profile.

#### Misconception 2: "It only works for one special arrival pattern"

Keep four requests, 4 ms of locked work each and a 20 ms window. Change only when they arrive.

> [!question] Predict before opening  
> All four arrive at $t = 0$. Find $W$ and $L$. Does $L = \lambda W$ still hold?

> [!check]- Answer & Why  
> They leave at 4, 8, 12 and 16 ms, so $W = 40/4 = 10$ ms. Counting by columns, $L = (4+3+2+1)\times 4 / 20 = 2.0$.
>
> $\lambda W = 0.2\text{ per ms} \times 10\text{ ms} = 2.0$. It holds, because rows and columns still measure the same area.

| Arrival times (ms) | $\lambda$ (per ms) | $W$ (ms) | $L$ | $\lambda W$ |
| --- | --- | --- | --- | --- |
| 0, 5, 10, 15 | 0.2 | 4.0 | 0.8 | 0.8 |
| 0, 1, 2, 3 | 0.2 | 8.5 | 1.7 | 1.7 |
| 0, 0, 0, 0 | 0.2 | 10.0 | 2.0 | 2.0 |

The pattern changes $W$ and $L$. It does not break the relation between them.

#### Move the box

The law works for any part of the system, as long as all three quantities use that part. In the original trace:

| Box | $W$ | $L = \lambda W$ | Meaning |
| --- | --- | --- | --- |
| Waiting for the lock | $(0+3+6+9)/4 = 4.5$ ms | 0.9 | average number waiting |
| Holding the lock | 4 ms | 0.8 | fraction of time the lock is busy: its utilization |
| Whole handler | 8.5 ms | 1.7 | $0.9 + 0.8$ |

#### Where you can go wrong

- **Using a percentile as $W$.** Suppose 90% of requests take 10 ms and 10% take 1,000 ms. The mean is 109 ms, but the median is 10 ms. At 200 per second, $L = 21.8$. Using the median would give 2.
- **Mixing boxes.** Server-side latency with a client-side in-flight count describes two different things.
- **Ignoring growth.** If arrivals stay above completions, backlog keeps climbing and there are no settled long-run averages to plug in. Use the accumulating-backlog calculation from ch05.it01.
- **Cutting requests at the window edges.** The identity is exact when the window starts and ends empty. Otherwise it is a good approximation when the window is much longer than $W$ and the backlog is not trending.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A teammate says: "Our requests arrive unevenly and finish out of order, so Little's Law cannot apply." Answer them without quoting the formula as your reason.

> [!check]- Answer & Why  
> Picture one bar per request, lasting from arrival to departure. Adding the bar lengths gives total request time. Adding the number of bars present at each instant gives the same total, because it is the same set of bars sliced the other way.
>
> Uneven arrivals move the bars, and out-of-order completion changes their lengths. Neither makes the two sums disagree. Dividing that one total by the number of requests gives $W$, and dividing it by the window length gives $L$.
>
> What does matter is using the same box and window, using means, and handling requests that cross the window edges.

> [!question] 2. Apply it to a new service  
> A backend has 40 worker threads. Each thread carries one request from start to finish, occupying it for 80 ms on average. Requests arrive at 800 per second, and each one waiting holds 32 KiB.
>
> 1. What is the highest completion rate, if the 80 ms stays the same?
> 2. How much memory does the backlog hold after 60 s, starting empty?
> 3. Will 80 threads fix it?

> [!check]- Answer & Why  
> **1.** Draw the box around the workers. At most 40 requests can be inside, so $\lambda = L/W \le 40/0.08 = 500$ per second.
>
> **2.** Backlog grows at about $800 - 500 = 300$ requests per second. After 60 s that is 18,000 requests, or $18{,}000 \times 32\text{ KiB} = 562.5$ MiB. The whole service is not steady, so use the growth calculation here, not a long-run $L = \lambda W$.
>
> **3.** It depends on what fills the 80 ms. If it is mostly waiting on a dependency that can take more concurrent calls without slowing, 80 threads allow up to $80/0.08 = 1000$ per second. If it is mostly waiting on one shared lock that already limits throughput, extra threads raise the time each request occupies a worker and do not raise the ceiling. An off-CPU profile showing where the threads block tells you which case you have.

### Retention Anchors

**Core primitives**

- $L$: time-averaged number inside the box.
- $\lambda$: arrivals per unit time into that box.
- $W$: mean time each arrival spends inside it.

**Causal edges**

- Same $\lambda$, longer $W$ → larger $L$ → more memory held by requests.
- Fixed throughput ceiling, more outstanding requests → longer $W$.
- Fixed number of workers, longer time per request → lower maximum $\lambda$.

**Boundary conditions**

- One box, one window, one set of units.
- Means, never percentiles.
- No particular arrival pattern or service order is needed.
- A steadily growing backlog has no settled long-run values.
- The law relates the three quantities. It does not explain why any of them changed, or predict $W$ on its own.

**One-line recall:** *count the same request time by rows and by columns, and you get $L = \lambda W$.*
