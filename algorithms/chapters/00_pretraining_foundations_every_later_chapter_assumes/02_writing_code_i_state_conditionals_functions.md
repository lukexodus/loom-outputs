## Writing code I: state, conditionals, functions

*Defaults used throughout: the language is Python 3, and every input is a sensible value of the kind the task describes (no negative ages, no text where a number belongs).*

### Advance Organizer

**Goal.** Starting from a blank page, you will write a function that does what a one-sentence description asks, then check it by hand on three inputs.

**What you already bring.** You can read short programs and follow what they do. From the unit on quantifiers, negation, and implication, you know that "for all" claims are broken by a single counterexample, and you can negate a statement.

**When this procedure applies.** Use it when the task gives you some values, asks for one result, and can be done in a fixed number of steps with some choices along the way.

**Reading is not writing.** It is tempting to think that if you can follow code, you can produce it. They are different jobs:

| When reading | When writing |
| --- | --- |
| The lines are given to you | You decide which lines should exist |
| The order is given | You choose the order |
| The cases are visible | You must find the cases, including missing ones |

So writing needs its own procedure, which this unit gives you.

> [!question] Entry Prediction  
> After these three lines run, what are `x` and `y`? Also, how can the third line make sense, when no number equals itself plus 1?
>
> 
>
```python
x = 3
y = x
x = x + 1
```

> [!check]- Answer & Why  
> `x` is 4 and `y` is 3.
>
> `=` in Python is a **command**, not a claim of equality. It means "work out the right side, then store the result under the name on the left."
>
> `y = x` copies the value `x` has *at that moment*. It creates no lasting link, so changing `x` later leaves `y` alone.

### Conceptual Why + Worked Example

#### Idea 1: variables are changing state

Picture a whiteboard with labelled boxes. Each box holds one thing, and writing something new erases the old.

- A **variable** is a name (the label) attached to a **value** (what is in the box).
- **Assignment** is the act of storing a value under a name, written `=`.
- The **state** is what all the names hold at one particular moment.

Here is the state after each line:

| Line run | `x` | `y` |
| --- | --- | --- |
| `x = 5` | 5 | not yet created |
| `x = x + 1` | 6 | not yet created |
| `y = x` | 6 | 6 |
| `x = 10` | 10 | 6 |

If `x = x + 1` were an equation, you could subtract `x` from both sides and get $0 = 1$, which is false. As a command it is fine: read the old `x`, add 1, store the result back in `x`.

**The rule:** right side first, using current values; then store into the left name.

#### Idea 2: conditionals and boolean expressions

A **boolean** is a value that is either `True` or `False`. A **boolean expression** is anything that works out to one of those two.

| Written | Meaning |
| --- | --- |
| `a == b` | a equals b (this one *asks*; a single `=` *stores*) |
| `a != b` | a does not equal b |
| `a < b`, `a <= b` | less than; less than or equal to |
| `a > b`, `a >= b` | greater than; greater than or equal to |
| `p and q` | True only when both are True |
| `p or q` | True when at least one is True, including both |
| `not p` | flips True and False |

A **conditional** runs some lines only when a boolean expression (the **condition**) is True. Each group of lines it controls is a **branch**.

```python
if temperature > 30:
    advice = "stay in"
else:
    advice = "go out"
```

The **indentation** (spaces at the start of a line) shows which lines belong to which branch.

An `if` differs from the implication "if P, then Q". An implication is a statement that is true or false. A Python `if` is an instruction: "when P holds right now, do this."

#### Idea 3: turning a written description into a function

A **specification** is a description of what the code must do, without saying how. A **function** is a named block of code that receives some values, works with them, and hands a result back.

```python
def add_tip(bill, tip):      # bill and tip are parameters
    total = bill + tip
    return total             # hand this value back and stop

amount = add_tip(200, 30)    # a call; 200 and 30 are arguments
```

A **parameter** is a name waiting for a value. An **argument** is the value you supply. A **call** is the act of running the function; writing `def` alone runs nothing. `return` ends the function immediately.

**The blank-page procedure:**

1. **Names:** what values come in, and what goes back?
2. **Examples:** work out three answers by hand, before any code.
3. **Cases:** which conditions change the answer, and in what order?
4. **Code:** write the `def` line, the steps, and the `return`.
5. **Trace:** run your code by hand on the examples and compare. This is called **hand-tracing**.

#### Worked example

> **Specification:** A cinema ticket costs 200, reduced by 80 for anyone under 12 or at least 65, and reduced by a further 50 on Tuesdays.

**Step 1, names.** The answer depends on two things: `age` (a whole number) and `is_tuesday` (a boolean). One number goes back: the price.

**Step 2, examples.** Pick inputs that hit different cases and edges.

| Input | By hand | Why pick it |
| --- | --- | --- |
| age 30, not Tuesday | 200 | no discount |
| age 12, Tuesday | 150 | 12 is *not* under 12 |
| age 65, Tuesday | 70 | 65 *is* at least 65; both discounts |

**Step 3, cases.** There are two separate questions: "age discount?" and "Tuesday?". The word "further" says both can apply, so neither should block the other.

**Step 4, code.**

```python
def ticket_price(age, is_tuesday):
    price = 200                    # start from the normal price
    if age < 12 or age >= 65:      # either group gets the same cut
        price = price - 80         # update the running price
    if is_tuesday:                 # a new "if": checked regardless
        price = price - 50
    return price                   # hand back the final state
```

**Flow of the function:**

```mermaid
flowchart TD
    A["price = 200"] --> B{"age < 12 or age >= 65"}
    B -- True --> C["price = price - 80"]
    B -- False --> D{"is_tuesday"}
    C --> D
    D -- True --> E["price = price - 50"]
    D -- False --> F["return price"]
    E --> F
```

Both paths from the first question lead to the second. That is why the discounts can combine.

**Step 5, trace.**

| Input | Start | Age test | Price after | Tuesday test | Returns |
| --- | --- | --- | --- | --- | --- |
| (30, False) | 200 | False | 200 | False | **200** |
| (12, True) | 200 | False | 200 | True | **150** |
| (65, True) | 200 | True | 120 | True | **70** |

All three match Step 2.

Notice the converse trap: "under 12 gets the age discount" is true, but "got the age discount, so is under 12" is false. A 70-year-old gets it too.

### Faded Example

> **Specification:** A delivery costs 60, plus 25 if the parcel weighs more than 5 kilograms, but it is free for members whose order total is at least 1000.

Names and examples are done for you. Note that "free" overrides everything else, so that case can be settled first.

| Input (`weight`, `is_member`, `order_total`) | Expected |
| --- | --- |
| (3, True, 1000) | 0 |
| (5, False, 2000) | 60 |
| (8, True, 999) | 85 |

> [!question] Fill the four blanks, then trace all three inputs
>
> 
>
```python
def delivery_fee(weight, is_member, order_total):
    if is_member ___(1)___ order_total >= 1000:
        return ___(2)___
    fee = 60
    if weight ___(3)___ 5:
        fee = ___(4)___
    return fee
```

> [!check]- Answer & Why
>
> 1. `and`. Both must hold: being a member *and* a large enough order. With `or`, a non-member with a total of 2000 would ship free.
> 2. `0`. This `return` ends the function at once, so no extra charge can be added afterwards.
> 3. `>`. "More than 5" excludes 5 itself.
> 4. `fee + 25`. This updates the current fee. Writing just `25` would erase the 60.
>
> **Traces**
>
> - (3, True, 1000): first condition is True, returns **0**.
> - (5, False, 2000): first condition is False; `fee` is 60; `5 > 5` is False; returns **60**.
> - (8, True, 999): `999 >= 1000` is False, so the first condition is False; `fee` is 60; `8 > 5` is True; `fee` becomes 85; returns **85**.

### Boundary Conditions & Failure Modes

#### Order matters in a chain

`elif` means "otherwise, if". In an `if / elif / else` chain, Python tests from the top and runs **only the first** branch whose condition is True.

```python
def grade(score):            # broken
    if score >= 60:
        return "pass"
    elif score >= 90:
        return "distinction"
    else:
        return "fail"
```

`grade(95)` returns `"pass"`. No score can ever reach `"distinction"`, because every score of at least 90 is also at least 60. Test the narrower condition (`>= 90`) first.

#### State can change between two `if`s

```python
if light_on:
    light_on = False
if not light_on:
    light_on = True
```

This always ends with the light on. The first `if` may change the state that the second one then reads. To switch the light to its opposite, use `if ... else`, so that only one branch runs.

#### Common breakages

| Mistake | What happens | Fix |
| --- | --- | --- |
| `if x = 5:` | Python rejects it as a syntax (grammar) error | `if x == 5:` |
| `age < 12 or >= 65` | syntax error | `age < 12 or age >= 65` |
| `x == 1 or 2` | runs, but always counts as true: it means `(x == 1) or 2`, and Python treats the number 2 as true | `x == 1 or x == 2` |
| `print(price)` instead of `return price` | shows the value but hands nothing back | `return price` |
| a path with no `return` | the function hands back `None`, Python's "no value" | give every path a `return` |

#### What `else` really means

The `else` branch runs when the condition is **negated**. For `age < 12 or age >= 65`, that is `age >= 12 and age < 65`. Negating an `or` gives an `and` of the negations.

#### Where the procedure stops

- **Three correct traces are not a proof.** They show there exist inputs where the code works. The specification is a claim about *all* valid inputs. Choosing inputs at each edge and in each branch finds more bugs, but proving correctness comes later in the course.
- **A vague specification cannot be coded as it stands.** If it does not say what happens at exactly 5 kilograms, write down your assumption.
- **Fixed steps only.** Tasks that repeat a step an unknown number of times need tools from a later unit.

### Exit Check (Unassisted Problem & Transfer)

Close the sections above and use a blank page.

> [!question] Unassisted problem  
> Write a function for this specification, then hand-trace it on three inputs that you choose.
>
> *A parking fee is 40, plus 30 if the car stayed more than 3 hours, and the whole amount is then halved for residents.*

> [!check]- Answer & Why
>
> 
>
```python
def parking_fee(hours, is_resident):
    fee = 40
    if hours > 3:
        fee = fee + 30
    if is_resident:
        fee = fee / 2
    return fee
```
>
| Input | Trace of `fee` | Returns |
| --- | --- | --- |
| (3, False) | 40 | **40** |
| (4, False) | 40, then 70 | **70** |
| (4, True) | 40, then 70, then 35.0 | **35.0** |
>
> **Why this order:** "the whole amount is then halved" means the extra 30 must be added first. Halving first would give $40 / 2 + 30 = 50$ instead of 35.
>
> **Why `35.0`:** Python's `/` always produces a number with a decimal point. It is equal to 35.
>
> Your names may differ. Check that exactly 3 hours adds nothing.

> [!question] Transfer: when the old state matters  
> *A heater turns on if the temperature is below 18, turns off if it is above 22, and otherwise stays as it was.*
>
> (a) Write the function and trace three inputs.  
> (b) A classmate's version is the single line `return temperature < 18`. Give one input where it fails.

> [!check]- Answer & Why  
> **(a)** "Stays as it was" means the old state is something the function must be given, so it is a parameter.
>
> 
>
```python
def next_heater(temperature, heater_on):
    if temperature < 18:
        return True
    elif temperature > 22:
        return False
    else:
        return heater_on
```
>
| Input | Branch | Returns |
| --- | --- | --- |
| (15, False) | first | **True** |
| (20, True) | `else` | **True** |
| (20, False) | `else` | **False** |
>
> The last two have the same temperature but different answers, because the previous state differs.
>
> **(b)** Temperature 20 with the heater on. The specification says it stays on (`True`), but `20 < 18` is `False`. This one counterexample is enough to show the classmate's version does not meet the specification for all inputs.

### Retention Anchors

**Decision triggers**

| When the description says | Reach for |
| --- | --- |
| "plus", "reduced by", "then" | update a variable, and check the order |
| "if", "unless", "for anyone who" | a conditional |
| "and also", "a further" | separate `if`s |
| "otherwise", exactly one of several outcomes | `if / elif / else` |
| "stays as it was" | pass the old state in as a parameter |

**Always true**

- Assignment works out the right side first, then stores.
- A chain with an `else` runs exactly one branch.
- `return` ends the function immediately.

**Common error traps**

- Reading `=` as "equals".
- Mixing up `>` and `>=` at the edges.
- Putting a broad condition before a narrow one.
- Treating a few passing traces as proof.

**Blank-page routine:** Names → Examples → Cases → Code → Trace.
