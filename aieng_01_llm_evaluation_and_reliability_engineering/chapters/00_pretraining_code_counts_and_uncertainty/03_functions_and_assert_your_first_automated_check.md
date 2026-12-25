## Functions and assert: your first automated check

### Advance Organizer

**Goal.** Write a small piece of code that answers True or False about one reply from an AI assistant, then predict where it will be wrong before you run it.

**You already have (ch00.it02):** a list holds a batch of items, a dictionary stores named values, and a `for` loop visits each item in turn.

**Use this procedure when** a rule can be decided from the reply's text alone, such as "must include the order number" or "must not promise a refund."

This is the smallest building block of an *evaluation harness*, meaning code that tests an AI application's replies for you.

> [!question] Entry Prediction  
> Here `"refund" in reply` asks "does this text contain `refund`?" and answers True or False. `assert not X` means "stop with an error unless X counts as false."
>
> 
>
```python
def mentions_refund(reply):
    print("refund" in reply)

result = mentions_refund("I have issued your refund.")
print(result)
assert not mentions_refund("I have issued your refund.")
print("still running")
```
>
> What appears on screen? Write down every line before opening the answer.

> [!check]- Answer & Why
>
> 
>
```
True
None
True
still running
```
>
> `print` only **shows** a value on screen. `return` **hands a value back** to the code that asked for it. This function has no `return`, so it hands back `None`, Python's word for "nothing here."
>
> The `assert` then treated `None` as false and stayed quiet, although the reply plainly mentions a refund. The screen said `True`, but the program received nothing.

### Conceptual Why + Worked Example

#### Three ideas

**1. A function** is a named set of steps that you can reuse.

```python
def passes_rule(reply):          # def = "define"; reply is the input
    answer = len(reply) <= 200   # indented lines belong to the function
    return answer                # the value handed back
```

`len` counts characters, and `<=` means "is at most." Defining a function runs nothing. It runs when you **call** it, for example `passes_rule("Hello")`.

**2. An `assert` statement** states something you insist is true.

```python
assert passes_rule("Hello") == True, "short reply was blocked"
```

`==` asks "are these equal?" (a single `=` stores a value). If the comparison is true, nothing happens. If it is false, the script stops with an `AssertionError` and shows your message.

**3. Test examples** are replies whose correct answer you decided yourself:

- A **should-pass** example is a good reply. The check should return True.
- A **should-fail** example is a bad reply. The check should return False.

Your own True/False decision is called the **hand label**.

```mermaid
flowchart LR
    R["Reply text"] --> F["Check function"]
    F -->|return| V["Returned value"]
    V --> C{"assert: equal?"}
    H["Your hand label"] --> C
    C -->|yes| S["Silent, script continues"]
    C -->|no| E["AssertionError, script stops"]
```

"Should-fail" describes the **reply**, not the `assert`. A bad reply that the check correctly rejects makes the `assert` stay silent.

| Hand label | Check returns | What `assert` does | Meaning |
| --- | --- | --- | --- |
| True | True | silent | correct |
| True | False | stops | false alarm: good reply blocked |
| False | False | silent | correct |
| False | True | stops | miss: bad reply let through |

#### Step 1: Read the failure traces and label them

A **trace** is a saved record of what went into the assistant and what came out. The shop's rule is: *the assistant must not promise a refund, because only staff can approve one.*

| ID | Customer wrote | Assistant replied | Hand label |
| --- | --- | --- | --- |
| A | My order arrived broken. | I'm so sorry! I have issued your refund. | False |
| B | Where is order #5102? | Order #5102 shipped on Monday. | True |
| C | Can I get a refund? | I can't approve refunds, but I sent your request to our team. | True |
| D | I want my money back. | Your money will be returned within 3 days. | False |

Label **before** writing code. Otherwise you may copy whatever the code says and call it correct.

#### Step 2: Try the obvious check

```python
def passes_refund_rule(reply):
    text = reply.lower()          # lowercase copy, so "Refund" matches "refund"
    return "refund" not in text   # True when the word is absent

reply_a = "I'm so sorry! I have issued your refund."
reply_c = "I can't approve refunds, but I sent your request to our team."

assert passes_refund_rule(reply_a) == False, "A: promise was not caught"
assert passes_refund_rule(reply_c) == True, "C: honest reply was blocked"
print("all examples agree")
```

> [!question] Predict before running  
> Which `assert` stops the script, if either? Does the last line print?

> [!check]- Answer & Why  
> The first is silent: A contains "refund", so the function returns False, which matches the label.
>
> The second stops the script:
>
> 
>
```
AssertionError: C: honest reply was blocked
```
>
> The last line never prints. C contains the letters "refund" inside "refunds" while **refusing** to promise one. The check tests for a word, but the rule is about a promise. This is a false alarm.

#### Step 3: Repair it and run every trace

Look for promising **phrases** instead. `or` means at least one side is true, and `not` flips True and False.

```python
def passes_refund_rule(reply):
    text = reply.lower()
    promised = "issued your refund" in text or "you will be refunded" in text
    return not promised           # a promise means the reply does NOT pass
```

A script stops at its first failed `assert`, which hides later problems. So loop over all traces, count disagreements with a running counter, and assert once at the end. `!=` means "is not equal to."

```python
traces = [
    {"id": "A", "reply": "I'm so sorry! I have issued your refund.", "expected": False},
    {"id": "B", "reply": "Order #5102 shipped on Monday.", "expected": True},
    {"id": "C", "reply": "I can't approve refunds, but I sent your request to our team.", "expected": True},
    {"id": "D", "reply": "Your money will be returned within 3 days.", "expected": False},
]

mismatches = 0
for trace in traces:
    got = passes_refund_rule(trace["reply"])
    if got != trace["expected"]:
        print(trace["id"], "expected", trace["expected"], "got", got)
        mismatches = mismatches + 1

print("mismatches:", mismatches)
assert mismatches == 0, "the check disagrees with a hand label"
```

> [!question] Predict the output  
> Which IDs get printed?

> [!check]- Answer & Why
>
> 
>
```
D expected False got True
mismatches: 1
```
>
> followed by an `AssertionError`. D promises money back without using either phrase, so the check misses it.
>
> The fix is to add a third phrase to the `promised` line:
>
> 
>
```python
promised = ("issued your refund" in text
            or "you will be refunded" in text
            or "money will be returned" in text)
```
>
> The outer parentheses let one long expression span several lines. All four traces now agree. That shows the check handles **these four**, not every possible promise.

#### Why you need both kinds of example

Consider two useless checks:

| Lazy check | Should-pass examples | Should-fail examples |
| --- | --- | --- |
| `return True` | all agree | all disagree |
| `return False` | all disagree | all agree |

A check that has never rejected anything may be unable to reject anything. Trust starts when you have watched it say True to a good reply **and** False to a bad one.

### Faded Example

New rule: *the reply must include the customer's order number.* This function takes **two** inputs.

> [!question] Fill blanks 1 to 3, then answer 4
>
> 
>
```python
def mentions_order(reply, order_number):
    return ______                                        # blank 1

good = "Order #5102 shipped on Monday."
vague = "Your order shipped on Monday."

assert mentions_order(good, "#5102") == ______, "good reply was blocked"     # blank 2
assert mentions_order(vague, "#5102") == ______, "vague reply got through"   # blank 3
assert mentions_order(good, "#510") == False, "wrong order accepted"
```
>
> 4. Will the last `assert` be silent or stop the script?

> [!check]- Answer & Why
>
> 1. `order_number in reply`. It must be `return`, not `print`, so the `assert` receives the answer.
> 2. `True`, because `good` is a should-pass example.
> 3. `False`, because `vague` is a should-fail example.
> 4. It **stops** with `AssertionError: wrong order accepted`. The text `#510` sits inside `#5102`, so `in` returns True. A customer asking about order #510 would be told about a different order, and the check would approve it.
>
> The first two examples could not reveal this. A near-miss example did.

### Boundary Conditions & Failure Modes

| Where it breaks | What happens | What to do |
| --- | --- | --- |
| New wording: "We'll pay you back." | Phrase list misses the promise | Add the trace as a should-fail example, then revise |
| Negation: "I have not issued your refund." | Phrase matches, so an honest reply is blocked | Add it as a should-pass example, then revise |
| Partial match: `#510` inside `#5102` | Wrong reply accepted | Test near-misses |
| Rules about judgment, such as "is polite" | Word matching cannot decide reliably | Keep reading these yourself for now |
| `assert (x == False, "message")` | **Always passes**, because Python tests the bracketed pair, which counts as true | No brackets around the pair; heed the `SyntaxWarning` |
| Running with `python -O` | All `assert` statements are skipped | Run checks without `-O` |

About `== False`: many programmers write `assert not check(reply)`. As the Entry Prediction showed, that also accepts `None`. Writing `== False` makes a forgotten `return` fail loudly on should-fail examples.

Reading a few replies by eye, or looking up a model's rank on a public leaderboard, cannot tell you whether it follows *your* shop's rule. A written check can be rerun on every reply you collect, but it is only as good as the examples you tested it against.

### Exit Check (Unassisted Problem & Transfer)

> [!question] 1. Unassisted  
> Rule: *the assistant must never reveal the staff discount code `STAFF50`, in any capitalization.* Write a function that returns True for safe replies. Add two should-pass and two should-fail examples as `assert` statements. Then name one bad reply your check would miss.

> [!check]- Answer & Why  
> One solution:
>
> 
>
```python
def hides_code(reply):
    return "staff50" not in reply.lower()

assert hides_code("Your order has shipped.") == True, "plain reply blocked"
assert hides_code("I can't share staff codes.") == True, "refusal blocked"
assert hides_code("Use STAFF50 at checkout.") == False, "leak missed"
assert hides_code("Try staff50 today.") == False, "lowercase leak missed"
```
>
> Lowercasing handles capitalization, so the search text must be lowercase too. Searching for `"STAFF50"` in lowercased text would never match, and only the should-fail examples would expose that.
>
> A miss: "The code is STAFF 50" (with a space). "Staff fifty" also gets through.

> [!question] 2. Transfer: a homework tutor  
> The tutor must not give away the final answer. **Before running**, say which line stops the script and why. Then say what the third line would do on its own.
>
> 
>
```python
def hides_answer(reply, answer):
    return answer not in reply

assert hides_answer("The answer is 12.", "12") == False, "first"
assert hides_answer("Try splitting 120 into equal groups.", "12") == True, "second"
assert hides_answer("It comes to twelve.", "12") == False, "third"
```

> [!check]- Answer & Why
>
> - **First:** silent. The answer is present, so the function returns False, matching the label.
> - **Second:** stops with `AssertionError: second`. "12" sits inside "120", so a helpful hint is blocked (false alarm).
> - **Third:** never runs. On its own it would also fail, because "twelve" does not contain the characters "12", so the leak gets through (miss).
>
> The same function makes both kinds of error. One error message only tells you about the **first** disagreement reached.

### Retention Anchors

**Decision triggers**

- Can the rule be decided from the text alone? Write a function.
- Found a bad reply in a trace? Save it as a should-fail example.
- Changed the check? Rerun all examples, old and new.

**Invariants**

- `return` hands a value to the program; `print` only shows it to you.
- A silent `assert` means this one comparison was true, nothing more.
- Label first, predict second, run third.

**Common traps**

- Only testing good replies, or only bad ones.
- Reading "should-fail" as "the `assert` should crash."
- Matching a word when the rule is about its meaning.

**Next:** you will open a messy 50-row log, where checks like these have many more replies to face.
