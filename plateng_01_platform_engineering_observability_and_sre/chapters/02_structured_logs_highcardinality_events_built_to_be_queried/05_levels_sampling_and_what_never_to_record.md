## Levels, Sampling and What Never to Record

### Advance Organizer

**Where you are:** Chapter 2 of 9, structured logs. You can already write an event as a key-value record, attach a request ID and forward it between services. You also know success ratio, error budget and burn rate.

**Refresher (Why Logging Everything Backfires):** logging everything buries useful events in noise, raises cost and can back up the log pipeline.

**Problem solved here:** you have to write fewer events *without* losing the failures, without distorting your numbers, and without storing things that should never be stored.

> [!question] Entry Prediction  
> A checkout service stores **every** failed request and **1 in 10** successful ones. Each request writes one event when it finishes. In the log store you count 100 failures and 900 successes.
>
> What was the service's real success ratio: 90%, or something else? Commit to a number.

> [!check]- Answer & Why  
> About **98.9%**. Each stored success stands for about 10 real ones, so 900 stored means about 9,000 happened. Each stored failure stands for only itself.
>
> $$
> \frac{9000}{9000 + 100} \approx 98.9\%
> $$
>
> Answering 90% treats the stored events as the traffic. They are a filtered copy, with failures deliberately over-represented.

### Concrete-to-Abstract Model

#### Failure trace 1: debug logging left on

A checkout service has an arrival rate of 100 requests per second. Each request writes 1 routine event and 20 debugging events. The pipeline accepts 5,000 lines per second and can hold 600,000 waiting lines. When that space is full, new lines are thrown away.

| Moment | Arrivals per second | Lines per second | What happens |
| --- | --- | --- | --- |
| Normal day | 100 | 2,100 | Pipeline keeps up |
| Dependency slows, clients retry | 300 | 6,300 | Backlog grows by 1,300 lines each second |
| About 7.7 minutes later | 300 | 6,300 | Space is full; new lines are lost, errors included |

The pipeline does not know which lines matter. With debugging events off, the same storm produces about 300 lines per second.

#### Severity levels

A **severity level** is a field that states how serious an event is. The levels are ordered.

| Level | Use it when | Example |
| --- | --- | --- |
| `DEBUG` | You need internal detail to study the code | Contents of a cart during price calculation |
| `INFO` | Something normal and worth knowing happened | Checkout completed |
| `WARN` | Something went wrong, but the caller still got what they asked for | Payment call failed once, retry worked |
| `ERROR` | The caller did not get what they asked for | Checkout failed |
| `FATAL` | The process cannot continue | Required setting missing at startup |

A **threshold** is the lowest level the program will write. With the threshold at `INFO`, a `DEBUG` event is never written at all. Libraries name some levels differently (Python says `WARNING` and `CRITICAL`), but the ordering idea is the same.

#### Keep every error, sample the successes

**Sampling** means storing only some events. The rule here:

- `ERROR` and `FATAL`: always keep. Each has **weight** 1, meaning it stands for one event.
- Everything else that passes the threshold: keep 1 in 10. Each kept event has weight 10.

To pick the 1 in 10, use a **hash**: a function that turns text into a number, always the same number for the same text, with different texts spread fairly evenly. Hash the request ID into a slot from 0 to 99, and keep slots 0 to 9.

Choosing by request ID, rather than by a fresh random draw per event, means all routine events of one request are kept or dropped together. Services that receive the forwarded ID and use the same hash and the same 1-in-N setting make the same choice.

```mermaid
flowchart TD
    A["Code emits an event"] --> B{"Level at or above threshold?"}
    B -- "No" --> X["Never written"]
    B -- "Yes" --> C["Keep only allowed fields"]
    C --> D{"Level ERROR or FATAL?"}
    D -- "Yes" --> E["Store with weight 1"]
    D -- "No" --> F{"Request slot under 10?"}
    F -- "Yes" --> G["Store with weight 10"]
    F -- "No" --> Y["Discard"]
```

**Invariant:** every stored event records how many events it stands for. The estimated original count is the sum of the weights $w_i$:

$$
\text{estimated count} = \sum_i w_i
$$

#### Failure trace 2: the secret in the error log

During a retry storm, a developer's error event includes all the request headers (the extra information sent with a request) to help with diagnosis. One header holds the user's login **token**, a string that lets whoever holds it act as that user. Because every error is kept, the log store now holds a token for every failed request.

**Sensitive-field exclusion** means such values never enter an event.

| Never record | Record instead, if you need it |
| --- | --- |
| Passwords | Nothing |
| Login tokens, session cookies, API keys | Nothing |
| Full payment card numbers, security codes | An internal payment reference |
| Government ID numbers, health details | An internal record ID |
| Whole request headers or bodies | Specific fields you chose by name |

Use an **allow-list** (name the fields that may be written) rather than a block-list (name the fields to remove). If someone adds a new field tomorrow, an allow-list leaves it out until a person approves it. An internal `user_id` is useful for filtering, but it may still count as personal data, so follow your organization's policy.

This is basic reliability hygiene. Controlling who can read the log store and hardening it against attackers belong to SecEng 04.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: write the rule

```python
import zlib

LEVELS = {"DEBUG": 10, "INFO": 20, "WARN": 30, "ERROR": 40, "FATAL": 50}
THRESHOLD = LEVELS["INFO"]
KEEP_ONE_IN = 10          # this simple version needs a divisor of 100
ALLOWED = {"level", "event", "service", "request_id",
           "user_id", "build_id", "reason"}

def slot(request_id):
    return zlib.crc32(request_id.encode()) % 100

def process(event):
    level = LEVELS[event["level"]]
    if level < THRESHOLD:
        return None                               # 1. below threshold
    if level >= LEVELS["ERROR"]:
        weight = 1                                # 2. always keep errors
    elif slot(event["request_id"]) < 100 // KEEP_ONE_IN:
        weight = KEEP_ONE_IN                      # 3. sampled in
    else:
        return None                               # 4. sampled out
    kept = {k: v for k, v in event.items() if k in ALLOWED}
    kept["sample_weight"] = weight                # 5. remember the weight
    return kept
```

Why each step is there:

1. The threshold runs first, so debugging events cost the pipeline nothing.
2. The error check comes **before** the slot check, so an error can never be sampled out.
3. `zlib.crc32` gives the same number in every run. Python's built-in `hash()` of a string can differ between runs, so two processes could disagree.
4. Returning `None` means the event is not sent.
5. Without the stored weight, nobody can scale the counts back later, especially after someone changes `KEEP_ONE_IN`.

#### Worked example: predict the survivors

| Request | Slot | Level | Event | Result | Reason |
| --- | --- | --- | --- | --- | --- |
| `req-1007` | 3 | `DEBUG` | cart contents | Never written | Below threshold |
| `req-1007` | 3 | `INFO` | checkout completed | Stored, weight 10 | 3 is under 10 |
| `req-1002` | 68 | `INFO` | checkout completed | Discarded | 68 is not under 10 |
| `req-1001` | 10 | `INFO` | checkout completed | Discarded | Boundary: 10 is not *under* 10 |
| `req-1003` | 54 | `INFO` | payment started | Discarded | Sampled out |
| `req-1003` | 54 | `ERROR` | checkout failed | Stored, weight 1 | Errors skip the slot check |

Look at `req-1003`. The error survived but the earlier "payment started" event did not. Your error event therefore needs to be wide enough to make sense on its own.

#### Worked example: scale back to totals

In one hour, 200,000 checkouts succeed and 300 fail. Suppose exactly 20,000 successes are stored. The target is 99.9%, so the allowed failing fraction is 0.1%.

|  | Weighted (correct) | Raw stored events (wrong) |
| --- | --- | --- |
| Successes | 20,000 × 10 = 200,000 | 20,000 |
| Failures | 300 × 1 = 300 | 300 |
| Success ratio | 200,000 / 200,300 = **99.85%** | 20,000 / 20,300 = **98.52%** |
| Burn rate | (300 / 200,300) / 0.001 ≈ **1.5** | (300 / 20,300) / 0.001 ≈ **14.8** |

The raw calculation could wake someone for a crisis roughly ten times worse than the real one. In a real hour the stored successes will be near 20,000 rather than exactly 20,000, so the weighted total is an **estimate**.

#### Your turn (faded)

The team changes to **1 in 5**.

> [!question] Faded Step  
> **A.** Which slots are now kept?
>
> **B.** Give each event's result and weight.
>
| Request | Slot | Level |
| --- | --- | --- |
| `req-1009` | 12 | `INFO` |
| `req-1031` | 17 | `WARN` |
| `req-1000` | 28 | `INFO` |
| `req-1002` | 68 | `ERROR` |
| `req-1019` | 9 | `DEBUG` |
>
> **C.** The store holds 1,200 successful and 80 failed finishing events, all written under the new rule. Estimate the success ratio.

> [!check]- Answer & Why  
> **A.** Slots 0 to 19, because 100 // 5 = 20 slots are kept.
>
> **B.**
>
> - `req-1009`: stored, weight 5, since 12 is under 20.
> - `req-1031`: stored, weight 5. `WARN` is not an error, so it goes through the slot check.
> - `req-1000`: discarded, since 28 is not under 20.
> - `req-1002`: stored, weight 1, because errors are always kept.
> - `req-1019`: never written. Its slot would qualify, but the threshold rejects `DEBUG` first.
>
> **C.** 1,200 × 5 = 6,000 successes, plus 80 failures, gives 6,000 / 6,080 ≈ **98.68%**. Only the sampled group is multiplied.

#### Misconception repair

**"Any sampling loses the errors that matter."** Sampling that ignores level would. This rule checks the level first, so events marked `ERROR` never enter the draw. The real limits are narrower:

- A silent failure logged as `INFO` is sampled like any success.
- Routine events leading up to an error may be discarded.
- A slow success gets no special treatment from a rule that looks only at level.
- A full pipeline can still lose errors, because keeping them all does not cap their volume. If everything fails, this rule removes none of the failures.

**"Debug logging should stay on in production just in case."** Failure trace 1 shows the cost: the extra lines can crowd out the errors during the very incident you kept them for. Instead, turn debugging on through a setting when you have a specific question, limit it to one instance or a small share of requests, and set a time for it to switch off.

### Exit Check (Production & Transfer)

> [!question] A new system  
> A photo service takes upload jobs from a queue. Each job writes one finishing event. It keeps every `ERROR` and **1 in 20** of other events (slots 0 to 4, hashed from the job ID). The threshold is `INFO`. The target success ratio is 99.5%.
>
> **1.** Which of these are stored, and at what weight? A: `INFO`, slot 4. B: `INFO`, slot 5. C: `ERROR`, slot 91. D: `DEBUG`, slot 0. E: `WARN`, slot 2.
>
> **2.** The store holds 1,900 successful and 240 failed finishing events. Estimate the success ratio and burn rate.
>
> **3.** Explain why counting stored events directly misleads.
>
> **4.** A colleague proposes marking failed jobs `WARN` to cut volume. Another adds `upload_url` to the error event, where the link contains an access token. What goes wrong with each, and what would you do?

> [!check]- Answer & Why  
> **1.** A: stored, weight 20. B: discarded, because slot 5 is outside 0 to 4. C: stored, weight 1. D: never written. E: stored, weight 20.
>
> **2.** Successes are 1,900 × 20 = 38,000, and the total is 38,240. The success ratio is 38,000 / 38,240 ≈ **99.37%**. The allowed failures are 0.005 × 38,240 = 191.2, so the burn rate is 240 / 191.2 ≈ **1.26**. The budget is being spent faster than the target allows, though only moderately.
>
> **3.** The rule keeps failures and successes with different chances, so the stored mix differs from the real mix. Raw counts give 240 / 2,140 ≈ 11.2% failing and a burn rate near 22. Weighting undoes the unequal chances.
>
> **4.** Marking failures `WARN` sends them through the draw, so about 19 in 20 individual failures disappear. A calculation that counts only `ERROR` as failing would then report 100% success. Keep failed jobs at `ERROR`. The link is a secret stored on every failure: leave it out, record an internal upload ID, and keep the allow-list strict. Since tokens may already be stored, report it so they can be cancelled and the stored values removed.

### Retention Anchors

**Core primitives**

- **Level:** how serious the event is. The **threshold** decides whether it is written.
- **Sampling rule:** every error, plus 1 in N of the rest.
- **Weight:** how many events a stored one stands for.
- **Allow-list:** only named fields get written.

**Causal edges**

- Debug left on → far more lines → backlog → errors delayed or lost.
- Error check before the slot check → errors are never sampled out.
- Unequal keep chances → raw counts exaggerate failure → weights correct it.
- Sensitive value in an error event + keep every error → the value is stored on every failure.

**Boundary conditions**

- Weighted totals for successes are estimates. Small groups are unreliable: at 1 in 10, a user with 5 successful requests has about a 59% chance of having none stored.
- "Keep every error" covers only events marked as errors that reach storage.
- An allow-list checks field **names**. A secret typed into an allowed text field still gets through, so keep fields such as `reason` to short, fixed codes.
