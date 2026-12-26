## Tool Calling and the Agent Loop

### Advance Organizer

**Goal.** You will write a loop around a scripted fake model. The model proposes calls, your code runs them and returns the results, and the loop stops on a final answer.

**What you already have**

- **ch00.it02:** functions, branches, loops and assertions are the only programming tools this loop needs.
- **ch00.it04:** one LLM call takes a list of messages and returns a reply, and it remembers nothing between calls (it is *stateless*).

**When this procedure applies.** Use it when a request needs something the model's reply cannot do by itself, such as looking up a live order status, doing an exact calculation or changing a setting.

**Four new terms**

| Term | Plain meaning | Everyday picture |
| --- | --- | --- |
| **Tool schema** | A written description of one function: its name, its purpose and the inputs it takes | A line on a menu |
| **Model-proposed call** | A reply that says "please run this function with these inputs" | A filled-in order slip |
| **Application-side execution** | *Your program* runs the function | The kitchen cooks the order |
| **Agent loop** | Call the model, run what it proposes, send back the result, repeat until it answers | Taking orders until the customer is done |

A **tool** is an ordinary function that you offer to the model in this way.

> [!question] Entry Prediction  
> Your program sends a model the question "Has order A17 shipped?" plus a schema for `get_order_status`. The model replies with this dictionary:
>
> 
>
```python
{"type": "tool_call", "name": "get_order_status",
 "arguments": {"order_id": "A17"}}
```
>
> Your program prints the reply and exits. Has `get_order_status` run? Does the model know the order's status?

> [!check]- Answer & Why  
> **No to both.** The reply is only data: a name and some inputs. No line of your program called the function, so it did not run. The model never received a result, so it has nothing to base a status on. To get an answer, your code must run the function and then call the model *again* with the result.

### Conceptual Why + Worked Example

#### Why a loop is needed

A model produces tokens. Your program receives them as a reply, sometimes as plain text and sometimes as a structured proposal. Receiving a proposal does not run anything, just as reading an order slip does not cook a meal.

The result of a tool also has to get back to the model. Because each call is stateless, you add the proposal and the result to the message list and send the **whole list** again.

In the diagram, notice that **no arrow goes from the model to the tool**.

```mermaid
sequenceDiagram
    participant U as User
    participant A as Your code (agent loop)
    participant M as Model
    participant T as Tool function (your code)
    U->>A: Has order A17 shipped?
    loop Until a final answer or the call limit
        A->>M: All messages plus tool schemas
        alt Reply is a proposed call
            M-->>A: Name and arguments (data only)
            A->>A: Check name and arguments
            A->>T: Run the function
            T-->>A: Return value
            A->>A: Add the result to the messages
        else Reply is a final answer
            M-->>A: Final text
        end
    end
    A-->>U: Final text, or nothing if the limit was hit
```

#### Step 1: Write the tool and its schema

The function does the work. The schema only *describes* it, so the model knows what it can ask for.

```python
import json

ORDERS = {"A17": "shipped", "B42": "packing"}
EXECUTION_LOG = []   # names of tools that really ran

def get_order_status(order_id):
    if order_id not in ORDERS:
        return {"error": "no such order"}
    return {"order_id": order_id, "status": ORDERS[order_id]}

# What the model is told
TOOL_SCHEMAS = {
    "get_order_status": {
        "description": "Look up the shipping status of one order.",
        "parameters": {"order_id": "string"},
    }
}

# What your code can actually run
TOOL_FUNCTIONS = {"get_order_status": get_order_status}
TYPES = {"string": str, "integer": int}
```

**Why two dictionaries?** `TOOL_SCHEMAS` holds text that goes to the model, where it takes up room in the context window. `TOOL_FUNCTIONS` holds real functions that stay in your program.

#### Step 2: Script a fake model

A **scripted fake model** is a function that stands in for a real model and replies by fixed rules. A real model's output is sampled and can differ between runs. The fake behaves the same way every time, so you can test your loop with exact assertions.

```python
def fake_model(messages, tool_schemas):
    last = messages[-1]                      # newest message
    if last["role"] == "user":               # nothing looked up yet
        return {"role": "assistant", "type": "tool_call", "id": "call_1",
                "name": "get_order_status",
                "arguments": {"order_id": "A17"}}
    data = json.loads(last["content"])       # JSON text -> dictionary
    return {"role": "assistant", "type": "final",
            "content": "Order A17 is " + data["status"] + "."}
```

**Why does it read `messages`?** Like a real stateless call, it can only use what you send it. A real model would also read `tool_schemas`; this script does not need to. The `id` is a label that lets a later result say which proposal it answers.

#### Step 3: Execute in your own code

This is application-side execution. Treat every proposal as **unchecked input**: the schema asks the model for a certain shape but cannot make sampled output obey.

```python
def run_tool(name, arguments):
    if name not in TOOL_FUNCTIONS:                    # 1. real tool?
        return {"error": "unknown tool"}
    expected = TOOL_SCHEMAS[name]["parameters"]
    if sorted(arguments) != sorted(expected):         # 2. same input names?
        return {"error": "wrong argument names"}
    for key in expected:                              # 3. right types?
        if not isinstance(arguments[key], TYPES[expected[key]]):
            return {"error": "wrong type for " + key}
    EXECUTION_LOG.append(name)
    return TOOL_FUNCTIONS[name](**arguments)          # the actual execution
```

- `sorted(...)` on a dictionary lists its keys in order, so the two sets of names can be compared.
- `isinstance(value, str)` asks whether the value is a string.
- `**arguments` turns `{"order_id": "A17"}` into `order_id="A17"`.

**Why return errors as data?** The loop can send the error back, and the model gets a chance to propose something better.

#### Step 4: Write the agent loop

This is the loop and branch from ch00.it02 with a model call inside.

```python
def run_agent(model, user_text, max_model_calls):
    messages = [
        {"role": "system", "content": "You are a shop helper."},
        {"role": "user", "content": user_text},
    ]
    for step in range(max_model_calls):               # a hard limit
        reply = model(messages, TOOL_SCHEMAS)
        messages.append(reply)                        # keep the proposal
        if reply["type"] == "final":                  # normal stop
            return reply["content"], messages
        result = run_tool(reply["name"], reply["arguments"])
        messages.append({"role": "tool",
                         "tool_call_id": reply["id"],
                         "content": json.dumps(result)})  # dict -> JSON text
    return None, messages                             # limit reached
```

**Why `for` and not `while True`?** A model might never give a final answer. The `for` loop guarantees an end. `None` means "no answer", and the function returns it together with the message list.

#### Step 5: Prove it with assertions

```python
answer, messages = run_agent(fake_model, "Has order A17 shipped?", 5)
assert answer == "Order A17 is shipped."
assert EXECUTION_LOG == ["get_order_status"]
roles = [m["role"] for m in messages]
assert roles == ["system", "user", "assistant", "tool", "assistant"]
```

The final message list shows who did what:

| # | Role | Holds | Produced by |
| --- | --- | --- | --- |
| 1 | system | Standing instruction | Your code |
| 2 | user | The question | The user |
| 3 | assistant | Proposed call | Model, call 1 |
| 4 | tool | `{"order_id": "A17", "status": "shipped"}` | **Your code** |
| 5 | assistant | Final answer | Model, call 2 |

#### Step 6: Test the idea that "the model runs the tools"

Here is a model that *claims* it did something without proposing any call.

```python
def boasting_model(messages, tool_schemas):
    return {"role": "assistant", "type": "final",
            "content": "Done! I cancelled order B42."}

EXECUTION_LOG.clear()                  # empty the list
answer, messages = run_agent(boasting_model, "Cancel order B42.", 5)
assert EXECUTION_LOG == []             # nothing ran
assert ORDERS["B42"] == "packing"      # nothing changed
```

Both assertions pass. The sentence "I cancelled it" is just text. Things change only when your code runs a function that changes them. To find out what happened, check your program's records, not the model's words.

Real provider APIs use different field names from this teaching format, and some deliver `arguments` as a JSON string that you must parse first. The division of work is the same: the model proposes, and your application executes.

### Faded Example

A shop assistant must work out the price of 3 mugs using two tools. Fill in blanks **A to D**. The argument checks from Step 3 are left out here so you can focus on the loop.

```python
import json
PRICES = {"mug": 8}
EXECUTION_LOG = []

def get_price(item): return {"price": PRICES[item]}
def multiply(a, b): return {"product": a * b}
TOOL_FUNCTIONS = {"get_price": get_price, "multiply": multiply}

def run_tool(name, arguments):
    if name not in TOOL_FUNCTIONS:
        return {"error": "unknown tool"}
    EXECUTION_LOG.append(name)
    return TOOL_FUNCTIONS[name](**arguments)

def fake_model(messages):
    last = messages[-1]
    if last["role"] == "user":
        return {"role": "assistant", "type": "tool_call", "id": "c1",
                "name": "get_price", "arguments": {"item": "mug"}}
    data = json.loads(last["content"])
    if "price" in data:
        return {"role": "assistant", "type": "tool_call", "id": "c2",
                "name": "multiply", "arguments": {"a": data["price"], "b": 3}}
    return {"role": "assistant", "type": "final",
            "content": "3 mugs cost " + str(data["product"]) + " dollars."}

def run_agent(model, user_text, max_model_calls):
    messages = [{"role": "user", "content": user_text}]
    for step in range(max_model_calls):
        reply = model(messages)
        # A: record the reply
        # B: stop if this is the answer
        # C: execute the proposal
        # D: send the result back
    return None, messages
```

> [!question] Faded Steps
>
> 1. Write the code for A, B, C and D.
> 2. With a limit of 5, how many messages are in the final list?
> 3. With a limit of **2**, what is the answer, and which tools have run?

> [!check]- Answer & Why
>
> 
>
```python
        messages.append(reply)                                   # A
        if reply["type"] == "final":                             # B
            return reply["content"], messages
        result = run_tool(reply["name"], reply["arguments"])     # C
        messages.append({"role": "tool",                         # D
                         "tool_call_id": reply["id"],
                         "content": json.dumps(result)})
```
>
> - **A comes first** so that the history shows the proposal before its result, and so that the final answer is recorded too.
> - **B comes before C** because a final reply has no `name` or `arguments` to run.
> - **C is the only place a tool runs.**
> - **D is what lets the loop move forward.** Without it, the newest message is still the model's own proposal, and this script fails when it looks for `content` in it.
>
> **Limit 5:** there are 6 messages (user, proposal, result, proposal, result, final). The answer is "3 mugs cost 24 dollars."
>
> **Limit 2:** the answer is `None`, yet **both** tools have run. Both model calls were spent on proposals, and no call was left for the answer. A limit stops future steps; it does not undo past ones.

### Boundary Conditions & Failure Modes

#### A proposal can be well-formed and still wrong

| What goes wrong | Do the Step 3 checks catch it? | What to do |
| --- | --- | --- |
| Made-up tool name | Yes | Return an error result |
| `level: "high"` where an integer is needed | Yes | Return an error result |
| `order_id: "B42"` when the user asked about A17 | **No**, it is a valid string | Add checks on the value in your code |
| `True` where an integer is needed | **No**, Python counts `True` as an `int` | Reject true/false values explicitly |
| `arguments` is not a dictionary, or is broken JSON text | **No**, the simple code may crash | Parse and check the shape first |

Some APIs can force arguments to match the schema's shape. A correct shape still does not make the chosen action or value correct.

#### A runaway loop costs money

Suppose a tool keeps returning "not ready, try again" and the model keeps proposing the same call. Every turn resends the whole history, so each call is larger than the one before.

Say the first call sends $b = 500$ input tokens and each round adds $g = 200$. The total input over $k$ calls is:

$$
\text{total} = kb + g\,\frac{k(k-1)}{2}
$$

| Model calls | Total input tokens |
| --- | --- |
| 3 | 2,100 |
| 20 | 48,000 |

That is about 7 times as many calls but about 23 times as many tokens. A call limit puts a ceiling on this. These token counts are made-up round numbers for illustration.

#### Other limits of this procedure

- **Repeated actions.** If a model proposes "send the email" twice, this loop sends two emails. For actions that change things, your code needs its own record of what has already been done.
- **Several proposals at once.** Some real APIs return more than one proposal in a reply. Run or reject each one, and return a result for each `id`.
- **Provider-hosted tools.** Some providers offer tools that run on *their* servers. Ordinary software there does the running, not the model itself, and your loop may never see a step where you execute it.
- **What a fake model proves.** Passing assertions show that *your loop* behaves correctly for that script. They do not show what a real model will propose.
- **When you do not need a loop.** If your code always knows which function to call, call it directly.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> Without looking above, write `fake_model`, `run_tool` and `run_agent` for this heating system, using the same reply and message shapes as the lesson.
>
> 
>
```python
import json

TEMPS = {"lab": 16}
HEATERS = {"lab": 0}
EXECUTION_LOG = []

def read_temperature(room):
    return {"celsius": TEMPS[room]}

def set_heater(room, level):
    HEATERS[room] = level
    return {"level": level}

def propose(call_id, name, arguments):
    return {"role": "assistant", "type": "tool_call", "id": call_id,
            "name": name, "arguments": arguments}

SCRIPT = [
    propose("c1", "turn_on_lights", {"room": "lab"}),
    propose("c2", "read_temperature", {"room": "lab"}),
    propose("c3", "set_heater", {"room": "lab", "level": "high"}),
    propose("c4", "set_heater", {"room": "lab", "level": 2}),
    {"role": "assistant", "type": "final", "content": "Lab heater set to 2."},
]
```
>
> Requirements:
>
> 1. `fake_model(messages)` returns the next `SCRIPT` entry, working out its position from `messages` alone.
> 2. `run_tool` rejects unknown names, wrong input names and wrong types, and logs only tools that run.
> 3. `run_agent(model, user_text, max_model_calls)` returns the answer (or `None`) and the messages.
> 4. With a limit of 8, predict the answer, the log, the heater level and the number of messages. Then predict the first three for a limit of 3. Write assertions for your predictions.

> [!check]- Answer & Why
>
> 
>
```python
SCHEMAS = {"read_temperature": {"room": str},
           "set_heater": {"room": str, "level": int}}
FUNCTIONS = {"read_temperature": read_temperature,
             "set_heater": set_heater}

def fake_model(messages):
    turn = 0
    for message in messages:
        if message["role"] == "assistant":
            turn = turn + 1
    return SCRIPT[turn]

def run_tool(name, arguments):
    if name not in FUNCTIONS:
        return {"error": "unknown tool"}
    expected = SCHEMAS[name]
    if sorted(arguments) != sorted(expected):
        return {"error": "wrong argument names"}
    for key in expected:
        if not isinstance(arguments[key], expected[key]):
            return {"error": "wrong type for " + key}
    EXECUTION_LOG.append(name)
    return FUNCTIONS[name](**arguments)

def run_agent(model, user_text, max_model_calls):
    messages = [{"role": "user", "content": user_text}]
    for step in range(max_model_calls):
        reply = model(messages)
        messages.append(reply)
        if reply["type"] == "final":
            return reply["content"], messages
        result = run_tool(reply["name"], reply["arguments"])
        messages.append({"role": "tool", "tool_call_id": reply["id"],
                         "content": json.dumps(result)})
    return None, messages

answer, messages = run_agent(fake_model, "Warm up the lab.", 8)
assert answer == "Lab heater set to 2."
assert EXECUTION_LOG == ["read_temperature", "set_heater"]
assert HEATERS["lab"] == 2
assert len(messages) == 10

EXECUTION_LOG.clear()
HEATERS["lab"] = 0          # reset the world between tests
answer, messages = run_agent(fake_model, "Warm up the lab.", 3)
assert answer is None
assert EXECUTION_LOG == ["read_temperature"]
assert HEATERS["lab"] == 0
```
>
> **Why these results**
>
> - `turn_on_lights` is proposed but does not exist, so nothing runs. A proposal cannot create an ability that your code lacks.
> - `"high"` fails the type check. The error goes back, and the next scripted proposal uses `2`.
> - There are 10 messages: 1 from the user, 4 proposal-and-result pairs, and 1 final answer. Rejected proposals still get a result.
> - With a limit of 3, the loop stops after the rejected `"high"` proposal, so the heater was never set.
>
> Your code may differ. It is correct if the model function only returns data, tools run only inside your execution step, and the loop always ends.

> [!question] Transfer: A New Case  
> A teammate adds a `send_email(address, body)` tool to an agent loop that runs every proposal passing the type checks. They say: "This is harmless. The model sits on another company's computers and has no connection to our email server."
>
> 1. What is right and what is wrong in this argument?
> 2. The assistant later says "I've emailed your receipt," but `send_email` is not in the execution log. Was it sent by this loop?
> 3. With $b = 500$, $g = 200$ and a budget of 20,000 total input tokens, what is the largest call limit that stays within budget if every call is used?

> [!check]- Answer & Why
>
> 1. **Right:** the model cannot reach the email server itself. **Wrong:** "harmless." Your program can reach it, and this loop sends whatever passes the type checks. Any two strings pass, including a wrong address or a wrong body. What matters is what your code is *willing to run* when the model proposes it.
> 2. **No.** The log records each tool just before it runs, and `send_email` is not there. The sentence is generated text, not evidence of an action.
> 3. **12 calls.** For $k = 12$: $12 \times 500 + 200 \times 66 = 19{,}200$. For $k = 13$: $13 \times 500 + 200 \times 78 = 22{,}100$, which is over budget. This assumes every round adds exactly 200 tokens. Large tool results would break that assumption, so a real program should also count tokens as it goes.

### Retention Anchors

**Invariants (always true in this design)**

1. A proposed call is data. It does nothing until your code acts on it.
2. In your agent loop, *your* code runs the tool and returns the result.
3. A schema describes a tool. It does not enforce anything.
4. Each model call receives only the messages and schemas you send.
5. Every loop needs a stop for success (final answer) and a stop for safety (call limit).

**Decision triggers**

| When you see | Do this |
| --- | --- |
| A proposed call | Check name, inputs, types and values before running |
| A rejected call | Return an error result under the same `id` |
| A final answer | Stop the loop |
| A claim that something was done | Check the execution log and the real state |
| A tool that changes or sends something | Decide in code when it may run, and guard against repeats |

**Common error traps**

- Saying "the model called the API" when you mean "the model proposed a call and our code made it."
- Forgetting to add the result to the messages, so the next call cannot use it.
- Writing `while True` with no limit.
- Assuming that hitting the limit undoes earlier actions.

**Next:** ch00.it07 covers identity, permission and tenants, which bear on *whose* data a tool may touch and what it may do for them.
