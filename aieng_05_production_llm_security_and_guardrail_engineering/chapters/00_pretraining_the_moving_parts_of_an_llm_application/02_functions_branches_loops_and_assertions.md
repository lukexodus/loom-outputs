## Functions, Branches, Loops, and Assertions

### Advance Organizer

**Goal.** By the end you can write a Python function that filters records, trace it by hand, and write a check that fails when the function returns the wrong ones.

**Why this matters for security.** Suppose a program is about to hand notes to an AI model so it can answer a question from someone on the Blue team:

```python
notes = [
    {"id": 1, "team": "blue", "text": "Launch is Friday."},
    {"id": 2, "team": "red",  "text": "The bonus list is in drawer 4."},
    {"id": 3, "team": "blue", "text": "Order more badges."},
]
```

If the program hands over all three with the written instruction "only use Blue notes", the Red note is still in front of the model. A request in English does not remove anything. A **filter** is ordinary code that removes note 2 *before* the model sees it. This unit builds that filter and the check that shows whether it works. Larger attack traces and defensive designs come in later chapters.

**Refresher.** A *string* is text in quotes, a *list* is an ordered collection in `[ ]`, and a *dictionary* in `{ }` lets you look up a value by its key, so `note["team"]` gives that note's team.

**Terms you need first:**

| Term | Meaning |
| --- | --- |
| variable | a name that refers to a value, as `notes` does above |
| `=` | "make this name refer to this value" |
| `==` | "are these two values equal?" The answer is `True` or `False` |
| `kept.append(x)` | add `x` to the end of the list `kept` |
| `def` | start defining a named set of steps |
| indentation | the spaces at the start of a line, which Python uses to decide what belongs inside what |

**When to use this procedure:** whenever code must keep some items and drop others, and a wrong choice matters.

> [!question] Entry Prediction  
> This code is meant to return only Blue notes. Using `notes` from above, predict three things: what appears on screen, what `result` holds, and whether Python reports an error.
>
> 
>
```python
def notes_for_team(notes, team):
    kept = []
    for note in notes:
        if note["team"] == team:
            print(note["id"])
        kept.append(note)
    return kept

result = notes_for_team(notes, "blue")
```

> [!check]- Answer & Why
>
> - **Screen:** `1` then `3`.
> - **`result`:** all three notes, *including the Red one*.
> - **Error:** none.
>
> `kept.append(note)` is lined up with `if`, not placed inside it, so it happens for every note. The screen shows only Blue ids, which looks right, but the screen is not what the function hands back. Two beliefs fail here: "what I printed is what I returned" and "it ran without errors, so it is correct".

### Conceptual Why + Worked Example

#### Do it by hand first

Start with an empty pile. Pick up note 1: it is Blue, so put it on the pile. Pick up note 2: it is Red, so leave it. Pick up note 3: it is Blue, so put it on the pile. Hand the pile back.

That routine contains three of the four ideas:

| What you did | Name | Why it is needed |
| --- | --- | --- |
| Followed one reusable routine and handed back a result | **function** with a **return value** | Write the rule once, and give the rest of the program something to use |
| Did the same thing for each note | **loop** | The rule works for 3 notes or 3,000 |
| Kept the note only if it was Blue | **conditional branch** | Different items need different actions |

#### The code, annotated

```python
def notes_for_team(notes, team):    # FUNCTION: a name, plus two inputs
    kept = []                       # start empty: nothing gets in by default
    for note in notes:              # LOOP: `note` is each item in turn
        if note["team"] == team:    # BRANCH: runs the next line only if True
            kept.append(note)
    return kept                     # RETURN: hand the list back to the caller

result = notes_for_team(notes, "blue")   # CALL: run it and name what comes back
```

The names inside the parentheses on the `def` line are **parameters**: placeholders filled in when the function is called. Defining a function runs nothing. The steps run only when you **call** it.

Two placement decisions carry the logic:

- `kept = []` is *before* the loop. Inside the loop, it would empty the pile on every pass.
- `return kept` is lined up with `for`, so it happens *after* the loop. `return` ends the function immediately.

#### The same thing as a picture

```mermaid
flowchart TD
    A["Call the function with notes and 'blue'"] --> B["kept starts empty"]
    B --> C{"Loop: any note left?"}
    C -- "yes, take the next" --> D{"Branch: is its team 'blue'?"}
    D -- "True" --> E["Append note to kept"]
    D -- "False" --> C
    E --> C
    C -- "no" --> F["Return kept"]
    F --> G{"Assert: ids equal 1 and 3?"}
    G -- "True" --> H["Program continues silently"]
    G -- "False" --> I["Program stops with AssertionError"]
```

#### Trace it

To **trace** code is to follow it line by line, writing down what each name holds.

| Pass | `note["id"]` | `note["team"] == "blue"` | ids in `kept` afterward |
| --- | --- | --- | --- |
| before loop | none | not tested | `[]` |
| 1 | 1 | `True` | `[1]` |
| 2 | 2 | `False` | `[1]` |
| 3 | 3 | `True` | `[1, 3]` |

#### Printing is not returning

`print` shows text on the screen for a person. `return` gives a value to the code that called the function.

```python
def count_a(notes):
    print(len(notes))     # len(...) counts the items

def count_b(notes):
    return len(notes)

x = count_a(notes)        # screen shows 3
y = count_b(notes)        # screen shows nothing
print(x)                  # None
print(y)                  # 3
```

A function that reaches its end without returning a value gives back `None`, Python's value for "nothing here". So `x` holds nothing, even though you saw a `3`.

#### The fourth idea: the assertion

An **assertion** states something that must be true. `assert condition, message` does nothing if the condition is `True`. If it is `False`, the program stops with an `AssertionError` showing your message.

```python
def ids_of(records):
    ids = []
    for record in records:
        ids.append(record["id"])
    return ids

result = notes_for_team(notes, "blue")
ids = ids_of(result)
assert ids == [1, 3], f"wrong notes returned: {ids}"
print("check passed")
```

- **Why compare ids?** They are short and identify exactly which notes came back.
- **Why the exact list `[1, 3]`?** It fails if a note is extra *or* missing.
- **What is `f"...{ids}"`?** A string that inserts the value of `ids` where the braces are.
- **Where does `[1, 3]` come from?** From your reading of the data, decided by hand. Do not copy it from the function's own output, or you only confirm that the code does what it does.

Save the data and code in a file named `notes.py` and run `python3 notes.py`. You should see `check passed`.

**Now make the check fail.** Replace the function with the broken one from the Entry Prediction and run again. You get:

```
AssertionError: wrong notes returned: [1, 2, 3]
```

A check you have never seen fail might be unable to fail.

### Faded Example

New rule: return Blue notes that are **not drafts**. Two new words: `and` is `True` only when both sides are `True`, and `not` flips `True` to `False` and back.

```python
notes = [
    {"id": 1, "team": "blue", "draft": False},
    {"id": 2, "team": "red",  "draft": False},
    {"id": 3, "team": "blue", "draft": True},
    {"id": 4, "team": "blue", "draft": False},
]
```

> [!question] Fill in blanks A to D
>
> 
>
```python
def finished_notes_for_team(notes, team):
    kept = []
    for note in ____A____:
        if ____B____:
            kept.append(note)
    ____C____

result = finished_notes_for_team(notes, "blue")
assert ____D____
```
>
> Decide D by reading the data *before* you work out B.

> [!check]- Answer & Why
>
> 
>
```python
def finished_notes_for_team(notes, team):
    kept = []
    for note in notes:                                      # A
        if note["team"] == team and not note["draft"]:      # B
            kept.append(note)
    return kept                                             # C

result = finished_notes_for_team(notes, "blue")
assert ids_of(result) == [1, 4]                             # D
```
>
> - **A:** the loop visits each item of the list that was passed in.
> - **B:** both conditions must hold. With `or`, note 2 (finished but Red) and note 3 (Blue but draft) would get in.
> - **C:** `return`, lined up with `for`, so every note is examined first.
> - **D:** an exact expected list. The data includes one note that fails *only* the team rule and one that fails *only* the draft rule, so each rule is tested on its own.
>
> Keep `ids_of` from the worked example in the same file.

### Boundary Conditions & Failure Modes

#### Code that runs but is wrong

| Mistake | What happens | Fix |
| --- | --- | --- |
| `return kept` indented inside the loop | Returns after the first note: you get `[1]`, not `[1, 3]` | Line `return` up with `for` |
| Team stored as `"Blue"`, asked for `"blue"` | The note is silently dropped, since `==` is case-sensitive | Settle on one spelling and test for it |
| Removing unwanted items from the list you are looping over | Items get skipped, so a Red note can survive | Build a new `kept` list |
| Test data contains no Red note | A function that returns everything passes | Include items that **must be rejected** |
| Checking only "every returned note is Blue" | An empty result passes, because there is nothing to check | Compare with the exact expected list |

#### Missing information

`note["team"]` stops with an error if a note has no `"team"` key. The alternative `note.get("team")` gives `None` instead of stopping. That creates a trap: if `team` is also `None`, then `None == None` is `True`, and every unlabeled note is returned. Refuse that case with an early branch at the top of the function:

```python
    if team is None:      # "is None" asks: is there no value here?
        return []
```

When unsure, this filter should return *less*, not everything.

#### `assert` is a test, not a guard

Running `python3 -O notes.py` (capital letter O, "optimize") **removes every `assert`**. Use `assert` to test your code. Use `if` to enforce a rule while the program runs.

Also write `assert condition, message` without parentheses around the pair. `assert (condition, message)` tests a two-item group that always counts as true, so it can never fail. Recent Python versions warn about this.

#### What this filter cannot do

- It trusts the `team` value it is given. If the person asking can choose it, they can choose `"red"`.
- It checks each note's label, not its text. A Blue note containing instructions meant to steer the model still gets through.
- A passing assertion covers only the inputs you tried.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: write it from nothing  
> Each document is a dictionary with `"id"`, `"team"`, and `"status"` (either `"approved"` or `"pending"`). Without looking back:
>
> 1. Write `shareable_ids(docs, team)`, which **returns the ids** of that team's approved documents.
> 2. Invent test data that would expose a team leak and an unapproved leak.
> 3. Write one assertion for `"blue"` and one for a team with no documents.

> [!check]- Answer & Why
>
> 
>
```python
def shareable_ids(docs, team):
    ids = []
    for doc in docs:
        if doc["team"] == team and doc["status"] == "approved":
            ids.append(doc["id"])
    return ids

docs = [
    {"id": 10, "team": "blue", "status": "approved"},
    {"id": 11, "team": "red",  "status": "approved"},
    {"id": 12, "team": "blue", "status": "pending"},
    {"id": 13, "team": "blue", "status": "approved"},
]

assert shareable_ids(docs, "blue") == [10, 13]
assert shareable_ids(docs, "green") == []
```
>
> Document 11 exposes a missing team rule, and document 12 exposes a missing status rule. Document 13 sits last, so an early `return` would be caught. The `"green"` check confirms that no match means nothing returned. Your names and data can differ, as long as each of those mistakes would make an assertion fail.

> [!question] Problem 2: transfer to a new case  
> A classmate's function should list students cleared for a school trip. Each needs a signed form **and** a paid fee. Their check passes, so they call it correct.
>
> 
>
```python
def cleared(students):
    names = []
    for s in students:
        if s["signed"] or s["paid"]:
            names.append(s["name"])
    return names

students = [
    {"name": "Ana", "signed": True,  "paid": True},
    {"name": "Ben", "signed": False, "paid": False},
]
assert cleared(students) == ["Ana"]
```
>
> Is it correct? If not, why did the check pass, what test data would expose the problem, and what is the fix?

> [!check]- Answer & Why  
> It is **wrong**: `or` clears anyone who has done *either* step. The check passed because Ana meets both conditions and Ben meets neither, and for those two cases `or` and `and` give the same answer.
>
> Add the two mixed cases:
>
> 
>
```python
students.append({"name": "Cai", "signed": False, "paid": True})
students.append({"name": "Dee", "signed": True,  "paid": False})
assert cleared(students) == ["Ana"]
```
>
> The old function returns `["Ana", "Cai", "Dee"]`, so the assertion now fails. Changing `or` to `and` makes it pass. The lesson carries to any filter with two rules: test items that pass one rule and fail the other.

### Retention Anchors

**Decision triggers**

- Need to reuse a rule and use its result? Write a **function** that `return`s.
- Need to examine every item? Use a **loop**.
- Need to keep some and drop others? Use a **branch**.
- Need proof the result is what you expected? **Assert** the exact answer.

**Invariants (things that should always hold)**

- The result starts empty, and an item gets in only by passing the rule.
- `return` comes after the loop has seen everything.
- Test data contains items that must be kept *and* items that must be rejected.

**Error traps**

- Seeing it printed does not mean it was returned.
- No error does not mean correct.
- A passing check means little if it could never have failed.
- An instruction to a model is not a filter.

**Next:** requests, URLs, and logs, which show how text leaves a machine.
