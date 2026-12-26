## Chains, Gates, and Routers

### Advance Organizer

**Goal.** You will build a staged workflow and a router in plain Python, and calculate when a check plus one retry makes it more reliable.

**What you already have:**

- **Designing Decision Schemas:** a model's decision should be a closed list of described choices, with a way to say "none of these" and with the reason written before the verdict.
- **Who Picks the Next Step?:** in a code-defined workflow your code chooses what runs next, so you can list every reachable path.
- **Compounding step errors:** when steps do not affect each other, you multiply their success rates to get the end-to-end rate.
- **Bounded repair loops:** feed the validation error back, cap the attempts, then fall back or hand over to a person.

**Three new terms:**

| Term | Plain meaning |
| --- | --- |
| **Prompt chain** | A fixed sequence of model calls (**stages**), where code passes the result of one stage into the next |
| **Gate** | Ordinary code between stages that either passes a result on or rejects it with a reason |
| **Router** | A stage that picks one label from a closed list. Code runs the **branch** (path) for that label, with a **default branch** for everything else |

**When this applies:** you can write down the steps before any input arrives. Different kinds of input may need different steps, as long as you can list the kinds.

> [!question] Entry Prediction  
> Customer C-7 writes: *"I was charged twice for order A-1042. Please refund the extra charge."* A chain with no gates produces this execution trace:
>
> 
>
```text
step 1  model  extract  -> {"order_id": "A-1024"}
step 2  model  reply    -> {"reply": "We are refunding 12.00 on order A-1024."}
step 3  code   refund   -> A-1024, 12.00 -> ok
```
>
> 1. Which step raises an error?
> 2. Where is the first divergence?
> 3. If you split a task into more stages, must it become less reliable?

> [!check]- Answer & Why
>
> 1. **None.** Every reply is valid JSON with the right shape, and the refund call succeeds. This is a silent failure.
> 2. **Step 1**, where two digits were swapped. Steps 2 and 3 faithfully build on the wrong value, and the harm only shows up later.
> 3. **No.** Extra unchecked stages multiply in extra chances to fail. A stage boundary also gives you a place to check a result and retry it before anything depends on it. Which effect wins is a matter of arithmetic, worked out below.

### Conceptual Why + Worked Example

#### Why put code between stages?

A model reply is only text that the model wrote. The trust boundary says to parse it, then validate it, then act on it. A chain applies that rule **at every stage boundary**, not just before the final action.

A good gate checks more than shape. For the trace above, code can ask:

- Does this order ID appear in the email?
- Does the order exist, and does it belong to the sender?
- Does it really have a duplicate charge?
- Has it already been refunded?

Each question is answered by the email or the database, so the model's confidence plays no part.

#### Why route?

A double charge and an address change need different instructions, checks, and permissions. One giant prompt would have to hold all of them at once. A router makes one small decision, then each branch carries only its own rules.

```mermaid
flowchart TD
    E["Incoming email"] --> R["Router stage: model picks a label"]
    R --> RG{"Gate: label allowed?"}
    RG -->|reject, retry left| R
    RG -->|double_charge| X["Stage 1: extract order id"]
    RG -->|other, or retries used up| H["Default branch: send to a person"]
    X --> G1{"Gate 1: order checks"}
    G1 -->|reject, retry left| X
    G1 -->|reject, retries used up| H
    G1 -->|pass| D["Stage 2: draft reply"]
    D --> G2{"Gate 2: id and amount stated?"}
    G2 -->|reject, retry left| D
    G2 -->|reject, retries used up| H
    G2 -->|pass| W["Code writes the refund once"]
    W -->|confirmed| S["Return the reply"]
    W -->|timeout, outcome unknown| H
```

Notice two things. The only write comes **after every gate**. The retry arrows go around model calls only, **never around the write**.

#### Worked example: the complete program

The script uses a fake model with scripted replies, so you can run it without any service. A real `call_model` would send the message list and schema to a provider's strict mode and return the reply text and stop reason.

**Part 1: data, shape check, and the stage runner**

```python
import json
import time

ORDERS = {
    "A-1042": {"customer": "C-7", "charges": [4500, 4500], "refunded": False},  # cents
    "A-1024": {"customer": "C-7", "charges": [1200], "refunded": False},
}

def object_schema(fields):
    # A closed object whose fields are all strings.
    return {"type": "object",
            "properties": {k: {"type": "string"} for k in fields},
            "required": fields,
            "additionalProperties": False}

def shape_error(data, fields):
    # Check again in code, even when strict mode was requested.
    if not isinstance(data, dict) or set(data) != set(fields):
        return f"expected exactly the keys {fields}"
    if not all(isinstance(data[k], str) for k in fields):
        return "every value must be a string"
    return None

def check(text, stop, gate, ticket):
    # Order matters: finished? then parse, then validate.
    if stop != "end":
        return None, f"reply did not finish normally: {stop}"
    try:
        data = json.loads(text)
    except json.JSONDecodeError as e:
        return None, f"not valid JSON: {e.msg}"
    error = gate(data, ticket)
    if error:
        return None, error
    return data, None

def run_stage(stage, system, user, schema, gate, ticket,
              call_model, trace, max_attempts=2):
    messages = [{"role": "system", "content": system},
                {"role": "user", "content": user}]
    for attempt in range(1, max_attempts + 1):       # the attempt cap
        start = time.perf_counter()
        text, stop = call_model(stage, messages, schema)
        ms = round((time.perf_counter() - start) * 1000)  # time taken
        data, error = check(text, stop, gate, ticket)
        trace.append({"stage": stage, "attempt": attempt,
                      "reply": text, "error": error, "ms": ms})
        if error is None:
            return data
        # Change the request, so the retry is not blind.
        messages.append({"role": "assistant", "content": text})
        messages.append({"role": "user", "content": "Rejected: " + error})
    return None                                      # caller must handle this
```

**Part 2: the gates and the double-charge chain**

```python
def escalate(ticket, reason):
    return {"status": "escalated", "reason": reason}

def duplicate_charge(order):
    for amount in order["charges"]:
        if order["charges"].count(amount) > 1:
            return amount
    return None

def gate_extract(data, ticket):
    error = shape_error(data, ["order_id"])
    if error:
        return error
    oid = data["order_id"]
    if oid not in ticket["email"]:                   # catches swapped digits
        return f"order_id {oid!r} does not appear in the email"
    order = ORDERS.get(oid)
    if order is None or order["customer"] != ticket["sender"]:  # existence, ownership
        return f"no order {oid!r} for this customer"
    if duplicate_charge(order) is None:              # business rule
        return f"order {oid} has no duplicate charge"
    if order["refunded"]:
        return f"order {oid} was already refunded"
    return None

def gate_reply(data, ticket):
    error = shape_error(data, ["reply"])
    if error:
        return error
    if ticket["order_id"] not in data["reply"]:
        return "reply must name the order id"
    if ticket["amount_text"] not in data["reply"]:
        return f"reply must state the amount {ticket['amount_text']}"
    return None

def refund_api(order_id, amount):
    ORDERS[order_id]["refunded"] = True              # stands in for a payment service

EXTRACT_SYSTEM = "Return the id of the order charged twice. Copy it exactly."
REPLY_SYSTEM = "Write a short reply saying this amount on this order is being refunded."

def handle_double_charge(ticket, call_model, trace):
    found = run_stage("extract", EXTRACT_SYSTEM, ticket["email"],
                      object_schema(["order_id"]), gate_extract,
                      ticket, call_model, trace)
    if found is None:
        return escalate(ticket, "no valid order id")

    order_id = found["order_id"]
    amount = duplicate_charge(ORDERS[order_id])      # money comes from the database
    facts = dict(ticket)
    facts["order_id"] = order_id
    facts["amount_text"] = f"{amount / 100:.2f}"

    user = json.dumps({"order_id": order_id, "amount": facts["amount_text"]})
    draft = run_stage("reply", REPLY_SYSTEM, user, object_schema(["reply"]),
                      gate_reply, facts, call_model, trace)
    if draft is None:
        return escalate(ticket, "no acceptable reply")

    try:
        refund_api(order_id, amount)                 # one write, after all gates
    except TimeoutError:
        # The refund may have happened. Do not send it again blindly.
        return escalate(ticket, "refund outcome unknown")
    return {"status": "refunded", "reply": draft["reply"]}
```

**Part 3: the router, the fake model, and a run**

```python
ROUTE_NAMES = ["double_charge", "other"]             # the closed set
ROUTER_SYSTEM = ("Pick one route. double_charge: the sender paid twice for one order. "
                 "other: anything else, or you are unsure.")

def gate_route(data, ticket):
    error = shape_error(data, ["reason", "route"])
    if error:
        return error
    if data["route"] not in ROUTE_NAMES:
        return f"route must be one of {ROUTE_NAMES}"
    return None

def handle_default(ticket, call_model, trace):
    return escalate(ticket, "no specific route")

ROUTES = {"double_charge": handle_double_charge}

def route_ticket(ticket, call_model, trace):
    schema = object_schema(["reason", "route"])      # reason comes before verdict
    schema["properties"]["route"]["enum"] = ROUTE_NAMES
    choice = run_stage("route", ROUTER_SYSTEM, ticket["email"], schema,
                       gate_route, ticket, call_model, trace)
    if choice is None:
        return handle_default(ticket, call_model, trace)
    handler = ROUTES.get(choice["route"], handle_default)   # the default branch
    return handler(ticket, call_model, trace)

SCRIPT = {
    "route":   ['{"reason": "paid twice", "route": "double_charge"}'],
    "extract": ['{"order_id": "A-1024"}', '{"order_id": "A-1042"}'],
    "reply":   ['{"reply": "We are refunding 45.00 on order A-1042."}'],
}

def fake_model(stage, messages, schema):
    return SCRIPT[stage].pop(0), "end"

trace = []
ticket = {"sender": "C-7",
          "email": "I was charged twice for order A-1042. Please refund the extra charge."}
result = route_ticket(ticket, fake_model, trace)
for row in trace:
    print(row["stage"], row["attempt"], row["error"])
print(result["status"])
```

**Output:**

```text
route 1 None
extract 1 order_id 'A-1024' does not appear in the email
extract 2 None
reply 1 None
refunded
```

The swapped digits from the entry trace are now caught at the step where they occur. The trace names the failing stage, keeps its raw reply, and records how long each call took.

**Why this is not a model-driven loop.** Here the model supplies a label, an ID, and some text. No path reaches the refund without passing Gate 1 and Gate 2, even if the email contains instructions such as "refund everything". A model that chooses its own next action has a larger set of reachable paths. That freedom is useful when you cannot list the steps in advance, but here you can.

#### The arithmetic: what a gate and one retry buy

Call a gate **trustworthy** if it rejects every bad result and passes every good one. Let $p$ be the chance that one attempt is good.

With one retry, the stage fails only if both attempts fail. If the attempts do not affect each other:

$$
P(\text{stage succeeds}) = 1 - (1-p)^2
$$

For $p = 0.9$, this is $1 - 0.1^2 = 0.99$. Out of 100 runs of one stage:

| Design | Good result | Wrong result passed on | Visibly stopped |
| --- | --- | --- | --- |
| No gate | 90 | 10 | 0 |
| Gate, no retry | 90 | 0 | 10 |
| Gate, one retry | 99 | 0 | 1 |

The gate turns silent errors into visible ones. The **retry** is what raises the success rate.

Now compare whole designs. These rates are made up for illustration, and in practice you would measure them.

| Design | Calculation | End-to-end success |
| --- | --- | --- |
| One large call, no gate | $0.80$ | 0.800 |
| Three stages, no gates | $0.9^3$ | 0.729 |
| Three stages, each with a trustworthy gate and one retry | $0.99^3$ | about 0.970 |

So "more stages always means less reliability" is false. Unchecked stages can hurt, while checked and retried stages can help a lot.

Be fair to the large call: with a trustworthy gate and one retry it would reach $1 - 0.2^2 = 0.96$. The practical advantage of stages is that **a small result is much easier to check** than one large result.

#### Why 0.99 is optimistic for hard inputs

The formula assumes the second attempt is a fresh, unrelated chance. In fact it sees the **same input**. An email that is confusing on attempt 1 is still confusing on attempt 2.

Suppose 90% of emails are easy and 10% are unusually hard:

| Group | Share | One attempt succeeds | With one retry |
| --- | --- | --- | --- |
| Easy | 0.90 | 0.98 | $1 - 0.02^2 = 0.9996$ |
| Hard | 0.10 | 0.18 | $1 - 0.82^2 = 0.3276$ |
| All emails | 1.00 | $0.882 + 0.018 = 0.90$ | $0.89964 + 0.03276 \approx 0.932$ |

The average single attempt is still 0.90, but the real success with a retry is about **93%, not 99%**. Failures are nearly seven times as common as predicted, and they cluster in the hard group.

The three-stage figure is optimistic too. It comes to about 0.90 if the same emails are hard at every stage, or about 0.81 if each stage has its own hard cases. Both are well below 0.97. When the same emails are hard everywhere, a hard email gets through all three stages only about $0.3276^3 \approx 3.5\%$ of the time.

The model used here even treats attempts on one email as unrelated once you know its group. Feeding back the error may raise the second-attempt rate, or the model may repeat its mistake. Measure the rate on retries, especially for hard inputs.

### Faded Example

Add an **address change** branch. The chain is: extract, gate, write. Fill in the six blanks. The new rules are that the order must belong to the sender and must not have shipped.

```python
ORDERS["A-2001"] = {"customer": "C-9", "shipped": False, "address": "12 Rizal Ave"}

def address_api(order_id, new_address):
    ORDERS[order_id]["address"] = new_address

ADDRESS_SYSTEM = "Return the order id and the new address, both copied exactly."

def gate_address(data, ticket):
    error = shape_error(data, ["order_id", "new_address"])
    if error:
        return error
    oid = data["order_id"]
    # BLANK 1: reject an order id that is not in the email
    # BLANK 2: reject a missing order, someone else's order, or a shipped order
    # BLANK 3: reject an address that was not copied from the email
    return None

def handle_change_address(ticket, call_model, trace):
    found = run_stage("address", ADDRESS_SYSTEM, ticket["email"],
                      object_schema(["order_id", "new_address"]),
                      gate_address, ticket, call_model, trace)
    # BLANK 4: handle a stage that produced nothing acceptable
    # BLANK 5: perform the write and handle a lost reply
    return {"status": "address_changed"}

# BLANK 6: let the router reach this branch
```

> [!check]- Answer & Why
>
> 
>
```python
    # BLANK 1
    if oid not in ticket["email"]:
        return f"order_id {oid!r} does not appear in the email"
    # BLANK 2
    order = ORDERS.get(oid)
    if order is None or order["customer"] != ticket["sender"]:
        return f"no order {oid!r} for this customer"
    if order["shipped"]:
        return "order has already shipped"
    # BLANK 3
    address = data["new_address"]
    if not address.strip() or address not in ticket["email"]:
        return "new_address must be copied exactly from the email"
```
>
> 
>
```python
    # BLANK 4
    if found is None:
        return escalate(ticket, "address change not verified")
    # BLANK 5
    try:
        address_api(found["order_id"], found["new_address"])
    except TimeoutError:
        return escalate(ticket, "address update outcome unknown")
```
>
> 
>
```python
# BLANK 6 (after the function is defined)
ROUTE_NAMES.append("change_address")
ROUTES["change_address"] = handle_change_address
ROUTER_SYSTEM += " change_address: the sender wants an order sent elsewhere."
```
>
> **Why:**
>
> - Ownership is checked against the sender recorded by your system, not against a name the model read in the email.
> - The empty-text check matters because Python treats `""` as being inside every string.
> - The write sits outside `run_stage`, so a rejected model reply can never repeat it.
> - A router label needs all three changes: allowed, described, and connected to a handler. An allowed label with no handler silently lands in the default branch.

### Boundary Conditions & Failure Modes

| Situation | What breaks | What to do |
| --- | --- | --- |
| Gate checks shape only | Well-formed wrong values pass | Add database and business-rule checks |
| Email mentions two orders, both double-charged | The model may pick the wrong one and pass Gate 1 | Escalate when more than one ID qualifies |
| Gate is too strict (customer types `a1042`) | Reasonable requests get rejected | Normalize the text in code, or accept the escalation |
| The model cannot fix the rejection (already refunded) | The retry is wasted | Escalate immediately for such errors |
| Router confidently picks the wrong allowed label | The default branch never runs | Keep branch gates, and test the router on labeled examples |
| A write sits inside a retried stage | Duplicate side effects | Keep writes outside the retry, after the gates |
| Steps cannot be listed in advance | No fixed chain covers the task | Consider a model-driven loop, with limits |

**Partial gates.** Real gates rarely catch everything. Suppose $p = 0.9$, the gate catches only half of bad results, there is one retry, and attempts do not affect each other. Good results are $0.9 + 0.1 \times 0.5 \times 0.9 = 0.945$. Wrong results passed on are $0.0525$, and visible stops are $0.0025$. You do not get 0.99, and about 5 runs in 100 are still silently wrong.

**Repeated rejection.** A hard input often looks like this in the trace:

```text
extract  attempt 1  {"order_id": "A-1024"}  rejected: not in email
extract  attempt 2  {"order_id": "A-1024"}  rejected: not in email
```

The attempt cap ends this and escalates. Without the cap, the program could repeat it indefinitely.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Part A: Build it  
> A library receives messages from known members. Loan renewals should be automated, and everything else goes to a person.
>
> - `LOANS["B-17"] = {"member": "M-3", "renewals": 0, "reserved": False}`
> - A renewal is allowed only if the loan exists, belongs to the sender, has fewer than 2 renewals, and is not reserved.
> - `renew_api(book_id)` renews the loan, returns the new due date as text, and may raise `TimeoutError`.
> - A model stage must then write a reply stating the book ID and new due date.
>
> Without looking back, write the router, the gates, and the renewal branch. Decide what happens if the reply stage fails.

> [!check]- Answer & Why  
> This reuses `object_schema`, `shape_error`, `run_stage`, `escalate`, and `route_ticket`.
>
> 
>
```python
def gate_book(data, ticket):
    error = shape_error(data, ["book_id"])
    if error:
        return error
    book = data["book_id"]
    if book not in ticket["email"]:
        return "book_id does not appear in the message"
    loan = LOANS.get(book)
    if loan is None or loan["member"] != ticket["sender"]:
        return "no such loan for this member"
    if loan["renewals"] >= 2:
        return "renewal limit reached"
    if loan["reserved"]:
        return "book is reserved"
    return None

def gate_due_reply(data, ticket):
    error = shape_error(data, ["reply"])
    if error:
        return error
    if ticket["book_id"] not in data["reply"] or ticket["due"] not in data["reply"]:
        return "reply must state the book id and due date"
    return None

def handle_renew(ticket, call_model, trace):
    found = run_stage("book", "Copy the id of the book to renew.", ticket["email"],
                      object_schema(["book_id"]), gate_book,
                      ticket, call_model, trace)
    if found is None:
        return escalate(ticket, "renewal not verified")
    book = found["book_id"]
    try:
        due = renew_api(book)
    except TimeoutError:
        return escalate(ticket, "renewal outcome unknown")

    facts = dict(ticket)
    facts["book_id"] = book
    facts["due"] = due
    draft = run_stage("due_reply", "Confirm the renewal and due date.",
                      json.dumps({"book_id": book, "due": due}),
                      object_schema(["reply"]), gate_due_reply,
                      facts, call_model, trace)
    if draft is None:
        text = f"{book} is renewed. New due date: {due}."
    else:
        text = draft["reply"]
    return {"status": "renewed", "reply": text}

ROUTE_NAMES = ["renew", "other"]
ROUTES = {"renew": handle_renew}
ROUTER_SYSTEM = ("Pick one route. renew: the member wants to extend a loan. "
                 "other: anything else, or you are unsure.")
```
>
> **Why:** the reply needs the due date, so it must come after the write. If it fails, the renewal **has already happened**. Reporting a failed renewal would be false, and calling `renew_api` again could use up a second renewal. A fixed sentence written by code is a safe fallback.

> [!question] Part B: Calculate  
> A chain has four stages, and each attempt succeeds with $p = 0.8$.
>
> 1. What is end-to-end success with no gates?
> 2. What is it with a trustworthy gate and one retry at every stage, assuming nothing affects anything else?
> 3. In fact, 80% of inputs are easy ($p = 0.95$) and 20% are hard ($p = 0.2$). What is one stage's success with a retry?

> [!check]- Answer & Why
>
> 1. $0.8^4 = 0.4096$, about 41%.
> 2. Each stage reaches $1 - 0.2^2 = 0.96$, so the chain reaches $0.96^4 \approx 0.849$.
> 3. Easy: $1 - 0.05^2 = 0.9975$. Hard: $1 - 0.8^2 = 0.36$. Overall: $0.8 \times 0.9975 + 0.2 \times 0.36 = 0.87$.
>
> The average single attempt is still $0.76 + 0.04 = 0.80$. The retry gives 0.87 instead of 0.96 because a hard input stays hard on the second try. Stage failures are 13%, not 4%.

> [!question] Part C: Transfer to a new case  
> A teammate builds invoice intake. A router chooses `"invoice"` or `"receipt"`, then runs `ROUTES[choice["route"]]`. The invoice stage asks a model for the fields **and inserts a database row**. A gate then checks the amount, and a failed gate reruns the whole stage. Name the faults and repair the design.

> [!check]- Answer & Why
>
> - **The write happens before the check.** A rejected amount is already stored.
> - **The write is inside the retry.** One invoice can produce two rows.
> - **There is no default branch.** The list needs an `"other"` choice, or a memo gets forced into invoice or receipt. The code also needs `ROUTES.get(..., handle_default)`, and it must handle a router stage that returns nothing.
>
> **Repair:** route, then extract fields with no side effects, then gate, then insert once from code. If the insert times out, check the outcome before any second attempt, or hand it to a person.

### Retention Anchors

**Decision triggers**

| When you notice... | Reach for... |
| --- | --- |
| Steps are known before the input arrives | A chain |
| Kinds of input need different steps | A router with a default branch |
| A later step depends on a model's value | A gate right there |
| A result can be checked and safely regenerated | One retry with the error fed back |

**Invariants**

- Parse, then validate, then act, at every stage boundary.
- Every writing path passes its gates first.
- Retries surround model calls, not writes.
- Every retry has a cap, and every failed stage has somewhere to go.

**Arithmetic**

- Trustworthy gate with one retry and unrelated attempts: $1 - (1-p)^2$.
- A gate without a retry exposes failures but does not raise success.
- Hard inputs fail repeatedly, so the formula is optimistic.

**Error traps**

- "It is valid JSON, so it is right."
- "The router has a default, so it cannot misroute."
- "Each stage has a retry, so it reaches 99%."
- "More stages always means less reliability."
