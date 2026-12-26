## Write Your First Sizing Function in Python

### Advance Organizer

**Goal:** starting from a blank file, write `footprint_bytes(shape, dtype)`, predict its output by hand, then run it to check.

**Refresher:** from ch00.it02, a tensor's footprint is its **element count** (the numbers in its shape multiplied together) times its **bytes per element**, and you will save your code in a plain text file.

**When to use this:** you know a tensor's shape and number format (`dtype`, short for "data type"), and you want the size of its raw numbers, especially if you will do this more than once.

The lookup values come from ch00.it01:

| Format | Bits per element | Bytes per element |
| --- | --- | --- |
| FP32 | 32 | 4 |
| FP16 | 16 | 2 |
| BF16 | 16 | 2 |
| INT8 | 8 | 1 |
| INT4 | 4 | 0.5 |

**Setup:** this unit assumes Python 3.8 or newer is installed. Save your code in a file called `sizing.py`, using a plain text editor. Then open a **terminal** (a window where you type commands), go to the folder holding the file, and type `python3 sizing.py`. On Windows, type `py sizing.py`.

---

### Entry Prediction

> [!question] Entry Prediction  
> In Python, `def` creates a named, reusable set of steps, and writing the name followed by `()` runs those steps. The two sets below look almost the same.
>
> 
>
```python
def size_a():
    print(8000000 * 2)

def size_b():
    return 8000000 * 2

x = size_a()
y = size_b()
```
>
> 1. What appears on the screen?
> 2. What is stored in `x`, and what is stored in `y`?
> 3. Which of `x / 1000000` and `y / 1000000` works?

> [!check]- Answer & Why
>
> 1. `16000000` appears **once**. It comes from `size_a`.
> 2. `x` holds `None`, Python's word for "no value". `y` holds `16000000`.
> 3. `y / 1000000` gives `16.0`. `x / 1000000` stops with a `TypeError`, because you cannot divide "no value".
>
> **Why:** `print` shows a value to a person. `return` hands a value back to the code that asked for it. The screen output of `size_a` looks like a result, but your program never receives it.

---

### Conceptual Why + Worked Example

#### Step 1: Variables and expressions

An **expression** is a piece of code that Python can work out into a value, such as `4096 * 1024`. A **variable** is a name attached to a value.

Take an FP16 tensor of shape 4096 by 1024:

```python
elements = 4096 * 1024      # 4194304
bytes_each = 2              # FP16
total = elements * bytes_each
print(total)                # 8388608
```

- `=` means "work out the right side, then store it under the name on the left".
- `*` means multiply.
- Text after `#` is a comment for humans, which Python ignores.

**Why use names?** `elements * bytes_each` says what is being calculated. `4194304 * 2` does not.

#### Step 2: A dictionary as a lookup table

Typing `2` from memory invites mistakes. A **dictionary** stores pairs: a **key** (what you look up) and a **value** (what you get back).

```python
BYTES_PER_ELEMENT = {
    "FP32": 4,
    "FP16": 2,
    "BF16": 2,
    "INT8": 1,
    "INT4": 0.5,
}
print(BYTES_PER_ELEMENT["BF16"])   # 2
```

- Curly brackets `{}` create the dictionary.
- Text in quotes, such as `"BF16"`, is called a **string**.
- Square brackets `[]` look up a key.
- Capital letters in the name are a habit meaning "do not change this table while the program runs".

**Why this helps:** each fact is written in one place. If you ask for a key that is not there, Python stops with a `KeyError` and does not guess.

#### Step 3: A function

A **function** is a named set of steps with blanks to fill in. The blanks are **parameters**. The **return value** is what the function hands back.

Here is the complete `sizing.py`:

```python
import math                                 # load Python's math toolbox

BYTES_PER_ELEMENT = {
    "FP32": 4, "FP16": 2, "BF16": 2,
    "INT8": 1, "INT4": 0.5,
}

def footprint_bytes(shape, dtype):          # two parameters
    elements = math.prod(shape)             # multiply the shape's numbers
    bytes_each = BYTES_PER_ELEMENT[dtype]   # look up the format
    return elements * bytes_each            # hand the answer back

result = footprint_bytes((4096, 1024), "FP16")
print(result)
```

- `(4096, 1024)` is a **tuple**, a fixed group of values in round brackets. It holds the shape.
- `math.prod` is a ready-made function that multiplies all the numbers in the group, so the same line works for shapes with two, three or more numbers.
- The indented lines (four spaces) belong to the function.
- The function returns the number, and the line outside decides to print it. This lets other code reuse the result.

```mermaid
flowchart LR
    S["shape<br/>(4096, 1024)"] --> P["math.prod(shape)<br/>4,194,304 elements"]
    D["dtype<br/>'FP16'"] --> L["BYTES_PER_ELEMENT[dtype]<br/>2 bytes each"]
    P --> M["multiply"]
    L --> M
    M -->|return| R["result<br/>8,388,608 bytes"]
    R -->|print| H["screen"]
```

#### Step 4: Predict, then run

Before running, write down your own answer:

1. Element count: $4096 \times 1024 = 4{,}194{,}304$
2. Bytes per element for FP16: $2$
3. Footprint: $4{,}194{,}304 \times 2 = 8{,}388{,}608$

Now run `python3 sizing.py`. It should show `8388608`. A mismatch means either your arithmetic or your code is wrong, and you need to find out which.

**Same function, INT4:** `footprint_bytes((4096, 1024), "INT4")` gives $4{,}194{,}304 \times 0.5 = 2{,}097{,}152$. Python shows `2097152.0`. The `.0` appears because multiplying by a number with a decimal point gives a decimal-point result.

#### Step 5: Convert units outside the function

Keep the function's job narrow: it returns **bytes**. Convert afterwards, and name each variable after its unit. Replace the last two lines of `sizing.py` with:

```python
size = footprint_bytes((32000, 4096), "BF16")
size_gb = size / 1_000_000_000      # decimal GB
size_gib = size / 2**30             # binary GiB
print(size, "bytes")
print(size_gb, "GB")
print(size_gib, "GiB")
```

Here `/` divides, `2**30` means 2 to the power 30, and the underscores only make a long number easier to read.

Predicted by hand: $32{,}000 \times 4096 = 131{,}072{,}000$ elements, times 2 bytes is $262{,}144{,}000$ bytes. The output is:

```text
262144000 bytes
0.262144 GB
0.244140625 GiB
```

---

### Faded Example

> [!question] Fill blanks A to E, then predict the output  
> This file adds the sizes of two INT8 weight tensors. Work out the printed number **before** you run it.
>
> 
>
```python
import math

BYTES_PER_ELEMENT = {"FP32": 4, "FP16": 2, "BF16": 2,
                     "INT8": 1, "INT4": ___A___}

def footprint_bytes(shape, ___B___):
    elements = ___C___(shape)
    bytes_each = BYTES_PER_ELEMENT[dtype]
    ___D___ elements * bytes_each

first = footprint_bytes((2048, 8192), "INT8")
second = footprint_bytes((8192, 2048), "INT8")
total = first + second
print(___E___)
```

> [!check]- Answer & Why
>
> - **A:** `0.5`. The table holds bytes, and 4 bits is half a byte.
> - **B:** `dtype`. The function body uses that name, so it must be a parameter.
> - **C:** `math.prod`. It multiplies the shape's numbers. Adding them would not count elements.
> - **D:** `return`. Without it, `first` and `second` would both be `None`, and adding them would fail.
> - **E:** `total`, the name holding the sum.
>
> **Output:** `33554432`. Each tensor has $2048 \times 8192 = 16{,}777{,}216$ elements at 1 byte each. Swapping the order of the shape changes the tensor's layout but not its element count, so the two sizes match.

---

### Boundary Conditions & Failure Modes

Some mistakes stop the program. The more dangerous ones run cleanly.

| Situation | What happens | Fix |
| --- | --- | --- |
| `"fp16"` instead of `"FP16"` | `KeyError`: capital letters matter | Use the exact key |
| Shape written `(4096)` | `TypeError`: this is a plain number, not a group | Write `(4096,)` with the comma |
| Table filled with **bits** (`"FP16": 16`) | **Runs**, answer is 8 times too big | Store bytes |
| Divided by `2**30`, labeled "GB" | **Runs**, number is about 7% below the true GB figure | Match label to divisor |
| `print` used instead of `return` | Screen looks right, caller gets `None` | `return`, then print outside |

**Code that runs is not proof of correct units.** Python sees only numbers. It has no idea whether `16` means bits or bytes. A quick test is to size a single element, where you already know the answer:

```python
print(footprint_bytes((1,), "FP16"))   # must show 2
```

**A stored result does not update itself.** After `total = elements * bytes_each`, changing `elements` leaves `total` at its old value until that line runs again.

**The function sizes raw numbers only.** For INT4, 3 elements give `1.5`, but storage comes in whole bytes, so at least 2 are needed. Compressed formats such as INT4 also usually store extra helper numbers used to recover approximate values. Treat the result as a minimum for that tensor, not as the size of a real file.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Close this unit's examples. In a new, empty file, write `footprint_bytes(shape, dtype)` with its dictionary. Use it to find the combined size of:
>
> - a BF16 tensor of shape (20000, 1000)
> - an FP32 tensor of shape (1000, 1000)
>
> Print the total in bytes and in decimal GB. Write your predicted numbers down before running.

> [!check]- Answer & Why
>
> 
>
```python
import math

BYTES_PER_ELEMENT = {"FP32": 4, "FP16": 2, "BF16": 2,
                     "INT8": 1, "INT4": 0.5}

def footprint_bytes(shape, dtype):
    return math.prod(shape) * BYTES_PER_ELEMENT[dtype]

total = (footprint_bytes((20000, 1000), "BF16")
         + footprint_bytes((1000, 1000), "FP32"))
print(total)
print(total / 1_000_000_000)
```
>
> **Output:** `44000000`, then `0.044`.
>
> **Why:** the BF16 tensor is $20{,}000{,}000 \times 2 = 40{,}000{,}000$ bytes. The FP32 tensor is $1{,}000{,}000 \times 4 = 4{,}000{,}000$ bytes. It has 20 times fewer elements but only 10 times fewer bytes, because each element is twice as wide. Writing the expression directly after `return` is fine, since no middle variable is required.

> [!question] Transfer: review a colleague's code  
> Your colleague wants one combined size in GB.
>
> 
>
```python
import math

BYTES_PER_ELEMENT = {"FP32": 4, "FP16": 2, "INT8": 1, "INT4": 0.5}

def footprint_gb(shape, dtype):
    size = math.prod(shape) * BYTES_PER_ELEMENT[dtype]
    print(size / 2**30)

a = footprint_gb((32768, 32768), "INT8")
b = footprint_gb((32768, 32768), "INT4")
print(a + b)
```
>
> What appears when it runs? Find **two** defects and fix them.

> [!check]- Answer & Why  
> **What appears:** `1.0`, then `0.5`, then a `TypeError` on the last line.
>
> **Defect 1:** the function prints but never returns, so `a` and `b` are both `None`. The two correct-looking numbers on screen hide this until the addition.
>
> **Defect 2:** the name says GB, but `2**30` produces GiB. This one raises no error at all.
>
> **Fix:**
>
> 
>
```python
def footprint_gb(shape, dtype):
    size = math.prod(shape) * BYTES_PER_ELEMENT[dtype]
    return size / 1_000_000_000
```
>
> The combined size is about `1.6106` GB. If GiB is what your colleague wanted, keep `2**30` and rename the function to `footprint_gib`, which gives `1.5`. Either fix works as long as the name and divisor agree.

---

### Retention Anchors

**Decision triggers**

- Repeating the same arithmetic with new numbers? Write a **function**.
- Translating a name into a fixed number? Use a **dictionary**.
- Need to reuse a result? **`return`** it.

**Invariants**

- Footprint in bytes = `math.prod(shape)` × bytes per element.
- Sizing one element gives the dictionary's value for that format.
- A unit in a name (`_gb`, `_gib`, `_bytes`) matches the arithmetic that produced it.

**Error traps**

- Printing is not returning.
- Running without errors is not the same as being correct.
- Bits are not bytes, and GB is not GiB.

**Habit:** predict by hand, run, compare. Explain any difference before you trust the number.
