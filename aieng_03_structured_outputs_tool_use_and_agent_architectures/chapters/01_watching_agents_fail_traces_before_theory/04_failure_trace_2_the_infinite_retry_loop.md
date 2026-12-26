## Failure Trace 2: The Infinite Retry Loop

### Advance Organizer

**Where you are.** Chapter 1 is about watching agents fail. You can already read a trace and find where it first went wrong. This trace shows what happens when the code around the model cannot give up.

**Two refreshers:**

- **Branches, loops and errors:** `while True` repeats until something such as `break` leaves the loop, and `try/except` catches an error so the script can carry on.
- **Reading a trace:** the *first divergence* is the earliest step that departs from what should have happened, and later bad lines may only be symptoms of it.

**The problem this unit solves:** one small mistake by the model turns into hundreds of requests, with no answer and no error message to tell you.

> [!question] Entry Prediction  
> Here is the core of a harness. The model's first reply asks for order `"20481"`, and the order service answers `404` (not found).
>
> 
>
```python
while True:
    reply = call_model(messages)
    try:
        call = json.loads(reply)
        status, body = get_order(call["order_id"])
        if status == 200:
            break
    except Exception:
        continue
```
>
> What happens next? Commit to one before reading on.
>
> - **A.** After a few tries, the model notices the repetition and corrects itself or stops.
> - **B.** The same wrong call is made over and over until something outside the loop stops it.
> - **C.** Python ends the loop on its own after a built-in number of repeats.

> [!check]- Answer & Why  
> **B.** Nothing inside the loop changes `messages`, so the model receives the same input every time. The only way out is `status == 200`, and that depends on the model writing a different ID.
>
> **A** fails because the model is given no record of earlier tries. **C** fails because Python puts no limit on how many times a `while` loop runs.

### Concrete-to-Abstract Model

#### Concrete: the trace

A customer asks, "Where is my order 20481?" Real order IDs look like `ORD-20481`, but the system prompt never says so. This is a constructed teaching trace:

```text
request 1    message list: 2 messages (system, user)
             model: {"tool": "get_order", "order_id": "20481"}
             tool:  404 not found
request 2    message list: 2 messages (system, user)
             model: {"tool": "get_order", "order_id": "20481"}
             tool:  404 not found
   ...
request 412  message list: 2 messages (system, user)
             model: {"tool": "get_order", "order_id": "20481"}
             tool:  404 not found
             [a person presses Ctrl+C to kill the script]
```

There are two separate defects here:

| Defect | Where it first shows | What kind it is |
| --- | --- | --- |
| The ID is missing `ORD-` | Request 1 | Well-formed but wrong argument |
| The code asks again with nothing changed, forever | Request 2 onward | A fault in your loop |

The first divergence is still request 1. The loop is what turns that one wrong reply into 412 of them.

#### Why the mistake repeats

A **blind retry** means sending the same request again after a failure, with nothing changed. The `continue` line jumps to the top of the loop without touching `messages`, so it is a blind retry.

The message list is the model's only input. The same list gives the same next-token shares, so the same reply stays just as likely. This is the second idea to keep: **an unchanged request tends to repeat the mistake.**

It says "tends to" because of sampling:

- **At temperature 0**, you will nearly always get the same reply. Some hosted services still show small differences.
- **Above temperature 0**, each request is a fresh random draw, so a reply can differ. The odds of a good reply do not improve from one try to the next.

Call $p$ the chance that one request goes wrong. You could estimate it by sending the same request many times and counting the bad replies. The draws are separate, so the chance that three tries **all** fail is $p \times p \times p = p^3$.

| Chance one try fails, $p$ | Chance all 3 fail, $p^3$ | What retrying buys you |
| --- | --- | --- |
| 0.10 (rare slip) | 0.001 (0.1%) | A lot |
| 0.50 (coin flip) | 0.125 (12.5%) | Something |
| 0.90 (request is unclear) | 0.729 (about 73%) | Little |
| 1.00 (request makes success impossible) | 1 (100%) | Nothing |

The cost adds up either way. At an assumed 500 tokens per request, the trace above used $412 \times 500 = 206{,}000$ tokens and produced no answer.

#### Representational: the shape of the loop

A **stop condition** is a test that ends a loop. The bare loop has only one, which is success. It has a **missing stop condition** for the case where success never comes.

```mermaid
flowchart TD
    subgraph Bare["Bare loop: one way out"]
        A1["Send the message list"] --> B1{"Call succeeded?"}
        B1 -->|yes| C1(["Done"])
        B1 -->|"no, list unchanged"| A1
    end
    subgraph Patched["Patched loop: two ways out"]
        A2["Send the message list and count the try"] --> B2{"Call succeeded?"}
        B2 -->|yes| C2(["Done"])
        B2 -->|no| D2{"Tries left?"}
        D2 -->|yes| A2
        D2 -->|no| E2(["Stop with an explicit failure"])
    end
```

The patched loop as a transition table:

| State | Event | Next state |
| --- | --- | --- |
| Asking | Call succeeds | Done (terminal) |
| Asking | Call fails, tries left | Asking |
| Asking | Call fails, no tries left | Failed (rejecting) |

#### Abstract: the invariant

> **Every loop that calls a model needs an exit that does not depend on the model getting it right.**

This follows from the bare tool loop you have already met: the model proposes and your code acts. Sending another request is an action, so deciding when to stop belongs to your code.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: patch the bare loop

You can run this as it stands. `call_model` is a stand-in that always gives the wrong reply, so you can test the worst case without a real model.

```python
import json

def call_model(messages):
    return '{"tool": "get_order", "order_id": "20481"}'

def get_order(order_id):
    orders = {"ORD-20481": "shipped"}
    if order_id in orders:
        return 200, orders[order_id]
    return 404, None

messages = [
    {"role": "system", "content": "To look up an order, reply with a get_order call as JSON."},
    {"role": "user", "content": "Where is my order 20481?"},
]

MAX_TRIES = 3

def lookup_order(messages):
    last_problem = None
    for attempt in range(1, MAX_TRIES + 1):
        reply = call_model(messages)
        try:
            call = json.loads(reply)
            status, body = get_order(call["order_id"])
            if status == 200:
                return body
            last_problem = f"status {status}"
        except (json.JSONDecodeError, KeyError, TypeError, TimeoutError) as err:
            last_problem = repr(err)
        print(f"try {attempt}/{MAX_TRIES} failed: {last_problem}")
    raise RuntimeError(f"order lookup failed after {MAX_TRIES} tries: {last_problem}")

print(lookup_order(messages))
```

Output (file location details left out):

```text
try 1/3 failed: status 404
try 2/3 failed: status 404
try 3/3 failed: status 404
RuntimeError: order lookup failed after 3 tries: status 404
```

#### Why each line is there

| Step | Code | Reason |
| --- | --- | --- |
| 1 | `MAX_TRIES = 3` | The limit lives in code, where no model reply can change it. It counts **all** requests: the first one plus two more. |
| 2 | `for attempt in range(1, MAX_TRIES + 1)` | A counted loop advances by itself, so no branch can forget to count. It yields 1, 2, 3. |
| 3 | `return body` | This is the success exit. |
| 4 | `except (...)` | It names the failures you expect. Any other error still stops the script where you can see it. |
| 5 | `last_problem` and `print` | They leave evidence: one trace line per try, plus the final reason. |
| 6 | `raise RuntimeError(...)` | This is the explicit failure. The caller cannot mistake it for an order status, as it could with `None` or `""`. |

**What the patch does not do:** it does not fix the wrong ID. All three tries still fail. It changes an endless, quiet failure into a short, visible one. The number 3 is a choice for this example, not a rule.

The tool here only reads data, so asking again changes nothing in the database.

#### Faded step

> [!question] Fill the two blanks  
> This function looks up stock for a product code (`sku`). Complete it, then state the largest number of model requests it can make.
>
> 
>
```python
MAX_TRIES = 4

def lookup_stock(messages):
    last_problem = None
    for attempt in ______:            # blank 1
        reply = call_model(messages)
        try:
            call = json.loads(reply)
            status, body = get_stock(call["sku"])
            if status == 200:
                return body
            last_problem = f"status {status}"
        except (json.JSONDecodeError, KeyError, TypeError, TimeoutError) as err:
            last_problem = repr(err)
    ______                            # blank 2
```

> [!check]- Answer & Why  
> **Blank 1:** `range(1, MAX_TRIES + 1)`
>
> **Blank 2:** `raise RuntimeError(f"stock lookup failed after {MAX_TRIES} tries: {last_problem}")`
>
> **Largest number of requests:** 4.
>
> **Why:** `range(1, MAX_TRIES)` would stop at 3, one short, because `range` leaves out its end value. Without blank 2, Python would reach the end of the function and return `None`, and the caller might treat that as a real stock value.

#### Misconception repair: "The model will notice it is repeating itself and stop"

| The belief | What actually happens |
| --- | --- |
| "It remembers the last 400 tries." | Each request stands alone. In this trace the list holds 2 messages and no record of any earlier try. |
| "It will get suspicious eventually." | Request 400 is identical to request 1, so from the model's side there is no "eventually". |
| "If it could see the earlier tries, it would surely stop." | It might reply differently, but nothing guarantees that. |
| "I can write 'try at most 3 times' in the system prompt." | The model cannot count tries it never sees, and your loop does not obey that sentence. |
| "The model can end the loop." | The model only writes text. Your code decides whether to send another request. |

To see this for yourself, add `print(len(messages))` inside the loop. It prints `2` on every try.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A teammate says: "Our loop has no limit, but we sample at temperature 1, so it will get a good reply eventually." In two or three sentences, say what is right and what is wrong with this.

> [!check]- Answer & Why  
> **Right:** above temperature 0, replies can differ, so if $p$ is below 1, a later try may succeed.
>
> **Wrong:** there is no fixed number of tries by which it must happen, and every failed try costs time and tokens. If the request makes success impossible ($p = 1$), it never happens. Only a limit in code guarantees that the loop ends.

> [!question] 2. Apply it to a new case  
> A nightly script reads the email "Let's meet sometime soon" and asks a model for `{"date": "YYYY-MM-DD"}`. The function `is_date` returns `True` only for text in that pattern. The author says the loop is safe because it stops at 3.
>
> 
>
```python
tries = 0
while tries < 3:
    reply = call_model(messages)
    try:
        date = json.loads(reply)["date"]
    except (json.JSONDecodeError, KeyError, TypeError):
        continue
    if is_date(date):
        break
    tries += 1
```
>
> 1. What kind of reply makes this run forever, and why?
> 2. What goes wrong when the reply is `{"date": "soon"}` every time?
> 3. Rewrite it so that both problems are gone.
> 4. At 600 tokens per request, what is the most your version can spend?

> [!check]- Answer & Why  
> **1.** A reply that raises an error, such as the plain sentence `There is no date in this email.` The `continue` jumps past `tries += 1`, so `tries` stays at 0. A limit works only if **every** failing path counts toward it.
>
> **2.** The loop does stop after 3 tries, but then the script carries on with `date` equal to `"soon"`. Stopping is not enough; the failure must be explicit.
>
> **3.**
>
> 
>
```python
MAX_TRIES = 3

def extract_date(messages):
    last_problem = None
    for attempt in range(1, MAX_TRIES + 1):
        reply = call_model(messages)
        try:
            date = json.loads(reply)["date"]
            if is_date(date):
                return date
            last_problem = f"not a date: {date!r}"
        except (json.JSONDecodeError, KeyError, TypeError) as err:
            last_problem = repr(err)
    raise RuntimeError(f"no date after {MAX_TRIES} tries: {last_problem}")
```
>
> **4.** $3 \times 600 = 1{,}800$ tokens.
>
> **Why failing is correct here:** the email contains no date, so no number of tries can produce a true one. A model might also invent a date in the right pattern. That is a well-formed but wrong value, and a limit on tries does not catch it.

### Retention Anchors

**Core primitives**

- **Blind retry:** the same request, sent again after a failure with nothing changed.
- **An unchanged request tends to repeat the mistake:** the same input gives the same odds.
- **Missing stop condition:** a loop with no way out when success never comes.

**Causal edges**

- Unchanged message list → same next-token shares → the same mistake stays likely.
- Success is the only exit + the mistake repeats → requests and tokens pile up without end.
- A counted limit on tries + `raise` → a bounded run with a visible failure.

**Boundary conditions**

- Retrying can help with a rare slip or a brief timeout. It does little when the request itself causes the mistake.
- A limit on tries ends the loop. It does not correct the mistake.
- Every failing path must count toward the limit.
- "The model will notice" is never a stop condition.
