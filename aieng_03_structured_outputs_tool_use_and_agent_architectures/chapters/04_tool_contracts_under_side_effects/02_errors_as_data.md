## Errors as Data

[Inference] This unit is labeled as a whole because a few sentences describe how language models tend to behave. Those sentences are marked and rest on observed patterns, not on a test run here. The Python output shown below comes from running the code. The payment, calendar and enrolment services are invented for teaching, and the three error classes are a design convention.

### Advance Organizer

**Goal.** When a tool call fails, your program should name the kind of failure and make the right next move: **wait and resend**, **correct the arguments**, or **stop**.

**You already have:**

- **Bounded repair loops (ch02.it02):** check the model's output, feed the error back, cap the attempts, and fall back to a person.
- **The tool contract (ch04.it01):** each narrow tool declares its input schema, output schema, side effect and preconditions.
- **APIs and databases (ch00.it03):** a request gets a reply with a status code, and a write changes something that persists.
- **The infinite retry loop (ch01.it04):** an unchanged request tends to repeat the mistake.

**When this applies:** any tool call that can fail, whether the failure comes from an API, a database, a permission check or your own code.

**Route.** We need the **three classes** first, because they decide the next move. Then we need a **record** to carry the class. Then we can write the **message** inside that record.

> [!question] Entry Prediction  
> An agent has a refund tool. Its loop says: "If the tool raises any exception, send the same call again, up to 5 sends."
>
> Three separate runs fail like this:
>
> - **A.** The model typed order `A-71`, but the real order is `A-17`.
> - **B.** The payment service is busy for a few seconds.
> - **C.** The agent does not have permission to refund this order.
>
> For which failures can resending help? How many sends are wasted on the others?

> [!check]- Answer & Why  
> Only **B** can be helped by resending, because its cause is outside the request and may pass with time.
>
> **A** sends the same wrong ID 5 times. **C** is refused 5 times. After the first send in each, the other 4 sends are wasted, because nothing that caused the failure has changed.
>
> This refutes **"every error deserves a retry."** A resend is useful only if something relevant will be different.

### Conceptual Why + Worked Example

#### Start with three phone calls

You phone a friend and the call fails.

| What you hear | What you do |
| --- | --- |
| Busy signal | Wait, then dial the same number |
| "Wrong number" from a stranger | Fix the number, then dial |
| "Your phone is blocked from calling this number" | Stop, and get help another way |

The analogy breaks in one place. A busy signal tells you the call never connected. An API failure does **not** always tell you that nothing happened. You saw this with a lost reply after a successful write.

#### The three classes

To classify a failure, ask: **"What would have to change for the same goal to succeed?"**

| Class | What must change | Next move | Typical clues |
| --- | --- | --- | --- |
| **Transient** (passing) | Only time | Code waits and resends the same call | Status 429 (too many requests), 503 (service unavailable) |
| **Caller-fixable** | The arguments, which the caller can change | Tell the model what to correct | 400 or 422 (bad input), 404 for a mistyped ID |
| **Permanent** | Something neither time nor the caller can change | Stop, and hand off | 401 (not authenticated), 403 (not allowed) |

The **caller** is whoever wrote the arguments. In an agent, that is usually the model.

A status code is a clue, not the class itself. You decide the class from what you know about that API and that tool.

> [!question] Checkpoint  
> Two calls both return status 404 ("not found"):
>
> 1. The model asked for `file_id: "rep-99"`, which does not exist.
> 2. Your tool code has a typo in the web address of the API.
>
> Same class?

> [!check]- Answer & Why  
> No. **1 is caller-fixable:** the model can choose a different `file_id`.
>
> **2 is permanent** for this run: no argument the model sends can repair your code. A person has to fix it. The same status code led to different classes because a different party can fix each one.

#### The failure becomes a record

Recall that the message list is the model's only input. Your code also cannot reliably branch on a paragraph of error text. So the tool should **return** its failure as ordinary data.

A **structured error result** is a returned value with fixed fields that describes a failure:

```json
{
  "ok": false,
  "error": {
    "class": "caller_fixable",
    "code": "order_not_found",
    "message": "No order 'A-71'. Copy order_id exactly from the customer's ticket.",
    "retry_after_s": null
  }
}
```

Each field has a job:

- `ok` separates success from failure.
- `class` is read by your **code** to pick the next move. Make it an `enum` of the three values.
- `code` is a short, stable name you can count in traces.
- `message` is read by the **model** or by the **person** who takes over.
- `retry_after_s` holds the wait in seconds, if the service suggested one.

#### The message inside the record

An **actionable error message** says enough for its reader to do the correct next thing. Check three points:

1. **What was rejected**, using argument names the reader knows.
2. **What is expected or allowed.**
3. **What to do next**, including when *not* to proceed.

A **stack trace** is the printout of which lines of code were running when an exception happened. Compare:

| Weak feedback | Actionable feedback |
| --- | --- |
| `Traceback ... line 41, in issue_refund ... KeyError: 'A-71'` | `No order 'A-71'. Copy order_id exactly from the customer's ticket.` |
| `Error 400` | `amount 80 exceeds refundable balance 50. Re-read the ticket.` |

This refutes **"a raw stack trace is the best feedback for the model."**

- It points at code the model cannot edit.
- It buries the one useful fact.
- It stays in the history, using tokens on every later step.
- It can expose internal details such as file paths or table names.

[Inference] Based on observed patterns, a model given only a trace is more likely to resend or guess than one told which argument to fix.

Keep the stack trace in your **log**, where a developer can use it.

Be careful with point 3. "Send 50 or less" sounds helpful, but [Inference] a model may then refund 50 just to make the error disappear. That is a well-formed but wrong argument. The message should protect the user's intent.

#### The next move

```mermaid
flowchart TD
    A["Model proposes a tool call"] --> B["Code runs the tool"]
    B --> C{"ok?"}
    C -- "yes" --> D["Append result as observation"]
    C -- "no" --> E{"error.class"}
    E -- "transient" --> F{"Sends below cap?"}
    F -- "yes" --> G["Wait, resend same arguments"]
    G --> B
    F -- "no" --> S["needs_human"]
    E -- "caller_fixable" --> H{"Rejections below cap?"}
    H -- "yes" --> I["Append message for the model"]
    I --> A
    H -- "no" --> S
    E -- "permanent" --> S
```

Notice the two loops. The transient loop stays **inside your code**, so it uses no model tokens. The correction loop goes **back through the model**, because only new arguments can help. Both have caps.

#### Worked example: a refund tool

The four blocks below form one file, `refund.py`. Arguments are assumed to have passed the schema check already.

**Part 1: one way to build every failure.**

```python
import time, traceback

ORDERS = {"A-17": {"paid": 50, "refunded": 0},
          "B-02": {"paid": 20, "refunded": 0}}
MAX_SENDS = 3        # cap on sending one tool call
MAX_REJECTIONS = 3   # cap on corrections by the model

def fail(kind, code, message, retry_after_s=None):
    return {"ok": False, "error": {"class": kind, "code": code,
            "message": message, "retry_after_s": retry_after_s}}
```

*Why:* a single builder gives every failure the same shape. The two caps are separate because they limit different things.

**Part 2: the tool assigns the class.**

```python
def from_status(status, retry_after_s):
    if status in (429, 503):   # this API's docs: rejected, nothing changed
        return fail("transient", f"http_{status}",
                    "Payment service is busy. Arguments are fine.", retry_after_s)
    if status == 403:
        return fail("permanent", "not_allowed",
                    "This agent may not refund this order. "
                    "A staff member must do it.")
    return fail("permanent", f"http_{status}",
                "Unexpected payment failure. A person must check it.")

def issue_refund(args, payments):
    order = ORDERS.get(args["order_id"])
    if order is None:
        return fail("caller_fixable", "order_not_found",
                    f"No order '{args['order_id']}'. Copy order_id exactly "
                    "from the customer's ticket.")
    left = order["paid"] - order["refunded"]
    if left == 0:
        return fail("permanent", "nothing_left",
                    "Order is already fully refunded.")
    if args["amount"] > left:
        return fail("caller_fixable", "amount_too_high",
                    f"amount {args['amount']} exceeds refundable balance {left}. "
                    "Re-read the ticket. If the customer really asked for more "
                    "than the balance, do not refund; ask a person.")
    status, retry_after_s = payments(args)
    if status != 200:
        return from_status(status, retry_after_s)
    order["refunded"] += args["amount"]
    return {"ok": True, "refunded": args["amount"]}
```

*Why:*

- The tool classifies because it knows the most about what went wrong.
- Existence and business-rule checks run **before** money moves.
- Anything unrecognized is `permanent`. Stopping is the safer default for a write.

**Part 3: code handles the transient class.**

```python
def run_tool_call(args, payments, trace, sleep):
    for send in range(1, MAX_SENDS + 1):
        stack = None
        try:
            result = issue_refund(args, payments)
        except Exception:
            stack = traceback.format_exc()   # for the developer only
            result = fail("permanent", "internal_error",
                          "The refund tool broke. A developer must check the log.")
        error = result.get("error", {})
        trace.append({"order": args.get("order_id"), "send": send,
                      "class": error.get("class"), "code": error.get("code", "ok"),
                      "stack": stack})
        if result["ok"] or error["class"] == "caller_fixable":
            return "tell_model", result
        if error["class"] == "transient" and send < MAX_SENDS:
            sleep(error["retry_after_s"] or 2)
            continue
        return "stop", result
```

*Why:*

- The `try` turns a crash into the same record shape. The stack trace goes to the trace log, not into the message.
- Only `transient` reaches `continue`. It waits for the suggested time, or 2 seconds if none was given.
- A permanent failure, or a transient one that used all its sends, returns `"stop"`.

**Part 4: the agent loop, with a list standing in for the model.**

```python
def run_task(proposals, replies, sleep=time.sleep):
    replies = list(replies)
    payments = lambda args: replies.pop(0)      # fake payment API
    trace, rejections = [], 0
    for args in proposals:                      # stands in for the model
        action, result = run_tool_call(args, payments, trace, sleep)
        if action == "stop":
            return "needs_human", trace
        if result["ok"]:
            return "success", trace
        print("  observation to model:", result["error"]["message"])
        rejections += 1
        if rejections == MAX_REJECTIONS:
            break
    return "needs_human", trace

def show(name, proposals, replies):
    print(name)
    end, trace = run_task(proposals, replies, sleep=lambda s: print(f"  wait {s}s"))
    for r in trace:
        print(" ", r["order"], "send", r["send"], r["class"], r["code"])
    print("  end:", end)

show("Run 1", [{"order_id": "A-71", "amount": 50},
               {"order_id": "A-17", "amount": 50}], [(429, 5), (200, None)])
show("Run 2", [{"order_id": "B-02", "amount": 20}], [(403, None)])
show("Run 3", [{"order_id": "B-02"}], [])
```

*Why:* `print` stands in for appending an observation. Run 3 leaves out `amount` and skips the schema check on purpose, to force a crash.

#### Read the trace

```text
Run 1
  observation to model: No order 'A-71'. Copy order_id exactly from the customer's ticket.
  wait 5s
  A-71 send 1 caller_fixable order_not_found
  A-17 send 1 transient http_429
  A-17 send 2 None ok
  end: success
Run 2
  B-02 send 1 permanent not_allowed
  end: needs_human
Run 3
  B-02 send 1 permanent internal_error
  end: needs_human
```

Run 1 used **two** model proposals but **three** sends. The wait line prints first because the trace is shown after the run ends.

With `class` and `code` in every row, you can count which failures happen most and fix their causes.

#### The same idea on an MCP tool server

The Model Context Protocol (MCP) is a published standard for how programs list and call tools on a tool server. In its 2026-07-28 revision, failures such as API errors, invalid input and business-rule errors are reported inside the tool result with `isError: true`. It also says the receiving program should pass these to the model so it can correct itself. [modelcontextprotocol](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)

Problems with the request itself, such as an unknown tool name, use a separate protocol error channel. [modelcontextprotocol](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)

Your record can travel as the text of such a result:

```json
{
  "content": [{"type": "text",
    "text": "{\"class\":\"permanent\",\"code\":\"not_allowed\",\"message\":\"This agent has read access only.\"}"}],
  "isError": true
}
```

`isError` says only that the call failed. The three classes are something you add. An agent with read access that calls a write tool should get `permanent`, enforced by the server's permission check rather than by the prompt.

### Faded Example

A tool books meeting rooms. **The user wants hour 14 and accepts any room.** Room `R1` is taken then, and `R2` is free. Fill in blanks 1 to 6, then answer question 7. `fail` is the builder from Part 1.

```python
ROOMS = {"R1", "R2"}
TAKEN = {("R1", 14)}

def book_room(args, calendar):
    if args["room_id"] not in ROOMS:
        return fail("__1__", "room_not_found",
                    f"No room '{args['room_id']}'. __2__")
    if (args["room_id"], args["start_hour"]) in TAKEN:
        return fail("caller_fixable", "slot_taken", "__3__")
    status, wait = calendar(args)
    if status == 200:
        TAKEN.add((args["room_id"], args["start_hour"]))
        return {"ok": True}
    if status == 429:   # docs: rejected before anything was booked
        return fail("__4__", "http_429", "Calendar is busy.", wait)
    if status == 403:   # this agent has read access only
        return fail("__5__", "not_allowed", "__6__")
    return fail("permanent", f"http_{status}", "Unexpected failure.")
```

> [!question] Faded steps  
> Fill blanks 1 to 6.
>
> **7.** Suppose the user had said "Only R1 at hour 14." What class is `slot_taken` now?

> [!check]- Answer & Why
>
> 1. `caller_fixable`: a different `room_id` can succeed.
> 2. `Valid room_id values: ['R1', 'R2'].` Listing the allowed set removes the need to guess.
> 3. `R1 is taken at hour 14. Rooms free at that hour: R2. Keep start_hour 14.` It gives the fix and protects the part the user cares about. In real code, compute the free list from `TAKEN`.
> 4. `transient`: only time needs to change, and the docs say nothing was booked.
> 5. `permanent`: neither waiting nor new arguments grants permission.
> 6. `This agent can read the calendar but cannot book. A person with booking access must do it.`
> 7. **Permanent for this task.** The only arguments that could succeed would break the user's requirement. The class depends on what the caller is *allowed* to change.

### Boundary Conditions & Failure Modes

**A write may already have happened.** Status 500 (server error) or 504 (a middle server gave up waiting) may not promise that nothing changed. A lost reply is the same danger. Resend a write automatically only when the API documents that the request was rejected before any change. Otherwise, hand it to a person for now.

**The same failure in a read.** A read changes nothing, so resending it cannot duplicate a write. A 504 on a read can reasonably be treated as transient.

**Transient that does not pass.** When the sends are used up, stop. The class is still transient, but this run has no attempts left.

**The model repeats a rejected call.** Your action fingerprint should catch identical *model proposals*. Do not count your code's planned transient resends as the model looping.

**The error is your bug.** A 400 caused by your tool building a bad request is not caller-fixable, because the model cannot edit your code.

**Error text from outside.** Text returned by another service may contain instructions (prompt injection). Write your own message and keep the original in the log.

**A success that is really a failure.** Some APIs reply with status 200 and an error inside the body. Check the body, or you get a silent failure.

**Asking the model to reflect.** More thought cannot grant a missing permission. The class should come from evidence that code checks. None of this needs a separate "error-handling agent": it is a few branches in one orchestrator.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A tool `add_to_waitlist(student_id, course_code)` writes to an enrolment system. `MAX_SENDS = 3`. For each case, give the class and the orchestrator's next move.
>
> - **A.** The model sent `course_code: "CS-1O1"` (letter O). The API replies 404, course not found.
> - **B.** The API replies 503 with a wait of 10 seconds. Its docs say the request was not processed.
> - **C.** The API replies 403 because the agent's access is read-only.
> - **D.** Your tool code raises a `TypeError` partway through.
> - **E.** Case B happens on all 3 sends.
>
> Then write the full structured error result for **A**.

> [!check]- Answer & Why
>
> - **A: caller-fixable.** Return the message to the model and count one rejection. New arguments can succeed.
> - **B: transient.** Code waits 10 seconds and resends the same arguments. Nothing was processed.
> - **C: permanent.** Stop and hand off. Permission does not change with retries.
> - **D: permanent.** Log the stack trace, return a clean record, and stop. You may not know how far the code got.
> - **E:** stop with `needs_human` after the third send. There is no fourth.
>
> 
>
```json
{"ok": false, "error": {
  "class": "caller_fixable",
  "code": "course_not_found",
  "message": "No course 'CS-1O1'. After the hyphen, course_code uses digits only, like 'CS-101'. Copy it from the student's request.",
  "retry_after_s": null}}
```
>
> The message names the argument, states the expected format and says where to get the right value.

> [!question] Transfer: new situations
>
> - **F.** A `search_students` tool runs correctly and finds zero matching rows.
> - **G.** `add_to_waitlist` returns 504, and the docs say nothing about whether the request was processed.
> - **H.** A tool server you cannot edit returns `isError: true` with a 40-line stack trace for a write. What goes to the model, and what happens next?

> [!check]- Answer & Why
>
> - **F: not an error.** Return `{"ok": true, "students": []}`. Calling it an error would invite the model to "fix" a query that worked.
> - **G: do not resend automatically.** The row may already be written. Stop and give a person the arguments and the trace. In this unit's three classes, use `permanent` as the safe choice for the orchestrator.
> - **H:** log the full trace. Pass on, at most, your own short record: `permanent`, `tool_server_failure`, "The write tool failed. A person must check whether anything changed." Then stop. You cannot justify a resend from a trace you do not understand. If you later learn that a particular failure changes nothing and can pass with time, add a specific rule for it.

### Retention Anchors

**Decision triggers**

| Ask | If yes |
| --- | --- |
| Can time alone fix it, with nothing changed by the failed call? | Transient: code waits and resends |
| Can the caller fix it without breaking the user's intent? | Caller-fixable: send an actionable message |
| Neither, or you cannot tell? | Permanent: stop and hand off |

**Invariants**

- Every failure returns the same record shape.
- Code reads `class`; the model or a person reads `message`.
- Every loop has a cap.
- Stack traces go to the log.

**Common traps**

- Retrying everything.
- Treating a status code as the class without asking who can fix it.
- Writing a message that pushes the model to change what the user asked for.
- Marking an empty result as a failure.
- Resending a write when you cannot tell whether it happened.

**Next unit:** how long to wait, and how many times to try, when a failure looks transient.
