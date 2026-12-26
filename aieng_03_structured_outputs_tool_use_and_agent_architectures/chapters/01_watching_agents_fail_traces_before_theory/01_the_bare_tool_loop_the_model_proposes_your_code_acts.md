## The Bare Tool Loop: The Model Proposes, Your Code Acts

### Advance Organizer

**Goal.** By the end, you can write a loop from a blank file that asks a model what to do, runs the requested function, hands back the result, and stops on a final answer. You will also be able to predict every message in the list after each pass.

**What you are building on:**

- **Branches, loops, errors:** your code can choose a path, repeat work, and raise an exception when something goes wrong.
- **APIs and databases:** a side effect, such as updating a row, is a change that persists outside your program.
- **The model call:** a model reads a message list, produces text one token at a time, and keeps no memory between calls.
- **JSON:** a text format for writing objects with named values, which your code can read back.

**When this procedure applies.** Use it when a task needs actions or facts from outside the model, and the next action depends on what the previous one returned. If you already know every action and its order, write them as ordinary code. A model choosing them adds a chance of a wrong choice and gains you nothing.

> [!question] Entry Prediction  
> A table holds order 17 with status `paid`. Your system message says: *"To cancel an order, reply with `{"tool": "cancel_order", "args": {"order_id": ...}}`."* The user says *"Cancel order 17."* Your whole program is:
>
> 
>
```python
reply = ask_model(messages)
print(reply)
```
>
> It prints this, with no error:
>
> 
>
```
{"tool": "cancel_order", "args": {"order_id": 17}}
```
>
> What is the status of order 17 now? Why?

> [!check]- Answer & Why  
> It is still `paid`. The model produced characters, and your program printed them. No line of code updated the row.
>
> The reply *looks* like a command, but it is only a request written as text. It has the same power over the database as the sentence "please cancel it" written on paper.

### Conceptual Why + Worked Example

#### Three facts that force the design

**1. The model can only write.** A **tool** is a function that your code is willing to run when the model asks. A **tool call** is the model's text asking for it, in a format you described. The model picks the tokens of that text the same way it picks the tokens of a poem.

**2. Only running code can act.** The **harness** is the code you write around the model. It **parses** the reply (turns the text into a dictionary) and **dispatches** it (finds the named function and runs it).

**3. The model remembers nothing.** An **observation** is the result of a tool, written as a message and appended to the list. If the result is not in the list, the model cannot know it.

Picture a sealed booth with a slot. The person inside is the model and can only pass out paper slips. The clerk outside is the harness, who alone has the keys to the database cabinet and the outside phone line.

<!-- tapestry-visual:start id=ch01.it01.v1 -->
![A figure sealed in a booth passes a slip through a slot to a clerk. The clerk holds the keys and stands next to a locked database cabinet and a telephone, neither of which the figure can reach.](Attachments/ch01_it01_v1.png)
*The model writes requests. Only the harness can open the cabinet or use the phone.*
<!-- tapestry-visual:end id=ch01.it01.v1 -->

**Where the picture breaks:** a person in a booth would remember earlier slips. The model does not. That is why the clerk pushes the **whole stack** back through the slot every time, not just the newest slip.

#### The complete loop

This file runs on its own. A dictionary stands in for the database table. A scripted function stands in for the model, so you can test the loop without an account or a network. Like a real model call, it takes a message list and returns text.

Two library functions appear: `json.loads` turns JSON text into a dictionary, and `json.dumps` turns a dictionary into JSON text.

```python
import json

# Stand-in for a database table. A real table would keep the change after the program ends.
ORDERS = {17: {"status": "paid"}, 18: {"status": "shipped"}}

def get_order(order_id):                       # reads only
    return {"order_id": order_id, "status": ORDERS[order_id]["status"]}

def cancel_order(order_id):                    # writes
    if ORDERS[order_id]["status"] != "paid":   # the rule lives in code, so code can refuse
        return {"error": "only paid orders can be cancelled"}
    ORDERS[order_id]["status"] = "cancelled"
    return {"order_id": order_id, "status": "cancelled"}

# The full menu: a name the model may write -> the function your code will run.
TOOLS = {"get_order": get_order, "cancel_order": cancel_order}

# The model cannot see your Python, so describe the menu and the format in words.
SYSTEM = """You handle order requests. Reply with one JSON object and nothing else.
To read an order:   {"tool": "get_order", "args": {"order_id": 1}}
To cancel an order: {"tool": "cancel_order", "args": {"order_id": 1}}
When finished:      {"final": "your answer to the user"}"""

def fake_model(messages):                      # scripted stand-in for a model
    last = messages[-1]["content"]
    if last.startswith("Cancel order 17"):
        return '{"tool": "get_order", "args": {"order_id": 17}}'
    if '"status": "paid"' in last:
        return '{"tool": "cancel_order", "args": {"order_id": 17}}'
    if '"status": "cancelled"' in last:
        return '{"final": "Order 17 is cancelled."}'
    return '{"final": "I could not complete that."}'

def run(user_text, ask_model):
    messages = [
        {"role": "system", "content": SYSTEM},
        {"role": "user", "content": user_text},
    ]
    for turn in range(10):                     # a counted loop: never more than 10 model calls
        reply = ask_model(messages)            # 1. ASK, sending the whole list
        messages.append({"role": "assistant", "content": reply})   # 2. RECORD the reply

        request = json.loads(reply)            # 3. PARSE text into a dictionary
        if "final" in request:                 # 4. STOP on a final answer
            return request["final"], messages

        function = TOOLS[request["tool"]]      # 5. DISPATCH: look up by name...
        result = function(**request["args"])   #    ...run it (** turns keys into named inputs)

        observation = "OBSERVATION: " + json.dumps(result)         # 6. APPEND the result
        messages.append({"role": "user", "content": observation})
    raise RuntimeError("no final answer within 10 turns")

answer, messages = run("Cancel order 17.", fake_model)
print(answer)
for m in messages[1:]:                         # skip the long system message
    print(m["role"], "|", m["content"])
print(ORDERS[17])
```

#### What it prints

```
Order 17 is cancelled.
user | Cancel order 17.
assistant | {"tool": "get_order", "args": {"order_id": 17}}
user | OBSERVATION: {"order_id": 17, "status": "paid"}
assistant | {"tool": "cancel_order", "args": {"order_id": 17}}
user | OBSERVATION: {"order_id": 17, "status": "cancelled"}
assistant | {"final": "Order 17 is cancelled."}
{'status': 'cancelled'}
```

The observation uses the `user` role because this loop sticks to the three roles you know. The `OBSERVATION:` prefix marks it as a tool result rather than something the person typed. Model providers usually offer dedicated fields for tool calls and results, with names that differ between providers. The division of labor is the same: the model produces a request, and your code runs it.

To use a real model, replace `fake_model` with a function that sends the list to a model API (with a timeout) and returns the reply text. The system message *asks* for the JSON format, but asking does not guarantee that a real model follows it.

#### Predicting the list, turn by turn

A **turn** here means one model call plus what the harness does with the reply.

| Moment | Messages in list | Just added | Order 17 |
| --- | --- | --- | --- |
| Start | 2 | system, user | paid |
| After turn 1 | 4 | request `get_order`, observation | paid |
| After turn 2 | 6 | request `cancel_order`, observation | cancelled |
| After turn 3 | 7 | final answer | cancelled |

The pattern: each tool turn adds **two** messages, and the final turn adds **one**.

```mermaid
sequenceDiagram
    participant M as Model
    participant H as Harness (your code)
    participant D as Orders table
    H->>M: whole list, 2 messages
    M-->>H: text asking for get_order
    H->>D: read row 17
    D-->>H: status paid
    Note over H: list now holds 4 messages
    H->>M: whole list, 4 messages
    M-->>H: text asking for cancel_order
    H->>D: update row 17
    D-->>H: status cancelled
    Note over H: list now holds 6 messages
    H->>M: whole list, 6 messages
    M-->>H: text with final answer
```

No arrow connects the model to the table. Every path to the data goes through your code.

### Faded Example

Now the task reaches an outside service: remind a customer who owes money. The list `SENT` stands in for an email service. Fill in blanks A to D.

> [!question] Complete the loop, then predict
>
> 
>
```python
import json

BALANCES = {"c1": 40}
SENT = []

def get_balance(customer_id):
    return {"customer_id": customer_id, "owed": BALANCES[customer_id]}

def send_reminder(customer_id):
    SENT.append(customer_id)
    return {"customer_id": customer_id, "sent": True}

TOOLS = {"get_balance": get_balance, "send_reminder": send_reminder}

SYSTEM = """Reply with one JSON object only.
{"tool": "get_balance" or "send_reminder", "args": {"customer_id": "..."}}
or {"final": "..."}"""

def fake_model(messages):
    if len(messages) == 2:
        return '{"tool": "get_balance", "args": {"customer_id": "c1"}}'
    if len(messages) == 4:
        return '{"tool": "send_reminder", "args": {"customer_id": "c1"}}'
    return '{"final": "Reminder sent to c1."}'

def run(messages, ask_model):
    for turn in range(10):
        reply = ask_model(messages)
        # BLANK A: record what the model wrote
        request = json.loads(reply)
        # BLANK B: stop if this is a final answer
        # BLANK C: run the requested function
        # BLANK D: put the result where the model can read it
    raise RuntimeError("no final answer within 10 turns")

messages = [
    {"role": "system", "content": SYSTEM},
    {"role": "user", "content": "Remind customer c1 if they owe money."},
]
print(run(messages, fake_model))
```
>
> After the run, how many messages are in the list, and what is in `SENT`?

> [!check]- Answer & Why
>
> 
>
```python
        # A
        messages.append({"role": "assistant", "content": reply})
        # B (goes after the json.loads line)
        if "final" in request:
            return request["final"]
        # C
        result = TOOLS[request["tool"]](**request["args"])
        # D
        messages.append({"role": "user",
                         "content": "OBSERVATION: " + json.dumps(result)})
```
>
> The list holds **7** messages: 2 at the start, 2 for the balance turn, 2 for the reminder turn, and 1 final answer. `SENT` is `["c1"]`.
>
> - **A** keeps a record of the request, so the later result has something to answer.
> - **B** comes before C because a final answer has no `"tool"` key. Looking it up would raise an error.
> - **C** is the only line that can cause an email.
> - **D** is the only way the model learns what happened.

### Boundary Conditions & Failure Modes

This bare loop is deliberately small. Know where it gives way.

| Situation | What happens | Why |
| --- | --- | --- |
| Result is not appended | The next call does not show that the function ran, so the model may ask for it again | The list is its only input |
| Request is not appended | The list shows a result with nothing saying what was asked | The model does not remember writing it |
| Reply is `Sure! {"tool": ...}` | `json.loads` raises an exception and the program stops | The extra words make the whole text invalid JSON |
| Reply names `delete_order` | The `TOOLS` lookup raises an exception | That name is not on your menu |
| Reply says "I cancelled it" inside `final`, with no earlier call | The order stays as it was | A claim is text, and no function ran |

Two design rules follow:

- **Dispatch only through your dictionary.** Never execute model text as code. The dictionary limits what can be run to the functions you chose.
- **Put hard rules inside functions.** `cancel_order` refuses a shipped order no matter what the model writes. A sentence in the system message is only a request to the model.

Some APIs let one reply contain several tool calls. The loop then needs to run each one and append a result for each, a case this version does not handle.

### Exit Check (Unassisted Problem & Transfer)

> [!question] 1. From a blank file  
> Without looking above, build this:
>
> - A table with book `b1`, which has 1 free copy, and an empty list of holds.
> - `check_book(book_id)` reads the number of free copies.
> - `hold_book(book_id, member_id)` records a hold and reduces the copies by 1. It refuses if there are 0.
> - A scripted model that checks, then holds, then gives a final answer.
> - A loop that handles the request *"Hold book b1 for member m5."*
>
> **Before running it**, write down the roles in the message list after each turn.

> [!check]- Answer & Why
>
> 
>
```python
import json

BOOKS = {"b1": {"copies": 1}}
HOLDS = []

def check_book(book_id):
    return {"book_id": book_id, "copies": BOOKS[book_id]["copies"]}

def hold_book(book_id, member_id):
    if BOOKS[book_id]["copies"] == 0:
        return {"error": "no free copy"}
    BOOKS[book_id]["copies"] = BOOKS[book_id]["copies"] - 1
    HOLDS.append({"book_id": book_id, "member_id": member_id})
    return {"held": True, "book_id": book_id, "member_id": member_id}

TOOLS = {"check_book": check_book, "hold_book": hold_book}

SYSTEM = """Reply with one JSON object only.
{"tool": "check_book", "args": {"book_id": "..."}}
{"tool": "hold_book", "args": {"book_id": "...", "member_id": "..."}}
{"final": "..."}"""

def fake_model(messages):
    if len(messages) == 2:
        return '{"tool": "check_book", "args": {"book_id": "b1"}}'
    if len(messages) == 4:
        return '{"tool": "hold_book", "args": {"book_id": "b1", "member_id": "m5"}}'
    return '{"final": "Book b1 is held for member m5."}'

messages = [
    {"role": "system", "content": SYSTEM},
    {"role": "user", "content": "Hold book b1 for member m5."},
]

for turn in range(10):
    reply = fake_model(messages)
    messages.append({"role": "assistant", "content": reply})
    request = json.loads(reply)
    if "final" in request:
        print(request["final"])
        break
    result = TOOLS[request["tool"]](**request["args"])
    messages.append({"role": "user", "content": "OBSERVATION: " + json.dumps(result)})
```
>
| Moment | Roles in the list |
| --- | --- |
| Start | system, user |
| After turn 1 | system, user, assistant, user |
| After turn 2 | system, user, assistant, user, assistant, user |
| After turn 3 | the six above, then assistant |
>
> After turn 2, `HOLDS` has one entry and `b1` has 0 copies. This stand-in only counts messages and ignores what the observations say, so it tests your loop, not the model's judgment.

> [!question] 2. Transfer  
> A teammate says: *"I put the database address and password in the system message. Now the model can look up invoices itself. No extra code needed."* The model replies: *"I checked the database: invoice 88 is paid."* What actually happened, and what would you build?

> [!check]- Answer & Why  
> Nothing was checked. The password is just more text in the message list. The model has no means to open a connection; it can only write. The sentence about invoice 88 is generated text with no lookup behind it, so it could be right or wrong.
>
> Build a `get_invoice(invoice_id)` function, add it to the tool dictionary, describe it in the system message, and run the loop. The password belongs in your program's settings, where the function can use it. It should stay out of the message list, since anything there can show up in a reply.

### Retention Anchors

**Decision triggers**

- The task needs outside facts or actions, **and** the next action depends on the last result: use the loop.
- The actions and their order are already known: write ordinary code.

**Invariants**

- The model proposes; your code acts.
- A change happens only when a line of your code makes it happen.
- The model knows only what is in the list you send.
- One tool turn adds two messages (request, then observation). The final turn adds one.

**The loop from memory:** Ask → Record → Parse → Stop if final → Dispatch → Append → repeat.

**Error traps**

- Treating a tool call as an action already taken.
- Treating "I did it" as evidence.
- Running a function and forgetting to append what it returned.
