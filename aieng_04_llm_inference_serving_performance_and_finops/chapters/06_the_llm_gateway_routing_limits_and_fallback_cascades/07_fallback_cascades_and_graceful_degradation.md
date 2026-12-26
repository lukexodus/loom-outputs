## Fallback Cascades and Graceful Degradation

### Advance Organizer

**Goal.** By the end you can design and code a gateway that still behaves sensibly when its first-choice model fails.

Two plain-language terms frame the unit:

- A **backend** is any server or hosted service that runs a model for your gateway.
- **Graceful degradation** means the service gets worse in a planned, visible way instead of simply breaking.

**What you build on:**

- **Retries without retry storms:** retry only errors that might succeed next time, wait with backoff and jitter, and cap the total with a retry budget.
- **Model routing:** send each request to a model tier that is capable enough for its task.
- **Timeouts that match the phases:** the three timers below now also decide *what you are allowed to do next*.

| Timer | What it detects | Role in this unit |
| --- | --- | --- |
| First-token timeout | Nothing has started | Move to another backend |
| Inter-token idle timeout | A started stream has stalled | Apply the partial-stream rule |
| Overall deadline | The request has taken too long in total | Stop trying further backends |

**When the procedure applies:** a request has failed on its chosen backend, and retrying that same backend is not allowed or not worthwhile. A *retry* asks the same place again. A *fallback* asks a different place.

---

### Entry Prediction

> [!question] Entry Prediction  
> A support assistant streams answers to a person. The gateway log shows:
>
> 
>
```text
t=0.00  gateway → big-east   r-17 "What is the refund window?"
t=0.60  big-east → user      HTTP 200, stream starts
t=1.40  user has read:       "The refund window is 14 days from delivery. To start a return,"
t=4.40  gateway:             no new token for 3 s (idle timeout fires)
```
>
> The code then sends the same prompt to a backup model and appends the backup's tokens to the open stream.
>
> 1. What will the user probably read?
> 2. Could the gateway instead answer with HTTP 503?

> [!check]- Answer & Why
>
> 1. Something like: *"…To start a return,You can return items within 30 days…"*. The backup received only the prompt, so it starts a **new answer from the beginning**. The user sees a repeat, a broken sentence, or two facts that contradict each other.
> 2. No. An HTTP reply sends its status code once, before the body. The 200 left at t=0.60, so the failure can only be reported *inside* the stream.
>
> Even the same model with the same prompt may word things differently, because models usually pick each token with some randomness.

---

### Conceptual Why + Worked Example

#### 1. The ordered fallback chain

An **ordered fallback chain** is a list of places to try, in a fixed order, stopping at the first one that works. The order matters because each step down gives up more.

| Step | Where the request goes | What you may give up |
| --- | --- | --- |
| 1 | Primary backend | Nothing |
| 2 | **Same model elsewhere** (another data center or provider) | Warm prefix cache, possibly price |
| 3 | **Smaller model** | Answer quality, context length |
| 4 | **Saved reply or honest failure** | A live answer |

The last step is a **degraded-mode response**: a reply produced without running a live model. It is one of two things:

- **A saved reply:** finished text stored earlier for the same question. It must be recent enough, safe to show this user, and labeled as saved.
- **An honest failure:** a clear statement that no answer was produced.

A saved reply is not the prefix cache. The prefix cache stores KV blocks (the model's working data for a prompt's beginning) and **still runs the model**. A saved reply skips the model entirely.

#### 2. Not every model can stand in

A backup is **eligible** for a request only if it passes every check:

1. **It fits:** prompt tokens + `max_tokens` ≤ the model's context limit (the most tokens it can handle at once).
2. **It has the needed features,** such as returning output in a required format.
3. **It passed your quality gate for this task.** Use your per-task evaluation slices, not one overall score.

Here is a support product with a gate of at least 95% correct. All numbers are illustrative.

| Link | Context limit | FAQ questions | Contract clause extraction |
| --- | --- | --- | --- |
| `big-east` (primary) | 32,000 | 97% | 96% |
| `big-west` (same model) | 32,000 | 97% | 96% |
| `small` | 8,192 | 96% | 81% |

**Contract request:** 14,000 prompt tokens + 1,000 `max_tokens` = 15,000.  
`small` fails twice: 15,000 > 8,192, and 81% < 95%. The chain is `big-east → big-west → honest failure`. A saved reply makes no sense for one user's own contract.

**FAQ request:** 900 + 300 = 1,200.  
`small` passes both checks. The chain is `big-east → big-west → small → saved reply or honest failure`.

So the chain is chosen **per task and per request**. Using a different model without checking is risky. Using it without recording it is also risky, because nobody can explain later why the answers changed.

"Same model" needs checking too. A copy served at a different precision or context limit must be evaluated as a different model. A 4-bit copy might hold up on FAQ questions and fail on extraction.

#### 3. Failure after streaming has started

**Failure after streaming has started** means a backend dies or stalls after the caller has already received some of its answer. It needs its own rule.

```mermaid
flowchart TD
    A["Request arrives"] --> B{"Another link left?"}
    B -- "no" --> G["Degraded-mode response"]
    B -- "yes" --> C{"Eligible?"}
    C -- "no, skip it" --> B
    C -- "yes" --> T{"Enough time left?"}
    T -- "no" --> G
    T -- "yes" --> D["Call the backend"]
    D -- "400: request is broken" --> E["Return the error"]
    D -- "other failure before first token" --> B
    D -- "first token reaches caller" --> F{"Stream finishes?"}
    F -- "yes" --> H["Done: record which link served"]
    F -- "no" --> I["Tell the caller it is incomplete.<br/>Never append backup text"]
```

The rule turns on one question: **has the caller received any output?**

- **No:** you may fall back. The caller sees only extra waiting.
- **Yes:** do not join another attempt onto it. Either mark the answer as incomplete, or tell the client to erase it and visibly start again (only if the client supports that).

Some model interfaces can take the partial text and continue it. Support varies, and the continuation can still clash with what came before. Treat that as a separate feature to test and announce, not as an invisible swap.

In both cases, cancel the abandoned call and log it as incomplete. Its tokens may still be billed.

#### 4. Code the chain

The code uses fake backends, so you can run it. A real `stream_from` would call the backend, apply all three timers, and cancel abandoned calls. It reports events as pairs: `("token", text)`, `("done", "")`, or `("fail", reason)`.

Save the three blocks, in order, as `fallback.py`.

**Block 1: settings and helpers**

```python
import time

CHAIN = [  # order = preference
    {"name": "big-east", "context_limit": 32000,
     "tasks": ["faq", "contract"], "first_token_timeout": 2.0},
    {"name": "big-west", "context_limit": 32000,
     "tasks": ["faq", "contract"], "first_token_timeout": 2.0},
    {"name": "small", "context_limit": 8192,
     "tasks": ["faq"], "first_token_timeout": 1.0},  # not passed for contracts
]

SAVED = {"how long do refunds take?":
         {"text": "Refunds take 5 business days.", "age_days": 3}}

def eligible(link, request):
    needed = request["prompt_tokens"] + request["max_tokens"]
    # "in" asks: is this task in the list?
    return request["task"] in link["tasks"] and needed <= link["context_limit"]

def degraded(request, send, log):
    saved = SAVED.get(request["question"])  # .get gives None if missing
    if request["task"] == "faq" and saved is not None and saved["age_days"] <= 7:
        send("notice", "Live answers are unavailable. This is a saved answer.")
        send("token", saved["text"])
        send("done", "")
        log.append("degraded:saved")
    else:
        send("error", "We can't answer right now. Please try again shortly.")
        log.append("degraded:failure")
```

**Block 2: the chain.** Here `continue` means "skip to the next link" and `break` means "leave this loop".

```python
def answer(request, stream_from, send, deadline_s=20.0):
    start = time.monotonic()  # one clock for the whole request
    log = []
    for link in CHAIN:
        if not eligible(link, request):
            log.append(link["name"] + ":skipped")
            continue
        remaining = deadline_s - (time.monotonic() - start)
        if remaining < link["first_token_timeout"]:
            break  # no time for another attempt
        sent_any = False  # has the caller received output?
        reason = "ended without done"
        for kind, value in stream_from(link, request, remaining):
            if kind == "token":
                if not sent_any:
                    send("model", link["name"])  # disclose who answers
                    sent_any = True
                send("token", value)
            elif kind == "done":
                send("done", "")
                log.append(link["name"] + ":ok")
                return log
            else:  # "fail"
                reason = value
                break
        log.append(link["name"] + ":failed " + str(reason))
        if sent_any:  # partial-stream rule
            send("interrupted", "This answer was cut off and is incomplete.")
            return log
        if reason == 400:  # the request is broken, so stop here
            send("error", "The request is invalid.")
            return log
    degraded(request, send, log)
    return log
```

**Block 3: a test run.** The helpers are passed in as parameters, so fakes can replace real ones.

```python
FAKE = {
    "big-east": [("fail", 503)],
    "big-west": [("token", "Refunds take "), ("token", "5 days."), ("done", "")],
}

def fake_stream(link, request, remaining):
    return FAKE.get(link["name"], [("fail", 503)])

def show(kind, value):
    print(kind, value)

request = {"task": "faq", "question": "how long do refunds take?",
           "prompt_tokens": 900, "max_tokens": 300}
print(answer(request, fake_stream, show))
```

Expected output:

```text
model big-west
token Refunds take 
token 5 days.
done 
['big-east:failed 503', 'big-west:ok']
```

Try two changes. Set `FAKE = {}` to see the saved reply. Make `big-east` send one token and then `("fail", "idle_timeout")` to see the partial-stream rule.

A real web server should also give an honest failure an error status such as 503 when nothing has been sent yet. A failure should not look like a successful answer.

#### 5. Check the time and the money

A fallback answer costs waiting time. Suppose both big backends hang silently on an FAQ request, and `small` then takes 0.4 s to produce a first token. The user's TTFT is measured from when *their* request arrived:

$$
\text{TTFT} = 2.0 + 2.0 + 0.4 = 4.4 \text{ s}
$$

With 300 output tokens at a TPOT of 0.02 s:

$$
\text{E2E} = 4.4 + (300-1)\times 0.02 = 10.38 \text{ s}
$$

This fits the 20 s deadline but would miss a 3 s TTFT target. Log TTFT from the user's side, or the dashboard will report 0.4 s and hide the wait.

Money can change too. Take the contract request, with 12,000 of its 14,000 prompt tokens normally read from the prefix cache. Assume $3 per million input tokens, $0.30 per million cached tokens, and ignore any cache write premium.

| Backend state | Calculation | Input cost |
| --- | --- | --- |
| Primary, cache warm | (2,000 × $3 + 12,000 × $0.30) ÷ 1,000,000 | $0.0096 |
| Backup, cache cold | 14,000 × $3 ÷ 1,000,000 | $0.042 |

The "same model" fallback costs about 4.4 times as much on input, and its prefill takes longer, because it does not share the primary's cache.

---

### Faded Example

A ticket sorter returns a short structured label that **a program** reads, not a person. The gateway holds the whole reply until it is complete. The quality gate is 95%.

| Link | Context limit | Pass rate | First-token timeout |
| --- | --- | --- | --- |
| `mid-east` (primary) | 16,000 | 98% | 1.5 s |
| `mid-west` (same model, served in 4-bit) | 16,000 | 91% | 1.5 s |
| `tiny` | 4,096 | 96% | 0.8 s |

The request has 3,200 prompt tokens and `max_tokens` of 200.

> [!question] Step 1: Build the chain  
> Which links are eligible, and what is the longest wait if each one hangs before its first token?

> [!check]- Answer & Why  
> The request needs 3,200 + 200 = 3,400 tokens.
>
> - `mid-east`: eligible.
> - `mid-west`: **not eligible**. It scores 91% < 95%. Sharing a model name does not carry over the quality result.
> - `tiny`: eligible, since 3,400 ≤ 4,096 and 96% ≥ 95%.
>
> Chain: `mid-east → tiny → degraded`. Longest wait before the first token: 1.5 + 0.8 = **2.3 s**.

> [!question] Step 2: Fill in blanks A and B
>
> 
>
```python
buffer = []  # created fresh for each link
for kind, value in stream_from(link, request, remaining):
    if kind == "token":
        buffer.append(value)  # caller has received nothing
    elif kind == "done":
        ____A____
        return log
    else:
        ____B____
        break
```
>
> If `mid-east` dies after 50 tokens, may you fall back?

> [!check]- Answer & Why  
> **A:**
>
> 
>
```python
send("result", "".join(buffer))  # glue the pieces, release once
log.append(link["name"] + ":ok")
```
>
> **B:**
>
> 
>
```python
reason = value  # keep why it failed; the partial buffer is never sent
```
>
> **Yes, you may fall back.** The backend generated 50 tokens, but the *caller* received none. The next link starts with an empty `buffer`, so nothing gets spliced.

> [!question] Step 3: Choose the degraded-mode response  
> Both eligible links fail. A teammate suggests returning the label `"low priority"` so the program keeps running. What should happen?

> [!check]- Answer & Why  
> Return an **explicit failure**, so the ticket goes to a person for review. A new ticket has no saved reply. A made-up default looks like a real decision, and an urgent ticket could be buried as low priority.

---

### Boundary Conditions & Failure Modes

| Where it breaks | What goes wrong | What to do |
| --- | --- | --- |
| Links share a dependency (same provider, account, or quota) | They fail together | Check what each link depends on |
| A broken request (400) | It usually fails everywhere | Return the error; do not cascade |
| One backend rejects the gateway's own credentials (401) | The request is fine, but that link is unusable | Fall back and alert an operator (the sample code already falls back; the alert is yours to add) |
| All traffic moves to the backup at once | The backup hits its rate limit | Check its limits against your full load |
| Fallback is never reported | A smaller model serves for days unnoticed | Track the share served by each link and alert on changes |
| An agent already performed an action, such as sending an email | Rerunning the whole workflow repeats it | Fall back only for the failed model call |
| A saved reply is old or belongs to another customer | Wrong or leaked information | Set an age limit and keep customers' entries separate |

**Rate-limit arithmetic.** If you need 600,000 tokens per minute and the backup allows 200,000, only one third of the traffic fits. The rest receives 429.

**Time limits.** Adding up first-token timeouts bounds only failures *before* the first token. A buffered reply can stream for a long time and then die. Only the overall deadline limits that.

**A remaining weakness.** This chain tries a hung primary again on every new request, so each request can pay the same 2 s wait. The next unit, on circuit breakers, addresses this.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> A legal research chat streams to a person. The overall deadline is 15 s, the TTFT target is 2.5 s, and the quality gate is 95%.
>
| Link | Context limit | Pass rate | First-token timeout |
| --- | --- | --- | --- |
| `large-A` | 64,000 | 97% | 2.0 s |
| `large-B` (identical setup, other provider) | 64,000 | 97% | 2.5 s |
| `medium` | 16,000 | 96% | 1.0 s |
| `small` | 8,192 | 88% | 0.5 s |
>
> A question about one user's uploaded document has 18,500 prompt tokens and `max_tokens` of 800.
>
> 1. Write the full chain, including the final step.
> 2. `large-A` hangs. `large-B` produces its first token 1.2 s after being called, with a TPOT of 0.015 s. Find the user's TTFT. Can all 800 tokens arrive before the deadline?
> 3. State what the gateway does if the deadline hits mid-answer.

> [!check]- Answer & Why  
> **1.** The request needs 19,300 tokens. `medium` is too small (16,000). `small` is too small and below the gate. Chain: `large-A → large-B → honest failure`. There is no saved reply for a question about a private document.
>
> **2.** TTFT = 2.0 + 1.2 = **3.2 s**, which misses the 2.5 s target.
>
> $$
> \text{E2E} = 3.2 + 799 \times 0.015 \approx 15.19 \text{ s}
> $$
>
> That exceeds 15 s. To find the number of tokens $n$ that fits:
>
> $$
> 3.2 + (n-1)\times 0.015 = 15 \;\Rightarrow\; n \approx 787.7
> $$
>
> Only **787 whole tokens** arrive.
>
> **3.** The user already has text, so the gateway cancels the call, marks the answer incomplete, and logs it. It does not append another model's output. Possible design changes include a shorter first-token timeout for `large-A` or a longer deadline. Test either against real traffic, since a timeout that is too short abandons healthy requests.

> [!question] Transfer: A Voice Assistant  
> Tokens are turned into speech as they arrive. A teammate says: "Hold tokens until a whole sentence is ready. Then we can switch backends invisibly."
>
> Judge the claim. Then estimate the extra delay before the first sound if the first sentence is 25 tokens and TPOT is 0.03 s. Ignore speech conversion time.

> [!check]- Answer & Why  
> **The claim is only partly true.** A switch is invisible only *before the first sentence is released*. After the user hears something, a backup's new answer can repeat or contradict it. Later buffered sentences do not undo what was spoken.
>
> $$
> \text{Extra delay} = (25-1)\times 0.03 = 0.72 \text{ s}
> $$
>
> Speech cannot be erased from a screen, so announce the break ("Sorry, I was cut off. Let me start again.") or say that the answer is incomplete. Holding the *entire* reply would allow free fallback, but the wait may be too long for a conversation.

---

### Retention Anchors

**Decision triggers**

| When you see… | Do this |
| --- | --- |
| A retryable failure, nothing delivered | Retry within budget, or move down the chain |
| A broken request | Return the error |
| A failure after delivery | Mark incomplete, or visibly restart |
| No eligible link or no time left | Saved reply if valid, otherwise honest failure |

**Invariants**

- Every link must pass fit, features, and the per-task quality gate.
- The question that controls fallback is what the **caller** has received.
- Record which link served each request and why earlier links did not.
- Measure TTFT from the user's arrival, including failed attempts.

**Common error traps**

- "Any model will do." Check this task and this request size.
- "Same name, same quality." Precision and context limits may differ.
- "I can swap streams without anyone noticing." After delivery, you cannot count on that.
- "A default value is better than an error." A fake answer is harder to detect than a failure.
