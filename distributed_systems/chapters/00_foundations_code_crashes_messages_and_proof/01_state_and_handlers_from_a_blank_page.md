## State and Handlers From a Blank Page

### Advance Organizer

**Goal.** By the end, you can start with an empty file and write a short function that takes a request, checks what the program already remembers, changes it only when the rules allow, and sends back a reply. You can also predict what is remembered after any series of requests.

**What you need.** You can trace a short piece of code line by line, and you can run a script by typing a command. The examples use Python 3. Save code in a file such as `seats.py` and run `python3 seats.py` (on some computers the command is `python`).

**When this procedure applies.** Use it whenever something receives requests and must remember results between them, as when a ticket app remembers which seats are taken.

| Term | Plain meaning |
| --- | --- |
| **State** | What the program remembers right now |
| **Request** | What someone is asking for |
| **Reply** | What the program hands back |
| **Handler** | The function that deals with one request |

> [!question] Entry Prediction  
> Write down your answer before opening the key. What does the last line show?
>
> 
>
```python
seats = {}            # an empty lookup table
backup = seats        # meant as a safety copy
seats["A1"] = "Ana"
print(backup)
```

> [!check]- Answer & Why  
> It shows `{'A1': 'Ana'}`, not `{}`.
>
> `backup = seats` made no copy. It gave the **same** table a second name, so a change made through either name is visible through both. If you predicted `{}`, you have found the main trap of this unit.

---

### Conceptual Why + Worked Example

#### Piece 1: Variables and dictionaries hold state

Picture a ticket desk with a notebook. Each line pairs a seat with the person holding it. In Python, that notebook is a **dictionary**: a table that pairs a **key** (what you look up) with a **value** (what you find).

A **variable** is a name that refers to a value. The sign `=` means "make the name on the left refer to the thing on the right."

```python
seats = {}                 # empty dictionary
seats["A1"] = "Ana"        # add a new key
seats["A2"] = "Ben"
seats["A1"] = "Cy"         # same key again: the old value is replaced
print(seats)               # {'A1': 'Cy', 'A2': 'Ben'}
print(seats["A2"])         # Ben
print("A3" in seats)       # False: there is no key "A3"
```

Each key appears once. Asking for `seats["A3"]` when there is no such key stops the program with a `KeyError`, so check with `in` first.

#### Piece 2: Functions take inputs and return a result

A **function** is a named set of steps. The names in its parentheses are **parameters**, the inputs it expects. `return` ends the function and hands a value back to the line that called it.

```python
def double(n):             # n is the parameter
    result = n * 2
    return result

answer = double(5)         # answer is now 10
```

`print` and `return` differ. `print` only shows text on the screen. A function that finishes without `return` hands back `None`, Python's word for "no value."

#### Piece 3: Branching chooses which steps run

```python
if age < 12:
    price = 5
elif age < 65:             # "else if": tried only if the test above was false
    price = 10
else:                      # everything left over
    price = 7
```

Python runs the first branch whose test is true and skips the rest of that chain. The indented lines belong to the line above them.

| Test | Asks |
| --- | --- |
| `a == b` / `a != b` | Equal? / Not equal? |
| `a < b`, `a <= b`, `a > b` | Less? Less or equal? Greater? |
| `k in d` / `k not in d` | Is key `k` present / absent in `d`? |
| `x and y` | Are both true? |

Note that `=` changes what a name or key refers to, while `==` only asks a question.

#### The blank-page procedure

Being able to read code does **not** mean you can write it. When you read, someone else has already made the decisions. On a blank page, you have to make them. Answer these five questions in ordinary words before typing:

1. **Remember:** What must be kept between requests? What are its keys and values?
2. **Receive:** What fields does a request carry?
3. **Cases:** What different situations can happen?
4. **Effect:** In each case, what changes and what is the reply?
5. **Order:** Which checks must happen before any change?

#### Worked example: a seat booking handler

The task: people can **book** a free seat or **look up** who holds a seat.

| Question | Decision | Why |
| --- | --- | --- |
| Remember | Dictionary: seat → name | Each seat has at most one holder, and keys are unique |
| Receive | `action`, `seat`, and `name` (for booking) | The handler needs to know what, where, and who |
| Cases | Book free seat, book taken seat, look up empty or held seat, unrecognised action | A missed case behaves in a way you never chose |
| Effect | Only booking a free seat changes state | Refusals and lookups should leave no trace |
| Order | Check "taken?" **before** writing | Writing first destroys the answer to the check |

```mermaid
flowchart TD
    R[Request arrives] --> A{action?}
    A -->|book| T{seat already in state?}
    T -->|yes| N[reply: seat taken<br/>state unchanged]
    T -->|no| W[write seat and name<br/>reply: ok]
    A -->|lookup| H{seat in state?}
    H -->|no| E[reply: holder is None<br/>state unchanged]
    H -->|yes| F[reply: holder's name<br/>state unchanged]
    A -->|anything else| U[reply: unknown action<br/>state unchanged]
```

The request and the reply are dictionaries too, so each field has a readable label.

```python
def handle(request, state):              # inputs: what is asked, what is remembered
    action = request["action"]           # pull out fields under short names
    seat = request["seat"]

    if action == "book":
        if seat in state:                # check BEFORE changing anything
            return {"ok": False, "reason": "seat taken"}   # leave early
        state[seat] = request["name"]    # reached only if the seat is free
        return {"ok": True}

    elif action == "lookup":
        if seat not in state:            # avoids a KeyError on the next line
            return {"ok": True, "holder": None}
        return {"ok": True, "holder": state[seat]}

    else:                                # anything we did not plan for
        return {"ok": False, "reason": "unknown action"}

state = {}   # created once, OUTSIDE the function, so it survives between calls

reply = handle({"action": "book", "seat": "A1", "name": "Ana"}, state)
print(reply, state)
reply = handle({"action": "book", "seat": "A1", "name": "Ben"}, state)
print(reply, state)
reply = handle({"action": "lookup", "seat": "A2"}, state)
print(reply, state)
reply = handle({"action": "book", "seat": "A2", "name": "Ben"}, state)
print(reply, state)
reply = handle({"action": "cancel", "seat": "A1"}, state)
print(reply, state)
```

#### Trace it: one row per call

| # | Request | Path taken | Reply | State afterwards |
| --- | --- | --- | --- | --- |
| 1 | book A1, Ana | book, free | ok | `{'A1': 'Ana'}` |
| 2 | book A1, Ben | book, taken | seat taken | `{'A1': 'Ana'}` |
| 3 | lookup A2 | lookup, empty | holder `None` | `{'A1': 'Ana'}` |
| 4 | book A2, Ben | book, free | ok | `{'A1': 'Ana', 'A2': 'Ben'}` |
| 5 | cancel A1 | `else` | unknown action | `{'A1': 'Ana', 'A2': 'Ben'}` |

To predict state, carry the **State afterwards** cell into the next row and apply one call at a time. Run the script to compare.

> [!question] Break it  
> Suppose the booking branch wrote first and checked second:
>
> 
>
```python
state[seat] = request["name"]
if seat in state:
    return {"ok": False, "reason": "seat taken"}
return {"ok": True}
```
>
> Starting from `{}`, Ana books A1 and then Ben books A1. Give both replies and the final state.

> [!check]- Answer & Why  
> Both get "seat taken," and the final state is `{'A1': 'Ben'}`.
>
> The write makes the seat present, so the test that follows is always true. Ana is told she failed although she was recorded, and Ben is told he failed although he replaced her. The replies and the state now disagree. **Check, then change, then reply.**

#### Why the handler's changes last: two names, one dictionary

During a call, the parameter `state` is another name for the dictionary you passed in. Nothing is copied. That is why `state[seat] = ...` inside the function changes what the caller sees.

If you want a separate copy, ask for one with `dict(...)`:

```python
desk = {}
other = desk              # second name, SAME dictionary
snapshot = dict(desk)     # NEW dictionary with the current contents
desk["A1"] = "Ana"
# desk     -> {'A1': 'Ana'}
# other    -> {'A1': 'Ana'}
# snapshot -> {}
```

```mermaid
flowchart LR
    desk[name: desk] --> D1[("Dictionary 1<br/>A1 : Ana")]
    other[name: other] --> D1
    snapshot[name: snapshot] --> D2[("Dictionary 2<br/>empty")]
```

To predict what a name shows, follow its arrow to the dictionary.

---

### Faded Example

A shop keeps stock as item → count. A request says which item and how many (`qty`) to buy.

Rules: refuse unknown items. Refuse if there is not enough stock. Otherwise reduce the stock and report how many are left.

> [!question] Step 1: fill in the three blanks
>
> 
>
```python
def handle(request, state):
    item = request["item"]
    qty = request["qty"]

    if item not in state:
        return {"ok": False, "reason": "no such item"}
    if ________:                       # blank 1
        return {"ok": False, "reason": "not enough stock"}
    ________                           # blank 2
    return ________                    # blank 3
```
>
> Then predict the final state: start with `{"apple": 3, "pear": 0}` and buy 2 apples, 2 apples, 1 pear, 1 kiwi.

> [!check]- Answer & Why
>
> 1. `qty > state[item]`. Use `>` rather than `>=`, because buying exactly what is left is allowed.
> 2. `state[item] = state[item] - qty`. The right side is worked out from the old count, then stored under the same key.
> 3. `{"ok": True, "left": state[item]}`. This reads after the update, so it reports the new count.
>
> The final state is `{'apple': 1, 'pear': 0}`. Only the first purchase succeeds. The others are refused for low stock, low stock, and unknown item, and each refusal returns before the write.

> [!question] Step 2: write a whole branch yourself  
> Requests now carry an `action`, either `"buy"` or `"restock"`. Restocking adds `qty` to a known item and reports the count. Unknown actions are refused. Rewrite the handler. Then predict: from `{"pear": 0}`, restock 4 pears and then buy 4.

> [!check]- Answer & Why
>
> 
>
```python
def handle(request, state):
    action = request["action"]
    item = request["item"]
    qty = request["qty"]

    if item not in state:
        return {"ok": False, "reason": "no such item"}

    if action == "restock":
        state[item] = state[item] + qty
        return {"ok": True, "left": state[item]}
    elif action == "buy":
        if qty > state[item]:
            return {"ok": False, "reason": "not enough stock"}
        state[item] = state[item] - qty
        return {"ok": True, "left": state[item]}
    else:
        return {"ok": False, "reason": "unknown action"}
```
>
> Final state: `{'pear': 0}`, and the buy reply reports 0 left. The "item exists" check sits above the branches because both actions need it. The stock check sits inside `buy` because only buying can run short. A key with value 0 is still present in the dictionary.

---

### Boundary Conditions & Failure Modes

The model so far is: one handler, called once at a time, each call finishing before the next begins, in a program that keeps running. Later units remove some of these assumptions. Even within them, watch for the following.

**A missing field or key.** `request["name"]` raises `KeyError` if the request has no `name`. The handlers above assume requests are well formed.

**A case you never wrote.** The shop accepts `qty = -5` for a purchase. The test `-5 > 3` is false, so stock goes **up** by 5. A handler refuses only what you told it to refuse.

**Replacing the name instead of changing the dictionary.** Inside a function, `state = {}` points the local name at a new dictionary. The caller's dictionary is untouched. `state[key] = value` changes the shared one.

**Dictionaries inside dictionaries.** `dict(...)` copies only the outer table. Inner tables are still shared.

```python
shop = {"seats": {}}
snap = dict(shop)
shop["seats"]["A1"] = "Ana"   # step into "seats", then set "A1"
print(snap)                   # {'seats': {'A1': 'Ana'}}
```

For a fully separate copy, write `import copy` at the top of the file (this loads a tool that comes with Python), then use `snap = copy.deepcopy(shop)`.

---

### Exit Check (Unassisted Problem & Transfer)

Close the sections above. Start from an empty file.

> [!question] Problem 1: a wallet  
> Write `handle(request, state)`, where state maps user → balance.
>
> - Every request has `action` and `user`. Only `deposit` and `withdraw` have `amount`.
> - `deposit` adds money, creating the account if needed.
> - `withdraw` removes money. A missing account counts as 0.
> - `balance` reports the balance (0 if there is no account) and must **not** create one.
> - Success replies look like `{"ok": True, "balance": ...}`.
> - Refusals look like `{"ok": False, "reason": ...}`, with reason `"bad amount"` (amount is 0 or less), `"insufficient funds"`, or `"unknown action"`.
>
> **Before running**, predict each reply and the last three printed lines. Then add this below your function and run it.
>
> 
>
```python
state = {}
print(handle({"action": "deposit", "user": "ana", "amount": 50}, state))
before = state
snap = dict(state)
print(handle({"action": "withdraw", "user": "ana", "amount": 80}, state))
print(handle({"action": "balance", "user": "ben"}, state))
print(handle({"action": "deposit", "user": "ben", "amount": 20}, state))
print(handle({"action": "withdraw", "user": "ana", "amount": 50}, state))
print(handle({"action": "deposit", "user": "ben", "amount": -5}, state))
print(handle({"action": "close", "user": "ben"}, state))
print(state)
print(before)
print(snap)
```

> [!check]- Answer & Why  
> One correct solution (yours may be arranged differently):
>
> 
>
```python
def handle(request, state):
    action = request["action"]
    user = request["user"]

    if user in state:
        current = state[user]
    else:
        current = 0

    if action == "balance":
        return {"ok": True, "balance": current}
    if action != "deposit" and action != "withdraw":
        return {"ok": False, "reason": "unknown action"}

    amount = request["amount"]      # read only when the action has one
    if amount <= 0:
        return {"ok": False, "reason": "bad amount"}

    if action == "withdraw":
        if amount > current:
            return {"ok": False, "reason": "insufficient funds"}
        state[user] = current - amount
    else:
        state[user] = current + amount

    return {"ok": True, "balance": state[user]}
```
>
> The replies, in order: balance 50, insufficient funds, balance 0, balance 20, balance 0, bad amount, unknown action.
>
> The last three lines:
>
> 
>
```
{'ana': 0, 'ben': 20}
{'ana': 0, 'ben': 20}
{'ana': 50}
```
>
> `before` is a second name for `state`, so it follows every change. `snap` is a separate copy taken after the first deposit.
>
> If you got a `KeyError` on `balance` or `close`, you read `amount` too early. If Ben appeared in state after only asking for his balance, your lookup wrote when it should only have read.

> [!question] Problem 2 (transfer): one vote per person  
> State starts as `{"voters": {}, "counts": {"tea": 0, "coffee": 0}}`. A request has `voter` and `choice`. Each person may vote once. Unknown choices are refused and must not use up the person's vote. A successful reply reports the new count for that choice.
>
> Write the handler. Then suppose `snapshot = dict(state)` is taken first, followed by: ana votes pizza, ana votes tea, ana votes coffee, ben votes tea. What are the four replies, the final state, and the contents of `snapshot`?

> [!check]- Answer & Why
>
> 
>
```python
def handle(request, state):
    voter = request["voter"]
    choice = request["choice"]

    if choice not in state["counts"]:
        return {"ok": False, "reason": "no such choice"}
    if voter in state["voters"]:
        return {"ok": False, "reason": "already voted"}

    state["voters"][voter] = choice
    state["counts"][choice] = state["counts"][choice] + 1
    return {"ok": True, "count": state["counts"][choice]}
```
>
> Replies: no such choice, count 1, already voted, count 2. Your reason wording may differ.
>
> Final state: `{'voters': {'ana': 'tea', 'ben': 'tea'}, 'counts': {'tea': 2, 'coffee': 0}}`.
>
> `snapshot` shows **the same contents**. It has its own outer table, but `"voters"` and `"counts"` still lead to the shared inner ones. `copy.deepcopy(state)` would have kept the starting values.
>
> Both checks come before both writes. That keeps the two tables in agreement: a vote is recorded in both or in neither during these calls.

**You pass this unit** if you wrote both handlers without looking back and your predictions matched. If not, note which of the five questions you skipped, wait a while, and rewrite that handler from an empty file.

---

### Retention Anchors

**Decision triggers**

| When you notice... | Do this |
| --- | --- |
| Something must be remembered between calls | Keep a dictionary outside the function and pass it in |
| You are about to read a key that may be absent | Test with `in` first |
| A request might be refused | Check and `return` before any write |
| You need the old contents later | Make a copy, and make it deep if dictionaries are nested |
| You face a blank page | Answer: remember, receive, cases, effect, order |

**Rules to keep true**

- **Check, then change, then reply.**
- A refused request leaves state as it was.
- A request that only asks a question writes nothing.

**Common error traps**

- `b = a` gives one dictionary two names. It does not copy.
- `=` assigns, while `==` compares.
- `print` shows a value, while `return` hands it back.
- Following code someone else wrote is weaker evidence of skill than writing it from an empty file.
