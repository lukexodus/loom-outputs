## Functions: Inputs, Return Values, Local Names

### Advance Organizer

**Where you are.** In *Loops and Accumulators*, you traced a loop that repeats a block while a name (the accumulator) is rebound to build a running result.

**The problem now.** You want to use the same steps again with different starting values, without copying the code. A **function** is a named, reusable block of steps. The numerical pipelines later in this course are built from functions.

**By the end**, you can write a small function from a one-sentence description and trace which names exist while it runs. Array shapes come later. Today's debugging skill is finding which call owns which name.

> [!question] Entry Prediction  
> `def double(n):` creates a function named `double` that accepts one input, called `n`. Write down exactly what this script displays.
>
> 
>
```python
def double(n):
    print(n * 2)

result = double(5)
print(result)
```

> [!check]- Answer & Why
>
> 
>
```text
10
None
```
>
> `print(n * 2)` puts `10` on the screen but hands nothing useful back to the line that used `double`. A function that finishes without `return` gives back `None`, a real Python object meaning "no value". So `result` is bound to `None`.

---

### Concrete-to-Abstract Model

#### A grounded case

Tickets cost 150 each, plus one booking fee of 20 per order. Save this as `tickets.py` and run `python tickets.py`.

```python
def ticket_total(count):
    total = count * 150 + 20
    return total

first = ticket_total(3)
second = ticket_total(5)
print(first)     # 470
print(second)    # 770
```

Text after `#` is a comment, which Python ignores.

| Piece | Name for it | What it does |
| --- | --- | --- |
| `def ... :` | function definition | Creates the function and binds the name `ticket_total` to it |
| `count` | **parameter** | A name waiting for an input |
| indented lines | body | Steps that run only when the function is used |
| `ticket_total(3)` | **call** | Runs the body now |
| `3` | **argument** | The object supplied for this call |
| `return total` | return statement | Ends the call and hands an object back |

Reading `def` does **not** run the body. It only makes the function available. With several parameters, arguments are matched left to right: in `f(2, 3)` for `def f(a, b):`, `a` gets 2 and `b` gets 3.

#### What happens during one call

For each call, Python creates a **call frame**: a private table of names for that one run of the function.

1. `ticket_total(3)` creates a frame where `count` points to `3`.
2. `total = count * 150 + 20` adds `total`, pointing to `470`, to that frame.
3. `return total` sends the object `470` back.
4. The frame is discarded. The call expression now stands for `470`, so `first` is bound to it.

Names created in the frame, including parameters, are **local**: they belong to that call. After it ends, a line outside the function cannot use `count`. Python would stop with an error saying the name is not defined.

#### `return` and `print` travel to different places

```mermaid
flowchart LR
    A["Calling line: x = f(5)"] -->|"argument 5 goes in"| B["Frame for f"]
    B -->|"return: an object goes back"| A
    B -.->|"print: text goes out"| C["Screen"]
```

|  | `return value` | `print(value)` |
| --- | --- | --- |
| Who receives it? | The code that made the call | The person looking at the screen |
| Ends the function? | Yes, immediately | No |
| Can later code calculate with it? | Yes | No, displaying it does not hand it back |

`print` is itself a ready-made function. It displays something and returns `None`.

#### Calls inside calls: the stack

A function can call another function. The first one **pauses** until the second returns.

```python
def add_fee(amount):
    total = amount + 20
    return total

def ticket_total(count):
    subtotal = count * 150
    total = add_fee(subtotal)
    return total

total = 0
answer = ticket_total(3)
print(answer)   # 470
print(total)    # 0
```

The frames form a **stack**: the newest goes on top, and the top one finishes first. Your file's own outermost names sit at the bottom, called the *file frame* here.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 270" width="100%" role="img" aria-label="Call stack just before add_fee returns (svg_diagram)">  
 <title>Call stack just before add_fee returns (svg_diagram)</title>  
 <g fill="none" stroke="currentColor" stroke-width="1.5">  
 <rect x="20" y="40" width="480" height="55" rx="6" stroke-width="3" />  
 <rect x="20" y="105" width="480" height="55" rx="6" />  
 <rect x="20" y="170" width="480" height="55" rx="6" />  
 </g>  
 <g fill="currentColor" font-family="sans-serif" font-size="14">  
 <text x="20" y="24">Just before add_fee returns (svg_diagram)</text>  
 <text x="35" y="62">TOP: add_fee (running)</text>  
 <text x="35" y="83">amount → 450 total → 470</text>  
 <text x="35" y="127">ticket_total (paused)</text>  
 <text x="35" y="148">count → 3 subtotal → 450</text>  
 <text x="35" y="192">BOTTOM: file frame (paused)</text>  
 <text x="35" y="213">total → 0</text>  
 <text x="20" y="252">A call adds a frame on top. Finishing a call removes that top frame.</text>  
 </g>  
</svg>

| Step | Stack, bottom → top | Event |
| --- | --- | --- |
| 1 | file | `total → 0` |
| 2 | file, `ticket_total` | `count → 3`, then `subtotal → 450` |
| 3 | file, `ticket_total`, `add_fee` | `amount → 450`, then `total → 470` |
| 4 | file, `ticket_total` | `470` comes back; this frame's `total → 470` |
| 5 | file | `470` comes back; `answer → 470` |

**Invariant** (always true in this model): only the top frame is running, and when it returns, its object goes to the exact call that was waiting for it.

The three places that use `total` do not interfere. Same spelling, different frames.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example

**Spec:** *Given a whole number `limit`, return the sum of the even numbers from 1 through `limit`.*

```python
def sum_evens(limit):                 # 1
    total = 0                         # 2
    for n in range(1, limit + 1):     # 3
        if n % 2 == 0:                # 4
            total = total + n
    return total                      # 5

print(sum_evens(6))   # 12
print(sum_evens(1))   # 0
```

1. The value that varies is `limit`, so it is the parameter.
2. The accumulator starts at 0, which is also the right answer if nothing is even.
3. `range` stops *before* its second number, so `limit + 1` includes `limit`.
4. A remainder of 0 after dividing by 2 means `n` is even.
5. `return` lines up with `for`, so it runs **after the whole loop**.

| `n` | before the loop | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `total` | 0 | 0 | 2 | 2 | 6 | 6 | 12 |

#### Faded step 1: finish the code

> [!question] Fill both blanks  
> Return how many numbers from 1 through `limit` are divisible by 3. Also decide how far to indent the second blank.
>
> 
>
```python
def count_threes(limit):
    count = 0
    for n in range(1, limit + 1):
        if ______:
            count = count + 1
    ______

print(count_threes(10))   # should show 3
print(count_threes(2))    # should show 0
```

> [!check]- Answer & Why  
> First blank: `n % 3 == 0`. Second: `return count`, lined up with `for`.
>
> If `return` were inside the loop but outside the `if`, the call would end on the first pass and give `0`. If it were inside the `if`, it would give `1` at the first match, and `None` when there is no match.

#### Faded step 2: trace the stack

> [!question] Which frames exist, and what comes back?
>
> 
>
```python
def square(x):
    return x * x

def sum_of_squares(a, b):
    first = square(a)
    second = square(b)
    return first + second

print(sum_of_squares(2, 3))
```
>
> Write the stack each time `square` is running, including the value of `x`.

> [!check]- Answer & Why
>
| Moment | Stack, bottom → top | Returns |
| --- | --- | --- |
| first `square` call | file, `sum_of_squares` (`a → 2`, `b → 3`), `square` (`x → 2`) | 4 |
| second `square` call | file, `sum_of_squares` (also has `first → 4`), `square` (`x → 3`) | 9 |
>
> The script displays `13`. The first `square` frame is gone before the second is created, so the two `x` names never coexist.

#### Misconception 1: "`print` and `return` do the same thing"

```python
def area_shown(w, h):
    print(w * h)

def area_given(w, h):
    return w * h

print(area_given(2, 3) + 1)   # 7
print(area_shown(2, 3) + 1)   # displays 6, then stops with an error
```

The last line fails because `area_shown` gives back `None`, and Python cannot add `None` and `1`.

**Why they look alike:** in the REPL, typing `area_given(2, 3)` displays `6` automatically. In a script run with `python file.py`, a returned value stays invisible unless you print it or otherwise use it.

#### Misconception 2: "Rebinding a parameter changes the caller's name"

Recall that names point to objects. At the start of a call, the parameter is a **new local name** pointing to the argument's object.

```python
def add_one(score):
    score = score + 1
    return score

score = 10
new_score = add_one(score)
print(score)       # 10
print(new_score)   # 11
```

| Moment | File frame | `add_one` frame |
| --- | --- | --- |
| Call starts | `score → 10` | `score → 10` (same object) |
| After rebinding | `score → 10` | `score → 11` |
| After return | `score → 10`, `new_score → 11` | gone |

If the caller wants its own name updated, the caller must rebind it: `score = add_one(score)`.

#### Boundaries of the local-name rule

- A function **can read** an outside name it never assigns. If `fee = 20` is in the file frame, `return amount + fee` works. Passing `fee` as a parameter is usually clearer, because every input is then visible in the call.
- If a function **assigns** a name anywhere in its body, Python ordinarily treats that name as local throughout the body. So with `count = 0` outside, writing `count = count + 1` inside a function stops with an error: the local `count` has no value yet.
- Some objects you will meet later can be changed internally. Changing an object is different from rebinding a name, and the caller can see such a change.

---

### Exit Check (Production & Transfer)

Do these without looking back.

> [!question] 1. Explain the output  
> Predict all the output, then give the cause of each line.
>
> 
>
```python
def triple(n):
    n = n * 3
    print(n)

n = 4
x = triple(n)
print(n)
print(x)
```

> [!check]- Answer & Why
>
> 
>
```text
12
4
None
```
>
> `12`: the local `n` was rebound and displayed. `4`: the file frame's `n` was never rebound. `None`: `triple` has no `return`.

> [!question] 2. Debug it  
> `sum_to(4)` should return 10. What does it return, what does `sum_to(0)` return, and what is the fix?
>
> 
>
```python
def sum_to(limit):
    total = 0
    for n in range(1, limit + 1):
        total = total + n
        return total
```

> [!check]- Answer & Why  
> `sum_to(4)` returns `1`, because `return` ends the whole call during the first pass. `sum_to(0)` returns `None`, because the loop runs zero times and the function reaches its end without a `return`.
>
> Fix: move `return total` left so it lines up with `for`.

> [!question] 3. Write it from a blank file  
> Create `parking.py` with no copied code.
>
> - `parking_fee(hours)` takes a whole number of hours and returns the fee: the first 2 hours are free, each later hour costs 30, and the fee is never more than 150.
> - `two_car_fee(hours_a, hours_b)` returns the combined fee for two cars by **calling** `parking_fee`.
>
> Print the results of these calls and compare them.
>
| Call | Expected |
| --- | --- |
| `parking_fee(2)` | 0 |
| `parking_fee(4)` | 60 |
| `parking_fee(7)` | 150 |
| `parking_fee(12)` | 150 |
| `two_car_fee(4, 12)` | 210 |

> [!check]- Answer & Why
>
> 
>
```python
def parking_fee(hours):
    if hours <= 2:
        return 0
    fee = (hours - 2) * 30
    if fee > 150:
        return 150
    return fee

def two_car_fee(hours_a, hours_b):
    return parking_fee(hours_a) + parking_fee(hours_b)

print(parking_fee(2))
print(parking_fee(4))
print(parking_fee(7))
print(parking_fee(12))
print(two_car_fee(4, 12))
```
>
> Each early `return` settles one case and ends the call, so later lines need not handle it again. `two_car_fee` can add the two results because `parking_fee` **returns** numbers. Printing inside `parking_fee` instead would give `two_car_fee` two `None` objects to add, which fails. Other correct solutions are fine if they produce the expected results.

**Gate:** move on when you can solve all three unaided. If question 3 needed the answer, delete your file and write it again later from blank.

---

### Retention Anchors

**Core primitives**

- `def name(parameters):` creates a function.
- `name(arguments)` calls it.
- `return value` ends the call and hands back an object.
- A call frame holds one call's local names.

**Causal edges**

- Call → new frame → parameters bound to the argument objects.
- Nested call → caller pauses → new frame goes on top.
- Return → top frame removed → the object replaces the call expression.
- `print` → text on screen, with no useful value handed back.

**Boundary conditions**

- No `return`, or a bare `return`, gives `None`.
- `return` inside a loop ends the loop and the whole call.
- Rebinding a parameter never rebinds the caller's name.
- Reading an outside name is allowed; assigning a name in a function makes it local by default.
