## Build a Grammar-Guided Generator

### Advance Organizer

Start with a failure. An agent must restock items 7 and 9, and the restock tool writes to a stock database. The model writes the tool call as text, and the harness parses it. This trace is illustrative.

```text
attempt 1  model    {"ids":[7,9}
           harness  parse error at char 11: expected ',' or ']'
attempt 2  model    {"ids":[7,9,]}     (error was fed back)
           harness  parse error: trailing comma
attempt 3  model    {"ids":[7,9}}
           harness  parse error at char 11: expected ',' or ']'
           attempt cap reached -> escalate to a human
```

The attempt cap stopped an endless loop, but the task still failed. Feeding the error back helps the model, yet it cannot stop the next illegal token. Asking the model to "check your JSON" only produces more text, which can also be wrong. A **token mask** removes illegal tokens before one is picked.

**Goal:** write, from a blank file, a generator whose text is always the legal start of a small JSON document. Such a legal start is called a **legal prefix**. Random numbers stand in for the model.

**What you bring:**

- **Finite-state machines:** a transition table says which next moves are legal in each state.
- **CFG token masking:** block the tokens the grammar forbids here, then rescale the remaining shares to total 1.
- **Also reused:** loops and error handling, and production rules that can nest.

**When this applies:** your code picks each token from the model's shares, and the required format can be written as grammar rules.

> [!question] Entry Prediction  
> The text so far is `{"ids":[7`. Values here can be whole numbers, arrays, or objects. The model offers these tokens and raw shares:
>
| Token | `]}` | `}]` | `]` | `5]` | `,}` |
| --- | --- | --- | --- | --- | --- |
| Raw share | 0.40 | 0.30 | 0.10 | 0.10 | 0.10 |
>
> Which tokens survive the mask, and what are their new shares?

> [!check]- Answer & Why  
> `]}`, `]`, and `5]` survive. Their raw shares total 0.60, so the new shares are about **0.67, 0.17, and 0.17**.
>
> - `]}` closes the array, then the object. Both characters are legal in that order.
> - `5]` turns 7 into 75, then closes the array.
> - `}]` fails at once because the innermost open bracket is `[`.
> - `,}` starts well, but `}` cannot follow that comma.
>
> Two shortcuts fail here. Assuming **one token equals one JSON symbol** keeps only `]` and throws away `]}`. Checking **only the first character** lets `,}` through and produces invalid text.

---

### Conceptual Why + Worked Example

First we build a generator for nested arrays of whole numbers, such as `[7,[0,12],[]]`.

```text
document -> array
array    -> "[" "]"  |  "[" value rest "]"
rest     -> (nothing)  |  "," value rest
value    -> number  |  array
number   -> "0"  |  (a digit 1-9, then any number of digits)
```

We choose an array as the outer value, so the document is finished when the outer bracket closes.

#### Idea 1: Grammar state

A **grammar state** is a short label for what the rules permit at this point in the text.

| State | Where we are | May come next |
| --- | --- | --- |
| `START` | nothing written | `[` |
| `OPEN_ARR` | just after `[` | value or `]` |
| `NEED_VALUE` | just after `,` | value only |
| `ZERO` | just after a leading `0` | `,` or `]` |
| `INT` | inside a number starting 1–9 | digit, `,`, or `]` |
| `AFTER_VALUE` | just after an inner `]` | `,` or `]` |
| `DONE` | outer array closed | end only |

`OPEN_ARR` and `NEED_VALUE` differ in one way: only the first allows `]`. That difference forbids `[1,]`. `ZERO` and `INT` differ so that `05`, which JSON rejects, cannot appear.

#### Idea 2: Push and pop for nesting

A state cannot say how many arrays are still open. The **stack** remembers that. Writing `[` **pushes** (adds) a mark onto the stack. Writing `]` **pops** (removes) the newest mark. If the stack is then empty, the document is done.

The state and stack together are our **position**. They hold everything needed to judge the next character.

#### Idea 3: Tokens that span several grammar symbols

The **vocabulary** is the list of all tokens the model can pick. A token is a piece of text, so it may hold several symbols, such as `],`. To judge it, walk its characters through the machine without committing anything. The token is legal only if **every** character is accepted.

Here is `],` tried from state `ZERO` with stack `[[`, so the text is `[[0`:

| Character | Result |
| --- | --- |
| `]` | pop: `AFTER_VALUE`, stack `[` |
| `,` | `NEED_VALUE`, stack `[` |

From stack `[` (text `[0`), the same token fails: `]` finishes the document, then `,` has nowhere to go. Legality depends on the state **and** the stack.

#### The loop

```mermaid
flowchart TD
    A["Position: state + stack"] --> B["Model stand-in: a random share per token"]
    B --> C["Walk each token from the position, without committing"]
    C --> D["Mask failures and rescale survivors"]
    D --> E["Draw one token"]
    E --> F["Record a trace row"]
    F --> G{"Is it the end token?"}
    G -- "no: commit token, new position" --> A
    G -- "yes" --> H["Return accepted text"]
```

#### Code, part 1: one character

Put the next four code blocks, in order, into `arrays.py`.

```python
import json
import random

DIGITS = "0123456789"
END = "<end>"                       # special token: "I am finished"
VOCAB = ["[", "]", ",", "0", "1", "7", "05", "[[", "]]", "[]", "],",
         ",[", "7]", ",]", "}", "Sure", END]     # includes junk on purpose

def step(state, stack, ch):
    """Return the new (state, stack), or None if ch is illegal here."""
    value_may_start = state in ("OPEN_ARR", "NEED_VALUE")
    value_just_ended = state in ("ZERO", "INT", "AFTER_VALUE")
    if ch == "[" and (value_may_start or state == "START"):
        return "OPEN_ARR", stack + "["                  # push
    if ch in DIGITS and value_may_start:
        return ("ZERO" if ch == "0" else "INT"), stack  # first digit
    if ch in DIGITS and state == "INT":
        return "INT", stack                             # later digits
    if ch == "," and value_just_ended:
        return "NEED_VALUE", stack
    if ch == "]" and (value_just_ended or state == "OPEN_ARR") and stack.endswith("["):
        stack = stack[:-1]                              # pop
        return ("AFTER_VALUE" if stack else "DONE"), stack
    return None                                         # everything else
```

**Why this shape:** the code lists only legal moves, so anything you forgot is rejected rather than allowed. The stack is a string. `stack + "["` builds a **new** string, so trying a token cannot damage the real stack.

#### Code, part 2: whole tokens

```python
def feed(state, stack, token):
    for ch in token:
        result = step(state, stack, ch)
        if result is None:
            return None              # one bad character rejects the token
        state, stack = result
    return state, stack

def is_legal(state, stack, token):
    if token == END:
        return state == "DONE"       # cannot quit halfway
    return feed(state, stack, token) is not None
```

#### Code, part 3: the bounded generator

A **seed** is a starting number for the random source. The same code and seed replay the same draws, so you can rerun a failure exactly.

```python
def generate(seed, vocab=VOCAB, max_steps=40):
    rng = random.Random(seed)
    state, stack, text, trace = "START", "", "", []
    for n in range(1, max_steps + 1):                   # step budget
        raw = {t: rng.random() for t in vocab}          # stand-in for the model
        kept = {t: s for t, s in raw.items() if is_legal(state, stack, t)}
        if not kept:
            return {"ok": False, "error": "dead_end", "text": text, "trace": trace}
        total = sum(kept.values())
        shares = {t: s / total for t, s in kept.items()}          # rescale
        token = rng.choices(list(shares), weights=list(shares.values()))[0]
        trace.append({"step": n, "state": state, "stack": stack,
                      "allowed": len(kept),
                      "blocked": round(1 - total / sum(raw.values()), 2),
                      "token": token})
        if token == END:
            return {"ok": True, "text": text, "trace": trace}
        state, stack = feed(state, stack, token)        # commit
        text += token
    return {"ok": False, "error": "step_budget", "text": text, "trace": trace}
```

Random shares are a harsh test: they favor junk as readily as good tokens. `blocked` records how much raw share the mask removed at each step.

#### Code, part 4: replay and check

To test a prefix, finish it in the simplest way and ask Python's JSON parser. If the prefix were illegal, adding more text would not rescue it.

```python
def completion(state, stack):
    filler = {"START": "[]", "NEED_VALUE": "0"}.get(state, "")
    return filler + "]" * len(stack)

def check(result):
    state, stack, text = "START", "", ""
    for row in result["trace"]:
        if row["token"] != END:
            state, stack = feed(state, stack, row["token"])
            text += row["token"]
        json.loads(text + completion(state, stack))     # raises if illegal
    if result["ok"]:
        json.loads(result["text"])

if __name__ == "__main__":
    finished = 0
    for seed in range(1000):
        r = generate(seed)
        check(r)
        finished += r["ok"]
    print("finished:", finished, "out of budget:", 1000 - finished)
```

Running it prints `finished: 981 out of budget: 19`, and no prefix fails the check.

#### Reading one trace

`generate(18)` produces `[[0],[]]`:

| Step | State | Stack | Allowed | Blocked | Token |
| --- | --- | --- | --- | --- | --- |
| 1 | `START` | empty | 3 | 0.89 | `[[` |
| 2 | `OPEN_ARR` | `[[` | 10 | 0.39 | `0` |
| 3 | `ZERO` | `[[` | 5 | 0.61 | `],` |
| 4 | `NEED_VALUE` | `[` | 7 | 0.60 | `[]` |
| 5 | `AFTER_VALUE` | `[` | 3 | 0.80 | `]` |
| 6 | `DONE` | empty | 1 | 0.90 | `<end>` |

**Why the guarantee holds:**

1. Text grows only by tokens accepted in full.
2. Every accepted position has a legal way to finish.
3. Every unfinished state accepts some single character in `VOCAB`, so the mask is never empty.

The guarantee comes from the mask, whatever shares the model supplies.

---

### Faded Example: Add Objects

Now allow objects such as `{"a":0,"id":[7]}`. Keys are one or more lowercase letters.

```text
document -> array  |  object
value    -> number  |  array  |  object
object   -> "{" "}"  |  "{" pair more "}"
pair     -> key ":" value
more     -> (nothing)  |  "," pair more
key      -> '"' letters '"'
```

New states: `OPEN_OBJ` (just after `{`), `NEED_KEY` (after a comma in an object), `KEY_FIRST`, `KEY_REST`, and `NEED_COLON`.

> [!question] Fill blanks A–D  
> Copy `arrays.py`, then replace `step` and `VOCAB` and add the other pieces.
>
> 
>
```python
LETTERS = "abcdefghijklmnopqrstuvwxyz"
VOCAB = ["{", "}", "[", "]", ",", ":", '"', "a", "id", "0", "1", "7", "05",
         '{"', '":', '":"', '",', '"}', "]}", "}]", "[[", "},", ",}", "Sure", END]

def pop(stack):
    stack = stack[:-1]
    return ("AFTER_VALUE" if stack else "DONE"), stack

def step(state, stack, ch):
    value_may_start = state in ("OPEN_ARR", "NEED_VALUE")
    value_just_ended = state in ("ZERO", "INT", "AFTER_VALUE")
    if ch == "[" and (value_may_start or state == "START"):
        return "OPEN_ARR", stack + "["
    if ch == "{" and (value_may_start or state == "START"):
        return ____A____
    if ch == '"' and state in ("OPEN_OBJ", "NEED_KEY"):
        return "KEY_FIRST", stack
    if ch in LETTERS and state in ("KEY_FIRST", "KEY_REST"):
        return "KEY_REST", stack
    if ch == '"' and state == "KEY_REST":
        return "NEED_COLON", stack
    if ch == ":" and state == "NEED_COLON":
        return ____B____
    if ch in DIGITS and value_may_start:
        return ("ZERO" if ch == "0" else "INT"), stack
    if ch in DIGITS and state == "INT":
        return "INT", stack
    if ch == "," and value_just_ended:
        return ____C____
    if ch == "]" and (value_just_ended or state == "OPEN_ARR") and stack.endswith("["):
        return pop(stack)
    if ch == "}" and ____D____:
        return pop(stack)
    return None

FILLER = {"START": "[]", "NEED_VALUE": "0", "NEED_KEY": '"a":0',
          "KEY_FIRST": 'a":0', "KEY_REST": '":0', "NEED_COLON": ":0"}

def completion(state, stack):
    closers = {"[": "]", "{": "}"}
    return FILLER.get(state, "") + "".join(closers[c] for c in reversed(stack))
```

> [!check]- Answer & Why
>
> - **A:** `"OPEN_OBJ", stack + "{"`. Push the kind of bracket, so the matching closer is known later.
> - **B:** `"NEED_VALUE", stack`. After a colon, a value is required, just as after a comma in an array.
> - **C:** `("NEED_KEY" if stack.endswith("{") else "NEED_VALUE"), stack`. The same comma leads to different places. The top of the stack decides.
> - **D:** `(value_just_ended or state == "OPEN_OBJ") and stack.endswith("{")`. It allows `{}` or closing after a value, and rejects `{"a":1,}`.
>
> Closers are added in **reverse** order because the newest bracket must close first.

---

### Boundary Conditions & Failure Modes

| What goes wrong | Why | What to do |
| --- | --- | --- |
| Testing tokens changes the real stack | A list stack changed with `append` or `pop` is shared between trials | Use a string, or copy the list for each trial |
| The budget runs out | A legal prefix is not a finished document | Return `ok: False` and never run the tool on that text |
| The mask is empty | The vocabulary lacks a needed piece | Include every needed character as its own token |
| `{"a":1,"a":2}` appears | Our rules never forbid repeated keys | The mask enforces only what `step` encodes; add a separate check |
| You receive only finished text | You cannot mask tokens you do not pick | Parse, validate, then act, with an attempt cap |
| Masking is slow | Each step walks every token | Reuse results for positions that allow it |

On cost: 50,000 tokens of about 4 characters each could mean up to 200,000 `step` calls for **one** generated token. Practical systems precompute and reuse much of this work.

**The mask guarantees format, not safety.** Suppose the text goes to a **tool server**, a separate program that runs actions, for example one built on the Model Context Protocol (MCP). Well-formed arguments can still be wrong. The server must still check whether this caller may only read or may also write. A lost reply followed by a retry can still write twice.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] 1. Build it from a blank file  
> Close the code above. Write a generator for nested arrays and objects in which values may also be **strings** of one or more lowercase letters, such as `{"sku":"ab","qty":[2,0]}`.
>
> Your program must:
>
> - use random shares and a vocabulary containing multi-character tokens;
> - allow the end token only on a complete document;
> - have a step budget, a typed result, and a trace;
> - replay 1,000 seeds and check every prefix.

> [!check]- Answer & Why  
> `generate`, `feed`, `is_legal`, and `check` stay the same. Keep the object version of `step` and add these branches before the final `return None`:
>
> 
>
```python
    if ch == '"' and value_may_start:
        return "STR_FIRST", stack
    if ch in LETTERS and state in ("STR_FIRST", "STR_REST"):
        return "STR_REST", stack
    if ch == '"' and state == "STR_REST":
        return "AFTER_VALUE", stack
```
>
> Add two completion entries:
>
> 
>
```python
FILLER.update({"STR_FIRST": 'a"', "STR_REST": '"'})
```
>
> Raise `max_steps` to 80, since documents are richer now.
>
> **Why new states?** Keys and string values look alike, but different things follow them. A key needs `:`, while a value needs `,` or a closer. Reusing `KEY_REST` would forget which one you are writing.
>
> With the vocabulary above and 80 steps, my run finished 903 of 1,000 seeds. The rest hit the budget, and every prefix passed. Your finish count will differ with another vocabulary or branch order, but your check must never fail.

> [!question] 2. Transfer: a new format  
> A read-only database filter has this grammar:
>
> 
>
```text
expr -> name  |  "(" expr "&" expr ")"
name -> "a"  |  "b"
```
>
> Each pair of parentheses needs **exactly two** parts.
>
> 1. What must the stack remember?
> 2. After the text `((a&b`, which of these tokens are legal: `)`, `)&`, `))`, `&a`, `b)`, `)&(`?

> [!check]- Answer & Why  
> **Stack:** each mark must record progress inside that pair of parentheses. Push `1` on `(`, meaning "on the first part". On `&`, replace the top `1` with `2`. Allow `)` only when the top is `2`, then pop.
>
> 
>
```python
def step(state, stack, ch):
    if ch == "(" and state == "NEED_EXPR":
        return "NEED_EXPR", stack + "1"
    if ch in "ab" and state == "NEED_EXPR":
        return ("AFTER_EXPR" if stack else "DONE"), stack
    if ch == "&" and state == "AFTER_EXPR" and stack.endswith("1"):
        return "NEED_EXPR", stack[:-1] + "2"
    if ch == ")" and state == "AFTER_EXPR" and stack.endswith("2"):
        stack = stack[:-1]
        return ("AFTER_EXPR" if stack else "DONE"), stack
    return None
```
>
> Start in `NEED_EXPR` with an empty stack. After `((a&b`, the state is `AFTER_EXPR` and the stack is `12`.
>
| Token | Legal? | Why |
| --- | --- | --- |
| `)` | yes | closes the inner pair |
| `)&` | yes | the outer pair now needs `&` |
| `))` | no | the outer pair has only one part |
| `&a` | no | the inner pair already used its `&` |
| `b)` | no | two names cannot sit side by side |
| `)&(` | yes | the second outer part may be a pair |
>
> The method carries over: states say what comes next, the stack remembers unfinished structure, and tokens are walked character by character.

---

### Retention Anchors

**Decision triggers**

- You pick the tokens and the format has strict rules: mask during generation.
- The same symbol leads to different next moves: check the stack or split the state.
- Brackets can nest: push on open, pop on close.

**Invariants** (facts that must always stay true)

- Committed text is always a legal prefix.
- A token passes only if all its characters pass.
- Trying a token never changes the real position.
- The end token passes only in `DONE`.
- Every loop has a step budget.

**Common traps**

- Treating one token as one JSON symbol.
- Checking only a token's first character.
- Treating "legal so far" as "finished".
- Treating "parses" as "safe to execute".

**Next:** which rules can a mask enforce when you start from a description of the data you want, and which can it not?
