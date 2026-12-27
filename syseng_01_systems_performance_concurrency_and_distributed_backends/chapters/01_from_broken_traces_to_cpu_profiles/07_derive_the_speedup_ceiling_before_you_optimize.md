## Derive the Speedup Ceiling Before You Optimize

### Advance Organizer

**Where you are.** You can profile a backend, find a hot path, and confirm it (ch01.it05). This unit adds the step that comes before rewriting code: **calculating how much the rewrite could possibly help.**

**What you need.**

- **Rearranging one equation:** solving for whichever quantity you don't know.
- **Isolate and confirm (ch01.it05):** a wide frame gives you a hot-path hypothesis, and an experiment tests it.

**The problem solved.** You could spend a week making a function 10 times faster and find that users barely notice. A two-minute calculation can show this in advance.

Two terms first. An **endpoint** is one operation a service offers, such as `GET /report`. **Speedup** is old time divided by new time, so a speedup of 2 means the work takes half as long.

> [!question] Entry Prediction  
> One `GET /report` request takes 100 ms from start to finish. Its parts run one after another:
>
| Part | Time | Thread is |
| --- | --- | --- |
| Parse and authenticate | 5 ms | on-CPU |
| Wait for database | 55 ms | off-CPU |
| `score_items()` | 30 ms | on-CPU |
| Serialize (turn the result into bytes) and send | 10 ms | on-CPU |
>
> A CPU flame graph shows `score_items` as about 67% of samples. You make it **10 times faster**. Is the new request time closest to 10 ms, 40 ms or 73 ms? Commit to one, with a reason.

> [!check]- Answer & Why  
> **73 ms.** Only the 30 ms in `score_items` shrinks, to 3 ms. The other 70 ms stays.
>
> - **10 ms** assumes the whole request got 10 times faster.
> - **40 ms** treats 67% as a share of the *request*. It is a share of *CPU samples*. The CPU profile does not include the 55 ms database wait.

### Concrete-to-Abstract Model

#### The grounded case: draw the time budget

A **time budget** is the wall-clock decomposition you already know: the total time split into parts that don't overlap and that add up to the total.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 700 250" role="img" font-family="sans-serif" font-size="12">  
<title>(svg_diagram) Request time budget before, after a 10x speedup, and at the ceiling</title>  
<rect x="0" y="0" width="700" height="250" fill="`#ffffff`" />  
<text x="10" y="22" fill="`#111111`" font-size="14">(svg_diagram) One /report request, drawn to scale</text>  
<text x="10" y="67" fill="`#111111`">Before</text>  
<rect x="130" y="45" width="25" height="35" fill="`#cbd5e1`" stroke="`#334155`" />  
<rect x="155" y="45" width="275" height="35" fill="`#cbd5e1`" stroke="`#334155`" />  
<rect x="430" y="45" width="150" height="35" fill="`#f4a261`" stroke="`#334155`" />  
<rect x="580" y="45" width="50" height="35" fill="`#cbd5e1`" stroke="`#334155`" />  
<text x="139" y="67" fill="`#111111`">5</text>  
<text x="255" y="67" fill="`#111111`">DB wait 55</text>  
<text x="458" y="67" fill="`#111111`">score_items 30</text>  
<text x="598" y="67" fill="`#111111`">10</text>  
<text x="638" y="67" fill="`#111111`">100 ms</text>  
<text x="10" y="127" fill="`#111111`">10x faster</text>  
<rect x="130" y="105" width="25" height="35" fill="`#cbd5e1`" stroke="`#334155`" />  
<rect x="155" y="105" width="275" height="35" fill="`#cbd5e1`" stroke="`#334155`" />  
<rect x="430" y="105" width="15" height="35" fill="`#f4a261`" stroke="`#334155`" />  
<rect x="445" y="105" width="50" height="35" fill="`#cbd5e1`" stroke="`#334155`" />  
<text x="139" y="127" fill="`#111111`">5</text>  
<text x="255" y="127" fill="`#111111`">DB wait 55</text>  
<text x="434" y="127" fill="`#111111`">3</text>  
<text x="463" y="127" fill="`#111111`">10</text>  
<text x="503" y="127" fill="`#111111`">73 ms</text>  
<text x="10" y="187" fill="`#111111`">Cost = zero</text>  
<rect x="130" y="165" width="25" height="35" fill="`#cbd5e1`" stroke="`#334155`" />  
<rect x="155" y="165" width="275" height="35" fill="`#cbd5e1`" stroke="`#334155`" />  
<rect x="430" y="165" width="50" height="35" fill="`#cbd5e1`" stroke="`#334155`" />  
<text x="139" y="187" fill="`#111111`">5</text>  
<text x="255" y="187" fill="`#111111`">DB wait 55</text>  
<text x="448" y="187" fill="`#111111`">10</text>  
<text x="488" y="187" fill="`#111111`">70 ms</text>  
<text x="130" y="232" fill="`#111111`">Orange: the part you change. Grey: everything you leave alone.</text>  
</svg>

The bottom bar is the key picture. Even if `score_items` cost **nothing**, the request would still take 70 ms.

#### Name the pieces

- The **improved fraction** $f$ is the share of the *old total* that your change actually speeds up. Here $f = 30/100 = 0.30$.
- The **unchanged remainder** $1-f$ is the share your change leaves alone. Here it is $0.70$.

One more symbol: $s$ is how many times faster the improved part becomes. Here $s = 10$.

#### The invariant

Call the old total $T_{old}$. The new total is the untouched part plus the shrunken part:

$$
T_{new} = \underbrace{(1-f)\,T_{old}}_{\text{unchanged}} + \underbrace{\frac{f\,T_{old}}{s}}_{\text{improved}}
$$

Speedup $S$ is $T_{old}/T_{new}$. The $T_{old}$ cancels:

$$
S = \frac{1}{(1-f) + \dfrac{f}{s}}
$$

Now let $s$ grow without limit. The term $f/s$ approaches zero, leaving the **Amdahl speedup limit**:

$$
S_{max} = \frac{1}{1-f}
$$

This is the ceiling. **The part you don't touch sets it.** For `/report`, $S_{max} = 1/0.70 \approx 1.43$.

The formula relies on three conditions:

1. The parts don't overlap in time.
2. $f$ is measured against the same total you want to improve.
3. The remainder stays the same after your change.

#### The decision procedure

```mermaid
flowchart TD
    A["Pick the total that should get faster"] --> B["Measure its time budget"]
    B --> C["Find the improved fraction f"]
    C --> D["Ceiling = 1 / (1 - f)"]
    D --> E{"Can the ceiling meet the goal?"}
    E -- "No" --> F["Choose a different or larger target"]
    F --> C
    E -- "Yes" --> G["Estimate s and predict S"]
    G --> H["Change code, then compare before and after"]
```

### Worked -> Faded Practice + Misconception Repair

#### Worked example: `/report`

**Goal stated by the team:** bring this request from 100 ms down to 50 ms.

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Pick the total | 100 ms of wall-clock time | Users wait through both on-CPU and off-CPU time. |
| 2. Find $f$ | $30/100 = 0.30$ | Divide by the request time, not by CPU time. |
| 3. Find the remainder | $1 - 0.30 = 0.70$, or 70 ms | This is the floor your change cannot go below. |
| 4. Find the ceiling | $1/0.70 = 1.43$ | It assumes the best case, so no real rewrite beats it under these conditions. |
| 5. Compare with the goal | Needed: $100/50 = 2.0$, and $2.0 > 1.43$ | The goal is impossible by changing `score_items` alone. |
| 6. Redirect | Examine the 55 ms database wait | The budget points to where enough time exists. |

You reached the decision without writing any optimized code.

> [!question] Faded example: you finish it  
> A `/search` request takes 80 ms. Of that, `rank()` takes 48 ms and everything else takes 32 ms. The parts don't overlap.
>
> Given: the total is 80 ms, and $f = 48/80 = 0.6$.
>
> 1. What is the ceiling?
> 2. A rewrite makes `rank()` 4 times faster. What are $T_{new}$ and $S$?
> 3. How much faster must `rank()` become for the request to take 40 ms?
> 4. Can any change to `rank()` alone reach 30 ms?

> [!check]- Answer & Why
>
> 1. $S_{max} = 1/(1-0.6) = 2.5$.
> 2. $T_{new} = 32 + 48/4 = 44$ ms, so $S = 80/44 \approx 1.82$. A 4x local gain is not a 4x request gain because 32 ms never changes.
> 3. The target is $S = 2$. Rearrange the formula for $s$:
>
> $$
> s = \frac{f}{1/S - (1-f)} = \frac{0.6}{0.5 - 0.4} = 6
> $$
>
> Check: $32 + 48/6 = 40$ ms.
>
> 4. **No.** The unchanged 32 ms is already more than 30 ms. In the formula, the denominator for $s$ would be negative, which signals an impossible target.

#### Misconception repair: "10x faster function means 10x faster request"

This is false whenever the function is less than the whole request. Watch what happens to `/report` as `score_items` gets faster:

| `score_items` speedup $s$ | Request time | Request speedup $S$ |
| --- | --- | --- |
| 2x | 85 ms | 1.18x |
| 10x | 73 ms | 1.37x |
| 100x | 70.3 ms | 1.42x |
| Cost drops to zero | 70 ms | 1.43x |

Going from 10x to 100x could take heroic engineering, and it saves only 2.7 ms more. The orange slice is already almost gone.

**Check which time your change touches.** Suppose 12 of the 30 ms in `score_items` belong to a function it calls, and you only improve the loop inside `score_items` itself. Your improved part is the 18 ms of **self time**, so $f = 0.18$, not the 0.30 of total time.

#### Which total are you budgeting?

The same change can have a different $f$ for a different goal.

- **Latency of one request:** the total is 100 ms of wall-clock time, so $f = 0.30$.
- **Completed requests per second on one core:** the scarce resource is CPU time. Each request uses $5 + 30 + 10 = 45$ ms of it, so $f = 30/45 = 2/3$.

With `score_items` 10 times faster, CPU time falls from 45 to 18 ms. The most one core can complete rises from about 22 to about 56 requests per second, a **2.5x** gain, while a lone request gets only 1.37x faster.

That throughput figure assumes CPU stays the bottleneck resource, enough requests are in flight to use the core while others wait, and the database can absorb the extra load.

#### Percentiles can have different budgets

You learned to find percentiles by sorting latency samples (ch00.it01). A slow request near p99 may spend its time differently from a typical one.

Say a slow request takes 400 ms, of which `score_items` is still 30 ms. A 10x speedup gives 373 ms, only **1.07x**. Build the budget from the requests whose latency you care about. Don't add up each part's p99, because those slowest moments need not happen in the same request.

#### After the change, measure again

The formula is a prediction. Confirm it with a before-and-after comparison (ch01.it05).

Expect the picture to shift: the database wait is now $55/73 \approx 75\%$ of the request, although it takes the same 55 ms. A share can grow without its cost growing.

If the measured gain differs from the prediction, check the conditions. For example, on a saturated CPU, threads also wait for a turn to run. Reducing CPU work can shorten that wait, so the "unchanged" remainder shrinks and the gain exceeds your estimate.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A teammate says: "`encode()` is 80% of the CPU profile, so making it 5x faster will make requests almost 3x faster." A typical request takes 50 ms of wall-clock time, with 10 ms on-CPU. The parts don't overlap. What went wrong, and what should they expect?

> [!check]- Answer & Why  
> They used a share of CPU time as a share of request time. `encode` costs $0.8 \times 10 = 8$ ms, so for latency $f = 8/50 = 0.16$.
>
> The new time is $42 + 8/5 = 43.6$ ms, a speedup of about **1.15x**. The ceiling is $50/42 \approx 1.19$. The other 40 ms of off-CPU time and 2 ms of CPU work are untouched.

> [!question] 2. Choose a target  
> A request takes 200 ms. Option A makes a 40 ms function **20x** faster. Option B makes a separate 120 ms database wait **1.5x** faster. Which helps latency more? What if you do both?

> [!check]- Answer & Why
>
> - **A** saves $40 - 2 = 38$ ms, giving 162 ms (1.23x).
> - **B** saves $120 - 80 = 40$ ms, giving 160 ms (1.25x).
>
> **B wins slightly**, although its local factor is far smaller, because it acts on a much larger fraction.
>
> Doing both saves 78 ms, giving 122 ms (about 1.64x). Recompute the whole budget. Multiplying $1.23 \times 1.25$ gives the wrong answer, because each of those figures was calculated with the other part still at its old cost.

> [!question] 3. Transfer: more threads  
> A nightly job takes 10 s on one thread. For 2 s of that it holds a mutex, so this work can only run one thread at a time. The other 8 s splits perfectly across threads. A colleague expects 64 threads on 64 cores to give a 64x speedup. What is your prediction?

> [!check]- Answer & Why  
> Here $f = 0.8$ and $s = 64$:
>
> $$
> S = \frac{1}{0.2 + 0.8/64} \approx 4.7
> $$
>
> The ceiling is $1/0.2 = 5$, even with unlimited threads. The one-at-a-time 2 s is the unchanged remainder. Real results can be worse, since this estimate leaves out the added cost of threads competing for the lock and switching context.

### Retention Anchors

**Core primitives**

- **Improved fraction $f$:** the share of the old total your change touches.
- **Unchanged remainder $1-f$:** the share that stays.
- **Amdahl speedup limit:** $1/(1-f)$.

**Causal edges**

- Faster part → smaller $f/s$ term → less total time, with diminishing returns.
- Larger unchanged remainder → lower ceiling.
- Improved part shrinks → every other part takes a larger *share*, at the same *cost*.

**Boundary conditions**

- A CPU flame graph share is not automatically a share of request latency.
- Latency, throughput and p99 can each need their own budget.
- Overlapping parts or a remainder that changes with load break the simple formula, so measure.

**One-line habit:** before optimizing, set the target's cost to zero and ask whether what remains meets the goal.
