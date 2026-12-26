## Failure Trace 6: Compounding Step Errors

> **[Unverified] This label covers the whole unit.** The arithmetic can be checked by hand. The traces and success rates are invented for teaching and do not measure any real system. Statements about how AI models behave are marked [Inference].

### Advance Organizer

**Goal.** By the end, you can work out how often a whole chain of steps succeeds, and find the longest chain that still meets a target.

**When this applies.** A task needs several steps in a row, and **every** step must be right for the job to count as done.

**What you need first:**

- **Counting runs:** a "95% chance" means about 95 of every 100 runs.
- **Reading a trace:** the *first divergence* is the earliest step where a run went wrong, and later oddities may only be symptoms of it.
- **Percent as a decimal:** $95\% = 0.95$, and "95% of 200" is $0.95 \times 200 = 190$.

**One new phrase:** *end-to-end* means from the first step through the last.

#### The failing trace

An agent handles refunds. It reads from a database, calls outside services and makes changes that persist.

```text
Run 4127   request: "Refund order 8812, unopened blue mug returned"
step 1   read_ticket            ok
step 2   find_order             ok
step 3   get_payment            ok
step 4   check_refund_policy    ok
step 5   compute_amount         ok   -> 18.50
step 6   issue_refund  (write)  ok   -> money sent
step 7   mark_order    (write)  ok
step 8   restock_item  (write)  item="MUG-BLACK"  -> status 200
                                ^ first divergence: the mug was blue
step 9   send_email             ok
step 10  close_ticket           ok
final report: "Refund complete."
```

No error was raised. The arguments were well formed but wrong, and the stock count is now off.

Other runs from the same day fail elsewhere:

| Run | First divergence | What happened |
| --- | --- | --- |
| 4131 | step 2 | Looked up the wrong order number |
| 4140 | step 5 | Computed the wrong amount |
| 4152 | none | All ten steps correct |

No single step is "the broken one." Each step usually works, yet the job often fails.

> [!question] Entry Prediction  
> Suppose each of the 10 steps does its job 95 times in 100. Out of 100 requests, about how many finish with **all ten** steps right?
>
> (a) 95 (b) 90 (c) 60 (d) 10
>
> Write down your choice and your reason.

> [!check]- Answer & Why  
> **(c), about 60**, assuming the steps do not affect each other.
>
> - **95** treats the chain as if it were one step. Each of the ten steps gets its own chance to lose runs.
> - **90** would be about right for two steps, not ten.
> - **10** is far too low, because each step only loses 5% of the runs that *reach* it.

### Conceptual Why + Worked Example

#### Start with two steps

Send 100 requests into step 1.

1. Step 1 gets 95 right, so 95 runs are still correct.
2. Step 2 gets 95% of **those 95** right: $0.95 \times 95 = 90.25$.

So about 90 of 100 runs survive both. The quarter run is an average over many batches of 100.

The second 5% is taken from a smaller group. A run that already went wrong cannot become a fully correct run by doing well later.

**New term: per-step success rate.** Among the runs that reach a step with everything before it correct, this is the share that also get *this* step right. We call it $p$.

"Right" means the correct outcome. A status 200 with the wrong item counts as a failure.

> [!question] Checkpoint 1  
> 200 runs enter a two-step chain. Each step has $p = 0.90$. How many finish correctly?

> [!check]- Answer & Why  
> $200 \times 0.90 = 180$ survive step 1, then $180 \times 0.90 = 162$ survive step 2.
>
> Subtracting 10% of 200 twice gives 160. That is wrong because step 2 only receives 180 correct runs.

#### Now ten steps

Send in 10,000 requests and keep multiplying by 0.95. Counts are rounded to whole runs.

| After step | Still fully correct | Lost at this step |
| --- | --- | --- |
| 0 (start) | 10,000 |  |
| 1 | 9,500 | 500 |
| 2 | 9,025 | 475 |
| 3 | 8,574 | 451 |
| 4 | 8,145 | 429 |
| 5 | 7,738 | 407 |
| 6 | 7,351 | 387 |
| 7 | 6,983 | 368 |
| 8 | 6,634 | 349 |
| 9 | 6,302 | 332 |
| 10 | 5,987 | 315 |

Each lost run is counted once, at its **first divergence**.

```mermaid
flowchart LR
    A["10,000 runs start"] --> S1{"Step 1 right?"}
    S1 -- "9,500 yes" --> S2{"Step 2 right?"}
    S1 -- "500 no" --> F1["First divergence: step 1"]
    S2 -- "9,025 yes" --> M["Steps 3 to 10, same rule"]
    S2 -- "475 no" --> F2["First divergence: step 2"]
    M -- "5,987 correct" --> OK["Job done correctly"]
    M -- "3,038 no" --> F3["First divergence: steps 3 to 10"]
```

**New term: end-to-end success as a repeated product.** Multiply the per-step rates together, one for each step. When all $n$ steps share the same rate, we write this as $p^n$, which is shorthand for $p$ multiplied by itself $n$ times.

$$
0.95^{10} = 0.95 \times 0.95 \times \dots \times 0.95 \approx 0.599
$$

So about **60%** of runs succeed, and about 40% have at least one failure.

#### Check it with random draws

```python
import random

def run_once(p, n):
    for step in range(n):
        if random.random() >= p:   # this step failed
            return False
    return True

runs = 100_000
wins = 0
for i in range(runs):
    if run_once(0.95, 10):
        wins = wins + 1
print(wins / runs)
```

I did not run this script here. The math says it should print a value close to 0.599, varying slightly between runs.

#### Worked example: how long can the chain be?

**Task:** $p = 0.95$, and at least 80% of runs must succeed end-to-end.

**Procedure:** multiply one step at a time, and stop before the result drops below the target.

| Steps | Success | Meets 80%? |
| --- | --- | --- |
| 1 | 0.950 | yes |
| 2 | 0.903 | yes |
| 3 | 0.857 | yes |
| 4 | 0.815 | yes |
| 5 | 0.774 | **no** |

**Longest chain: 4 steps.** Adding steps can never raise the product, because every rate is at most 1. That is why you can stop at the first miss.

The same procedure as code:

```python
def longest_chain(p, target):
    n = 0
    success = 1.0
    while success * p >= target:   # would one more step still pass?
        success = success * p
        n = n + 1
    return n, success
```

#### Step count as a design choice

**New idea:** the number of steps that can go wrong is partly something *you* choose. The refund job needs ten actions, but the model does not have to perform all ten. Ordinary code can do the fixed ones.

| Action | Who does it | Why |
| --- | --- | --- |
| read_ticket | model | Free text must be understood |
| find_order | model | Picks search values from that text |
| get_payment | code | The order ID is already known |
| check_refund_policy | model | Judges whether the case qualifies |
| compute_amount | code | Plain arithmetic |
| issue_refund, mark_order, restock_item | code | Copy known values into fixed calls |
| send_email | model | Writes the message |
| close_ticket | code | Always the same action |

That leaves 4 model steps and 6 code steps. Code can still fail, for example on a timeout, so assume 0.999 per code step rather than 1.

$$
0.95^4 \times 0.999^6 \approx 0.815 \times 0.994 \approx 0.810
$$

End-to-end success rises from about 60% to about **81%**, with the same assumed model rate. The restock call now copies the item from the order record, so the model can no longer pick the wrong color *at that step*. A wrong order found at step 2 would still carry through.

> [!question] Checkpoint 2  
> A teammate merges two model steps ($p = 0.95$ each) into one bigger step. Testing shows the merged step has $p = 0.88$. Did this help?

> [!check]- Answer & Why  
> **No.** The two separate steps give $0.95 \times 0.95 = 0.9025$, which beats 0.88.
>
> Fewer steps help only if the new step's **measured** rate beats the product it replaces. A harder step can cost more than it saves.

### Faded Example

A five-step account setup chain has these per-step rates:

| Step | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- |
| $p$ | 0.98 | 0.98 | 0.90 | 0.98 | 0.98 |

**Done for you.** The rates differ, so multiply each one in turn. After steps 1 and 2: $0.98 \times 0.98 = 0.9604$.

> [!question] Fill in the rest
>
> 1. Finish the product through step 5.
> 2. You can make **one** change: raise step 3 to 0.98, or raise step 1 to 0.999. Which helps more?
> 3. With every step at 0.98 and a target of 90%, what is the longest chain?

> [!check]- Answer & Why
>
> 1. $0.9604 \times 0.90 = 0.8644$, then $\times 0.98 = 0.8471$, then $\times 0.98 \approx 0.830$. About **83%**.
> 2. **Raise step 3.** That gives $0.98^5 \approx 0.904$. Raising step 1 gives only about 0.846. The weakest step has the most room to improve.
> 3. **5 steps** (0.904). Six steps give about 0.886, which misses the target.

### Boundary Conditions & Failure Modes

#### When failures are linked

Multiplying assumes something about how the rates were measured.

Suppose you test two steps **separately**, handing each one correct input for the same 100 requests. Each fails on 20. How many requests get both right? It depends on *which* requests fail.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 530 185" width="100%" role="img" aria-label="Three cases for two steps that each fail 20 of 100 requests: 80, 64 or 60 succeed" font-family="sans-serif" font-size="12">  
<title>Overlap of failures changes end-to-end success (svg_diagram)</title>  
<text x="0" y="32" fill="currentColor">Same requests</text>  
<rect x="115" y="15" width="320" height="26" fill="`#2f7d55`" /><rect x="435" y="15" width="80" height="26" fill="`#9c3028`" />  
<text x="275" y="32" fill="`#ffffff`" text-anchor="middle">80 succeed</text><text x="475" y="32" fill="`#ffffff`" text-anchor="middle">20 both</text>  
<text x="0" y="77" fill="currentColor">No link</text>  
<rect x="115" y="60" width="256" height="26" fill="`#2f7d55`" /><rect x="371" y="60" width="64" height="26" fill="`#a85d0f`" /><rect x="435" y="60" width="16" height="26" fill="`#9c3028`" /><rect x="451" y="60" width="64" height="26" fill="`#a85d0f`" />  
<text x="243" y="77" fill="`#ffffff`" text-anchor="middle">64 succeed</text><text x="403" y="77" fill="`#ffffff`" text-anchor="middle">16</text><text x="443" y="77" fill="`#ffffff`" text-anchor="middle">4</text><text x="483" y="77" fill="`#ffffff`" text-anchor="middle">16</text>  
<text x="0" y="122" fill="currentColor">No overlap</text>  
<rect x="115" y="105" width="240" height="26" fill="`#2f7d55`" /><rect x="355" y="105" width="80" height="26" fill="`#a85d0f`" /><rect x="435" y="105" width="80" height="26" fill="`#a85d0f`" stroke="`#ffffff`" />  
<text x="235" y="122" fill="`#ffffff`" text-anchor="middle">60 succeed</text><text x="395" y="122" fill="`#ffffff`" text-anchor="middle">20 step 1</text><text x="475" y="122" fill="`#ffffff`" text-anchor="middle">20 step 2</text>  
<rect x="115" y="155" width="12" height="12" fill="`#2f7d55`" /><text x="132" y="166" fill="currentColor">both right</text>  
<rect x="220" y="155" width="12" height="12" fill="`#a85d0f`" /><text x="237" y="166" fill="currentColor">one step fails</text>  
<rect x="355" y="155" width="12" height="12" fill="`#9c3028`" /><text x="372" y="166" fill="currentColor">both fail</text>  
</svg>

Only the middle case equals $0.8 \times 0.8 = 0.64$.

The per-step rate as defined earlier handles this. In the top case, all 80 runs that pass step 1 also pass step 2, so step 2's rate *among arrivals* is 100%, not 80%. The error comes from multiplying rates that were measured separately.

The same counting applies to ten steps that each fail 5 of 100 requests. Success can be anywhere from **50** (no overlap) to **95** (the same 5 requests every time). The figure of 60 is the no-link case.

[Inference] (based on observed patterns) Real agent failures are often linked. An unclear request may trip several steps, and one service outage may hit several calls. I cannot verify how strong this is in your system, so measure whole runs as well as single steps.

#### Other limits

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| [Inference] (based on observed patterns) Long message lists dilute constraints or hold stale observations | Later steps may do worse than early ones, so one fixed $p$ can be too hopeful | Measure the rate by step position |
| Step count differs between runs | Using the average count can mislead | Compute each length, then average by share of runs |
| A step gets a second try | The one-try rate no longer describes it | Measure the rate with the retry included, and remember that retrying a write can duplicate it |
| Rate measured from very few runs | 10 of 10 does not show that $p = 1$ | Collect more runs and treat the figure as rough |
| `longest_chain` with $p = 1$ and a target of 1 or less | The loop never stops | Reject that input or add a step limit |

For the second row: if half of runs take 6 steps and half take 14, with $p = 0.95$, success is $(0.735 + 0.488) / 2 \approx 0.61$.

A failed run is also **not** the same as nothing happening. Run 4127 sent money before it failed. The product tells you how often the whole job is right, not what a wrong run leaves behind.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> An agent runs 8 steps, each with $p = 0.97$. The target is 85% end-to-end success, and the steps are assumed not to affect each other.
>
> 1. Does the chain meet the target?
> 2. What is the longest chain that does?

> [!check]- Answer & Why
>
> 1. **No.** $0.97^8 \approx 0.784$, or about 78%. A high per-step rate still shrinks when applied eight times.
> 2. **5 steps.** The products are 0.970, 0.941, 0.913, 0.885, 0.859, then 0.833. The sixth is the first to fall below 0.85.

> [!question] Transfer: compare two designs  
> A travel booking job has two designs. The target is 80%.
>
> - **A:** 12 model steps, each $p = 0.98$. Step 6 charges the customer's card.
> - **B:** 5 larger model steps, each $p = 0.96$, plus 7 code steps, each $p = 0.999$.
>
> 1. Which design meets the target?
> 2. In design A, in what share of runs is the charge made correctly but the whole job does **not** end correctly?
> 3. Name one reason your answer to part 1 might not hold in live use.

> [!check]- Answer & Why
>
> 1. **Only B.** A gives $0.98^{12} \approx 0.785$. B gives $0.96^5 \times 0.999^7 \approx 0.815 \times 0.993 \approx 0.810$. B wins despite a lower model rate, because it has far fewer model steps.
> 2. About **10%**. Correct through step 6 is $0.98^6 \approx 0.886$. Subtract the runs correct through step 12: $0.886 - 0.785 \approx 0.101$. These runs leave a real charge behind in an unfinished or wrong job.
> 3. Any one of these: failures may be linked; rates may have been measured on separate steps or too few runs; later steps may degrade as history grows. B's margin is only about 1 point, so a small error in the rates could erase it.

### Retention Anchors

**Decision triggers**

- "Every step must be right" means multiply.
- "Each step is 95% reliable" means ask how many steps there are.
- A missed target means raising the weakest rate, or reducing the number of steps the model performs.

**Invariants**

- End-to-end success can never exceed the success of any step the job depends on.
- Ten steps at 0.95, with no links, give about 0.60.
- Every failed run has exactly one first divergence.

**Error traps**

- Quoting one step's rate as the whole task's rate.
- Treating the product as exact when rates were measured separately.
- Counting "no error raised" as success.
- Merging steps without measuring the merged step.
- Forgetting that failed runs may already have written something.
