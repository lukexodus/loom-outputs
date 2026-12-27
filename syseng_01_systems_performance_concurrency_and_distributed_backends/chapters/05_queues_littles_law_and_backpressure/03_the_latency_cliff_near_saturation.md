## The Latency Cliff Near Saturation

### Advance Organizer

A backend passes its load test at half capacity. Near capacity, requests stall badly, yet the CPU never reads a steady 100% and no errors appear. No lock changed and no memory leaked. What changed is how long requests **wait in line**.

Where this fits:

- **ch01.it02, the load harness:** you learned to reproduce a stall on demand, and this unit explains one kind of stall that the harness can expose.
- **ch05.it02, Little's Law:** you derived $L = \lambda W$ (average items = arrival rate × average time) by counting.
- **The gap:** Little's Law links those three averages, but it does not say what $W$ will become when you raise $\lambda$. This unit does.

Terms used throughout:

| Term | Plain meaning | Symbol |
| --- | --- | --- |
| Service time | Time a worker spends actually processing one request | $S$ |
| Capacity | Most requests per second the worker can finish, $1/S$ | $\mu$ |
| Load (utilization) | Fraction of capacity in use, $\lambda \times S$ | $\rho$ |
| Waiting time | Time in the queue **before** processing starts | $W_q$ |
| Time in system | Waiting plus service, $W_q + S$ | $W$ |
| **Arrival burstiness** | How unevenly requests are spaced around their average gap |  |

> [!question] Entry Prediction  
> One worker takes exactly 10 ms per request. Requests arrive at random, independent moments, and are served first come, first served. At 50% load the average wait is **5 ms**. What is it at 90% and at 99%?
>
> - A: Close to 5 ms until load reaches 100%, then it jumps.
> - B: It grows in proportion to load: about 9 ms and 10 ms.
> - C: About 45 ms and 495 ms.
>
> Commit to one, with a reason, before reading on.

> [!check]- Answer & Why  
> **C.** The load rose by less than 2×, but the average wait rose by 9× and then 99×. Waiting is governed mainly by the **spare** capacity, which shrank from 50% to 10% to 1%. If you chose A or B, the trace below shows where the extra waiting comes from.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete. Same load, different spacing

The worker needs 10 ms per request, so its capacity is 100 requests per second. Six requests arrive with an average gap of 20 ms, which is 50% load.

**Evenly spaced** arrivals (0, 20, 40, 60, 80, 100 ms) never wait. Each request finishes 10 ms before the next one shows up.

**Bunched** arrivals have the same average gap:

| Request | Arrives | Starts | Finishes | Waited |
| --- | --- | --- | --- | --- |
| 1 | 0 | 0 | 10 | 0 |
| 2 | 5 | 10 | 20 | 5 |
| 3 | 10 | 20 | 30 | 10 |
| 4 | 70 | 70 | 80 | 0 |
| 5 | 90 | 90 | 100 | 0 |
| 6 | 100 | 100 | 110 | 0 |

The rule for each row is: **start = the later of (my arrival, previous finish)**.

The average wait is 2.5 ms, although the worker sat idle from 30 to 70 ms. That idle time could not be saved up and spent on the earlier bunch. **Unused capacity is lost, while unfinished work carries forward.**

#### Step 2: Worked example. How fast does a backlog drain?

Here **backlog** means unfinished work, measured in milliseconds. Suppose a burst has just happened, and an arriving request finds 30 ms of work ahead of it. After that, requests arrive evenly, $g$ ms apart. (The even spacing is a simplification that isolates draining.)

1. **Find the gap.** $g = S/\rho$. *Why:* lower load means requests are farther apart.
2. **Find the net drain per arrival.** In one gap the worker removes $g$ ms of work and the new request adds 10 ms, so the backlog shrinks by $g - 10$. *Why:* only the leftover time pays off old work.
3. **Count arrivals until the wait is zero.** $30/(g-10)$.
4. **Convert to clock time.** Multiply that count by $g$.

| Load | Gap $g$ | Drain per arrival | Arrivals to recover | Time to recover |
| --- | --- | --- | --- | --- |
| 50% | 20 ms | 10 ms | 3 | 60 ms |
| 90% | 11.11 ms | 1.11 ms | 27 | 300 ms |
| 99% | 10.10 ms | 0.10 ms | 297 | 3,000 ms |

The burst is identical in all three rows. At 99% load it disturbs about 100 times as many requests as at 50%.

#### Step 3: Your turn (faded example)

> [!question] Faded Example  
> Same worker ($S$ = 10 ms), load 80%. A request arrives to find 50 ms of work ahead. Find the gap, the drain per arrival, the number of arrivals to recover, and the recovery time.

> [!check]- Answer & Why
>
> - Gap: $10/0.8 = 12.5$ ms.
> - Drain per arrival: $12.5 - 10 = 2.5$ ms, because only the time beyond the new request's own service reduces old work.
> - Arrivals to recover: $50/2.5 = 20$.
> - Recovery time: $20 \times 12.5 = 250$ ms.
>
> Shortcut check: $50/(1 - 0.8) = 250$ ms.

#### Step 4: Abstract. The invariant

In each second, $\rho$ seconds of new work arrive on average and the worker can do 1 second. Only $1-\rho$ is left to repair a backlog $B$:

$$
T_{\text{drain}} = \frac{B}{1-\rho}
$$

**Capacity headroom** is that leftover, $1-\rho$. When headroom is small, a new burst is likely to land before the last one has drained, so backlogs **stack**. For one worker, the average wait is:

$$
W_q \approx \underbrace{\frac{\rho}{1-\rho}}_{\text{load effect}} \times \underbrace{V}_{\text{irregularity}} \times \underbrace{S}_{\text{service time}}
$$

| Situation | $V$ | Accuracy of the formula |
| --- | --- | --- |
| Perfectly even arrivals, fixed service time | 0 | Exact (below 100%) |
| Random independent arrivals, fixed service time | 0.5 | Exact long-run average |
| Random arrivals, widely varying (exponentially distributed) service | 1 | Exact long-run average |
| Other traffic | Measured spread | Approximation (Kingman's formula) |

"Exponentially distributed" means many short values and a few long ones.

The sharp rise of this curve as $\rho$ approaches 1 is the **queueing-delay cliff**.

**Figure: Average wait versus load, $S$ = 10 ms, $V$ = 0.5 (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 620 350" role="img" style="max-width:100%;height:auto">  
<title>Queueing-delay cliff (svg_diagram): average wait is 5 ms at 50% load, 45 ms at 90% and 495 ms at 99%</title>  
<g stroke="currentColor" stroke-width="1" fill="none">  
<path d="M60 30 V300 H575" />  
<path d="M55 170 H60 M55 40 H60 M60 300 V305 M310 300 V305 M510 300 V305 M560 300 V305" />  
<path d="M560 30 V300" stroke-dasharray="5 5" />  
</g>  
<polyline fill="none" stroke="`#d9534f`" stroke-width="3" points="60,300 110,299.7 160,299.4 210,298.9 260,298.3 310,297.4 360,296.1 410,293.9 460,289.6 485,285.3 510,276.6 525,265.5 535,250.6 540,237.6 545,215.9 550,172.6 552.5,129.4 555,42.6" />  
<g fill="`#d9534f`"><circle cx="310" cy="297.4" r="4" /><circle cx="510" cy="276.6" r="4" /><circle cx="555" cy="42.6" r="4" /></g>  
<g fill="currentColor" font-family="sans-serif" font-size="13">  
<text x="48" y="304" text-anchor="end">0</text><text x="48" y="174" text-anchor="end">250</text><text x="48" y="44" text-anchor="end">500</text>  
<text x="60" y="320" text-anchor="middle">0%</text><text x="310" y="320" text-anchor="middle">50%</text><text x="505" y="320" text-anchor="middle">90%</text><text x="565" y="320" text-anchor="middle">100%</text>  
<text x="310" y="283" text-anchor="middle">50%: 5 ms</text><text x="500" y="262" text-anchor="end">90%: 45 ms</text><text x="545" y="47" text-anchor="end">99%: 495 ms</text>  
<text x="60" y="20">average wait (ms)</text><text x="560" y="20" text-anchor="middle">capacity</text><text x="310" y="342" text-anchor="middle">load ρ</text>  
</g>  
</svg>

Little's Law turns these waits into average queue length, $L_q = \lambda W_q$:

| Load | Arrival rate | $W_q$ | $W$ | Average waiting requests |
| --- | --- | --- | --- | --- |
| 50% | 50/s | 5 ms | 15 ms | 0.25 |
| 90% | 90/s | 45 ms | 55 ms | about 4 |
| 99% | 99/s | 495 ms | 505 ms | about 49 |

---

### First-Principles Mechanism & Misconceptions

#### The causal chain

```mermaid
flowchart TD
    A["Arrivals come in bunches"] --> B["Work arrives faster than the worker for a while"]
    B --> C["Backlog builds"]
    D["Higher load means less headroom"] --> E["Backlog drains slowly"]
    C --> E
    E --> F["Next bunch lands on leftover backlog"]
    F --> G["Backlogs stack and waiting time climbs steeply"]
```

Irregularity **creates** the queue. Low headroom makes the queue **persist**. In the random model above, you need both for the cliff.

#### Misconception: "Latency stays flat until load reaches 100%"

> [!question] Predict  
> In the random-arrival, fixed-service model at only **50% load**, what fraction of requests has to wait at all: near 0%, about 10%, or about 50%?

> [!check]- Answer & Why  
> **About 50%.** With random independent arrivals to one worker, the chance of finding the worker busy equals the fraction of time it is busy. Delay is already present at moderate load. It is just small, so it is easy to miss.

**Refute it by simulation.** Each request's wait follows from the one before: previous wait, plus previous service, minus the gap that passed (never below zero). Save this as `sim.c`:

```c
#include <math.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>

static uint64_t seed;
static double uniform01(void) {   /* small repeatable random generator, [0,1) */
    uint64_t z = (seed += 0x9E3779B97F4A7C15ULL);
    z = (z ^ (z >> 30)) * 0xBF58476D1CE4E5B9ULL;
    z = (z ^ (z >> 27)) * 0x94D049BB133111EBULL;
    z ^= z >> 31;
    return (double)(z >> 11) / 9007199254740992.0;
}
static int cmp(const void *a, const void *b) {
    double x = *(const double *)a, y = *(const double *)b;
    return (x > y) - (x < y);
}
int main(int argc, char **argv) {
    int n = argc > 1 ? atoi(argv[1]) : 10000000;
    uint64_t s0 = argc > 2 ? strtoull(argv[2], 0, 10) : 1;
    const double S = 10.0;
    const double load[] = {0.50, 0.90, 0.99};
    double *w = malloc(n * sizeof *w);
    if (!w) return 1;
    for (int k = 0; k < 3; k++) {
        double mean_gap = S / load[k], wait = 0, sum = 0;
        long delayed = 0;
        seed = s0;
        for (int i = 0; i < n; i++) {
            double gap = -mean_gap * log(1.0 - uniform01()); /* random gap */
            wait = fmax(0.0, wait + S - gap);
            w[i] = wait; sum += wait; delayed += wait > 0;
        }
        qsort(w, n, sizeof *w, cmp);
        printf("load %.0f%%  mean wait %7.1f ms  p99 wait %7.1f ms  delayed %.1f%%\n",
               load[k] * 100, sum / n, w[(int)(0.99 * n)], 100.0 * delayed / n);
    }
    free(w);
}
```

Compile with `gcc -O2 sim.c -o sim -lm`. Output from a run of 10 million requests per load:

| Load | Mean wait | p99 wait | Delayed |
| --- | --- | --- | --- |
| 50% | 5.0 ms | 33.4 ms | 50.0% |
| 90% | 45.2 ms | 221.3 ms | 90.0% |
| 99% | 507.0 ms | 2,297.4 ms | 99.0% |

**Repair:** latency rises at every load level, gently at first and then very steeply. Capacity is where the steady wait grows without limit, so it is not a safe operating point.

#### Boundary conditions

**Short tests mislead near the cliff.** With only 2,000 requests (`./sim 2000 1` through `./sim 2000 5`), the 99% mean ranged from about **65 ms to 511 ms**. Large backlogs take a long time to build and drain, so one short run samples only a little of that behavior. Repeat runs, run longer, and compare the spread.

**At or above 100% there is no steady average.** At 110 arrivals per second against a capacity of 100, backlog grows by about 10 requests every second. After 60 s it is about 600 requests, or 6 s of work. The wait formula does not apply.

**More workers change the numbers, but the cliff remains.** Several identical workers sharing one queue wait less than one worker at the same load. Their wait still climbs without limit as load nears 100%.

#### Choosing headroom

Turn the formula around. If the largest average wait you can accept is $T$:

$$
\rho \le \frac{T}{T + V S}
$$

*Worked:* $T$ = 20 ms, $V$ = 0.5, $S$ = 10 ms gives $\rho \le 20/25 = 0.8$. Plan for at most 80 requests per second, keeping 20% headroom.

> [!question] Faded Step  
> Service times also vary ($V$ = 1), mean $S$ = 10 ms, and you can accept a 10 ms average wait. What arrival rate can one worker take?

> [!check]- Answer & Why  
> $\rho \le 10/(10+10) = 0.5$, so **50 requests per second**. Greater irregularity uses up more of your headroom. This limits the *average* only. A p99 limit is stricter and should be checked by measurement or simulation.

---

### Contrasting Cases

All cases use $S$ = 10 ms on average.

| Case | Traffic | Load | What you see | Why |
| --- | --- | --- | --- | --- |
| **Non-example:** metronome | Even gaps, fixed service | 99% | No waiting | Nothing ever bunches |
| Random arrivals | Fixed service | 90% | 45 ms average wait | Bunches meet little headroom |
| Random arrivals and service | Both vary | 90% | 90 ms average wait | Two sources of irregularity |
| **Different regime:** overload | Any spacing | 110% | Wait keeps rising with time | Work arrives faster than it can ever leave |

The metronome shows why the misconception is tempting: a perfectly paced test really does stay flat up to capacity.

A **closed-loop** generator can also hide the cliff. With one connection that sends only after receiving the previous reply, no second request can ever queue at the server. To test this behavior, use open-loop load with irregular gaps, and measure from each request's **intended** send time to avoid coordinated omission.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without the formula, explain why a worker that is idle 10% of the time can still impose long waits.

> [!check]- Answer & Why  
> Arrivals bunch, so backlog builds during some stretches. Idle time in other stretches cannot be banked. With only 10% headroom, each backlog drains slowly (about $B/0.1 = 10B$), so later bunches often arrive before it clears and the backlogs stack. A complete answer names both **irregularity** and **slow draining**.

> [!question] 2. Discrimination  
> Two 60-second runs each report high latency. Average wait per 10-second window:
>
> - Run X: 0.5, 1.5, 2.5, 3.5, 4.5, 5.5 s. Offered 110/s, completed 100/s.
> - Run Y: 30, 70, 25, 90, 40, 35 ms. Offered 90/s, completed about 90/s.
>
> Which is overloaded, and which is operating near the cliff?

> [!check]- Answer & Why  
> **X is overloaded.** Completions stay below arrivals and the wait climbs steadily, so backlog is accumulating. **Y is near the cliff.** Completions keep up on average, while the wait swings up and down as bunches build and drain. High latency alone does not separate them. The trend and the offered-versus-completed rates do.

> [!question] 3. Novel transfer  
> A service has 16 threads. Every request holds one global lock for 0.2 ms, and 4,500 requests arrive per second. A teammate proposes 64 threads. Predict the effect, then assess splitting the data into 4 independently locked shards.

> [!check]- Answer & Why
>
> - Treat the lock as the single worker. Its capacity is $1/0.0002 = 5{,}000$/s, so it is **90% loaded**.
> - **64 threads** do not shorten the hold time or raise that ceiling. They add waiting threads and may add contention overhead.
> - The formula suggests a lock wait of roughly 0.9 to 1.8 ms ($V$ from 0.5 to 1).
> - **4 shards** with evenly spread keys give each lock 1,125/s, or 22.5% load. The estimated wait falls to roughly 0.03 to 0.06 ms.
>
> [Inference] These are directional estimates: a fixed pool of threads does not produce exactly the random arrivals the model assumes. A hot key would also break the even split. Confirm with measured lock wait time before and after.

> [!question] 4. Spiral link: Utilization, Saturation, Errors  
> A dashboard shows 70% CPU utilization averaged over one minute and no errors, but p99 latency spikes. Can you rule out CPU queueing? What do you check next?

> [!check]- Answer & Why  
> **No.** Utilization is an average over time. For example, 40 s at 55% plus 20 s at 100% also averages 70%. Check **saturation** directly (runnable threads waiting for a CPU, request queue depth, waiting time) in short time windows, and line those up with the latency spikes. If they do not coincide, look at other layers, such as locks or I/O.

---

### Retention Anchors

**Primitives**

- **Arrival burstiness:** uneven spacing around the average gap.
- **Capacity headroom:** $1-\rho$, the capacity available to absorb and repair bursts.
- **Queueing-delay cliff:** the steep rise in waiting as headroom approaches zero.

**Causal edges**

- Bunched arrivals → temporary backlog.
- Less headroom → slower drain, $B/(1-\rho)$.
- Slower drain → backlogs stack → longer waits.
- More irregularity → more waiting at the same load.

**Numbers to remember** (random arrivals, fixed 10 ms service)

- 50% → 5 ms, 90% → 45 ms, 99% → 495 ms average wait.

**Refuted**

- "Latency is flat until 100%." It rises throughout, and sharply near capacity.
- "The average load is below capacity, so nothing queues." Bunches queue even when the average fits.
- "More threads fix a saturated lock." They leave its capacity unchanged.
