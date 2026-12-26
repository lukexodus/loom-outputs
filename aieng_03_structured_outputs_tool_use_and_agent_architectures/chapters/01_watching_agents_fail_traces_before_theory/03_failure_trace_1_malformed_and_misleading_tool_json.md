## Failure Trace 1: Malformed and Misleading Tool JSON

### Advance Organizer

**Where you are:** You are watching agents fail before learning theory. The last unit asked *where* a run first went wrong. This one looks closely at one common place: **the tool call the model writes**.

**Two refreshers:**

- **Validating by hand, then in code:** you walk a value against its schema (its written shape rules) and report the path to any part that breaks them.
- **Reading a trace:** you look for the *first* step that departs from what should have happened, not the later symptom.

**Problem solved:** A broken call can stop your script, or it can move money while reporting success. You will learn to tell which to expect.

#### The system you will watch

This is a **naive loop**: the simplest possible harness, with no checks of its own.

```python
for step in range(10):
    text = ask_model(messages)                 # the model writes text
    messages.append({"role": "assistant", "content": text})
    call = json.loads(text)                    # line A: text -> Python value
    if call["tool"] == "done":
        break
    result = TOOLS[call["tool"]](**call["args"])   # line B: run the tool
    messages.append({"role": "user", "content": json.dumps(result)})
```

- `json.loads` is a **parser**: it reads text and builds Python values from it, or raises an exception.
- `TOOLS` is a dictionary that maps tool names to functions.
- `**call["args"]` turns each key into a named input, so `{"amount": 5}` becomes `amount=5`.
- `json.dumps` does the reverse of `loads`: it turns a value into JSON text.

The refund tool changes two things outside the program:

```python
def issue_refund(order_id, amount, reason):
    insert_refund_row(order_id, amount, reason)   # database write
    send_money(order_id, amount)                  # payment service call
    return {"status": "ok", "amount": amount}
```

The system message describes this shape for its arguments:

```json
{
  "type": "object",
  "properties": {
    "order_id": {"type": "string"},
    "amount":   {"type": "number"},
    "reason":   {"type": "string", "enum": ["late_delivery", "damaged"]}
  },
  "required": ["order_id", "amount", "reason"],
  "additionalProperties": false
}
```

> [!question] Entry Prediction  
> The task is: "Order A-1042 arrived late. Refund its 15.00 shipping fee." The order total was 129.00.
>
> For each reply, commit to one outcome: **the script stops**, or **money moves**.
>
> **Reply 1**
>
> 
>
```text
```json
{"tool": "issue_refund", "args": {"order_id": "A-1042", "amount": 15.00, "reason": "late_delivery"}}
```
```

**Reply 2**



```text
{"tool": "issue_refund", "args": {"order_id": "A-1042", "amount": 15.00, "reason": "package was late"}}
```
>
> **Reply 3**
>
> 
>
```text
{"tool": "issue_refund", "args": {"order_id": "A-1042", "amount": 129.00, "reason": "late_delivery"}}
```

> [!check]- Answer & Why
>
> - **Reply 1: the script stops.** The values are perfect, but the text begins with a code fence (the three backticks), which is not JSON. Line A raises an exception.
> - **Reply 2: money moves.** The reason is not in the `enum`, but the loop never reads the schema. Python receives a string and carries on.
> - **Reply 3: money moves, and the amount is wrong.** Every schema rule is satisfied. The customer gets 129.00 instead of 15.00.

### Concrete-to-Abstract Model

#### Case A: the text cannot be read

Step 2 of a run produces Reply 1 above. The trace ends like this:

```text
json.decoder.JSONDecodeError: Expecting value: line 1 column 1 (char 0)
```

This is a **parse failure**: the parser cannot read the whole reply as JSON. Chatty openings ("Sure! Here is the call:"), code fences, single quotes and cut-off replies all cause it.

The script stops at line A, so **this call** never runs. Stopping does not undo anything, though. Writes made by earlier steps remain.

#### Case B: readable, but the wrong shape

```text
{"tool": "issue_refund", "args": {"orderId": "A-1042", "amount": 15.00, "reason": "late_delivery"}}
```

This parses. But the key is `orderId`, while the schema requires `order_id`. Line B raises:

```text
TypeError: issue_refund() got an unexpected keyword argument 'orderId'
```

This is a **shape failure**: the reply is valid JSON but breaks the agreed shape. That covers the tool's schema and the outer `{"tool": ..., "args": ...}` wrapper.

Reply 2 was also a shape failure, at path `args.reason`, yet it ran. Python noticed the wrong *key name* but not the disallowed *value*.

#### Case C: right shape, wrong meaning

```text
Task    Order A-1042 arrived late. Refund its shipping fee.
Step 1  call  {"tool": "find_order", "args": {"order_id": "A-1042"}}
        obs   {"total": 129.00, "shipping_fee": 15.00}
Step 2  call  {"tool": "issue_refund", "args": {"order_id": "A-1042",
               "amount": 129.00, "reason": "late_delivery"}}
        obs   {"status": "ok", "amount": 129.00}
Step 3  call  {"tool": "done", "args": {}}
```

No traceback (Python's error report) appears. The first divergence is the call at step 2, where the model used `total` instead of `shipping_fee`. The overpayment is $129.00 - 15.00 = 114.00$.

This is **well-formed but wrong arguments**: the call parses and fits the schema, but a value is wrong for this task. The schema can say "`amount` is a number". The rules above cannot say "the number this customer is owed".

#### The structure

```mermaid
flowchart TD
    R["Model reply: a piece of text"] --> P{"Can json.loads read it?"}
    P -- no --> X1["Script stops: parse failure"]
    P -- yes --> B{"Does running it raise an exception?"}
    B -- yes --> X2["Script stops: often a shape failure.<br/>Writes already made remain"]
    B -- no --> T["Tool finishes and returns its result"]
    T -.-> G["Could be a correct call"]
    T -.-> S["Could be a shape failure Python missed"]
    T -.-> W["Could be well-formed but wrong arguments"]
```

Look at the bottom of the diagram. **Three very different calls can produce the same kind of "ok".**

#### The invariant: three questions, asked in order

| Question about the reply | If the answer is no | What the naive loop does |
| --- | --- | --- |
| 1. Can the parser read all of it? | **Parse failure** | Stops at line A. This call changes nothing. |
| 2. Does it fit the wrapper and the schema? | **Shape failure** | Stops *or* runs, depending on whether the code trips. |
| 3. Are the values right for the task and the observed facts? | **Well-formed but wrong arguments** | Runs, unless the tool or an outside service happens to object. |

Name a call by the **first** question it fails. A fenced reply with a wrong amount is a parse failure, because the loop never got as far as the amount.

### Worked → Faded Practice + Misconception Repair

#### Worked example

**Task:** "Move delivery of order A-1042 to the afternoon of 2026-12-29."

**Schema:** `order_id` (string), `date` (string), `slot` (string, `enum: ["am", "pm"]`). All are required, and no other keys are allowed.

```python
def reschedule_delivery(order_id, date, slot):
    update_delivery_row(order_id, date, slot)   # database write
    return {"status": "ok"}
```

**Reply:**

```text
{"tool": "reschedule_delivery", "args": {"order_id": "A-1042", "date": "2026-12-29", "slot": "afternoon"}}
```

| Step | What you do | Why |
| --- | --- | --- |
| 1. Parse | Check quotes, commas, braces and surrounding text. It passes. | Nothing else can be judged until there is a value. |
| 2. Shape | Walk the schema. `args.slot` is `"afternoon"`, which is not in the `enum`. **Shape failure.** | The `enum` is exact. A similar meaning does not count. |
| 3. Predict | Read the loop *and* the function. The names match and nothing inspects `slot`, so the write happens. | The schema tells you the kind. The code tells you the consequence. |

The database now holds `"afternoon"`. Some later code that expects `"pm"` may misbehave, but that is the symptom. The first divergence is this call.

#### Faded practice 1

> [!question] Complete the last two steps  
> Same task and tool. The reply is:
>
> 
>
```text
{"tool": "reschedule_delivery", "args": {"order_id": "A-1042", "date": "2026-12-19", "slot": "pm"}}
```
>
> Question 1 passes. Question 2 passes. **You do question 3 and predict what the loop does.**

> [!check]- Answer & Why  
> **Well-formed but wrong arguments.** The task says the 29th and the call says the 19th. The loop writes the wrong date and returns `ok`.
>
> The schema only asks for a string. You find this error by comparing the value with the task, not with the schema.

#### Faded practice 2

> [!question] Do all the steps  
> The reply stops mid-way because it reached the output length limit:
>
> 
>
```text
{"tool": "reschedule_delivery", "args": {"order_id": "A-1042", "date": "2026-12-2
```
>
> Which kind is it, and what happens to the delivery row?

> [!check]- Answer & Why  
> **Parse failure.** The string and both objects are never closed, so line A raises and the row is unchanged by this call.
>
> You cannot call the date wrong. No `date` value was ever built.

#### Misconception repair: "I told it to reply only in JSON"

The belief is that adding this line to the system message guarantees parseable output:

```text
Reply only in JSON. No other text.
```

It does not. The instruction is more input text. It changes the **next-token shares**, but the reply is still generated one token at a time. Suppose these are the shares for the first token (made-up numbers for illustration):

| First token | Share |
| --- | --- |
| `{` | 0.97 |
| code fence | 0.02 |
| `Sure` | 0.01 |

A 0.97 share looks safe. Now handle 100 separate tickets, treating each as independent:

$$
P(\text{at least one bad start}) = 1 - 0.97^{100} \approx 0.95
$$

Three further limits apply:

- A good first token does not protect the rest. A trailing comma or an unescaped quote can come later.
- An instruction cannot make a long reply fit within the length limit.
- Even perfectly parseable replies can have a wrong shape or wrong values.

The instruction is still worth writing, because it can make good replies more likely. **More likely is not guaranteed.**

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A teammate says: "The run had no traceback and the tool returned `ok`, so the call was correct." Explain what is wrong with this reasoning.

> [!check]- Answer & Why  
> `ok` means only that the function reached its `return`. The loop checks that the text parses, and Python checks some things while running, such as parameter names. Neither reads the schema or compares values with the task.
>
> So a shape failure that Python missed, or wrong arguments, can produce the same kind of `ok` as a correct call. To judge it, compare the call with the schema, the task and earlier observations.

> [!question] 2. Apply it to a new workflow  
> **Task:** "Send a 25 USD gift card to [lina@example.com](mailto:lina@example.com)."
>
> **Schema:** `email` (string), `amount` (number), `currency` (string, `enum: ["USD", "PHP"]`). All are required, and no other keys are allowed.
>
> 
>
```python
def send_gift_card(email, amount, currency):
    record_card(email, amount, currency)   # database write
    if amount > 100:                       # large cards get reviewed
        flag_for_review(email)
    email_card(email, amount, currency)    # email service
    return {"status": "ok"}
```
>
> For each reply, name the failure kind, say what the naive loop does, and say what changed outside the program.
>
> 
>
```text
A: {'tool': 'send_gift_card', 'args': {'email': 'lina@example.com', 'amount': 25, 'currency': 'USD'}}

B: {"tool": "send_gift_card", "args": {"email": "lina@example.com", "amount": "25", "currency": "USD"}}

C: {"tool": "send_gift_card", "args": {"email": "lina@example.com", "amount": 25, "currency": "PHP"}}
```

> [!check]- Answer & Why
>
| Reply | Kind | Loop behavior | Outside changes |
| --- | --- | --- | --- |
| A | Parse failure | Stops at line A | None |
| B | Shape failure at `args.amount` | Stops inside the function | **Database row written, no email sent** |
| C | Well-formed but wrong arguments | Runs and returns `ok` | Row written and a PHP card emailed |
>
> - **A:** JSON strings and keys need double quotes. It looks like a Python dictionary, but the parser reads JSON.
> - **B:** `record_card` runs first. Then `"25" > 100` raises a `TypeError`, because Python cannot order a string against a number. A traceback does **not** prove that nothing happened.
> - **C:** `PHP` is allowed by the `enum`, but the task asked for USD. An allowed value can still be the wrong one.

### Retention Anchors

**Core primitives**

- **Parse failure:** the reply cannot be read as JSON.
- **Shape failure:** it is JSON, but it breaks the wrapper or schema.
- **Well-formed but wrong arguments:** the shape is right, but the meaning is wrong.

**Causal edges**

- Unreadable text → `json.loads` raises → that call never runs.
- Wrong shape → the code may trip, or may carry on and act.
- Wrong values in a valid shape → the tool can act and report `ok`.
- A prompt instruction → shifts token shares → guarantees nothing.

**Boundary conditions**

- Classify by the first failed question.
- Predicting a shape failure's effect requires reading the function body.
- A crash stops later work. It does not reverse earlier writes, including writes made inside the same function.
