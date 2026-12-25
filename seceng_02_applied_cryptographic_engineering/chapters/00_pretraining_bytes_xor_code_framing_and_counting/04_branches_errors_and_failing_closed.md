## Branches, Errors, and Failing Closed

### Advance Organizer

**Goal.** You will predict which lines run when a function receives bad input. You will also write functions that stop with an error, and hand back no data, whenever a check fails.

**Refresher (ch00.it03).** You wrote functions that take byte strings, loop over byte positions, and return a result, such as the XOR of two byte strings.

**When this procedure applies.** Use it whenever a function's result will be trusted by other code: unmasking stored data, reading a setting, or deciding whether to allow an action. All code here is Python 3.

> [!question] Entry Prediction  
> A door program compares a stored code with a typed code. `bytes.fromhex` turns hex text into bytes and reports an error if the text isn't valid hex. Read `try` / `except ValueError` as "attempt this; if that error happens, do the other thing instead."
>
> 
>
```python
def read_code(text):
    try:
        return bytes.fromhex(text)
    except ValueError:
        return b""          # "just return nothing"

def door_opens(stored_text, typed_text):
    return read_code(stored_text) == read_code(typed_text)
```
>
> The stored text has been damaged and now reads `"4f2g"` (`g` is not a hex digit). A person types nothing and presses Enter, so `typed_text` is `""`. Does the door open?

> [!check]- Answer & Why  
> **Yes. The door opens.**
>
> - `"4f2g"` is invalid, so `read_code` catches the error and returns `b""`.
> - `""` is *valid* hex for zero bytes, so it also gives `b""`.
> - `b"" == b""` is `True`.
>
> The fallback turned "I could not read the stored code" into "the stored code is empty." An empty value is still a value: it can be compared, saved, and passed along as if it were real.

### Conceptual Why + Worked Example

The door failed **open**: something went wrong and the action was still allowed. To **fail closed** means that when anything goes wrong, nothing is released and nothing is permitted. Picture a ticket gate that stays shut when it cannot read the ticket. You need two tools to build this.

#### Tool 1: a conditional check chooses a path

```python
if len(mask) != 4:
    print("wrong length")
```

The indented line runs only when the condition after `if` is true. `len` counts the bytes. The comparisons are `==` (equal), `!=` (not equal), `<` and `>`. A single `=` stores a value; a double `==` asks a question. The word `or` makes a condition true if either side is true.

#### Tool 2: raising an error stops the function

```python
if len(mask) != 4:
    raise ValueError("mask must be 4 bytes")
```

To **raise** an error is to stop the function on that line and report a problem. No later line in the function runs, and **no value is returned**. `ValueError` is Python's standard label for "this value is unacceptable."

The error travels to the **caller**, meaning the code that called the function. If no code deals with it, the program stops and prints an error report.

This is why raising beats returning `b""`. A returned value can be mistaken for data. A raised error cannot, because in `x = some_function()` the variable `x` never receives anything.

#### Handling an error

```python
try:
    ...   # lines that might raise
except ValueError:
    ...   # runs only if a ValueError was raised above
...       # execution continues here after either route
```

When an error is raised inside `try`, Python **skips the rest of the `try` lines** and jumps to the matching `except`. The handler is not automatically an exit: after it finishes, the program carries on below unless the handler returns or raises.

> [!question] Quick trace  
> Which letters print, in order?
>
> 
>
```python
def check(n):
    if n != 4:
        raise ValueError("bad length")
    return "ok"

try:
    print("A")
    print(check(3))
    print("B")
except ValueError:
    print("C")
print("D")
```

> [!check]- Answer & Why  
> **A, C, D.** `check(3)` raises, so it returns nothing and the `print` around it never happens. `"B"` is skipped because it is still inside `try`. The handler prints `"C"`, then execution continues to `"D"`.

#### Worked example: unmask a door code safely

**Task.** A 4-byte door code is stored as hex text after being XORed with a 4-byte mask. Recover the code, or return nothing at all.

```python
def unmask_code(masked_hex, mask):
    # Check 1. Why first: the loop below relies on a 4-byte mask.
    if len(mask) != 4:
        raise ValueError("mask must be 4 bytes")

    # Check 2. fromhex raises ValueError by itself on bad hex.
    # Why no try here: this function cannot repair bad text.
    masked = bytes.fromhex(masked_hex)

    # Check 3. Why still needed: valid hex can have the wrong length.
    if len(masked) != 4:
        raise ValueError("code must be 4 bytes")

    # Work starts only after every check has passed.
    result = bytearray()        # a byte string you can add to
    for i in range(len(masked)):
        result.append(masked[i] ^ mask[i])   # XOR undoes the mask

    return bytes(result)        # the one and only route that yields data
```

With the mask `0f 0f 0f 0f`, the input `"3e3d3c3b"` gives bytes `31 32 33 34`, which is the text `1234` in UTF-8.

| `masked_hex` | mask length | Stops at | Outcome |
| --- | --- | --- | --- |
| `"3e3d3c3b"` | 4 | nowhere | returns `b"1234"` |
| `"3e3d3c"` | 4 | check 3 | `ValueError` |
| `"3e3d3c3g"` | 4 | check 2 | `ValueError` |
| `""` | 4 | check 3 | `ValueError` |
| `"3e3d3c3b"` | 5 | check 1 | `ValueError` |

The last row matters. Without check 1, a 5-byte mask would silently work, because the loop never looks at the fifth byte. A wrong setting would go unnoticed.

Now the door decides what a failure means:

```python
def door_opens(stored_hex, typed_hex, mask):
    try:
        stored = unmask_code(stored_hex, mask)
        typed = bytes.fromhex(typed_hex)
    except ValueError as err:            # err holds the message
        print("door check failed:", err) # make the failure visible
        return False                     # closed: stay locked
    return stored == typed               # reached only if both were read
```

A yes-or-no function may answer `False`, because `False` here clearly means "do not open." A function that produces *data* should raise. (A later unit revisits how to compare sensitive values; `==` keeps the focus on branches here.)

```mermaid
flowchart TD
    A["unmask_code is called"] --> B{"Mask is 4 bytes?"}
    B -- no --> X["Raise ValueError<br/>no data returned"]
    B -- yes --> C{"Text is valid hex?"}
    C -- no --> X
    C -- yes --> D{"Decoded to 4 bytes?"}
    D -- no --> X
    D -- yes --> E["XOR each position"]
    E --> F["Return 4 bytes"]
    X --> G{"Does a caller handle it?"}
    G -- yes --> H["Door stays locked and reports why"]
    G -- no --> I["Program stops with an error report"]
```

### Faded Example

> [!question] Fill the five blanks  
> `combine` must XOR two hex inputs. It must reject empty input and inputs of unequal length. `show` must print a result only when there is one. (`.hex()` turns bytes back into hex text.)
>
> 
>
```python
def combine(a_hex, b_hex):
    a = bytes.fromhex(a_hex)
    b = bytes.fromhex(b_hex)
    if ________:                  # blank 1: nothing to work on
        ________                  # blank 2
    if ________:                  # blank 3: lengths must agree
        raise ValueError("lengths differ")
    result = bytearray()
    for i in range(len(a)):
        result.append(a[i] ^ b[i])
    ________                      # blank 4

def show(a_hex, b_hex):
    try:
        out = combine(a_hex, b_hex)
    except ValueError as err:
        print("rejected:", err)
        ________                  # blank 5
    print("result:", out.hex())
```

> [!check]- Answer & Why
>
> 1. `len(a) == 0`. Two empty inputs have equal lengths, so blank 3 alone would let them through. If only `b` is empty, blank 3 catches it.
> 2. `raise ValueError("empty input")`. Returning `b""` would recreate the door bug.
> 3. `len(a) != len(b)`. If `b` were longer, the loop would silently ignore its extra bytes. If it were shorter, the loop would fail partway with a less helpful error.
> 4. `return bytes(result)`. This comes after every check and after the whole loop.
> 5. `return`. It leaves `show` immediately. Without it, execution continues to the last line, where `out` was never given a value, and Python raises a second, confusing error.
>
> Test: `show("0f0f", "3c55")` prints `result: 335a`.

### Boundary Conditions & Failure Modes

#### "Catch everything and keep going" is not robustness

A **list** is an ordered collection, written with `[]`. `pass` means "do nothing."

```python
def unmask_all(stored_codes, mask):
    results = []
    for stored_hex in stored_codes:
        try:
            results.append(unmask_code(stored_hex, mask))
        except Exception:      # catches almost every kind of error
            pass
    return results
```

> [!question] Predict the damage  
> There are three stored codes, belonging to Ana, Ben, and Cy, in that order. What comes back if (a) only Ben's text is damaged, or (b) the mask has 3 bytes?

> [!check]- Answer & Why  
> (a) A list of **two** codes. Cy's code now sits in position two, where Ben's should be. Nothing reports that anything is missing.
>
> (b) An **empty list**. A broken setting looks exactly like "there are no codes."
>
> `except Exception` would even swallow your own typing mistakes, such as a misspelled variable name. The program keeps running, but its output is wrong. To fail closed, remove the `try` entirely, so that one bad record stops the whole job and no partial list is returned.

**Handling rule:** catch an error only when you know which error it is and have a correct response to it. Otherwise, let it travel upward.

#### Other ways the procedure breaks

| Trap | What actually happens | Repair |
| --- | --- | --- |
| `ValueError("bad")` without `raise` | An error object is created and discarded; execution continues | Write `raise` |
| `return ValueError("bad")` | The error is handed back as data, and `if result:` treats it as true | Write `raise` |
| Open the door, *then* check | Raising later does not undo an action already taken | Check, then act |
| Using `assert` to check input | Running Python with `-O` removes `assert` lines | Use `if` with `raise` |
| Right length, wrong content | A mistyped 4-byte mask passes every check and yields wrong bytes | Know what each check covers, and what it misses |

"Closed" means refusing to release data or grant permission. It does not always mean physically shut: an emergency exit should unlock during a failure. Decide what the safe outcome is, then make every failure lead there.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: write it unaided  
> Write `read_level(text_hex)`. The text must decode to exactly 1 byte with a value from 1 to 5. Return that number. In every other case, raise `ValueError` and return nothing. (`data[0]` is the number in the first byte.)
>
> Then predict the outcome for `"03"`, `"00"`, `"06"`, `"0303"`, `""`, and `"zz"`.

> [!check]- Answer & Why
>
> 
>
```python
def read_level(text_hex):
    data = bytes.fromhex(text_hex)
    if len(data) != 1:
        raise ValueError("need exactly 1 byte")
    level = data[0]
    if level < 1 or level > 5:
        raise ValueError("level out of range")
    return level
```
>
| Input | Outcome |
| --- | --- |
| `"03"` | returns `3` |
| `"00"`, `"06"` | range check raises |
| `"0303"`, `""` | length check raises |
| `"zz"` | `fromhex` raises |
>
> The length check must come before `data[0]`, because empty data has no first byte. Your wording may differ. What matters is that no failing route reaches `return`.

> [!question] Problem 2: transfer to an audit  
> This code limits payment amounts. A 2-byte limit is read as `first byte × 256 + second byte`.
>
> 
>
```python
def load_limit(limit_hex):
    try:
        data = bytes.fromhex(limit_hex)
        if len(data) != 2:
            ValueError("limit must be 2 bytes")
        return data[0] * 256 + data[1]
    except Exception:
        return 0

def payment_allowed(amount, limit_hex):
    limit = load_limit(limit_hex)
    if limit == 0:          # team habit: 0 means "no limit"
        return True
    return amount <= limit
```
>
> For an amount of 50000, what happens with limit text `"03e8"`, `"zz"`, `"e8"`, and `"0003e8"`? Then rewrite the code to fail closed.

> [!check]- Answer & Why
>
| Limit text | What happens | Allowed? |
| --- | --- | --- |
| `"03e8"` | limit is 1000 | No (correct) |
| `"zz"` | error caught, returns 0 | **Yes** |
| `"e8"` | length error never raised; `data[1]` fails; returns 0 | **Yes** |
| `"0003e8"` | length error never raised; limit becomes 3 | No, but the limit used is wrong |
>
> 
>
```python
def load_limit(limit_hex):
    data = bytes.fromhex(limit_hex)
    if len(data) != 2:
        raise ValueError("limit must be 2 bytes")
    return data[0] * 256 + data[1]

def payment_allowed(amount, limit_hex):
    try:
        limit = load_limit(limit_hex)
    except ValueError as err:
        print("payment refused, limit unreadable:", err)
        return False
    return amount <= limit
```
>
> There were three separate faults: a missing `raise`, a catch-all that returned a default, and a default that meant **unlimited**. A stored zero now allows no positive payment. If "unlimited" is truly needed, make it a separate, deliberate setting that a failure cannot produce.

### Retention Anchors

**Decision triggers**

- Before using an input, ask what must be true about it, and check that.
- When writing `except`, ask which error you expect and why your response is correct.
- When tempted to return `b""`, `0`, or `True` after a failure, raise or explicitly deny instead.

**Invariants**

- Data is returned only after **every** check has passed.
- A failed check produces no data and grants no permission.
- Actions happen after checks, never before.

**Error traps**

- "An empty value is harmless." Two failures can produce matching empty values.
- "Catching everything makes code robust." It hides failures and can return wrong results.
- "It decoded, so it is acceptable." `""` decodes without error.

**One-line recall:** check, raise, and only then work and return.
