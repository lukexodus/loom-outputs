## Valid but Wrong: Semantic Checks Against Ground Truth

### Advance Organizer

**Where you are.** You can turn model text into a parsed object, check it against a schema, and force its shape with constrained decoding. This unit adds the check that comes after all of those and before anything changes in the outside world.

**Two refreshers.**

- A database keeps **rows**, and a request that writes one causes a **side effect**, a change that persists after your program stops.
- Constrained output can still be cut off, refused, or be a forced guess, because a required field must be filled even when the model does not know the value.

**The problem.** In the first failure trace you saw tool JSON that was well formed but misleading. A refund request can have every field present, every type correct, and no extra keys, yet name the wrong order. Nothing raises an error, and the money moves.

Three terms used below:

- **Ground truth:** the records your system treats as authoritative, here the order table.
- **Semantic check:** a check on what the values *mean*, not on how they are written.
- **Session:** your application's own record of who is logged in.

> [!question] Entry Prediction  
> Customer `C-7` is logged in and types: "Please refund order A-1042, it arrived broken." Constrained decoding is on, and the schema is closed with all three fields required. The model writes:
>
> 
>
```json
{"order_id": "A-1043", "amount_cents": 4000, "reason": "damaged"}
```
>
> `A-1043` is a real, paid, 4000-cent order belonging to customer `C-9`. (Money is stored as whole cents, so 4000 means $40.00.)
>
> Predict what happens at (1) parsing, (2) the schema check, and (3) the refund write. Could a stricter `type` or `required` rule have stopped it?

> [!check]- Answer & Why
>
> 1. **Parsing succeeds.** The text is legal JSON.
> 2. **The schema check succeeds.** `order_id` is a string, `amount_cents` is an integer, nothing is missing or extra.
> 3. **The write succeeds**, unless something else checks it. The order exists and the payment system can refund it.
>
> No `type` or `required` rule helps. `"A-1042"` and `"A-1043"` are both perfectly good strings. What separates them is a row in a table and the identity of the logged-in customer, and the schema consults neither.

---

### Concrete-to-Abstract Model

#### The failing trace

Here is that run as an execution trace from a harness that stops at the schema check.

```text
step 1  user    "Please refund order A-1042, it arrived broken."
step 1  model   refund_order {"order_id":"A-1043","amount_cents":4000,"reason":"damaged"}
step 1  parse   ok
step 1  shape   ok
step 1  tool    refund written for A-1043   status=200
step 2  model   "Your refund for order A-1042 is on its way."
```

This is a **silent failure**. Every status says success, and the final message even names the correct order. The first divergence is the model's arguments at step 1. The symptom may appear days later, when `C-7` reports that no money arrived.

#### Two forms, one ledger

Set the two possible requests side by side. **Form 1** names `A-1042` and **Form 2** names `A-1043`. As forms, they are equally good. Only the **order ledger** (the order table) shows that one order belongs to customer `C-7` and the other to `C-9`.

<!-- tapestry-visual:start id=ch02.it07.v1 -->
![Two identical stamped refund forms next to an order ledger. The form for order A-1042 links to a row owned by customer C-7 and is marked correct. The form for order A-1043 links to a row owned by customer C-9 and is marked wrong.](Attachments/ch02_it07_v1.png)
*Both forms pass the format check. Only the ledger shows that the second points at another customer's order.*
<!-- tapestry-visual:end id=ch02.it07.v1 -->

#### Two different questions

|  | **Shape validity** | **Factual validity** |
| --- | --- | --- |
| Question | Is it written in the right form? | Is it true and allowed right now? |
| Compares the output with | The schema | Database rows, the session, your rules |
| Catches | Missing field, wrong type, extra key | Invented order, someone else's order, too much money |
| Can the answer change while the text stays the same? | No, for a fixed schema | Yes, whenever the records change |

The last row is the key. The same JSON can be a fine refund on Monday and an overpayment on Tuesday, after another refund has been recorded.

#### The three semantic checks

1. **Existence:** does the thing named actually have a row?
2. **Ownership:** is the logged-in user entitled to act on that row?
3. **Business-rule invariants:** will the rules that must *always* hold still hold after this action? (An **invariant** is a condition that must never become false.) Example: total refunded on an order never exceeds the amount paid.

```mermaid
flowchart TD
    T["Model text"] --> P{"Parses as JSON?"}
    P -- no --> R["Reject with structured error"]
    P -- yes --> S{"Fits the schema?"}
    S -- no --> R
    S -- yes --> E{"Order row exists?"}
    E -- no --> R
    E -- yes --> O{"Session customer owns it?"}
    O -- no --> R
    O -- yes --> B{"Rules still hold afterward?"}
    B -- no --> R
    B -- yes --> W["Write the refund"]
    D[("Order table")] -.-> E
    D -.-> O
    D -.-> B
    U[("Login session")] -.-> O
```

**The governing rule:** a write runs only when every value it depends on has been checked against a source the model did not write.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: a refund validator

The script below runs as it is. A dictionary stands in for the database table, and `ORDERS.get(...)` stands in for reading one row (it returns `None` when there is no such row). Assume the arguments have already passed the parse and shape checks.

```python
ORDERS = {
    "A-1042": {"customer_id": "C-7", "status": "paid",    "paid_cents": 4000, "refunded_cents": 0},
    "A-1043": {"customer_id": "C-9", "status": "paid",    "paid_cents": 4000, "refunded_cents": 0},
    "A-1050": {"customer_id": "C-7", "status": "paid",    "paid_cents": 2500, "refunded_cents": 1500},
    "A-1061": {"customer_id": "C-7", "status": "pending", "paid_cents": 0,    "refunded_cents": 0},
}

NOT_FOUND = "No such order on this account. Ask the customer to confirm the number."

def reject(code, path, message):
    return {"ok": False, "code": code, "path": path, "message": message}

def check_refund(args, session_customer_id, log):
    order = ORDERS.get(args["order_id"])                      # Step 1: existence
    if order is None:
        log.append("order_missing")
        return reject("order_not_found", "order_id", NOT_FOUND)

    if order["customer_id"] != session_customer_id:           # Step 2: ownership
        log.append("wrong_owner")
        return reject("order_not_found", "order_id", NOT_FOUND)

    if order["status"] != "paid":                             # Step 3: state rule
        log.append("status_" + order["status"])
        return reject("not_refundable", "order_id", "This order has no collected payment.")

    if args["amount_cents"] <= 0:                             # Step 4: sign rule
        log.append("not_positive")
        return reject("bad_amount", "amount_cents", "Amount must be above zero.")

    remaining = order["paid_cents"] - order["refunded_cents"] # Step 5: money invariant
    if args["amount_cents"] > remaining:
        log.append("over_remaining")
        return reject("exceeds_remaining", "amount_cents",
                      f"At most {remaining} cents can still be refunded.")

    return {"ok": True, "args": args}

calls = [("A-1042", 4000), ("A-1043", 4000), ("A-9999", 4000),
         ("A-1050", 2000), ("A-1061", 500)]
for order_id, amount in calls:
    log = []
    args = {"order_id": order_id, "amount_cents": amount, "reason": "damaged"}
    result = check_refund(args, "C-7", log)
    print(order_id, amount, "ACCEPT" if result["ok"] else result["code"], log)
```

Output:

```text
A-1042 4000 ACCEPT []
A-1043 4000 order_not_found ['wrong_owner']
A-9999 4000 order_not_found ['order_missing']
A-1050 2000 exceeds_remaining ['over_remaining']
A-1061 500 not_refundable ['status_pending']
```

#### Why each step is written this way

| Step | Decision | Causal reason |
| --- | --- | --- |
| 1 | Existence comes first | Later lines read fields from the row. With no row, they would crash. |
| 2 | Compare with `session_customer_id` | The identity comes from the login. A `customer_id` written by the model could be wrong or planted by injected instructions. |
| 2 | Same reply for "missing" and "not yours" | The reply enters the message list and may reach the user. It must not reveal that another customer's order exists. |
| 2 | Different `log` entries | Your trace still needs to tell the two failures apart. |
| 3–5 | Rules come after ownership | Rule messages disclose facts such as remaining money, so only the owner should get that far. |
| 5 | Subtract earlier refunds | `A-1050` was paid 2500, but only 1000 is left. Comparing with `paid_cents` alone would allow 2000. |

The function only *decides*. The harness writes the refund only when `ok` is true: **parse, then validate, then act**. With the check in place, the earlier trace becomes:

```text
step 1  model   refund_order {"order_id":"A-1043","amount_cents":4000,"reason":"damaged"}
step 1  parse   ok
step 1  shape   ok
step 1  facts   REJECT order_not_found   (log: wrong_owner)
step 1  observe structured error appended to message list
step 2  model   "I can't find that order on your account. Could you confirm the number?"
```

Step 2 shows the desired behavior, which your code cannot force the model to produce. What your code does guarantee is that no refund was written.

#### Faded practice: refunding one item

Now the tool is `refund_item` with `order_id`, `item_id`, and `quantity`. A second table records what each order contains:

```python
ITEMS = {"A-1042": {"mug": {"bought": 2, "refunded": 0, "unit_cents": 1500},
                    "lid": {"bought": 1, "refunded": 0, "unit_cents": 1000}}}
```

> [!question] Faded Step  
> The order checks are done for you. Fill in the three blanks.
>
> 
>
```python
def check_item_refund(args, session_customer_id):
    order = ORDERS.get(args["order_id"])
    if order is None or order["customer_id"] != session_customer_id:
        return reject("order_not_found", "order_id", NOT_FOUND)
    if order["status"] != "paid":
        return reject("not_refundable", "order_id", "Order is not paid.")

    # {} is the fallback when the order has no item list
    item = ITEMS.get(args["order_id"], {}).get(args["item_id"])

    # BLANK 1: does this item exist on THIS order?
    # BLANK 2: is the quantity possible?
    # BLANK 3: does the money invariant still hold?
    return {"ok": True, "args": args}
```

> [!check]- Answer & Why
>
> 
>
```python
    if item is None:                                        # BLANK 1
        return reject("item_not_on_order", "item_id", "That item is not on this order.")

    left = item["bought"] - item["refunded"]                # BLANK 2
    if args["quantity"] <= 0 or args["quantity"] > left:
        return reject("bad_quantity", "quantity", f"Units left to refund: {left}.")

    cost = args["quantity"] * item["unit_cents"]            # BLANK 3
    if cost > order["paid_cents"] - order["refunded_cents"]:
        return reject("exceeds_remaining", "quantity", "Too little money left on this order.")
```
>
> - **Blank 1:** the item is looked up *inside this order*. A real item from some other order must still fail.
> - **Blank 2:** the limit is what was bought minus what was already refunded.
> - **Blank 3 is not redundant.** Suppose `refund_order` earlier returned 1500 cents as an amount only. The order's money went down, but no item count changed. Two mugs (3000 cents) pass Blank 2, while only 2500 cents remain. The order-level invariant must hold no matter which tool moved the money.
>
> The matching write must update both the item's `refunded` count and the order's `refunded_cents`.

#### Misconception repair: "Schema-valid output is correct output"

This belief is tempting because constrained decoding really does remove parse failures and many shape failures. Its guarantee is about **which text can be written**.

- The token mask is determined by the grammar state. It never reads your order table.
- A forced field gets filled. If the model has no order number, a required string invites a plausible-looking invented one. An explicit abstain option helps, but the model may not choose it.
- You can list this customer's order IDs in an `enum` built for each request. That narrows the choices and is worth considering. It does not check the amount against the chosen order's remaining money, and the list can be out of date by the time of the write.

A second tempting repair is to ask the model, "Are you sure?" It may notice that `A-1043` differs from the number the user typed. It still cannot discover who owns the order or how much was refunded unless that information is in its message list, and even then its answer is more model text. **A second opinion is not a lookup.** Code performs the lookup and enforces the result.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A teammate says: "We use the provider's strict schema mode, so the model cannot produce a bad refund. Delete `check_refund`." Explain why this is wrong, and give one output that proves it.

> [!check]- Answer & Why  
> Strict mode restricts the *form* of the text, within the keyword subset the provider supports. Whether a refund is correct depends on rows and on the session, and the mask reads neither.
>
> Counterexample for customer `C-7`: `{"order_id": "A-1050", "amount_cents": 2000, "reason": "damaged"}`. The shape is perfect, the order exists, and the customer owns it, but only 1000 cents remain. A cut-off or refused reply is a separate problem that you must also still handle.

> [!question] 2. Apply it somewhere new  
> A tool `move_credit` takes `from_card`, `to_card`, and `amount_cents`. A customer may send store credit from their own card to **anyone's** card. Each card row has `owner`, `active`, and `balance_cents`.
>
> (a) List the semantic checks in order. (b) How does ownership differ from the refund case? (c) Describe an output that passes every check and is still wrong.

> [!check]- Answer & Why  
> **(a)**
>
> 1. `from_card` exists.
> 2. `from_card` belongs to the session customer. Use the same reply for this and check 1.
> 3. `to_card` exists.
> 4. Both cards are active.
> 5. `from_card` and `to_card` differ.
> 6. `amount_cents` is above zero. A negative amount could pull credit *out of* the other card.
> 7. `amount_cents` is at most the source balance.
>
> After the write, the two balances must add up to what they did before, and neither may be negative. So the subtraction and the addition must succeed or fail together.
>
> **(b)** Only the source needs an ownership check. Requiring ownership of `to_card` would block a legitimate use. Check ownership where the action needs *authority*, not on every ID by habit.
>
> **(c)** The model sends the right amount to a real, active card belonging to the wrong friend. The records permit it, but it is not what the user asked for. For actions that are costly to undo, show the recipient and amount and have the user confirm them.

---

### Retention Anchors

**Core primitives**

- **Shape validity:** the output fits the schema.
- **Factual validity:** its values agree with the records and are allowed now.
- **Existence check:** the named row is there.
- **Ownership check:** the session user has authority over it.
- **Business-rule invariant:** what must remain true after the action.

**Causal edges**

- Schema and mask never read rows → a perfectly shaped call can name a wrong or imaginary thing.
- Unchecked write → side effect with no error → the symptom appears far from the first divergence.
- Identity taken from the session → model text cannot grant itself authority.
- Structured rejection plus a logged reason → the model can respond, and you can attribute the failure.

**Boundary conditions**

- **Passing means allowed, not intended.** The customer's *other* real order can pass every check. After a rejection, tell the model to ask the user, not to guess more IDs, and keep your attempt cap.
- **A failed lookup is not a pass.** If the database read times out, reject with "cannot verify". Do not write, and do not report "not found".
- **Records can change between check and write.** Two requests can both see 1000 cents remaining. The write itself must enforce the limit at the moment it happens.
- **These checks do not stop duplicates.** A retried 1000-cent refund on a 4000-cent order still passes the money rule. Preventing repeated writes needs its own mechanism.
