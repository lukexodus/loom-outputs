## Chapter 0 Synthesis: Pre-Training: Code, Schemas, State Machines, Grammars, and Chance

### Cross-Unit Mental Model Map

The chapter follows one path. A model produces text, your code checks that text in layers, and only then does anything in the world change.

```mermaid
flowchart TD
    CODE["Values, collections, functions,<br/>branches and loops"]
    REQ["Model request:<br/>the message list you send"]
    GEN["Model draws tokens one at a time"]
    TXT["Reply is text"]
    G1{"Gate 1:<br/>loads as JSON?"}
    G2{"Gate 2:<br/>follows the schema?"}
    FACT{"Facts agree with a<br/>trusted source?"}
    FSM{"Move legal in the<br/>current state?"}
    WRITE["Write: a side effect"]
    DONE["Success reply: record the result"]
    UNK["No reply: outcome unknown"]
    READ["Read by reference,<br/>with a limit on checks"]
    RETRY{"Tries left?"}
    STOP["Give up visibly"]
    GRAM["Grammar: nesting needs a stack"]
    CHANCE["Chance in a chain:<br/>every step must succeed"]

    CODE -->|"build the checks"| G2
    REQ --> GEN --> TXT --> G1
    REQ -->|"timeout"| RETRY
    GRAM -->|"explains how nesting is checked"| G1
    G1 -->|"yes"| G2
    G2 -->|"yes"| FACT
    FACT -->|"yes"| FSM
    FSM -->|"yes"| WRITE
    G1 -->|"no"| RETRY
    G2 -->|"no"| RETRY
    FACT -->|"no"| STOP
    FSM -->|"no"| STOP
    RETRY -->|"yes"| REQ
    RETRY -->|"no"| STOP
    WRITE -->|"reply arrives"| DONE
    WRITE -->|"timeout"| UNK --> READ
    READ -->|"found"| DONE
    READ -->|"still not found at limit"| STOP
    CHANCE -.->|"estimates how often runs reach"| DONE
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when... | Use the second when... | Failure if you mix them up |
| --- | --- | --- | --- |
| `return` vs `print` | Code needs the value | A person needs to see it | The caller receives `None` |
| `try`/`except` vs `if` | A line can raise an exception | A value can be wrong without raising | Bad values pass silently |
| `for` with `range` vs `while` | You have a fixed number of tries | You repeat until a condition changes (add a limit) | The loop never ends |
| Error reply vs timeout | A status code arrived | Your waiting limit ran out with no reply | You assume an unanswered write failed |
| Retrying a read vs a write | Asking again changes no data | You must first check whether it already happened | Duplicate rows or actions |
| Gate 1 vs Gate 2 | You ask "Is this text JSON?" | You ask "Does this value have the right shape?" | Loadable data is trusted too early |
| Schema check vs fact check | You check types, keys and allowed values | You compare with a trusted record | A well-shaped wrong price is saved |
| Schema vs state machine | You check **what** the data looks like | You check **whether this step is allowed now** | Valid data triggers an action at the wrong time |
| State machine vs stack | There is a fixed set of situations | You must remember nesting of any depth | Deep brackets are matched wrongly |
| Message history vs program variable | The model needs the text to respond | Your program already knows an exact value, such as an ID | The value may be copied wrongly, and calls grow |
| Multiplying shares vs taking the weakest | You want the chance all independent steps succeed | You only want an upper limit | Reliability is overstated |

### Interleaved Practice Set

Write your prediction before opening each answer.

> [!question] 1. The check that found the problem  
> What does this print, and what is the bug?
>
> 
>
```python
def check_order(order):
    errors = []
    if type(order["quantity"]) is not int:
        errors.append("order.quantity: expected integer")
    print(errors)

errors = check_order({"quantity": "3"})
if not errors:
    print("saving order")
```

> [!check]- Answer & Why  
> It prints:
>
> 
>
```text
['order.quantity: expected integer']
saving order
```
>
> The check works, but the function never returns the list. It gives back `None`. An `if` treats `None` as false, so `not errors` is true and the save goes ahead.
>
> **Fix:** replace `print(errors)` with `return errors`.
>
> **Connection:** a small `print` versus `return` mistake can switch off validation and allow a side effect.

> [!question] 2. Silence after a write  
> A program uses this transition table:
>
> 
>
```python
TABLE = {
    "new":       {"validate": "validated"},
    "validated": {"send_write": "waiting"},
    "waiting":   {"reply_ok": "done", "timeout": "unknown"},
    "unknown":   {"read_found": "done", "read_missing": "unknown"},
    "done":      {},
}
```
>
> The proposed events are `["validate", "send_write", "timeout", "send_write"]`.
>
> 1. Which event is the first illegal one? Give its position and the current state.
> 2. What should happen instead?
> 3. Does this table guarantee that the run will end?

> [!check]- Answer & Why
>
> 1. The second `send_write`, at position `3` (the fourth event), while the state is `"unknown"`.
> 2. Read by reference. If the record is found, the write happened. If it is not found, it has only not been seen **yet**, so this does not prove that resending is safe.
> 3. No. `read_missing` leads from `"unknown"` back to `"unknown"`. Add a counter, and when it reaches the limit, give up visibly and report that the outcome is still unknown.
>
> **Connection:** the table blocks the blind resend, but you must check it **before** sending. A loop limit is a separate protection.

> [!question] 3. Where does each one stop?  
> The schema requires `item` (a string) and `quantity` (an integer), and sets `"additionalProperties": false`. It has no other rules.
>
> For each text, say whether it fails Gate 1, fails Gate 2, or passes both.
>
> - A: `{"item": "pen", "quantity": [2}`
> - B: `{"item": "pen" "quantity": 2}`
> - C: `{"item": "pen", "quantity": 2, "gift_nte": "Hi"}`
> - D: `{"item": "pen", "quantity": 2, "quantity": -500}`

> [!check]- Answer & Why
>
> - **A fails Gate 1.** The `[` is never closed properly. A stack check would see `}` arrive while `[` is on top.
> - **B fails Gate 1.** The brackets match, but a comma is missing. Matched brackets do not make valid JSON.
> - **C fails Gate 2.** The text loads, but the closed object rejects the unlisted key `gift_nte`.
> - **D passes both.** Python's loader silently keeps the last value, so `quantity` is `-500`. It is an integer, and the schema sets no lower bound.
>
> **Connection:** passing both gates does not make D sensible. You still need a rule or trusted check for the content.

> [!question] 4. How often does the whole run finish?  
> A run has three independent steps, and it stops at the first failure.
>
| Step | Success share |
| --- | --- |
| Model reply passes both gates | 0.9 |
| Fact check passes | 0.8 |
| Write succeeds | 0.95 |
>
> 1. Out of 1,000 runs, how many do you expect to finish?
> 2. You allow one extra model call when step 1 fails. Assume the second try is independent and also succeeds with share 0.9. What is the new chance of finishing?
> 3. Why can you not treat a timed-out write the same way?

> [!check]- Answer & Why
>
> 1. `1000 × 0.9 × 0.8 × 0.95 = 684` runs. The expected stops are 100, 180 and 36, and `100 + 180 + 36 + 684 = 1000`.
> 2. Step 1 now fails only if both tries fail: `0.1 × 0.1 = 0.01`. Its success share is `0.99`, so the chain is `0.99 × 0.8 × 0.95 = 0.7524`, about 75%.
> 3. Asking the model again writes nothing to your database, although it costs more. A timed-out write may already have happened, so sending it again can create a duplicate.
>
> **Watch the assumption:** if step 1 fails because a needed fact is missing from the request, both tries share a cause. The retry may then help much less than this calculation suggests.

### Novel Transfer Challenge

> [!question] The greenhouse that waters itself  
> A gardener types requests such as "give the tomatoes a drink." A model turns each request into JSON, and a valve controller does the watering.
>
> The requirements are:
>
> - The gardener must approve before any water flows.
> - The controller records each `message_id`, and you can look it up.
> - The schema requires a `beds` array. Each element requires `bed` (a string) and `litres` (an integer), and may have `delay_minutes`.
> - Only the outer object is closed.
>
> Here is the code. Assume `validate` returns a list of errors.
>
> 
>
```python
def handle(reply_text, message_id):
    command = json.loads(reply_text)
    errors = validate(command, SCHEMA, "command")
    print(errors)
    while True:
        try:
            send_to_valves(command, message_id)
            return "watered"
        except TimeoutError:
            pass
```
>
> 1. Find as many ways as you can for this to go wrong.
> 2. Put the safe steps in order.
> 3. A teammate says, "Each of 5 valves works 0.9 of the time, so a 5-bed command works 90% of the time." Assume the valves fail independently. Is the teammate right?

> [!check]- Answer & Why  
> **1. Problems**
>
| Problem | Consequence |
| --- | --- |
| `json.loads` has no `except` | Text that is not JSON crashes the run |
| Errors are printed and then ignored | Invalid commands reach the valves |
| Inner objects are open | A misspelled `delay_minute` passes, so the intended delay is lost |
| No content checks | A bed that does not exist, or 5,000 litres, can pass |
| An empty `beds` array is allowed | The program may report "watered" when nothing was |
| No approval check | Water flows without permission |
| Blind resend after a timeout | Plants may be watered twice or more |
| `while True` has no limit | The program may never stop |
>
> **2. A safe order**
>
> 1. Load the text, catching `json.JSONDecodeError`.
> 2. Validate the shape, with inner objects closed too. Stop if there are errors.
> 3. Check that the array is not empty, the beds exist and the litres are within an allowed range.
> 4. Get the gardener's approval, and check the transition table before sending.
> 5. Send **once**.
> 6. On a timeout, look up `message_id` a limited number of times.
> 7. If it is still not found, report "outcome unknown" and do not claim success.
>
> **3. No.** All five valves must work: `0.9 × 0.9 × 0.9 × 0.9 × 0.9 = 0.59049`, about 59%.
>
> If all the valves depend on one pump, their failures are no longer independent. Model the pump once, then model each valve's own failures.
>
> **The big idea:** each check answers a different question. Can I read it? Is it shaped correctly? Is the content acceptable? Is this action allowed now? Did it happen?
