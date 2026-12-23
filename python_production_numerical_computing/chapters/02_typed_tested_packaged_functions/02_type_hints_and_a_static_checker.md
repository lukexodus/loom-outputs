## Type Hints and a Static Checker

### Advance Organizer

**Where you are:** Chapter 2, unit 22 of 72. You can write function signatures. Now you will state what *kind* of value goes into and comes out of each one, and have a tool check that statement.

**Two refreshers:**

- **Function signatures (ch02.it01):** a `def` line can have ordinary parameters, defaults, `*args`, keyword-only parameters after `*`, and `**kwargs`.
- **Environments (ch00.it07):** activate your virtual environment, then install tools into it with `python -m pip install ...`.

**The problem:** a function meant for numbers can receive text and quietly produce nonsense.

**Four words used throughout:**

| Term | Plain meaning |
| --- | --- |
| **Type hint** (also **annotation**) | A label in your code saying what type a value should be |
| **Runtime** | While Python is executing your program |
| **Static** | Done by reading the code, without executing it |
| **Static checker** | A tool that reads your code and reports places where types do not fit |

This unit assumes Python 3.10 or newer. It uses nested lists for the shape exercises, since array libraries have not been introduced yet.

> [!question] Entry Prediction  
> The labels `: int` say both inputs are whole numbers. You save this as `price.py` and run `python price.py`.
>
> 
>
```python
def line_total(quantity: int, unit_price: int) -> int:
    return quantity * unit_price

print(line_total("3", 5))
```
>
> Which happens? **(a)** Python rejects the call. **(b)** An error occurs inside the function. **(c)** It prints `15`. **(d)** It prints something else.

> [!check]- Answer & Why  
> **(d):** it prints `33333`.
>
> Python does not compare `"3"` with the label `int`. It runs `"3" * 5`, and multiplying text by a whole number repeats the text. Nothing fails, so the wrong result travels onward silently.

---

### Concrete-to-Abstract Model

#### Concrete case: the same file, read two ways

Install a checker called **mypy**, then point it at the file:

```text
python -m pip install mypy
python -m mypy price.py
```

```text
price.py:4: error: Argument 1 to "line_total" has incompatible type "str"; expected "int"  [arg-type]
Found 1 error in 1 file (checked 1 source file)
```

[Unverified] The checker and traceback outputs in this unit were not run during authoring. Exact wording can vary by version, so match on the line number and the meaning.

Read the report left to right: file, line 4, what clashed, and a short error code in brackets.

**pyright** is another static checker that does the same job with different wording. It can be run with `python -m pip install pyright` followed by `python -m pyright price.py`. This unit uses mypy.

#### Structure

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 250" width="100%" role="img">  
<title>Python runs the file while mypy only reads it (svg_diagram)</title>  
<rect x="10" y="95" width="130" height="60" rx="8" fill="`#e8eefc`" stroke="`#4a66b0`" />  
<text x="75" y="121" text-anchor="middle" font-family="monospace" font-size="14" fill="#111">price.py</text>  
<text x="75" y="141" text-anchor="middle" font-size="12" fill="#111">code + hints</text>  
<line x1="140" y1="112" x2="216" y2="66" stroke="#888" stroke-width="2" marker-end="url(#arr)" />  
<line x1="140" y1="138" x2="216" y2="186" stroke="#888" stroke-width="2" marker-end="url(#arr)" />  
<rect x="220" y="25" width="220" height="75" rx="8" fill="`#fdf0dc`" stroke="`#b07a20`" />  
<text x="330" y="48" text-anchor="middle" font-family="monospace" font-size="13" fill="#111">python price.py</text>  
<text x="330" y="68" text-anchor="middle" font-size="12" fill="#111">runs lines with real values</text>  
<text x="330" y="86" text-anchor="middle" font-size="12" fill="#111">does not enforce hints</text>  
<rect x="220" y="150" width="220" height="75" rx="8" fill="`#e3f3e6`" stroke="`#3b8a4c`" />  
<text x="330" y="173" text-anchor="middle" font-family="monospace" font-size="13" fill="#111">python -m mypy price.py</text>  
<text x="330" y="193" text-anchor="middle" font-size="12" fill="#111">reads the source text</text>  
<text x="330" y="211" text-anchor="middle" font-size="12" fill="#111">runs none of your code</text>  
<line x1="440" y1="62" x2="506" y2="62" stroke="#888" stroke-width="2" marker-end="url(#arr)" />  
<line x1="440" y1="187" x2="506" y2="187" stroke="#888" stroke-width="2" marker-end="url(#arr)" />  
<rect x="510" y="35" width="160" height="55" rx="8" fill="`#fbe3e3`" stroke="`#b04040`" />  
<text x="590" y="58" text-anchor="middle" font-size="13" fill="#111">prints 33333</text>  
<text x="590" y="77" text-anchor="middle" font-size="12" fill="#111">no error at all</text>  
<rect x="510" y="160" width="160" height="55" rx="8" fill="`#e3f3e6`" stroke="`#3b8a4c`" />  
<text x="590" y="183" text-anchor="middle" font-size="13" fill="#111">error on line 4</text>  
<text x="590" y="202" text-anchor="middle" font-size="12" fill="#111">str given, int wanted</text>  
</svg>

**Invariant:** Python *runs* your code and does not enforce hints. The checker *reads* your hints and does not run your code.

The checker compares types wherever a value moves or gets used:

| Place | Question the checker asks |
| --- | --- |
| A call | Does each argument fit its parameter's hint? |
| A `return` | Does the returned value fit the `->` hint? |
| An operation or method | Does this type support it? |

#### Syntax to know from memory

```python
def total_cost(price: float, quantity: int = 1) -> float:
    return price * quantity
```

The pattern is `name: Type = default` for a parameter and `-> Type:` for the result. An `int` is accepted where a `float` is expected.

| You mean | You write |
| --- | --- |
| Returns nothing useful | `-> None` |
| List of whole numbers | `list[int]` |
| Text keys, number values | `dict[str, int]` |
| Set of text | `set[str]` |
| Fixed record: name, then age | `tuple[str, int]` |
| Grid: a list of rows | `list[list[float]]` |
| Either of two types | `int | str` |
| Text, or no value | `str | None` |
| Each extra positional argument is an `int` | `*scores: int` |
| Each extra keyword argument's value is a `str` | `**labels: str` |
| Empty container variable | `seen: set[str] = set()` |

A **union** is a type with `|` in it, read as "or". You usually do not annotate local variables, because the checker works out their types from what you assign. Empty containers are the common exception: `[]` alone does not say what will go inside.

> [!question] Recall check  
> Without looking up, write the header for `repeat`: it takes a word (text) and a keyword-only `times` that defaults to 2, and it returns a list of text.

> [!check]- Answer & Why
>
> 
>
```python
def repeat(word: str, *, times: int = 2) -> list[str]:
```
>
> The bare `*` makes `times` keyword-only. The hint comes before the default. `list[str]` describes both the container and what is inside it.

#### Narrowing: handling "maybe None"

`dict.get` returns the stored value, or `None` when the key is missing. A function built on it must say so:

```python
def find_price(menu: dict[str, int], item: str) -> int | None:
    return menu.get(item)

def describe(menu: dict[str, int], item: str) -> str:
    price = find_price(menu, item)
    if price is None:
        return "not sold"
    return f"with fee: {price + 5}"
```

`price is None` asks whether `price` is the `None` object. To **narrow** a type is to rule out possibilities, so the checker knows more on later lines.

| Position in `describe` | What the checker knows about `price` |
| --- | --- |
| Just after the call | `int | None` |
| Inside the `if` | `None` |
| After the `if`, which returned | `int` |

Delete the two `if` lines and mypy reports that `+` is unsupported between `None` and `int`. The program might work for every item you happened to try, but the checker considers every value the hint allows.

Write `is None`, not `if not price:`. The second form is also true for a price of `0`, which is a real price.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example, from a blank file

**Spec:** given lines such as `"ana,90"`, record each student's best score. Then report how many points a named student needs to reach a target, or `None` if the student is unknown.

**Step 1: decide the types before writing any body.**

| Value | Type | Why |
| --- | --- | --- |
| Input lines | `list[str]` | Several pieces of text |
| Best scores | `dict[str, int]` | Look up a score by name |
| Points needed | `int | None` | The student may be absent |

**Step 2: write `scores.py`.** `int(score_text)` builds a whole number from text such as `"90"`. These sample lines are written by us, so we know they are well formed.

```python
def best_scores(lines: list[str]) -> dict[str, int]:
    best: dict[str, int] = {}                  # empty, so state its contents
    for line in lines:
        name, score_text = line.strip().split(",")
        score = int(score_text)                # str becomes int here
        if name not in best or score > best[name]:
            best[name] = score
    return best

def points_to_target(
    best: dict[str, int], name: str, *, target: int = 100
) -> int | None:
    score = best.get(name)                     # int | None
    if score is None:                          # handle absence first
        return None
    return target - score                      # int from here on

sample = ["ana,90", "ben,72", "ana,95"]
table = best_scores(sample)
assert table == {"ana": 95, "ben": 72}
assert points_to_target(table, "ana") == 5
assert points_to_target(table, "cy") is None
assert points_to_target(table, "ben", target=80) == 8
print("all checks passed")
```

**Step 3: run both readers.**

```text
python scores.py          ->  all checks passed
python -m mypy scores.py  ->  Success: no issues found in 1 source file
```

The `assert` lines check **values** for the cases you chose. mypy checks **types** along the code paths it reads, including ones your examples never reach. You need both.

#### Faded step: you fill the blanks

`len(word)` counts characters, and `word.upper()` makes a capitalised copy.

> [!question] Complete the five blanks  
> `longest_word` returns `None` for an empty list. `shout_longest` returns `"(none)"` in that case.
>
> 
>
```python
def longest_word(words: ______) -> ______:
    longest: ______ = None
    for word in words:
        if longest is None or len(word) > len(longest):
            longest = word
    return longest

def shout_longest(words: list[str]) -> str:
    word = longest_word(words)
    ______
        ______
    return word.upper()

assert shout_longest(["a", "abc"]) == "ABC"
assert shout_longest([]) == "(none)"
```

> [!check]- Answer & Why
>
> 
>
```python
def longest_word(words: list[str]) -> str | None:
    longest: str | None = None
    for word in words:
        if longest is None or len(word) > len(longest):
            longest = word
    return longest

def shout_longest(words: list[str]) -> str:
    word = longest_word(words)
    if word is None:
        return "(none)"
    return word.upper()

assert shout_longest(["a", "abc"]) == "ABC"
assert shout_longest([]) == "(none)"
```
>
> - `longest` starts as `None` and later holds text, so its type is the union of both.
> - `len(longest)` is safe because the right side of `or` runs only when `longest is None` is false.
> - Without the `if`, mypy reports that the `None` part of `str | None` has no attribute `upper`.

#### Misconception 1: "Python raises an error when a hint is violated"

Sometimes you *do* see an error after passing the wrong type, which makes this belief tempting. Save this as `fee.py`:

```python
def add_fee(price: int, fee: int) -> int:
    return price + fee

print(add_fee("3", 5))
```

```text
Traceback (most recent call last):
  File "fee.py", line 4, in <module>
    print(add_fee("3", 5))
  File "fee.py", line 2, in add_fee
    return price + fee
TypeError: can only concatenate str (not "int") to str
```

Read from the bottom up. The failure is at **line 2**, where `+` cannot join text and a number. The hint on line 1 played no part.

**Test the hypothesis:** delete every hint and run again. You get the same `TypeError`. In `price.py`, `*` accepted the same mix of types, so there was no error at all.

#### Misconception 2: "`str | None` means I may leave the argument out"

```python
def greet(name: str | None) -> str:
    if name is None:
        return "Hello, stranger"
    return f"Hello, {name}"

print(greet(None))
print(greet())
```

The first call prints `Hello, stranger`. The second fails at runtime with `TypeError: greet() missing 1 required positional argument: 'name'`. mypy flags line 7 too, as a missing argument.

Two separate questions are involved. The **hint** says which values fit. The **default** says whether the caller may omit the argument.

| Parameter | May omit? | May pass `None`? |
| --- | --- | --- |
| `name: str` | No | No |
| `name: str = "friend"` | Yes | No |
| `name: str | None` | No | Yes |
| `name: str | None = None` | Yes | Yes |

The "No" in the last column means the checker rejects it. Python itself would still let the call happen.

#### Boundary: outside data

Text from a file or a person is known to be `str`, but its *contents* are unknown until runtime. A hint cannot tell `"12"` from `"twelve"`, so your code must look:

```python
def parse_quantity(text: str) -> int | None:
    cleaned = text.strip()
    if not cleaned.isdecimal():
        return None
    return int(cleaned)
```

`isdecimal()` is true when the text is non-empty and every character is a decimal digit. This version therefore returns `None` for `""`, `"twelve"`, and also `"-3"`.

#### Where the model stops

| Situation | What a clean mypy run does **not** tell you |
| --- | --- |
| File or typed-in data | That its contents are what you expected |
| `quantity: int` | That the number is positive or sensible |
| `list[list[float]]` | How many rows or columns there are, or that rows match |
| A function with no hints at all | Anything about its body: mypy skips it by default |

For that last case, `python -m mypy --strict file.py` turns on stricter checks, including complaints about missing hints.

---

### Exit Check (Production & Transfer)

Close the sections above before answering.

> [!question] 1. Explain the cause  
> A classmate makes two claims: "My script ran without errors, so my types are right" and "mypy passed, so my script cannot fail." Explain why each is wrong, with one example apiece.

> [!check]- Answer & Why  
> **First claim:** running does not enforce hints. `line_total("3", 5)` runs cleanly and returns `"33333"`. A run also covers only the paths and values actually used.
>
> **Second claim:** mypy never runs the code and cannot see runtime values. A function hinted `text: str` that calls `int(text)` can pass the check and still fail on `"twelve"`. A clean check can also coexist with wrong arithmetic, such as adding where you meant to subtract.

> [!question] 2. Shape debugging  
> Predict what mypy reports and what Python does for each of **A** and **B**.
>
> 
>
```python
def row_means(grid: list[list[float]]) -> list[float]:
    means: list[float] = []
    for row in grid:
        means.append(sum(row) / len(row))
    return means

def first_row_mean(grid: list[list[float]]) -> float:
    return row_means(grid)

print(first_row_mean([[2.0, 4.0], [6.0, 8.0]]))   # A
print(row_means([2.0, 4.0]))                      # B
```

> [!check]- Answer & Why  
> **A:** mypy reports an incompatible return value: got `list[float]`, expected `float`. Python prints `[3.0, 7.0]` without complaint. The result has one level of nesting too many. The fix is `return row_means(grid)[0]`.
>
> **B:** mypy reports that the list items are `float` where `list[float]` was expected. Python fails inside `row_means` with `TypeError: 'float' object is not iterable`, because `row` is `2.0` and `sum` needs a collection. The input has one level too few. The fix is `row_means([[2.0, 4.0]])`.
>
> **Method:** count the nesting levels. `float` has 0, `list[float]` has 1, and `list[list[float]]` has 2. Compare the count you have with the count the hint asks for.
>
> An empty row would still pass mypy and fail on division by zero, since hints do not record lengths.

> [!question] 3. Write it from a blank file  
> Create `stock.py` with full annotations and no looking back.
>
> 1. `parse_count(text)` returns a whole number, or `None` if the stripped text is not all decimal digits.
> 2. `total_stock(lines, *, sep=",")` reads lines such as `"pen,4"`. Assume each line contains exactly one separator. Return two things: total count per item, and a list of lines skipped because the count was bad.
> 3. `shortfall(totals, item, needed)` returns how many more units are needed (never below 0), or `None` for an unknown item.
>
> Add these checks, then make both `python stock.py` and `python -m mypy --strict stock.py` pass.
>
> 
>
```python
totals, skipped = total_stock(["pen,4", "pad,two", "pen, 3 "])
assert totals == {"pen": 7}
assert skipped == ["pad,two"]
assert shortfall(totals, "pen", 10) == 3
assert shortfall(totals, "pen", 5) == 0
assert shortfall(totals, "pad", 1) is None
assert parse_count("-2") is None
```

> [!check]- Answer & Why
>
> 
>
```python
def parse_count(text: str) -> int | None:
    cleaned = text.strip()
    if not cleaned.isdecimal():
        return None
    return int(cleaned)

def total_stock(
    lines: list[str], *, sep: str = ","
) -> tuple[dict[str, int], list[str]]:
    totals: dict[str, int] = {}
    skipped: list[str] = []
    for line in lines:
        item, count_text = line.split(sep)
        count = parse_count(count_text)
        if count is None:
            skipped.append(line)
        else:
            totals[item] = totals.get(item, 0) + count
    return totals, skipped

def shortfall(totals: dict[str, int], item: str, needed: int) -> int | None:
    have = totals.get(item)
    if have is None:
        return None
    return max(0, needed - have)   # max picks the larger value

totals, skipped = total_stock(["pen,4", "pad,two", "pen, 3 "])
assert totals == {"pen": 7}
assert skipped == ["pad,two"]
assert shortfall(totals, "pen", 10) == 3
assert shortfall(totals, "pen", 5) == 0
assert shortfall(totals, "pad", 1) is None
assert parse_count("-2") is None
```
>
> - Returning two values means returning a tuple, hence `tuple[dict[str, int], list[str]]`.
> - `count is None` narrows: the `else` branch knows `count` is an `int`.
> - `have == 0` would be a known item with no stock, which is why the test is `is None`.
> - The script prints nothing when every `assert` holds.

**Pass standard:** you wrote all three headers correctly from memory, predicted both A and B, and can say which tool produced each message.

---

### Retention Anchors

**Core primitives**

- `def f(x: int, y: str = "a") -> float:`
- `list[int]`, `dict[str, int]`, `set[str]`, `tuple[str, int]`, `str | None`
- `if value is None:` followed by handling it
- `python -m mypy file.py`

**Causal edges**

- Python does not enforce hints → a wrong type may fail later, or silently give a wrong result.
- The checker reads all values a hint *allows* → "maybe `None`" must be handled before use.
- A guard that returns early → the type is narrower on the lines after it.
- A default makes an argument omittable; `| None` only widens which values fit.

**Boundary conditions**

- Outside data needs a real `if` check in your code.
- Types do not record ranges, lengths, or grid dimensions.
- A clean check is not proof of correct results, so keep your `assert` examples.
