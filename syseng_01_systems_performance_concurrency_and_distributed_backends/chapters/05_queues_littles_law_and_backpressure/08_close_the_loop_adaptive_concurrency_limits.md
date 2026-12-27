## Close the Loop: Adaptive Concurrency Limits

### Advance Organizer

**Goal.** Build a limiter that changes how many requests may be **in flight** (admitted but not yet finished) based on measured delay, and predict how that limit swings after a sudden slowdown.

**What you bring:**

- **Little's Law:** $L = \lambda W$, so average items in the system equals completion rate times average time in the system.
- **The latency cliff:** as a resource nears saturation, waiting time climbs sharply.
- **Full queue:** you can block, reject or drop, and this limiter rejects.

**When to use this procedure.** Use it when your service calls something whose capacity can change while you run, such as a database, a disk or a follower replica, and excess requests queue there.

**The model used throughout.** A dependency has two properties:

- $W_0$: the latency of a request that never waits.
- $R$: the most requests it can complete per second.

If you keep $L$ requests in flight, latency is about $W(L) = \max(W_0,\ L/R)$. The point $L = R \times W_0$ is the **knee**: the dependency is just full. Beyond it, extra requests only wait. This is a simplified, steady-demand model, but it is enough to predict the loop's behavior.

> [!question] Entry Prediction  
> A dependency has $W_0 = 20$ ms and $R = 500$/s. Your fixed limit is 14 and callers give up after 60 ms. Suddenly $R$ falls to 200/s.
>
> 1. What happens to completions per second, latency and **goodput** (useful, on-time completions)?
> 2. A colleague proposes: "Halve the limit every time one response is slow." With 16 requests in flight and all of them about to return slowly, what is the limit after four responses?

> [!check]- Answer & Why
>
> 1. Completions fall to 200/s. Latency is $14/200 = 70$ ms. Every reply misses the 60 ms deadline, so goodput is **0**. The dependency is fully busy producing answers nobody is waiting for.
> 2. $16 \to 8 \to 4 \to 2 \to 1$. All four slow replies came from the **same** queue, built before your first cut could have any effect. You punished one problem four times.

---

### Conceptual Why + Worked Example

#### Start from the failing trace

This trace is generated from the model above. The slowdown hits just before second 11.

```text
second  limit  done/s  mean_ms  on_time/s (deadline 60 ms)
10      14     500     28       500
11      14     200     70       0
12      14     200     70       0
```

Nothing crashed and no queue grew without bound. The limit held exactly as configured, and the service still delivered nothing useful.

#### Why a limit tuned once goes wrong

The knee is $R \times W_0$. When either factor moves, the right limit can move with it.

| Situation | $W_0$ | $R$ | Knee | What a fixed 14 does |
| --- | --- | --- | --- | --- |
| Tuning day | 20 ms | 500/s | 10 | 500/s at 28 ms, a small queue |
| Dependency loses capacity | 20 ms | 200/s | 4 | 200/s at 70 ms, mostly waiting |
| Network path gets longer | 60 ms | 500/s | 30 | 233/s, over half the capacity unused |

So a fixed limit can become too high **or** too low. It stays right only if the changes happen to leave it suitable. Note also that raising in-flight work past the knee buys no throughput, only waiting.

#### Close the loop

A **balancing feedback loop** measures a result, compares it with a target, and acts to shrink the gap. The retry storm you studied is the opposite kind: its own effect (more load, so more timeouts, so more retries) makes the gap grow.

```mermaid
flowchart LR
    L["Limit L"] --> A{"in_flight below L?"}
    A -->|"no"| X["Reject fast"]
    A -->|"yes"| D["Dependency"]
    D --> M["Measure latency of completed requests"]
    M --> S["Queue delay = latency minus baseline"]
    S --> C{"Delay above target T?"}
    C -->|"yes: cut L by half"| L
    C -->|"no, and L was reached: add 1"| L
```

The loop has three design choices:

1. **Queue-delay signal and target.** The signal is measured latency minus a **baseline** (your estimate of $W_0$). It isolates waiting, which is the part your limit controls. The target $T$ is how much waiting you accept.
2. **Additive increase.** While delay is within $T$, add a fixed step (here 1). You do not know where the edge is, so you probe gently and overshoot only slightly.
3. **Multiplicative decrease.** When delay exceeds $T$, multiply the limit by a factor $b$ below 1 (here $\tfrac12$). You may be far over. Getting from 15 down to 6 takes two halvings, but nine subtractions of 1.

Together these two rules are called **AIMD**. Classic TCP congestion control uses the same shape, mainly with packet loss as its signal.

#### The implementation, with the reasons inline

The limiter makes **one decision per window**: a batch of samples from requests admitted since the last change. Each admission gets a ticket holding the current **epoch** (a counter of decisions), so late replies from an older limit cannot trigger a second cut.

```c
#include <pthread.h>

typedef struct {
    pthread_mutex_t mu;
    int limit, min_limit, max_limit;   /* min_limit >= 1, or it can never recover */
    int in_flight;
    double base_ms, target_ms;         /* baseline and allowed queue delay T */
    long epoch;                        /* bumps on every decision */
    int samples, hit_limit, saw_overload;
    double sum_ms;                     /* evidence for this window */
} limiter_t;

/* Returns a ticket (>= 0), or -1 meaning: reject now. */
long limiter_acquire(limiter_t *l) {
    long ticket = -1;
    pthread_mutex_lock(&l->mu);
    if (l->in_flight < l->limit) {     /* "<", not "!=": after a cut, in_flight > limit */
        l->in_flight++;
        ticket = l->epoch;
    }
    if (l->in_flight >= l->limit) l->hit_limit = 1;
    pthread_mutex_unlock(&l->mu);
    return ticket;
}

static void adjust(limiter_t *l) {     /* caller holds mu */
    double delay = l->sum_ms / l->samples - l->base_ms;       /* the signal */
    if (l->saw_overload || delay > l->target_ms) {
        l->limit /= 2;                                        /* multiplicative decrease */
        if (l->limit < l->min_limit) l->limit = l->min_limit;
    } else if (l->hit_limit && l->limit < l->max_limit) {     /* only if L was tested */
        l->limit += 1;                                        /* additive increase */
    }
    l->epoch++;                        /* older tickets stop counting */
    l->samples = 0;
    l->sum_ms = 0;
    l->saw_overload = 0;
    l->hit_limit = l->in_flight >= l->limit;
}

void limiter_release(limiter_t *l, long ticket, double latency_ms, int overloaded) {
    pthread_mutex_lock(&l->mu);
    l->in_flight--;                    /* on every outcome */
    if (ticket == l->epoch) {          /* only evidence about the current limit */
        l->sum_ms += latency_ms;
        l->samples++;
        if (overloaded) l->saw_overload = 1;   /* timeout or "busy" reply */
        if (l->samples >= l->limit) adjust(l);
    }
    pthread_mutex_unlock(&l->mu);
}
```

The limiter cannot cancel work already sent. After a cut, it simply admits nothing until `in_flight` drains below the new limit.

#### Trace the slowdown

Use $T = 10$ ms and baseline 20 ms. Assume each window's samples reflect that window's limit. The slowdown ($R$: 500 → 200/s) arrives in window 2.

| Window | Limit used | Latency (ms) | Queue delay (ms) | Next limit |
| --- | --- | --- | --- | --- |
| 1 | 14 | 28 | 8 | 15 |
| 2 | 15 | 75 | **55** | 7 |
| 3 | 7 | 35 | **15** | 3 |
| 4 | 3 | 20 | 0 | 4 |
| 5 | 4 | 20 | 0 | 5 |
| 6 | 5 | 25 | 5 | 6 |
| 7 | 6 | 30 | 10 | 7 |
| 8 | 7 | 35 | **15** | 3 |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 290" role="img" style="max-width:100%;height:auto;font-family:sans-serif;font-size:12px">  
<title>Concurrency limit per window after a slowdown (svg_diagram)</title>  
<line x1="40" y1="250" x2="620" y2="250" stroke="currentColor" />  
<line x1="40" y1="25" x2="40" y2="250" stroke="currentColor" />  
<line x1="87" y1="35" x2="87" y2="250" stroke="currentColor" stroke-dasharray="2 4" />  
<line x1="45" y1="55" x2="87" y2="55" stroke="`#2b8a3e`" stroke-width="2" stroke-dasharray="7 4" />  
<line x1="87" y1="172" x2="615" y2="172" stroke="`#2b8a3e`" stroke-width="2" stroke-dasharray="7 4" />  
<polyline fill="none" stroke="currentColor" stroke-width="2" points="60,68 114,55 168,159 222,211 276,198 330,185 384,172 438,159 492,211 546,198 600,185" />  
<g fill="currentColor"><circle cx="60" cy="68" r="4" /><circle cx="222" cy="211" r="4" /><circle cx="276" cy="198" r="4" /><circle cx="330" cy="185" r="4" /><circle cx="384" cy="172" r="4" /><circle cx="492" cy="211" r="4" /><circle cx="546" cy="198" r="4" /><circle cx="600" cy="185" r="4" /></g>  
<g fill="`#e8590c`"><circle cx="114" cy="55" r="6" /><circle cx="168" cy="159" r="6" /><circle cx="438" cy="159" r="6" /></g>  
<g fill="currentColor" text-anchor="middle"><text x="60" y="88">14</text><text x="114" y="43">15</text><text x="168" y="147">7</text><text x="222" y="229">3</text><text x="276" y="216">4</text><text x="330" y="203">5</text><text x="384" y="190">6</text><text x="438" y="147">7</text><text x="492" y="229">3</text><text x="546" y="216">4</text><text x="600" y="203">5</text><text x="60" y="266">1</text><text x="114" y="266">2</text><text x="168" y="266">3</text><text x="222" y="266">4</text><text x="276" y="266">5</text><text x="330" y="266">6</text><text x="384" y="266">7</text><text x="438" y="266">8</text><text x="492" y="266">9</text><text x="546" y="266">10</text><text x="600" y="266">11</text><text x="330" y="284">window</text></g>  
<text x="45" y="18" fill="currentColor">limit L (orange point = over target)</text>  
<text x="93" y="244" fill="currentColor">slowdown begins</text>  
<text x="240" y="165" fill="`#2b8a3e`">highest OK limit: 6</text>  
<text x="145" y="58" fill="`#2b8a3e`">was 15 before</text>  
</svg>

The limit does not settle. It draws a **sawtooth**: a slow climb, a sharp drop, repeat. That is normal, because the only way to learn whether more room exists is to try.

Against the fixed limit, latency in the new cycle stays between 20 and 35 ms instead of 70. All of it fits the deadline. The price is that at limit 3, throughput briefly falls to $3 / 0.020 = 150$/s, or 75% of capacity.

#### Predict the sawtooth without tracing

For step $+1$ and factor $b$, ignoring the minimum and maximum clamps:

| Quantity | Rule | After slowdown |
| --- | --- | --- |
| Highest limit within target | $L_{ok} = \lfloor R(W_0 + T) \rfloor$ | $\lfloor 200 \times 0.030 \rfloor = 6$ |
| Peak | $L_{ok} + 1$ | 7 |
| Trough | $\lfloor b \times \text{peak} \rfloor$ | 3 |
| Windows per cycle | peak − trough + 1 | 5 |

The first row is Little's Law: rate $R$ times the longest acceptable time in system. Throughput stays full through the whole cycle only if the trough is at or above the knee, roughly $b(W_0 + T) \ge W_0$.

#### Why reacting harder does not stabilize it

Reacting to every sample acts repeatedly on stale evidence, as your entry prediction showed. Bigger steps also widen the swings. Compare the post-slowdown cycles:

| Rule | Cycle | Windows over target | Lowest throughput |
| --- | --- | --- | --- |
| $+1$, $\times 0.5$ | 3, 4, 5, 6, 7 | 1 in 5 | 150/s |
| $+8$, $\times 0.1$ | 1, 9 | 1 in 2 | 50/s |

The aggressive loop alternates between starving the dependency and overfilling it.

---

### Faded Example

A new dependency has $W_0 = 40$ ms and $R = 300$/s. Use $T = 20$ ms, step $+1$, factor $\tfrac12$.

> [!question] Fill the missing steps  
> **Step 1 (done).** $L_{ok} = \lfloor 300 \times 0.060 \rfloor = 18$.
>
> **Step 2.** Peak = ___, trough = ___.
>
> **Step 3.** At limit 19, $R$ drops to 100/s. Complete the trace until the cycle is clear.
>
| Limit | Latency (ms) | Queue delay (ms) | Next |
| --- | --- | --- | --- |
| 19 | 190 | 150 | 9 |
| 9 | ___ | ___ | ___ |
| ___ | ___ | ___ | ___ |
>
> **Step 4.** Complete the calling code.
>
> 
>
```c
long t = limiter_acquire(&lim);
if (t < 0) return ________;                 /* (a) */
double start = now_ms();                    /* monotonic clock */
int rc = call_dependency(req);
int overloaded = ________;                  /* (b) */
________________________________;           /* (c) */
return rc;
```

> [!check]- Answer & Why  
> **Step 2.** Peak 19, trough $\lfloor 19/2 \rfloor = 9$.
>
> **Step 3.** Now $W(L) = \max(40,\ 10L)$ ms.
>
| Limit | Latency | Delay | Next |
| --- | --- | --- | --- |
| 9 | 90 | 50 | 4 |
| 4 | 40 | 0 | 5 |
| 5 | 50 | 10 | 6 |
| 6 | 60 | 20 | 7 (20 is not *above* $T$) |
| 7 | 70 | 30 | 3 |
>
> The cycle is 3, 4, 5, 6, 7. It matches $L_{ok} = \lfloor 100 \times 0.060 \rfloor = 6$. The first pass through 9 and 4 is the transient on the way there.
>
> **Step 4.**
>
> - (a) A rejection code such as `REJECTED`. Spinning or sleeping here would rebuild a hidden queue in front of the limit.
> - (b) `rc == DEP_TIMEOUT || rc == DEP_BUSY`. These are overload evidence even when the "busy" reply is very fast.
> - (c) `limiter_release(&lim, t, now_ms() - start, overloaded)`. It must run on every path after a successful acquire, or slots leak.
>
> The names `DEP_TIMEOUT`, `DEP_BUSY`, `REJECTED` and `now_ms` stand for your own definitions.

---

### Boundary Conditions & Failure Modes

#### The baseline is itself a tuned value

Suppose the network path lengthens so that $W_0$ goes from 20 to 60 ms, with $R$ still 500/s. The right knee is now 30. With a baseline stuck at 20 ms, the loop sees 40 ms of "queue delay" that no cut can remove. It falls to limit 1 and delivers about 17/s.

The loop adapts only if its baseline stays honest. One approach is to re-measure periodically at a very low limit and keep the lowest recent latency. A baseline learned while a queue exists is too high, so the limit drifts upward.

#### Other ways the loop breaks

| Condition | What you see | Response |
| --- | --- | --- |
| Increase even when the limit is never reached | Limit drifts to maximum in quiet hours, then a burst floods the dependency | Keep the `hit_limit` check |
| Timeouts left out of the samples | Only fast survivors are measured, so the limit rises during failure | Report them as overload |
| A path skips `limiter_release` | `in_flight` sticks at the limit and everything is rejected | Release on every exit path |
| One 1000 ms outlier among seven 20 ms samples | Mean delay jumps by about 122 ms and the limit halves | Use a larger window or a median |
| Latency rises for a reason unrelated to your concurrency | Limit sinks to minimum with no improvement | Profile the slow layer; a limit cannot repair it |
| Rejected callers retry at once | The retry amplification loop reappears outside the limiter | Jittered backoff with a retry budget |
| Several clients share the dependency | A late starter may count others' queue as its baseline | Do not assume fair shares; measure them |

The loop also has a speed limit. It moves once per window, so a slowdown that comes and goes within one window cannot be tracked.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> $W_0 = 10$ ms, $R = 1000$/s, $T = 5$ ms, step $+1$, factor $\tfrac12$. The limit is 14 when $R$ drops to 400/s.
>
> 1. List the limits until the cycle repeats.
> 2. What is the lowest throughput in the steady cycle?
> 3. Would factor 0.75 keep throughput full? What does it cost?

> [!check]- Answer & Why
>
> 1. $14 \to 7 \to 3 \to 4 \to 5 \to 6 \to 7 \to 3$. Latency is $\max(10,\ 2.5L)$ ms and $L_{ok} = \lfloor 400 \times 0.015 \rfloor = 6$.
> 2. The trough is 3, below the knee of 4, giving $3/0.010 = 300$/s (75%).
> 3. Yes. The trough becomes $\lfloor 0.75 \times 7 \rfloor = 5$, above the knee. The cost is a slower retreat: $14 \to 10 \to 7 \to 5$ has three over-target windows instead of two.

> [!question] Transfer: replication sender  
> A leader limits the number of unacknowledged log batches sent to a follower. The follower acknowledges after saving a batch to disk. Baseline round trip is 4 ms, $T = 4$ ms, step $+1$, factor $\tfrac12$. When the limit is reached, the leader waits instead of rejecting.
>
> 1. The follower's disk capacity falls from 2000 to 500 batches/s. What is the new cycle?
> 2. The disk recovers to 2000/s, but the follower moves farther away: the unqueued round trip is now 24 ms. The baseline stays at 4 ms. What happens?
> 3. You correct the baseline to 24 ms. Is throughput now full through the cycle?

> [!check]- Answer & Why
>
> 1. $L_{ok} = 500 \times 0.008 = 4$, so the limit cycles from 2 to 5. The knee is 2, so throughput stays full.
> 2. Every window shows at least 20 ms of apparent queue delay. The limit falls to 1, giving about 42 batches/s, roughly 2% of capacity. Distance was mistaken for congestion.
> 3. No. $L_{ok} = 2000 \times 0.028 = 56$, the peak is 57 and the trough is 28. The knee is $2000 \times 0.024 = 48$, so the trough delivers only about 1167/s. A gentler factor (at least about 0.85) or a larger target (about 24 ms, accepting more waiting) keeps the trough above the knee.

---

### Retention Anchors

**Decision triggers**

- Capacity or unqueued latency can change at runtime: close the loop instead of hard-coding the limit.
- Limit pinned at minimum: suspect the baseline, or slowness your concurrency does not cause.
- Limit pinned at maximum: check whether it is ever reached and whether failures are counted.

**Invariants**

- Every successful acquire has exactly one release.
- One window of evidence causes at most one decision.
- `in_flight` may exceed the limit after a cut, but no new request is admitted while it does.

**Rules to reconstruct**

- Signal: measured latency minus baseline.
- Within target and limit reached: add. Over target: multiply down.
- Highest acceptable limit: $R(W_0 + T)$. Expect a sawtooth around it.

**Error traps**

- "I tuned it once." The quantities behind the number move.
- "React to every slow reply." You cut repeatedly for one queue.
- "A flat limit line is the goal." AIMD keeps probing; judge it by delay, throughput and swing size.
