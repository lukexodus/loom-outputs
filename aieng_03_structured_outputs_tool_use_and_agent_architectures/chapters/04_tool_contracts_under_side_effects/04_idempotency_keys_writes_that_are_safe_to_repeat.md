## Idempotency Keys: Writes That Are Safe to Repeat

### Advance Organizer

**Goal.** After this unit you can predict what a database holds after a write is sent any number of times. You can also build a tool that performs the write once and hands every repeat the original result.

**What you already have:**

- **The silent duplicate write:** a write succeeds, its reply is lost, the retry writes again, and no error appears.
- **Detecting no progress:** an action fingerprint (a hash of the tool name and consistently ordered arguments) lets a loop notice that it is repeating itself.
- **Timeouts, backoff, and retry budgets:** these limit how long you wait and how often you retry, but they do not make a retried write safe.

**When this procedure applies.** Use it whenever a tool changes something that persists (adds a row, moves money, sends a message) and the same call could arrive twice. A call can arrive twice because the harness retries after a timeout, or because the model asks for the same action again later in its loop.

> [!question] Entry Prediction  
> A tool server ignores any request whose **key** (a label sent with the request) it has seen before. The harness makes a new random key for every attempt.
>
> 
>
```text
model   : issue_refund(order_id=47, amount_cents=1250)
harness : attempt 1, key "a91f"   server: new key, writes refund
harness : timeout (reply lost)
harness : attempt 2, key "07c2"   server: ?
harness : timeout (reply lost)
harness : attempt 3, key "d3e8"   server: ?
harness : reply received: ok
```
>
> How many refund rows exist? How much money moved? What does the model see?

> [!check]- Answer & Why  
> There are **three rows**, and $3 \times 1250 = 3750$ cents ($37.50) moved. The model sees one ordinary success.
>
> The server compares keys, and each key was new. It had no way to know that the three requests meant the same refund. Having a key is not enough. **The key must be the same on every attempt at the same action.**

### Conceptual Why + Worked Example

#### Some writes repeat safely, some do not

An operation is **idempotent** if doing it many times leaves the same stored state as doing it once (assuming nothing else changes that state in between).

| Operation | Run once | Run three times | Idempotent? |
| --- | --- | --- | --- |
| Set ticket 881 status to "closed" | closed | closed | Yes |
| Add 500 cents to a balance of 0 | 500 | 1500 | No |
| Insert a refund row | 1 row | 3 rows | No |

"Insert a refund" is not idempotent by nature. We make it behave that way by teaching the server to recognize a repeat.

#### The deli slip

You hand a deli counter order slip number 47, and the sandwich is made. If you hand over slip 47 again, the clerk points at the sandwich already waiting. If you scribble a new slip, number 48, for the same order, the clerk makes a second sandwich.

<!-- tapestry-visual:start id=ch04.it04.v1 -->
![Two deli counter scenes. In the first, a customer presents slip 47 again and the clerk points to the one sandwich already made. In the second, the customer presents a new slip 48 for the same order and a second sandwich is being made.](Attachments/ch04_it04_v1.png)
*Reuse the slip and you get the sandwich already made; write a new slip and you get another one.*
<!-- tapestry-visual:end id=ch04.it04.v1 -->

The mapping is: **slip number** = key, **order written on the slip** = arguments, **sandwich** = the write and its result, **clerk's memory of slips** = the server's stored record.

The analogy breaks in two places. A clerk may recognize your face, but a server has only what the request carries. A deli usually hands *you* the number, but here *your code* must choose it, and must choose the same one every time.

#### The three rules

1. **Derive the key from the intent.** The **intent** is the one real-world action you mean to happen, such as "the refund for ticket T-881". Build the key from something that exists before the first attempt and stays fixed, for example `"refund:T-881"`. Leave out the attempt number, the clock time, and anything the model rewords. Code attaches the key; the model does not invent it.
2. **Store a key-to-result record** where the write is performed. The caller lost the reply, so it cannot tell what happened. The server can, if it wrote down what it did.
3. **Reject a reused key with different arguments.** Returning the old result would claim that the new request was done, when it was not. Writing again would break the promise of the key.

```mermaid
flowchart TD
    A["Call arrives with a key and arguments"] --> B{"Key already in records?"}
    B -- "No" --> C["Perform the write"]
    C --> D["Save key, arguments, and result"]
    D --> E["Return the new result"]
    B -- "Yes" --> F{"Arguments match the saved ones?"}
    F -- "Yes" --> G["Return the saved result and write nothing"]
    F -- "No" --> H["Return an error and write nothing"]
```

#### Worked example: a refund tool

The list and dictionary below stand in for two database tables. This example handles one call at a time.

```python
import json

refunds = []   # stands in for the refunds table
records = {}   # stands in for the key-to-result table

def canonical(args):
    # Same arguments give the same text, whatever order they were written in
    return json.dumps(args, sort_keys=True)

def issue_refund(key, args):
    wanted = canonical(args)

    # Step A: has this intent been handled already?
    if key in records:
        saved = records[key]
        # Step B: same label, but is it the same request?
        if saved["args"] != wanted:
            return {"ok": False, "error_class": "caller_fixable",
                    "message": "Key " + key + " was already used with "
                               "different arguments. Nothing was written."}
        return saved["result"]          # the original answer, no new write

    # Step C: first time, so perform the write
    refund_id = len(refunds) + 1
    refunds.append({"id": refund_id,
                    "order_id": args["order_id"],
                    "amount_cents": args["amount_cents"]})

    # Step D: remember what was done and what was answered
    result = {"ok": True, "refund_id": refund_id}
    records[key] = {"args": wanted, "result": result}
    return result
```

**Why each step is there:**

- **A** comes before the write, because a check made afterwards cannot undo a second row.
- **B** catches a mistake in the caller, and the structured error makes it visible.
- **C** runs only for a key with no record.
- **D** saves the *result* as well as the key. A retry needs the refund ID that it never received, not just "already done".

Now the harness side. It builds the key **once**, outside the retry loop. The backoff wait is left out to keep the example short.

```python
def make_key(ticket_id):
    return "refund:" + ticket_id

def call_with_lost_replies(key, args, lost, max_attempts=3):
    for attempt in range(1, max_attempts + 1):
        result = issue_refund(key, args)     # the server does its work
        if attempt <= lost:                  # pretend the reply never arrives
            print("attempt", attempt, "timed out")
            continue
        return result
    return {"ok": False, "error_class": "transient",
            "message": "No reply. The refund may already exist."}

key = make_key("T-881")
args = {"order_id": 47, "amount_cents": 1250}
print(call_with_lost_replies(key, args, lost=2))
print("rows:", len(refunds))
```

Output:

```text
attempt 1 timed out
attempt 2 timed out
{'ok': True, 'refund_id': 1}
rows: 1
```

If all three replies were lost (`lost=3`), the harness would report an error, yet there would still be exactly one row. Using up the retry budget does not show that nothing happened.

#### Predicting the database state

For a tool built this way, while its records are kept:

$$
\text{rows added} = \text{number of different keys that completed a write}
$$

The number of attempts does not appear in this count.

#### Why a fresh random key fails

```python
import uuid   # uuid4() makes a new random ID each time it is called

# WRONG: every attempt looks like a new intent
for attempt in range(3):
    issue_refund(str(uuid.uuid4()), args)    # adds 3 rows

# RIGHT: one intent, one key
key = make_key("T-881")
for attempt in range(3):
    issue_refund(key, args)                  # adds at most 1 row
```

Randomness itself is not the fault; **making a new value per attempt** is. A random ID created once, saved with the intent, and reread on every retry also works. A key derived from the ticket is harder to get wrong, because any part of the program can rebuild it.

#### Key versus action fingerprint

|  | Action fingerprint | Idempotency key (the key in this unit) |
| --- | --- | --- |
| Built from | Tool name and arguments | The intent |
| Checked by | The loop in the harness | The code that performs the write |
| On a repeat | Signals no progress | Returns the original result |

Use both. The fingerprint stops a loop from wasting steps, and the key stops a repeat from changing data.

### Faded Example

> [!question] Fill the four blanks, then predict  
> This tool adds store credit. The intent is identified by a credit request ID. It reuses `canonical` from above.
>
> 
>
```python
balances = {"C-9": 0}
records = {}

def make_key(request_id):
    return ______                      # blank 1

def add_credit(key, args):
    wanted = canonical(args)
    if key in records:
        if ______:                     # blank 2
            return {"ok": False, "error_class": "caller_fixable",
                    "message": "Key reused with different arguments."}
        return ______                  # blank 3
    balances[args["customer_id"]] += args["amount_cents"]
    result = {"ok": True, "balance_cents": balances[args["customer_id"]]}
    ______                             # blank 4
    return result
```
>
> All calls are for customer C-9, in this order:
>
> 1. Request R-5, 500 cents, sent three times.
> 2. Request R-6, 500 cents, sent once.
> 3. Request R-5 again, now with 700 cents.
> 4. Request R-5 again, with 500 cents.
>
> What is the final balance, and what does call 4 return?

> [!check]- Answer & Why
>
> 1. `"credit:" + request_id`. It is fixed for one intent and differs between intents.
> 2. `records[key]["args"] != wanted`. This detects a reused key with a changed request.
> 3. `records[key]["result"]`. This replays the original answer.
> 4. `records[key] = {"args": wanted, "result": result}`. Without this line, every repeat writes again.
>
> The **final balance is 1000**. R-5 and R-6 are two intents with equal amounts, so both count. Call 3 is rejected.
>
> Call 4 returns `{"ok": True, "balance_cents": 500}`, although the balance is now 1000. The saved result describes **what happened at the original write**, not the present state. If the agent needs the current balance, it must call a read tool; treating the replayed value as current is a stale observation.

### Boundary Conditions & Failure Modes

| What goes wrong | Effect | Repair |
| --- | --- | --- |
| Key changes per attempt (random ID, timestamp) | Every retry writes again | Fix the key before the first attempt |
| Key too broad, such as `"refund:order-47"` when an order can have several refunds | A real second refund is blocked: same arguments replay the old result, different arguments are rejected | Identify the individual refund request |
| Key built only from the arguments | Two real actions with equal arguments collapse into one; a changed argument makes a new key and a second write | Build the key from the intent and compare arguments separately |
| Model rewrites a free-text argument on retry | The repeat is rejected as a mismatch | Save the validated arguments and resend them unchanged |
| Records are deleted, expire, or live only in memory | A late repeat writes again | Keep records for as long as a repeat can arrive |
| The write happens in an outside service | Your record guards only your own tool | Send the same key to that service if it supports one, and check its documented rules |

**Order of checks matters.** Check the shape of the arguments first. Then look up the key **before** any rule that the write itself changes. For example, a rule such as "no second refund on a fully refunded order" would otherwise reject the retry because of the refund that the first attempt made.

**Failed calls.** In this design, a call that is refused before writing saves no record, so a corrected call may use the same key. Outside services differ on whether they save failures.

**Naturally idempotent writes.** "Set address to A" is safe to repeat immediately. A *late* repeat, arriving after someone set the address to B, would put A back. A key prevents that. Also check for hidden extras: "set status to closed" is not idempotent if each call sends another email.

**A gap that remains.** Our code checks, writes, and then saves the record as separate steps. It is reliable only if calls run one at a time and nothing stops the program between the write and the save. The next unit closes this gap.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: build and predict  
> Write `book_room(key, args)` from a blank file. `args` holds `room` and `hour`. Bookings go in a list and records in a dictionary. Requirements:
>
> - A repeat returns the original result.
> - A reused key with different arguments is rejected.
> - A room cannot be booked twice for the same hour.
>
> Then predict each return value and the final number of bookings:
>
| Call | Key | Room | Hour | Note |
| --- | --- | --- | --- | --- |
| 1 | book:MR-12 | A | 14 | reply lost |
| 2 | book:MR-12 | A | 14 | arguments written in the other order |
| 3 | book:MR-12 | A | 15 |  |
| 4 | book:MR-13 | A | 14 |  |
| 5 | book:MR-13 | B | 14 |  |

> [!check]- Answer & Why
>
> 
>
```python
import json

bookings = []
records = {}

def book_room(key, args):
    wanted = json.dumps(args, sort_keys=True)

    if key in records:                      # key lookup comes first
        if records[key]["args"] != wanted:
            return {"ok": False, "error_class": "caller_fixable",
                    "message": "Key used with different arguments."}
        return records[key]["result"]

    for row in bookings:                    # then the business rule
        if row["room"] == args["room"] and row["hour"] == args["hour"]:
            return {"ok": False, "error_class": "caller_fixable",
                    "message": "Room taken. Pick another room or hour."}

    booking_id = len(bookings) + 1
    bookings.append({"id": booking_id, "room": args["room"],
                     "hour": args["hour"]})
    result = {"ok": True, "booking_id": booking_id}
    records[key] = {"args": wanted, "result": result}
    return result
```
>
| Call | Returns | Why |
| --- | --- | --- |
| 1 | booking 1 (never received) | First use of the key, so it writes |
| 2 | booking 1 | Sorted arguments match |
| 3 | mismatch error | Same key, different hour, even though 15 is free |
| 4 | room taken error | New intent, but the business rule blocks it |
| 5 | booking 2 | Call 4 saved no record, so this key is still unused |
>
> The final count is **2 bookings**. If the room rule came before the key lookup, call 2 would be told the room is taken by its own booking. Deduplication (recognizing a repeat) and business rules answer different questions, so you need both.

> [!question] Transfer: the weekly report  
> A workflow emails team A a summary every Monday. The model writes the email body. The recipient and subject are the same every week. Today's run is for the week starting 21 December 2026 (week 52).
>
> Which key is right, and what else must the harness do?
>
> - (a) `"report:team-A"`
> - (b) a hash of the recipient, subject, and body
> - (c) `"report:team-A:"` plus the current time
> - (d) `"report:team-A:2026-W52"`

> [!check]- Answer & Why  
> **(d)** is right. The intent is "team A's report for week 52", which stays fixed across retries and changes next week.
>
> - (a) is too broad. Next week's report would be replayed or rejected, so it would never be sent.
> - (b) follows the wording. A regenerated body produces a new key and a second email.
> - (c) is too narrow. Each attempt gets a new time and therefore sends again.
>
> The harness must also **generate the body once, save it, and resend exactly those arguments**. Otherwise a reworded retry is rejected as a mismatch. If an outside email service does the sending, send it the same key if it supports one. If it does not, your own record still has the gap described above.

### Retention Anchors

**Decision triggers**

- A tool changes stored state: ask, "What happens if this exact call arrives twice?"
- You are about to add a retry to a write: name the key first.
- Choosing a key: ask, "Which one real-world action is this?"

**Invariants**

- Same intent, same key, on every attempt.
- A repeat writes nothing and returns the original result.
- Same key with different arguments is an error.
- Attempts can grow without adding rows.

**Error traps**

- A new random key per retry protects nothing.
- A key made from arguments alone confuses "the same request again" with "another request like it".
- A replayed result is history, not the current state.
- Limiting retries limits how often you try, not how often an unprotected write happens per intent.
