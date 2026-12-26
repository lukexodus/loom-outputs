## Context-Free Grammar Notation: Rules That Nest

### Advance Organizer

A script asks a model for folder data as JSON and wants to save it in a database. The reply is only text. Before saving, the script runs a quick check that the brackets balance by counting them.

```python
import json

def counts_match(text):
    return (text.count("[") == text.count("]")
            and text.count("{") == text.count("}"))

reply = '{"tags": [1, {"id": 0]}}'   # hand-made stand-in for a model reply
print(counts_match(reply))
data = json.loads(reply)
```

```text
True
JSONDecodeError: Expecting ',' delimiter: line 1 column 22 (char 21)
```

The check approved text that Python's JSON reader rejects. The counts were right, but the **order** was wrong.

**Where this fits:**

- **JSON Schema** (ch00.it05) states what shape a JSON value must have.
- **Finite-state machines** (ch00.it07) state which moves are legal from each state.
- **This unit** asks an earlier question: how do you write down which texts are JSON at all, when values can sit inside values without a fixed limit?

Later in the course, rules like these help restrict what a model may write.

### Entry Prediction

> [!question] Commit before reading on  
> A teammate replaces counting with a state table. It has states for "0 brackets open", "1 open", "2 open", and so on.
>
> 1. Can some number of states make this work for **every** JSON text?
> 2. If not, what extra thing must the program remember?

> [!check]- Answer & Why
>
> 1. No. Any table you finish writing has a last depth it can count to, and input can always go one level deeper.
> 2. It must remember **which brackets are still open, in order**. A list that grows with the input can do that. A fixed set of states cannot.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: folders inside folders

A folder can hold files and other folders, which can hold more folders. JSON arrays behave the same way: `[0]`, `[[0]]`, `[[[0]]]`. You cannot list every legal shape, but you can describe how to **build** any of them.

#### Representational: a rulebook for Mini-JSON

**Mini-JSON** is a deliberately small slice of JSON, made for this unit. It allows no spaces and only a few values.

```text
value  ::= '0' | '1' | string | array | object
string ::= '"id"' | '"tags"'
array  ::= '[' ']' | '[' items ']'
items  ::= value | value ',' items
object ::= '{' '}' | '{' pairs '}'
pairs  ::= pair | pair ',' pairs
pair   ::= string ':' value
```

How to read it:

- Each line is a **production rule**: "the name on the left may be replaced by the right side."
- `::=` means "may be replaced by".
- `|` separates **alternatives**. You pick exactly one.
- An unquoted word such as `items` is a **rule name** and still needs replacing. Textbooks call it a *nonterminal*.
- A quoted piece such as `'['` is a **literal**, text that appears as written. Textbooks call it a *terminal symbol*. This is unrelated to a *terminal state* in ch00.it07.

A set of rules like this is a **context-free grammar**. "Context-free" means a rule name may be replaced using its rules no matter what text surrounds it.

#### Worked example: build `[1,[0]]`

Start at `value`. Replace one rule name at a time, leftmost first, until only literals remain. This sequence is called a **derivation**.

| # | Text so far | Replacement | Why this choice |
| --- | --- | --- | --- |
| 1 | `value` | start | The goal is one JSON value |
| 2 | `array` | value → array | The target begins with `[` |
| 3 | `[ items ]` | array → `[ items ]` | The array is not empty |
| 4 | `[ value , items ]` | items → `value , items` | More than one element is needed |
| 5 | `[ 1 , items ]` | value → `1` | The first element is `1` |
| 6 | `[ 1 , value ]` | items → value | Only one element remains |
| 7 | `[ 1 , array ]` | value → array | The second element is an array |
| 8 | `[ 1 , [ items ] ]` | array → `[ items ]` | That array is not empty |
| 9 | `[ 1 , [ value ] ]` | items → value | It holds one element |
| 10 | `[ 1 , [ 0 ] ]` | value → `0` | Only literals remain, so stop |

The spaces in the table are only for reading. The same derivation drawn as a tree shows each inner array sitting wholly inside the outer one:

```mermaid
flowchart TD
    v1["value"] --> a1["array"]
    a1 --> o1["["]
    a1 --> i1["items"]
    a1 --> c1["]"]
    i1 --> v2["value"]
    i1 --> com[","]
    i1 --> i2["items"]
    v2 --> one["1"]
    i2 --> v3["value"]
    v3 --> a2["array"]
    a2 --> o2["["]
    a2 --> i3["items"]
    a2 --> c2["]"]
    i3 --> v4["value"]
    v4 --> zero["0"]
```

#### Faded example: finish `{"id":[]}`

> [!question] Fill in rows 7 and 8
>
| # | Text so far | Replacement |
| --- | --- | --- |
| 1 | `value` | start |
| 2 | `object` | value → object |
| 3 | `{ pairs }` | object → `{ pairs }` |
| 4 | `{ pair }` | pairs → pair |
| 5 | `{ string : value }` | pair → `string : value` |
| 6 | `{ "id" : value }` | string → `"id"` |
| 7 | ? | ? |
| 8 | ? | ? |

> [!check]- Answer & Why
>
> - Row 7 is `{ "id" : array }`, using value → array, because the member's value begins with `[`.
> - Row 8 is `{ "id" : [ ] }`, using array → `[ ]`. Choosing `[ items ]` would force at least one element, because every `items` alternative contains a `value`.

#### Abstract: the invariant

> A text belongs to the grammar **if and only if** some derivation from the start name produces exactly that text.

### First-Principles Mechanism & Misconceptions

#### Why nesting works: recursive rules

A rule is **recursive** when expanding it can lead back to the same name. Mini-JSON does this in two ways:

- **Directly:** `items` contains `items`, which gives lists of any length.
- **Indirectly:** `value` leads to `array`, then `items`, then `value` again, which gives any depth.

```mermaid
flowchart LR
    V["value"] --> A["array"]
    A --> I["items"]
    I --> V
    I --> I
    V -->|exit| L["0, 1 or a string"]
    A -->|exit| E["empty array"]
```

The **exits** matter as much as the loops. Without an alternative that stops, a derivation could never finish. Your recursive validation walk works the same way: it calls itself on nested values and stops at plain ones.

The real JSON standard, [RFC 8259](https://www.rfc-editor.org/rfc/rfc8259.txt), uses a fuller notation. It writes an array as optional values with repeated comma-separated values between square brackets. It handles list length with a repetition mark, while depth still comes from a value being allowed to be an array. [rfc-editor](https://www.rfc-editor.org/rfc/rfc8259.txt)

#### Misconception: "A fixed pattern or state table can check any depth"

Here is a table for arrays only, with no commas or numbers. It starts in `D0` and accepts if the input ends in `D0`.

| State | on `[` | on `]` |
| --- | --- | --- |
| D0 | D1 | REJECT |
| D1 | D2 | D0 |
| D2 | REJECT | D1 |
| REJECT | REJECT | REJECT |

> [!question] Predict  
> What does the table say about `[[[]]]` (valid) and `[[[]]` (one `]` missing)? Then suppose `D2` on `[` is changed to stay in `D2`. What happens to each?

> [!check]- Answer & Why
>
| Table | `[[[]]]` | `[[[]]` |
| --- | --- | --- |
| Original | rejects (wrong) | rejects (right, by luck) |
| `D2` stays in `D2` | rejects (wrong) | **accepts (wrong)** |
>
> In the changed table, the states for `[[[]]` run D0, D1, D2, D2, D1, D0. The third `[` left no record, so one closing bracket is never missed.

**Refute it for any table size.** Suppose a table has $N$ states. Consider the $N+1$ beginnings with depth 0, 1, 2, and so on up to $N$ open brackets.

1. There are more beginnings than states, so two different depths, $i$ and $j$, end in the **same state**.
2. The next state depends only on the current state and the next character.
3. So after adding $i$ closing brackets to both, the table is again in one shared state.
4. But depth $i$ should now be accepted, and depth $j$ rejected. At least one answer is wrong.

A "fixed pattern" in the textbook sense (a regular expression) has the same limit, since it describes the same languages as finite-state machines. A standard [university proof](https://www.maths.tcd.ie/~stalker/22C00/lecture_29.pdf) shows that balanced parentheses cannot be described this way. [maths.tcd.ie](https://www.maths.tcd.ie/~stalker/22C00/lecture_29.pdf)

#### Repair: add a stack

A **stack** is a list where you add and remove only at the end, so the last item in is the first out. In Python, `append` adds and `pop` removes the last item.

The last bracket opened must be the first one closed, which is exactly a stack's order.

```python
PAIRS = {"]": "[", "}": "{"}

def brackets_match(text):
    stack = []
    for ch in text:
        if ch in "[{":
            stack.append(ch)
        elif ch in PAIRS:
            if not stack or stack.pop() != PAIRS[ch]:
                return False
    return not stack
```

Walking through the opening failure, `{"tags": [1, {"id": 0]}}`:

| Read | Action | Stack after (top on right) |
| --- | --- | --- |
| `{` | push | `{` |
| `[` | push | `{ [` |
| `{` | push | `{ [ {` |
| `]` | top is `{`, but `]` needs `[` | **reject** |

The final `return not stack` also matters. A reply cut off by a length limit, such as `[1,[0]`, leaves a bracket on the stack.

#### Boundary conditions

- **A depth limit changes the answer.** With a maximum depth, a large enough table can track it. The standard lets implementations limit how deeply values nest. The proof above is about unlimited depth. [rfc-editor](https://www.rfc-editor.org/rfc/rfc8259.txt)
- **One bracket type needs only a counter** that rises and falls and never goes below zero. The counter can grow, so it is not a fixed set of states. With two types, separate counters lose the order, as in `[{]}`.
- **Real memory is finite.** On CPython 3.12.3, `json.loads` handled 1,000 nested arrays in my run but raised `RecursionError` at 100,000.
- **Brackets inside strings are ordinary text.** `{"id":"]"}` is valid JSON, but `brackets_match` returns `False`.
- **Some regular-expression libraries add recursion**, which goes beyond the textbook definition. `[Unverified]` PCRE2 is one example; I did not check its documentation for this unit.
- **Grammar is not schema.** `{"id":[]}` is valid JSON, yet a schema may require `id` to be a number.

### Contrasting Cases

| Input | Counting check | Stack check | In Mini-JSON? | What it shows |
| --- | --- | --- | --- | --- |
| `[1,[0]]` | pass | pass | yes | Nesting done correctly |
| `{"tags":["id",[]]}` | pass | pass | yes | Mixed nesting done correctly |
| `{"tags":[1,{"id":0]}}` | pass | fail | no | Counts ignore order |
| `[1,[0]` | fail | fail | no | Something is left open |
| `[1 1]` | pass | pass | **no** | **Non-example:** matching brackets is not enough |

The stack solves **matching**. It does not check commas, colons, or keys. A full checker must follow all the grammar's rules.

### Exit Check (Unassisted Production)

Answer on paper before opening any block.

> [!question] 1. Mechanism recall  
> A teammate's table has 50 states and "surely covers real data". Explain why it cannot handle unlimited depth, and describe the pair of inputs that exposes it.

> [!check]- Answer & Why  
> Take the 51 beginnings with 0 to 50 open brackets. Two of them, with depths $i < j$, must land in the same state. Now add $i$ closing brackets to each. The first should be accepted and the second rejected, but the table ends in the same state for both, so it gives the same answer.
>
> It may still be adequate **if** you enforce a depth limit. That is a different claim from handling any depth.

> [!question] 2. Discrimination  
> For each input, give the result of `brackets_match` and say whether Mini-JSON can produce it: `{"tags":[1,[0]}`, `[0,]`, `{"a":[{}]]`.

> [!check]- Answer & Why
>
| Input | `brackets_match` | Mini-JSON | Why |
| --- | --- | --- | --- |
| `{"tags":[1,[0]}` | `False` | no | `}` arrives while `[` is on top |
| `[0,]` | `True` | no | After `,` there must be `items`, which needs a value |
| `{"a":[{}]]` | `False` | no | The last `]` arrives while `{` is on top. Also, `"a"` is not a Mini-JSON string |

> [!question] 3. Novel transfer  
> A records search accepts `paid`, `new`, or `old`. Two filters can be joined with `AND` or `OR`, and every join has its own parentheses.
>
> 1. Write the production rules.
> 2. Derive `(paid AND (new OR old))`.
> 3. Is `(paid AND new OR old)` allowed?
> 4. What is on the stack just after reading `new`?

> [!check]- Answer & Why
>
> 
>
> ```text
> filter ::= 'paid' | 'new' | 'old'
| '(' filter 'AND' filter ')'
| '(' filter 'OR' filter ')'
> ```
>
> Derivation, leftmost name first:
>
> 1. `filter`
> 2. `( filter AND filter )`
> 3. `( paid AND filter )`
> 4. `( paid AND ( filter OR filter ) )`
> 5. `( paid AND ( new OR filter ) )`
> 6. `( paid AND ( new OR old ) )`
>
> `(paid AND new OR old)` is not allowed, because each pair of parentheses holds exactly one join. After reading `new`, the stack holds `( (`: two joins are still unfinished.

> [!question] 4. Spiral link to ch00.it07  
> `brackets_match` wrongly rejects `{"id":"]"}`. Fix the design using a state table **and** the stack. Assume strings contain no backslashes. Which part remembers what?

> [!check]- Answer & Why
>
| State | on `"` | on a bracket | on anything else |
| --- | --- | --- | --- |
| OUTSIDE | INSIDE | push, or pop and compare | stay |
| INSIDE | OUTSIDE | ignore and stay | stay |
>
> At the end, require state OUTSIDE and an empty stack.
>
> The **state** remembers whether you are inside a string, which has only two possibilities. The **stack** remembers the open brackets, which has no fixed limit. Real JSON also allows `\"` inside strings, so it needs a third state for "just saw a backslash".

### Retention Anchors

**Primitives**

- **Production rule:** a name may be replaced by one of its alternatives.
- **Recursive rule:** expansion can lead back to the same name.
- **Stack:** last in, first out.

**Causal edges**

- Recursive rules allow unlimited nesting.
- Unlimited nesting means unlimited unfinished brackets to remember.
- A fixed number of states forces two different depths into one state.
- A stack keeps both the depth and the order of bracket types.
- A recursive rule needs an exit alternative, or a derivation cannot finish.

**Refuted misconceptions**

- "Equal counts mean the brackets are right." Order matters.
- "More states will fix it." They only move the depth at which it breaks.
- "Matched brackets mean valid JSON." `[1 1]` passes the stack check and is not JSON.
