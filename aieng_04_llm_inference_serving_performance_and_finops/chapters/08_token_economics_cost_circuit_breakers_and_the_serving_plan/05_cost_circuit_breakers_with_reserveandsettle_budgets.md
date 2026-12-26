## Cost Circuit Breakers with Reserve-and-Settle Budgets

**[Inference] This label covers the whole unit, because it contains some inferences and code I have not run.** Those are tagged where they appear. All prices, token counts and logs are invented teaching data.

### Advance Organizer

**Goal:** build a *budget guard*, a small piece of gateway code that decides whether a model call may be sent, so that many calls running at once cannot together spend more than a money limit.

**When it applies:** any time calls that share one budget can overlap, such as a workflow that sends several calls in parallel.

**What you need first, and why:**

| You already know | One-sentence refresher | Why we need it |
| --- | --- | --- |
| Per-workflow cost attribution | Each call is tagged with its workflow and tenant (customer), and its cost comes from the usage it reports. | A budget needs to know whose money is being spent. |
| Circuit breakers for failing backends | A breaker stops sending calls when a condition trips. | Here the condition is money instead of failure rate. |
| Token buckets | An allowance is deducted before work is admitted. | The budget guard also deducts first. |

**One convenient unit.** A *microdollar* (µUSD) is one millionth of a dollar. A price of $2 per million tokens is therefore exactly 2 µUSD per token. This lets us work in whole numbers.

**Your path:** you can already measure what a call *did* cost. Now you will control what calls are *allowed* to cost, before you know the final figure.

> [!question] Entry Prediction  
> One run of a workflow has a budget of 100,000 µUSD ($0.10), and 40,000 is already spent. Five calls start at the same moment. Each is estimated at 30,000. Before each call, the guard checks: "Is the remaining budget at least 30,000?" Each call ends up costing 28,000.
>
> How many calls are sent, and what is the final spend?

> [!check]- Answer & Why  
> **All five are sent, and the final spend is 180,000 µUSD ($0.18), which is 80% over the limit.**
>
> No call has finished when the others are checked, so all five see 60,000 remaining. Each check is correct on its own. Together they are wrong: 40,000 + 5 × 28,000 = 180,000.

---

### Conceptual Why + Worked Example

#### Concept 1: the concurrent overspend race

Here is what the gateway log looks like under check-only logic:

```
time_ms  call  event   remaining_seen  action
0        A     check   60000           send
1        B     check   60000           send
2        C     check   60000           send
3        D     check   60000           send
4        E     check   60000           send
2400     A     usage   -               cost 28000
2410     B     usage   -               cost 28000
...      (C, D, E report later: total spend 180000)
```

A **race condition** is a bug where the result depends on how the timing of simultaneous actions overlaps. The **concurrent overspend race** is the money version: several calls read the same remaining balance before any of them has changed it.

The misconception to drop is that **checking the remaining budget before each call is enough**. A check only *reads*. It leaves no mark for the next caller to see.

#### Concept 2: reserve, then settle

**Concrete picture:** a hotel places a hold on your card at check-in, then charges the real bill at checkout and frees the rest.

- **Reserve:** before the call, set aside the most it can cost.
- **Settle:** after the call, remove that hold and record what it really cost.

**Where the analogy breaks:** a hotel can sometimes charge more than its hold. Our guard cannot undo a call already billed, so its hold must be a true **upper bound** (a number the real cost never exceeds).

```mermaid
sequenceDiagram
    participant A as Call A
    participant B as Call B
    participant C as Call C
    participant L as Budget ledger
    Note over A,L: Available 60,000. Each call may cost 30,000
    A->>L: Reserve 30,000
    L-->>A: Held, 30,000 still available
    B->>L: Reserve 30,000
    L-->>B: Held, 0 still available
    C->>L: Reserve 30,000
    L-->>C: Refused, nothing is sent
    A->>L: Settle at 28,000
    L-->>A: Hold removed, 2,000 available again
```

A **ledger** is just the record of money for one budget. It holds three numbers: `limit`, `spent` (settled) and `reserved` (held for calls still running).

The admission rule is:

$$
\text{spent} + \text{reserved} + \text{new hold} \le \text{limit}
$$

#### Concept 3: per-run and per-window budgets

| Budget | Limits | Stops | Starts fresh |
| --- | --- | --- | --- |
| **Per-run** | One execution of a workflow | A single unusually expensive task | With each new run |
| **Per-window** | All calls by a tenant or workflow in a time period | Many cheap runs adding up | With each new period, such as each hour |

A call must fit **every** budget that applies to it. It is reserved in all of them or in none.

**Link back to token buckets.** A requests-per-minute or tokens-per-minute limit controls *speed*. For example, 100,000 output tokens per minute at 10 µUSD each is $1 per minute, or $1,440 if it runs all day. A window budget controls the *total*. Also, a bucket refills gradually with time, while our window starts fresh all at once and returns unused holds at settlement.

#### Worked example

**Setup:** input costs 2 µUSD per token and output costs 10. The run limit is 100,000, with 40,000 spent. Each call has 10,000 input tokens and `max_tokens` = 1,000 (the most output tokens it may generate).

**Step 1: compute the hold.**

$$
10{,}000 \times 2 + 1{,}000 \times 10 = 30{,}000
$$

*Why `max_tokens`?* [Inference, based on observed patterns of LLM generation] You cannot know an answer's length before generation ends. The limit you send is the figure you can plan around.

**Step 2: check and reserve as one indivisible step.**

*Why indivisible?* If A and B could both check before either writes its hold, the same race would return. An **atomic** step is one that no other caller can interrupt. In one program, a **lock** does this: only one caller can hold it at a time.

**Step 3: send the call, with that same `max_tokens`.** *Why?* A hold based on a limit you never send bounds nothing.

**Step 4: settle.** Call A used 800 output tokens: 20,000 + 8,000 = 28,000.

*Why remove the whole 30,000 and add 28,000?* The guess is replaced by the fact, which frees 2,000.

**Step 5: trace all five calls.**

| Event | spent | reserved | spent + reserved | Result |
| --- | --- | --- | --- | --- |
| Start | 40,000 | 0 | 40,000 |  |
| A reserves | 40,000 | 30,000 | 70,000 | admitted |
| B reserves | 40,000 | 60,000 | 100,000 | admitted |
| C, D, E try | 40,000 | 60,000 | 100,000 | refused |
| A settles | 68,000 | 30,000 | 98,000 |  |
| B settles | 96,000 | 0 | 96,000 | final |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 620 215" width="100%" role="img" aria-label="Three budget bars. Check-only spending runs far past the limit line. Reserved amounts stop at the line. Settled spending ends just before it.">  
<title>Budget bars against the limit (svg_diagram)</title>  
<g font-family="sans-serif" font-size="13" fill="currentColor">  
<text x="20" y="18">Check-only, final: 180,000</text>  
<text x="20" y="80">Reserve, peak: 100,000</text>  
<text x="20" y="142">After settling, final: 96,000</text>  
<text x="290" y="207">limit 100,000</text>  
</g>  
<rect x="20" y="26" width="120" height="24" fill="`#8a8a8a`" />  
<g fill="`#d9534f`" stroke="`#ffffff`">  
<rect x="140" y="26" width="84" height="24" />  
<rect x="224" y="26" width="84" height="24" />  
<rect x="308" y="26" width="84" height="24" />  
<rect x="392" y="26" width="84" height="24" />  
<rect x="476" y="26" width="84" height="24" />  
</g>  
<rect x="20" y="88" width="120" height="24" fill="`#8a8a8a`" />  
<g fill="`#f0ad4e`" stroke="`#ffffff`" stroke-dasharray="4 3">  
<rect x="140" y="88" width="90" height="24" />  
<rect x="230" y="88" width="90" height="24" />  
</g>  
<rect x="20" y="150" width="120" height="24" fill="`#8a8a8a`" />  
<g fill="`#3c9d5d`" stroke="`#ffffff`">  
<rect x="140" y="150" width="84" height="24" />  
<rect x="224" y="150" width="84" height="24" />  
</g>  
<line x1="320" y1="22" x2="320" y2="192" stroke="currentColor" stroke-width="2" />  
</svg>

Grey is earlier spend, red is unguarded calls, dashed orange is holds, and green is settled cost.

#### The guard in code

[Unverified] I have not executed this code.

```python
import threading

PRICE_IN = 2     # microdollars per input token
PRICE_OUT = 10   # microdollars per output token
lock = threading.Lock()

def cost(input_tokens, output_tokens):
    return input_tokens * PRICE_IN + output_tokens * PRICE_OUT

def new_budget(limit):
    return {"limit": limit, "spent": 0, "reserved": 0}

def reserve(budgets, amount):
    with lock:                      # one caller at a time
        for b in budgets:           # first check every budget
            if b["spent"] + b["reserved"] + amount > b["limit"]:
                return False
        for b in budgets:           # only then hold in every budget
            b["reserved"] += amount
        return True

def settle(budgets, held, actual):
    with lock:
        for b in budgets:
            b["reserved"] -= held
            b["spent"] += actual

def guarded_call(budgets, input_tokens, max_tokens, call_model):
    held = cost(input_tokens, max_tokens)
    if not reserve(budgets, held):
        return None                 # breaker open: nothing is sent
    actual = held                   # if usage is unknown, assume the worst
    try:
        reply = call_model(max_tokens)
        actual = cost(reply["input_tokens"], reply["output_tokens"])
        return reply
    finally:                        # runs after success OR error
        settle(budgets, held, actual)
```

Window budgets can live in a dictionary keyed by tenant and hour:

```python
windows = {}

def window_budget(tenant, hour, limit):
    with lock:
        if (tenant, hour) not in windows:
            windows[(tenant, hour)] = new_budget(limit)
        return windows[(tenant, hour)]
```

Pass `[run_budget, window_budget(...)]` to `guarded_call`. A call that starts in one hour and ends in the next settles against the hour where it was reserved.

> [!question] Checkpoint  
> Why is the lock **not** held while `call_model` runs?

> [!check]- Answer & Why  
> Holding it would let only one call run at a time, destroying parallelism. The lock only protects the short read-and-write of the ledger. The recorded hold protects the money during the long call.

---

### Faded Example

Prices stay at 2 and 10.

| Ledger | limit | spent | reserved |
| --- | --- | --- | --- |
| Run | 100,000 | 10,000 | 0 |
| Tenant, this hour | 200,000 | 150,000 | 0 |

Three identical calls arrive together. Each has 6,000 input tokens and `max_tokens` = 1,200.

> [!question] Fill in the missing steps
>
> 1. Hold per call = ______
> 2. For calls 1, 2 and 3, test **both** ledgers. Which calls are admitted, and which budget blocks any refusal?
> 3. Call 1 finishes with 500 output tokens. The window's new `spent` = ______ and `reserved` = ______
> 4. Can call 3 be retried now with the same settings?

> [!check]- Answer & Why
>
> 1. 6,000 × 2 + 1,200 × 10 = **24,000**.
> 2. Call 1: run 34,000 and window 174,000, so it is admitted. Call 2: run 58,000 and window 198,000, so it is admitted. Call 3: run 82,000 fits, but window 222,000 exceeds 200,000, so the **window budget** refuses it. Nothing is added to the run ledger either.
> 3. Call 1 cost 12,000 + 5,000 = 17,000. Window `spent` = **167,000** and `reserved` = **24,000** (call 2).
> 4. **No.** 167,000 + 24,000 + 24,000 = 215,000. Settling freed only 7,000.

---

### Boundary Conditions & Failure Modes

The promise "parallel calls cannot jointly overshoot" holds **only if every call's real cost is at most its hold**, and every call goes through the same ledger.

#### When the hold is too small

| Cause | Fix |
| --- | --- |
| No `max_tokens` sent | Always set it. Also confirm in your provider's documentation that it covers all billed output. |
| Input tokens guessed from text length | Count with the model's own tokenizer. |
| A cache write costs more than ordinary input | Hold at the highest input rate that could apply. |
| A fallback goes to a pricier model | Make a new hold at that model's prices. |
| A retry may be billed again | Give every attempt its own hold. |

#### When the real cost is unknown

A cancelled stream is the classic case. OpenAI's client library notes that an interrupted or cancelled stream may not deliver the final usage chunk. A reply in an OpenAI community thread also states that billing is still recorded on their side even when usage is missing from the stream. [github](https://github.com/openai/openai-node/pull/1391/files)[community.openai.com](https://community.openai.com/t/cancelling-stream-does-not-show-usage/1377768)

So **do not settle unknown usage as zero**. The code above charges the full hold. You can correct it later from billing records. If you have confirmed that a particular rejection is never billed, settle that case at zero.

#### When the system itself fails or grows

- **The gateway crashes before settling.** In a ledger stored outside the program, the hold would stay stuck. Give holds a time-to-live, and on expiry count them as spent unless billing shows otherwise.
- **You run several gateway replicas.** A Python lock protects only its own process. Put the ledger in one shared store and do check-and-reserve atomically there. For example, Redis guarantees that a script runs atomically. Its server is blocked while the script runs, so keep the script short. [redis](https://redis.io/docs/latest/develop/programmability/)
- **Fixed windows have edges.** A tenant can use one full budget just before the hour changes and another just after.

#### When the hold is too large

This is the money version of worst-case KV-cache reservation. With `max_tokens` = 8,000, the earlier call would hold 20,000 + 80,000 = 100,000. That is the entire run budget, so with 40,000 already spent it is refused, even if it would have written only 800 tokens.

Set `max_tokens` to fit the task. Holding a typical value instead of the maximum admits more calls, but it gives up the no-overshoot guarantee.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Input costs 3 µUSD per token and output costs 15. A run budget is 260,000, with 70,000 spent. Six calls arrive together, each with 8,000 input tokens and `max_tokens` = 2,000. Every call that runs produces 600 output tokens.
>
> 1. How many are admitted?
> 2. While they run, what is the largest `max_tokens` a further 8,000-input call could use and still be admitted?
> 3. What is the final spend with the guard, and what would it be with check-only logic?

> [!check]- Answer & Why
>
> 1. Hold = 24,000 + 30,000 = 54,000. Available = 190,000. Three holds use 162,000 and a fourth would not fit, so **3 are admitted**.
> 2. Available = 190,000 − 162,000 = 28,000. Solve 24,000 + 15 × m ≤ 28,000, so m ≤ 266.7. The answer is **266 tokens**, rounded down because rounding up would break the limit. Whether so short an answer is useful is a separate quality question.
> 3. Actual cost per call = 24,000 + 9,000 = 33,000. Guarded: 70,000 + 3 × 33,000 = **169,000**. Check-only: all six see 190,000 available, giving 70,000 + 6 × 33,000 = **268,000**, which is over the limit.

> [!question] Transfer  
> A team limits a tenant to $10 per hour. They run three gateway replicas. Each has its own in-memory ledger set to $10, with correct locks. When a user cancels a stream and no usage arrives, they settle it at zero.
>
> Name both flaws, their effects and the fixes.

> [!check]- Answer & Why  
> **Flaw 1: three separate ledgers.** Each replica can admit $10, so the tenant can spend about $30 per hour. Each lock works, but none can see the others' holds. Fix: use one shared ledger with atomic check-and-reserve. Splitting $10 three ways would also respect the total, but a busy replica could refuse calls while another had money unused.
>
> **Flaw 2: cancelled means free.** Work may be billed while the ledger records nothing, so real spend drifts above the ledger. Fix: settle at the hold and reconcile with billing later.

---

### Retention Anchors

**Decision triggers**

- Calls sharing a budget can overlap: **reserve before sending**.
- One task could be expensive: add a **per-run** budget.
- Many tasks could add up: add a **per-window** budget.

**Invariant**

$$
\text{spent} + \text{reserved} \le \text{limit}
$$

It stays true when every admission is atomic and every settled cost is no larger than its hold.

**Common traps**

- "I check the balance first." A check without a hold leaves the race open.
- "No usage came back, so it was free." Unknown is not zero.
- "I have a lock." A local lock does not cover other replicas.
- "I have a tokens-per-minute limit." A speed limit is not a total budget.

**Explain it back:** in two sentences, say why five correct checks can produce one wrong total, and what a reservation changes. If you can also apply that to the three-replica case, you have this unit.
