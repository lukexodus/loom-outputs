## Bounded Repair Loops

### Advance Organizer

**Goal.** Build a loop that sends a rejected model reply back with the location of the error, stops after `k` attempts, and then hands the request to a safe alternative.

**What you already have**

- **The infinite retry loop:** code that resends the same request after a failure, with no stop condition, can run forever while repeating the same mistake.
- **The Parse–Validate–Act boundary:** model text is parsed, then validated, and only an accepted object may cause an action.

**When this applies.** Use it when a model's reply must pass a check that code can run, and asking again changes nothing in the outside world.

Here is the failure this unit repairs. A support system asks a model to turn a customer message into a replacement order.

```text
call 1  reply: {"order_id": "A-1042", "quantity": "two", "reason": "damaged"}
        check: rejected
call 2  (same message list)
        reply: {"order_id": "A-1042", "quantity": "two", "reason": "damaged"}
        check: rejected
call 3  (same message list)
        ... continues until someone kills the program
```

Nothing crashes, but every call costs time and money.

> [!question] Entry Prediction  
> Across all requests, this model's replies are rejected 20% of the time. A teammate says: "So three rejections in a row has a chance of 0.2 × 0.2 × 0.2 = 0.8%. With ten tries, success is certain."
>
> One particular request has just been rejected. If you resend it unchanged, is the chance of another rejection **below 20%, exactly 20%, or above 20%**?

> [!check]- Answer & Why  
> Usually **above 20%**. The 20% is an average over easy and hard requests. A rejection is a clue that this request is one of the hard ones. The next section counts this out.
>
> Ten tries do not make success certain either. Some requests can never succeed, for example when a required fact is not in the message at all.

### Why a Failed Request Is Likely to Fail Again

In *Chances in a Chain*, you multiplied shares for steps that **do not affect each other**. Two attempts at the same request are linked: they share the same customer message, with the same gaps and confusing wording.

Take an illustrative set of 1,000 requests with two kinds mixed together. The retries here are unchanged (blind).

| Kind | Requests | Chance each attempt is rejected | Rejected on try 1 | Also rejected on try 2 | Also rejected on try 3 |
| --- | --- | --- | --- | --- | --- |
| Easy | 800 | 0.05 | 40 | 2 | 0.1 |
| Hard | 200 | 0.80 | 160 | 128 | 102.4 |
| **All** | **1,000** | **0.20 on average** | **200** | **130** | **102.5** |

Decimals are long-run averages.

- On try 1, the rejection share is $200 / 1000 = 20\%$.
- Among requests that **already failed once**, the share that fails again is $130 / 200 = 65\%$.
- The teammate's method predicts $1000 \times 0.2^3 = 8$ requests failing three times. The count gives about 103.

The mechanism is **sorting**. Easy requests mostly succeed and leave. The group still waiting becomes mostly hard requests: 20% hard at the start, but 160 of 200 (80%) after one rejection.

This gives two design rules:

1. **Change the request** before trying again.
2. **Stop** after a few tries, because the survivors are the ones least likely to succeed.

### The Three Parts of a Bounded Repair Loop

| Part | Plain meaning | What it prevents |
| --- | --- | --- |
| **Feeding the validation error back** | Append the rejected reply, then a message saying where and why it was rejected | Sending an unchanged request |
| **Attempt cap** | A fixed maximum `k` on model calls, counting the first one | Running forever |
| **Fallback or human escalation** | What happens after `k` rejections: a simple safe action, or handing the case to a person | Losing the request or acting on bad data |

```mermaid
flowchart TD
    A["Message list"] --> B["Call the model: attempt n"]
    B --> C{"Parse, then validate"}
    C -->|accepted| D["Act once, after leaving the loop"]
    C -->|rejected| E{"Is n less than k?"}
    E -->|yes| F["Append the reply and the error path"]
    F --> B
    E -->|no| G["Fallback or a person"]
```

**Why the error path helps.** "Try again" gives the model nothing specific. "Rejected at `$.quantity`: expected an integer" names the value to change and the rule it broke (`$` means the whole reply).

The error also comes from **code that checked the reply**. Asking the model "Are you sure? Review your answer" adds no outside check. Research on reasoning tasks (Huang et al., *Large Language Models Cannot Self-Correct Reasoning Yet*) found that such unaided self-correction often fails to help and can make answers worse.

### Worked Example: Replacement Orders

Read the program in three blocks: check, repair, act.

**Block 1: the check.** It returns a typed result: an accepted object, or a structured error.

```python
import json

REASONS = ["damaged", "missing", "wrong_item"]
FIELDS = ["order_id", "quantity", "reason"]

def rejected(path, problem):
    return {"ok": False, "path": path, "problem": problem}

def check(text):
    try:
        data = json.loads(text)                      # parse first
    except json.JSONDecodeError as e:
        return rejected("$", f"not valid JSON ({e.msg}, line {e.lineno}, column {e.colno})")
    if not isinstance(data, dict):
        return rejected("$", "expected an object")
    for name in FIELDS:                              # required
        if name not in data:
            return rejected(f"$.{name}", "required property is missing")
    for name in data:                                # closed object
        if name not in FIELDS:
            return rejected(f"$.{name}", "property is not allowed")
    if not isinstance(data["order_id"], str):
        return rejected("$.order_id", "expected a string")
    if type(data["quantity"]) is not int:            # also rejects true and false
        return rejected("$.quantity", "expected an integer")
    if data["reason"] not in REASONS:                # enum
        return rejected("$.reason", f"must be one of {REASONS}")
    return {"ok": True, "value": data}
```

Your recursive validator can replace this flat one, as long as it returns the same result shape.

**Block 2: the repair loop.**

```python
def repair_loop(call_model, messages, check, k=3):
    messages = list(messages)          # copy, so the caller's list is untouched
    trace = []                         # one record per attempt
    last_error = "no attempt was made"
    for attempt in range(1, k + 1):    # the cap: at most k model calls
        reply = call_model(messages)
        result = check(reply)
        if result["ok"]:
            trace.append({"attempt": attempt, "reply": reply, "error": None})
            return {"status": "accepted", "value": result["value"], "trace": trace}
        last_error = f'{result["path"]}: {result["problem"]}'
        trace.append({"attempt": attempt, "reply": reply, "error": last_error})
        messages.append({"role": "assistant", "content": reply})     # what was said
        messages.append({"role": "user", "content":                  # what was wrong
            f"Your reply was rejected at {last_error}. "
            "Send the whole corrected JSON object and nothing else."})
    return {"status": "escalate", "last_error": last_error, "trace": trace}
```

The reasons behind each choice:

- **A counted `for` loop** makes the cap part of the structure. No branch can forget to increase a counter.
- **Append the rejected reply too.** The message list is the model's only input. Without the reply, "`$.quantity` was wrong" points at text the model cannot see.
- **Ask for the whole object,** so `check` can treat every attempt the same way.
- **Return a status** so the caller must decide what happens on failure.
- **Keep a trace** so you can see which attempt succeeded and which error keeps returning.

**Block 3: act, or escalate.** `scripted` is a stand-in for a real model. It plays back prepared replies, so you can test the loop without an online service.

```python
def scripted(replies):
    def call_model(messages):
        turn = len([m for m in messages if m["role"] == "assistant"])
        return replies[turn]
    return call_model

REVIEW_QUEUE = []                      # cases waiting for a person

def create_replacement(order):
    print("WRITE replacement:", order)  # stands for the real database write

def handle(user_text, call_model):
    messages = [
        {"role": "system", "content": "Reply with one JSON object: order_id (string), "
         "quantity (integer), reason (damaged, missing, or wrong_item). Nothing else."},
        {"role": "user", "content": user_text},
    ]
    outcome = repair_loop(call_model, messages, check, k=3)
    for step in outcome["trace"]:
        print("attempt", step["attempt"], "->", step["error"] or "accepted")
    if outcome["status"] == "accepted":
        create_replacement(outcome["value"])          # one write, outside the loop
    else:
        REVIEW_QUEUE.append({"request": user_text, **outcome})
        print("ESCALATE to a person:", outcome["last_error"])

handle("Order A-1042: two mugs arrived broken.", scripted([
    '{"order_id": "A-1042", "quantity": "two", "reason": "damaged"}',
    '{"order_id": "A-1042", "quantity": 2, "reason": "damaged"}',
]))
print("---")
handle("My mug arrived broken.", scripted(['{"quantity": 1, "reason": "damaged"}'] * 3))
```

The `**outcome` part copies all of the outcome's entries into the queued record, so the person sees the request, every attempt, and the last error.

Output:

```text
attempt 1 -> $.quantity: expected an integer
attempt 2 -> accepted
WRITE replacement: {'order_id': 'A-1042', 'quantity': 2, 'reason': 'damaged'}
---
attempt 1 -> $.order_id: required property is missing
attempt 2 -> $.order_id: required property is missing
attempt 3 -> $.order_id: required property is missing
ESCALATE to a person: $.order_id: required property is missing
```

The first request had a **format mistake** that feedback could point at. The second message **contains no order number**, so naming the error cannot supply it. The fake model's replies were chosen to show these two cases; they are not evidence of how often a real model recovers.

**Fallback or person?** A fallback fits when a safe automatic step exists, such as sending the customer a form that asks for the order number. Escalate to a person when the case needs judgment. A fallback should never perform the write using guessed values.

### Faded Example: Support Tickets

This version uses a `while` loop, so you must manage the counter yourself.

> [!question] Fill blanks 1 to 5
>
> 
>
```python
def ticket_loop(call_model, messages, check, k):
    messages = list(messages)
    used = 0
    last_error = "no attempt was made"
    while ___1___:
        reply = call_model(messages)
        ___2___
        result = check(reply)
        if result["ok"]:
            return {"status": "accepted", "value": result["value"], "attempts": used}
        last_error = f'{result["path"]}: {result["problem"]}'
        ___3___
        messages.append({"role": "user", "content": ___4___})
    return ___5___
```
>
> Then predict: `k` is 2. The first reply has `"priority": "urgent"`, but the allowed values are `low`, `normal`, `high`. The second reply uses `"high"`. What is returned for `status` and `attempts`?

> [!check]- Answer & Why
>
> 1. `used < k`. Using `<=` would allow one call too many, because `used` starts at 0.
> 2. `used += 1`. Count right after the call, so both successful and rejected calls are counted.
> 3. `messages.append({"role": "assistant", "content": reply})`. The model needs to see what was rejected.
> 4. `f"Your reply was rejected at {last_error}. Send the whole corrected JSON object."` The path and problem are what make this request different and useful.
> 5. `{"status": "escalate", "last_error": last_error, "attempts": used}`. Running out of attempts must be a visible result. Returning the last reply would let rejected data reach the action.
>
> **Prediction:** `status` is `accepted` and `attempts` is 2. The cap permits the second call because `used` was 1, which is less than 2.

### Boundary Conditions & Failure Modes

| Situation | Why the loop breaks down | What to do |
| --- | --- | --- |
| A needed fact is absent from the input | Feedback cannot create it, and pressure to fill the field may produce a made-up value | Ask for the fact or escalate |
| Arguments are well-formed but wrong | `check` accepts `A-1024` when the customer wrote `A-1042` | A shape check is not enough on its own |
| The write is inside the retried code | A lost reply after a successful write can cause a duplicate | Keep writes outside this loop |
| The model call times out or errors | No reply exists to repair, and this code lets the exception escape | Handle call failures separately, with their own limit |
| The cap is large | Hard cases consume many calls, and the history grows each time | Start small, such as 2 or 3, and adjust using traces |
| The check is wrong | Correct replies get rejected repeatedly | If one error path dominates your traces, inspect the schema, prompt, and checker |

With `k = 3`, the third call sends six messages: the original two, plus two rejected replies and two corrections.

In the blind-retry table above, `k = 3` would cost $1000 + 200 + 130 = 1330$ calls and still leave about 103 requests unresolved. Feedback can change those figures, so measure your own: **of the requests reaching attempt n, what share is accepted there?**

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: count the survivors  
> You have 1,000 requests, retried blindly:
>
> - 900 are rejected with chance 0.10 per attempt
> - 80 are rejected with chance 0.75
> - 20 are always rejected
>
> (a) What is the rejection share on the first attempt?  
> (b) Among those rejected once, what share is rejected again?  
> (c) How many are still rejected after three attempts? Compare this with multiplying the average three times.  
> (d) Can a very large cap bring the number of failures to zero?

> [!check]- Answer & Why  
> **(a)** $90 + 60 + 20 = 170$, so 17%.
>
> **(b)** $9 + 45 + 20 = 74$, and $74 / 170 \approx 44\%$. This is far above 17% because the rejected group contains a much larger share of hard requests.
>
> **(c)** $0.9 + 33.75 + 20 = 54.65$, about 55 requests. Multiplying the average gives $1000 \times 0.17^3 \approx 5$. That method wrongly treats every attempt as a fresh draw from the whole mix.
>
> **(d)** No. The 20 that are always rejected remain at any cap. They need a fallback or a person.

> [!question] Transfer: a stock update job  
> A nightly job reads supplier emails and updates stock counts in a database. It uses `while True`. Inside the loop it calls the model, parses the reply, and **adds** the delivered quantity to the stock count. It then sends a confirmation to the supplier. If anything raises an exception, it appends "That was wrong, try again" and repeats.
>
> Name the faults and describe the corrected design.

> [!check]- Answer & Why
>
| Fault | Correction and why |
| --- | --- |
| No stop condition | Cap model calls at `k`, so one bad email cannot stall the job |
| Vague feedback | Append the rejected reply and the validator's error path, so the next request is specific |
| Write and confirmation are inside the retry | Leave the loop with an accepted object first. If the confirmation fails after the stock was added, the current code can add the same delivery again |
| Every exception is treated as a bad reply | Repair only parse and validation rejections. A database or sending failure is not something the model can fix |
| No outcome after failure | Queue the email, trace, and last error for a person, then continue with the next email |
>
> The order is: **bounded repair → accepted object → write**. The write and confirmation need separate failure handling. This repair loop does not make them safe to repeat.

### Retention Anchors

**Decision triggers**

- A reply fails a code check: feed back the error path and problem.
- The attempts run out: use a safe fallback or escalate.
- The needed information is missing: ask for it instead of retrying.
- The failed operation changes the outside world: this loop is the wrong tool.

**Invariants (always true in a correct design)**

- At most `k` model calls happen per repair loop.
- Only accepted objects reach the action.
- Each repair request contains the rejected reply and why it failed.
- Every request ends as accepted or handed to a defined alternative, when the model calls themselves return.

**Error traps**

- "Each retry has the average success rate." Survivors of a failure are harder than average.
- "Enough retries will succeed." Some requests can never succeed with the information given.
- "The reply passed, so it is correct." It passed only the checks you wrote.
