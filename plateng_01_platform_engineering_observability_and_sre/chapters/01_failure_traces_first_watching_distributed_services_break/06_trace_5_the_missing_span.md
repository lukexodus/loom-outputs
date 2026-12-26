## Trace 5: The Missing Span

### Advance Organizer

In **One Checkout Request, Many Places to Fail**, you saw that a single checkout passes through a chain of services, and any link in that chain can be where it goes wrong.

This unit asks a harder question: **what if the request is slow, every service says it succeeded, and nobody logged an error?**

You will learn to read **timed records**, subtract one from another, and find time that no record explains. This is a basic move for diagnosing slow services, because it tells you where to look next, even when it cannot yet tell you the cause.

| You already know | This unit adds |
| --- | --- |
| Latency and percentiles (p50, p99) | Where one slow request spent its time |
| Service call chains and timeouts | A record for each timed step |
| Errors and success ratios | Failures that raise no error at all |

### The Failure

A customer's checkout takes **1240 ms**. It succeeds. The error logs of all three services (checkout, inventory, payment) are empty.

Each service wrote down how long some of its own steps took. One such note is called a **span**: a *timed record of one operation*, saying what was done, when it started, how long it took and how it ended.

Assume these six spans have already been picked out as belonging to this one checkout. Each service measures start times on **its own clock**, counting from the moment its first span here began. Calls listed here happen one after another.

| Span | Service | Operation timed | Start (ms) | Duration (ms) | Outcome |
| --- | --- | --- | --- | --- | --- |
| A | checkout | handle the checkout | 0 | 1240 | ok |
| B | checkout | call inventory | 20 | 80 | ok |
| C | checkout | call payment | 110 | 1100 | ok |
| D | inventory | handle "reserve items" | 0 | 70 | ok |
| E | payment | handle "charge card" | 0 | 180 | ok |
| F | payment | call the bank | 15 | 150 | ok |

> [!question] Entry Prediction  
> Commit to one answer before reading on. Where did most of the 1240 ms go?
>
> 1. The bank was slow.
> 2. Payment's own code was slow while handling the charge.
> 3. Somewhere that none of these spans describes.

> [!check]- Answer & Why  
> **Answer 3.** The bank call took only 150 ms (span F). Payment's whole handling took only 180 ms (span E). Yet checkout waited 1100 ms for payment (span C). The difference, 920 ms, is described by no span from payment.

### Intuition to Formalism

#### Concrete: two stopwatches

You phone a shop and time the whole call: **11 minutes**. The clerk separately times how long they spent working on your question: **2 minutes**.

Both stopwatches are correct. The other 9 minutes are real too. You may have been on hold, the line may have dropped and been redialled, or the clerk may have set the phone down before hanging up. The clerk's stopwatch cannot tell you, because it was not running then.

Checkout's span C is your stopwatch. Payment's span E is the clerk's.

#### Representational: draw the spans as bars

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 330" width="100%" role="img" font-family="sans-serif" font-size="12" fill="currentColor">  
<title>Timed records for one slow checkout (svg_diagram)</title>  
<desc>Checkout waits 1100 ms for payment, but payment's handling record covers only 180 ms, leaving 920 ms unaccounted.</desc>  
<text x="4" y="18" font-weight="bold">One slow checkout (svg_diagram)</text>  
<text x="4" y="55">A checkout: handle</text>  
<rect x="180" y="40" width="470" height="24" fill="`#3b82f6`" fill-opacity="0.3" stroke="`#3b82f6`" />  
<text x="415" y="56" text-anchor="middle">1240 ms</text>  
<text x="4" y="100">B, C checkout: calls</text>  
<rect x="187.6" y="85" width="30.3" height="24" fill="`#3b82f6`" fill-opacity="0.3" stroke="`#3b82f6`" />  
<text x="202.7" y="101" text-anchor="middle">B</text>  
<rect x="221.7" y="85" width="416.9" height="24" fill="`#3b82f6`" fill-opacity="0.3" stroke="`#3b82f6`" />  
<text x="430" y="101" text-anchor="middle">C: call payment, 1100 ms</text>  
<text x="4" y="145">D inventory: reserve</text>  
<rect x="189.5" y="130" width="26.5" height="24" fill="`#10b981`" fill-opacity="0.35" stroke="`#10b981`" />  
<text x="222" y="146">70 ms</text>  
<text x="4" y="190">E payment: charge</text>  
<rect x="221.7" y="175" width="174.3" height="24" fill="`#f59e0b`" fill-opacity="0.18" stroke="`#d97706`" stroke-dasharray="6 4" />  
<text x="308.8" y="191" text-anchor="middle">no record</text>  
<rect x="396" y="175" width="68.2" height="24" fill="`#8b5cf6`" fill-opacity="0.35" stroke="`#8b5cf6`" />  
<text x="430" y="191" text-anchor="middle">180 ms</text>  
<rect x="464.2" y="175" width="174.4" height="24" fill="`#f59e0b`" fill-opacity="0.18" stroke="`#d97706`" stroke-dasharray="6 4" />  
<text x="551.4" y="191" text-anchor="middle">no record</text>  
<text x="4" y="235">F payment: call bank</text>  
<rect x="401.7" y="220" width="56.9" height="24" fill="`#8b5cf6`" fill-opacity="0.35" stroke="`#8b5cf6`" />  
<text x="466" y="236">150 ms</text>  
<line x1="180" y1="260" x2="650" y2="260" stroke="currentColor" />  
<text x="180" y="276" text-anchor="middle">0</text>  
<text x="415" y="276" text-anchor="middle">620</text>  
<text x="650" y="276" text-anchor="middle">1240 ms</text>  
<text x="4" y="300">Orange dashed areas together: 920 ms of C that payment's spans do not cover.</text>  
<text x="4" y="318">E's position inside C is drawn in the middle only as a placeholder. It is unknown.</text>  
</svg>

Why is E's position unknown? Two machines' clocks can disagree, so "payment's 0 ms" cannot be placed exactly on checkout's clock. **Durations are still safe to compare**, because each one was measured start-to-stop on a single clock.

#### Worked Example: account for every millisecond

**Step 1. Start with the outermost span.** A lasted 1240 ms. That is the total you must explain.  
*Why:* it covers the whole request as checkout experienced it.

**Step 2. Subtract what is inside it.** B and C ran one after another:

$$
1240 - (80 + 1100) = 60 \text{ ms}
$$

*Why:* this is time checkout spent outside both calls. It is small.

**Step 3. Compare each call with the other side's handling.**

$$
\text{inventory: } 80 - 70 = 10 \qquad \text{payment: } 1100 - 180 = 920
$$

*Why:* the caller's span includes getting there and back. The receiver's span includes only the part it timed. A few milliseconds of difference is ordinary travel and handling. 920 ms is not.

**Step 4. Go one level deeper.** Inside E, the bank call explains 150 of 180 ms, leaving 30 ms.

**Step 5. Check the sum.**

| Piece | Time (ms) |
| --- | --- |
| Checkout, outside its calls | 60 |
| Inventory call, outside D | 10 |
| D, inventory handling | 70 |
| **Payment call, outside E** | **920** |
| E, outside the bank call | 30 |
| F, the bank call | 150 |
| **Total** | **1240** |

*Why:* if the pieces do not add back to the total, you subtracted something twice or missed something. Here, 920 of 1240 ms (about 74%) is unexplained.

#### Abstract: the rule

An **unaccounted gap** is time inside a request that no more detailed record explains.

$$
\text{gap} = \text{outer duration} - \text{time covered by inner spans}
$$

If inner operations **overlap** (run at the same time), count the shared time only once. Adding their durations would count it twice and hide part of the gap.

A span is evidence about **only what it timed**. Time with no span is *unknown*. It is neither known to be fine nor known to be broken.

### First-Principles Mechanism & Misconceptions

#### Why gaps exist

A span exists only where someone's code starts and stops a timer. Payment's timer starts when its **handler** (the code that does the work for one request) starts running.

But the request may arrive while every **worker** (a slot that handles one request at a time) is busy. It then waits in a queue, as in your producer and consumer model. The handler's timer has not started yet, so that wait is absent from E and still present in C.

```mermaid
flowchart TD
    S["Caller's timer starts"] --> B["BEFORE: connection setup, network travel, failed earlier attempt, wait for a free worker"]
    B --> H1["Receiver's timer starts"]
    H1 --> I["INSIDE: timed calls, plus untimed code, waits and pauses"]
    I --> H2["Receiver's timer stops"]
    H2 --> A["AFTER: reply travels back, caller is too busy to read it"]
    A --> E["Caller's timer stops"]
```

For our 920 ms, the candidates are things that **could** be there. None is proven.

| Where | Candidate | What it means |
| --- | --- | --- |
| Before E | Waiting for a free worker | Arrivals outpaced service for a while |
| Before E | Slow connection setup or network | Opening the line to payment, or data in transit, stalled |
| Before E | A first attempt timed out, then a retry worked | E describes only the attempt that succeeded |
| Before E | An attempt hit a process that was killed for memory | The killed process never wrote its span |
| After E | Slow sending or receiving of the reply | E's timer had already stopped |
| After E | Checkout itself was paused or overloaded | The reply arrived, but nobody read it yet |

A pause can happen when a language **runtime** (the machinery running your program) stops your code briefly to reclaim unused memory.

To narrow the list, **time a smaller piece**. For example, record each attempt separately in checkout, and record when payment first receives a request as well as when its handler starts.

#### Why no error appears

An error line appears only if some code **notices** a problem and **chooses to write** it. That can fail in three ways:

1. **Nobody noticed.** Waiting in a queue is not an error to any line of code.
2. **Someone noticed and handled it quietly.** The error was caught, then retried or replaced.
3. **Nobody could write.** A process killed for running out of memory gets no chance to record its last moments.

This leads to the third idea. A **silent failure** is when something does not do its job (wrong result, lost work, or far slower than promised) and no error reports it.

#### Misconception: "No logged error means nothing went wrong there"

> [!question] Predict  
> The service that works out delivery fees has stopped answering. Checkout runs this code. What appears in checkout's error log, what does the customer see, and how much time is added?
>
> 
>
```python
def delivery_fee(order):
    for attempt in range(3):
        try:
            return fee_service.quote(order, timeout=0.3)  # seconds
        except TimeoutError:
            continue   # try again, write nothing
    return 0           # carry on without a fee
```

> [!check]- Answer & Why  
> **Refute:** The error log shows **nothing**. The checkout **succeeds**. Yet something went badly wrong.
>
> - Three attempts each wait 0.3 s, adding about **900 ms**.
> - The fee becomes **0**, so every affected customer gets free delivery and the business loses money.
> - The struggling fee service receives **3 times** the requests, which is load amplification.
>
> **Why the belief fails:** the error existed inside the program, but the code caught it and discarded it. An empty log means only that *no code wrote a line*.
>
> **Repair:** time each attempt, record that the fallback was used, and check results and durations as well as error lines. Whether a fee of 0 is an acceptable fallback is a decision someone should make on purpose.

#### Boundary conditions

- **A gap is not automatically a fault.** 10 ms of travel between B and D is normal.
- **A silent failure need not leave a gap.** A wrong answer returned instantly has perfectly ordinary timing.
- **A fully timed operation can still be a mystery inside.** F says the bank call took 150 ms, but nothing says how the bank spent it.

### Contrasting Cases

A gap is about **missing explanation of time**. A silent failure is about **a broken job with no alarm**. They are separate questions.

Assume each page or request below is promised to finish within 500 ms.

| Case | What happens | Error line? | Gap? | Silent failure? |
| --- | --- | --- | --- | --- |
| **1. Hidden wait** | A report takes 900 ms. Its only inner span is a 200 ms database query. It waited for one of a few shared database connections, which was not timed. | No | **Yes**, 700 ms | **Yes**, broke the promise |
| **2. Quiet default** | A stock check fails in 40 ms. Code catches the error and shows "0 in stock". | No | No | **Yes**, wrong answer |
| **3. Dropped receipt** | The email queue is full. Code throws away the new receipt and returns "ok". | No | No | **Yes**, lost work |
| **Non-example: loud timeout** | A bank call hits its 1000 ms timeout. Its span says "error", an error line is written and the customer is told. | Yes | No | **No**, it failed openly |

The non-example is still a failure, and a slow one. But its time is explained and its error is visible.

### Faded Example

Now you finish the accounting. A "show cart" request takes 900 ms. All outcomes are ok and no errors are logged. The calls happen one after another.

| Span | Service | Operation timed | Start (ms) | Duration (ms) |
| --- | --- | --- | --- | --- |
| G | cart | handle "show cart" | 0 | 900 |
| H | cart | call pricing | 30 | 840 |
| I | pricing | handle "price cart" | 0 | 820 |
| J | pricing | call tax | 520 | 290 |
| K | tax | handle "compute tax" | 0 | 285 |

**Done for you:**

- Cart outside its call: $900 - 840 = 60$ ms.
- Pricing call outside I: $840 - 820 = 20$ ms.

> [!question] Your steps
>
> 1. How much of span I is unaccounted, and how much of that falls **before** the tax call?
> 2. Name three things that could be hiding there.
> 3. Why is "pricing had no free worker" a poor candidate for that stretch?

> [!check]- Answer & Why
>
> 1. $820 - 290 = 530$ ms unaccounted. I and J are on the **same clock**, so their positions can be compared: **520 ms** is before the tax call and $820 - (520 + 290) = 10$ ms is after it.
> 2. Any three of: slow untimed code (such as a long loop), an untimed database read, waiting for a free database connection, waiting for a **lock** (a "one at a time" marker on shared data), rebuilding an expired cache entry, or a runtime memory-cleanup pause.
> 3. Waiting for a worker happens **before I starts**. It would appear in the difference between H and I, which is only 20 ms. The 520 ms begins after the handler was already running.
>
> **Check the sum:** $60 + 20 + 530 + 5 + 285 = 900$. The 5 ms is $290 - 285$.

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> Explain why time can be missing from a receiver's spans, and why something can go wrong with no error line.

> [!check]- Answer & Why  
> A span covers only what happens between a timer's start and stop. Anything before, after or without a timer is not described by it. An error line exists only if code notices a problem and writes it, so it is missing when nobody notices (waiting), someone handles it quietly (catch and replace), or the process cannot write (killed).

> [!question] 2. Discrimination  
> Label each as **gap**, **silent failure**, **both** or **neither**. The promise is 500 ms.
>
> - (a) Caller 40 ms, receiver 36 ms, correct answer.
> - (b) Caller 60 ms, receiver 55 ms. A failed price lookup was replaced with a price of 0.
> - (c) Caller 2000 ms, receiver 50 ms, correct answer, no error line.
> - (d) Caller 1000 ms, receiver 995 ms. An error is returned and logged, and the receiver's inner span shows a 990 ms failed database call.

> [!check]- Answer & Why
>
> - (a) **Neither.** 4 ms is ordinary overhead and the job was done.
> - (b) **Silent failure.** The timing is fine but the result is wrong and unreported.
> - (c) **Both.** 1950 ms has no explanation, and the promise was broken with no alarm.
> - (d) **Neither.** It is a loud failure: the time is explained and the error is visible.

> [!question] 3. Novel transfer  
> A clinic booking request takes 3100 ms and succeeds. No errors are logged.
>
| Service | Operation timed | Start (ms) | Duration (ms) |
| --- | --- | --- | --- |
| booking | handle "book slot" | 0 | 3100 |
| booking | call calendar | 20 | 3060 |
| calendar | handle "reserve slot" | 0 | 1040 |
>
> Booking's calling library has a 2000 ms timeout, retries once and writes nothing. Find the largest gap, list at least three candidates, and say what you would time next.

> [!check]- Answer & Why  
> **Gap:** $3060 - 1040 = 2020$ ms inside the calendar call. Booking's own extra is only 40 ms. The 1040 ms of calendar handling is slow too, and has no inner spans to break it down.
>
> **Candidates:** a first attempt that timed out at 2000 ms before a successful retry; waiting for a free calendar worker; slow connection setup or network; a slow or delayed reply.
>
> **The trap:** $2000 + 1040 = 3040$, which fits the hidden retry neatly. A fit is **not proof**, since a 2000 ms queue wait would look the same in these three spans. If the first attempt did happen, its missing span also needs explaining: perhaps it never reached calendar, was still waiting, or the process was killed.
>
> **Time next:** each attempt separately in booking, and the stretch in calendar from receiving a request to starting its handler. Separately, add spans inside the 1040 ms handling.

> [!question] 4. Spiral link: percentiles and the slow tail  
> Out of 10,000 checkouts, 150 took more than 1000 ms and none returned an error. The target is that 99% succeed **within 1000 ms**.
>
> - (a) Is p99 above or below 1000 ms?
> - (b) Compare the success ratio counting errors only with the one counting the time limit. Is the error budget exceeded?
> - (c) A typical checkout shows a 190 ms payment call and 180 ms payment handling. The slow one above showed 1100 ms and 180 ms. What does this tell you?

> [!check]- Answer & Why
>
> - (a) **Above.** p99 is at position 9,900 in the sorted list. Only 9,850 requests are at or below 1000 ms.
> - (b) Errors only: **100%**. With the time limit: $9850 / 10000 = 98.5\%$. The budget is $(1 - 0.99) \times 10000 = 100$ requests, and 150 failed the target, so it is **exceeded by 50**. Counting only errors would hide all of them.
> - (c) Payment's handling time is unchanged, while the unexplained part grew from 10 ms to 920 ms. For this pair, the extra payment-call time is **entirely outside the handler**, so speeding up the handler's code would not have removed it. One pair of requests does not show that all 150 slow ones behave this way.

### Retention Anchors

**Primitives**

- **Span:** a timed record of one operation.
- **Unaccounted gap:** time that no more detailed record explains.
- **Silent failure:** a job not done properly, with no error reporting it.

**Causal edges**

- Timer starts after the wait → the wait is missing from the receiver's span.
- Caller duration minus receiver duration → time spent outside the receiver's timer.
- Error caught and discarded → empty log, possibly wrong result and extra delay.
- Process killed mid-operation → its span is usually never written.

**Refuted**

- ~~No logged error means nothing went wrong there.~~ It means only that no error line was written.
- ~~Every span says ok, so the request was fine.~~ Check the total time, the gaps and the results.

**The move:** take the outer duration, subtract what is explained, list what could be in the remainder, then time a smaller piece.
