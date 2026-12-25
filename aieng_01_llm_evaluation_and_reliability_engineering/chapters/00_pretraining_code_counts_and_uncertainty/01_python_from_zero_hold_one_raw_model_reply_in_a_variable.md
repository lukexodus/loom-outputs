## Python from zero: hold one raw model reply in a variable

### Advance Organizer

**Goal.** You will predict what a short Python script prints when it stores and inspects one reply, and use an error report to find the fault.

**Prerequisite refresher.** You can make a folder, save a plain-text file in it with a text editor, and find that file again.

**When this applies.** You have one reply from an AI system, something looks wrong, and you want the computer to inspect the exact text.

**Words you need**

| Term | Plain meaning |
| --- | --- |
| LLM (large language model) | A program that takes text in and produces text back |
| Reply | The text it produced |
| Raw | Exactly as received, with nothing tidied or retyped |
| Python | A programming language, and the program that carries out instructions written in it |
| Script | A text file of Python instructions, with a name ending in `.py` |
| Terminal | A window where you type commands to your computer (**Terminal** on macOS and Linux, **PowerShell** on Windows) |

**Setup.** In the terminal, type `python3 --version` (on Windows, `python --version`). A reply such as `Python 3.13.1` means you are ready. If you get an error, install Python 3 from [python.org](https://www.python.org/downloads/), then open a new terminal.

> [!question] Entry Prediction  
> Someone saves this script and runs it. Write down everything you expect to see on the screen. A line starting with `print` displays whatever is inside its parentheses.
>
> 
>
```python
reply = "5"
print(reply + reply)
print(reply == 5)
print(replly)
```

> [!check]- Answer & Why  
> You see `55`, then `False`, then an error report ending in `NameError: name 'replly' is not defined`.
>
> - `"5"` is in quotes, so it is **text**. Adding text to text joins it end to end: `55`.
> - `==` asks "are these the same?". The text `"5"` and the number `5` are not, so the answer is `False`.
> - Line 4 misspells `reply`. Lines 2 and 3 had **already run**, so their output stays on the screen.

### Conceptual Why + Worked Example

#### Start from the failure

A **failure trace** is the saved record of what went in and what came out when something went wrong. Here is one from a shop's support assistant:

```text
INPUT    How long do I have to return an item?
OUTPUT   You have 30 days to return your item.
TRUTH    The shop's policy is 14 days.
```

You can see the fault by eye. The aim is to make the computer see it too, because later you will have far more replies than you can read.

#### Step 1: write the script

Make a folder named `aieng`. In your text editor, type the following and save it inside that folder as `show_reply.py`.

```python
# Reply copied exactly from the support assistant
reply = "You have 30 days to return your item."
policy_days = 14
says_14 = "14" in reply

print(reply)
print(type(reply))
print(type(policy_days))
print(says_14)
print(type(says_14))
```

#### Step 2: run it from the terminal

A terminal is always "standing in" one folder. The command `cd` (change directory, meaning folder) moves it. Move to the folder that holds `aieng`, or give the full path, then run:

```text
cd aieng
python3 show_reply.py
```

On Windows, use `python show_reply.py`. You should see:

```text
You have 30 days to return your item.
<class 'str'>
<class 'int'>
False
<class 'bool'>
```

#### Why each line works

A **variable** is a name attached to a value, so you can use the value again without retyping it. Retyping a reply risks changing it, and then you are inspecting something the model never said.

| Line | What it does | Why |
| --- | --- | --- |
| `# Reply copied...` | Nothing; Python skips text after `#` | A note for the human reader |
| `reply = "..."` | Stores the text under the name `reply` | A single `=` means **store** |
| `policy_days = 14` | Stores a number | No quotes, so you can calculate with it |
| `says_14 = "14" in reply` | Asks whether the characters `14` appear inside the reply, and stores the answer | Turns "does it state the policy?" into something the computer can answer |
| `print(...)` | Displays a value | A script shows nothing unless you ask |
| `type(...)` | Reports what kind of value it is | The kind decides what you can do with it |

`False` on the fourth output line means the reply never mentions `14`. You have captured the failure.

#### Variables have types

A **type** is the kind of a value.

| Type | Python's name | Examples | Typical use |
| --- | --- | --- | --- |
| Text ("string") | `str` | `"30"`, `"Hello"` | Every raw reply |
| Whole number | `int` | `30`, `14` | Counting and arithmetic |
| Decimal number | `float` | `0.5`, `99.9` | Fractions and percentages |
| True/False ("Boolean") | `bool` | `True`, `False` | Answers to yes/no questions |

**The text `"5"` and the number `5` are different values.** Save this as `five_types.py` and run it:

```python
text_five = "5"
number_five = 5

print(text_five + text_five)
print(number_five + number_five)
print(text_five == number_five)
print(text_five + number_five)
```

```text
55
10
False
Traceback (most recent call last):
  File "/home/you/aieng/five_types.py", line 7, in <module>
    print(text_five + number_five)
          ~~~~~~~~~~^~~~~~~~~~~~~
TypeError: can only concatenate str (not "int") to str
```

("Concatenate" means join end to end.) Python refuses to guess whether you wanted `55` or `10`. You decide by converting: `int(text_five)` gives the number `5`, so `int(text_five) + number_five` is `10`.

This matters in evaluation. A model can answer `5` perfectly, and a check that compares the text `"5"` with the number `5` will still report `False`. Then the fault is in your check, not in the reply.

#### Read a traceback

A **traceback** is Python's report of where it stopped and why. Save this as `broken.py`:

```python
reply = "You have 30 days to return your item."
print("Reply received:")
print(repply)
print("Done")
```

```text
Reply received:
Traceback (most recent call last):
  File "/home/you/aieng/broken.py", line 3, in <module>
    print(repply)
          ^^^^^^
NameError: name 'repply' is not defined. Did you mean: 'reply'?
```

Your folder path will differ, and older Python versions show fewer markers. Read it in this order:

1. **Last line:** what went wrong. `NameError` means you used a name Python has never been given.
2. **`line 3`:** where Python stopped.
3. **The `^^^^^^` markers:** which part of that line.
4. **Fix that one thing, save, and run again.**

An error message does **not** mean the whole program is wrong. Line 2 ran correctly. Line 4 was never reached, so you know nothing about it yet.

```mermaid
flowchart TD
    A["Python reads the whole file"] --> B{"Is every line written in valid Python?"}
    B -- "no" --> S["SyntaxError: no line runs"]
    B -- "yes" --> L1["Line 1 runs: reply is stored"]
    L1 --> L2["Line 2 runs: 'Reply received:' appears"]
    L2 --> L3{"Line 3: is the name repply known?"}
    L3 -- "no" --> E["Traceback: Python stops here"]
    L3 -. "never reached" .-> L4["Line 4: would print Done"]
```

The top branch is the exception to "earlier lines still run". If you leave out a closing quote, as in `print("Done)`, Python cannot read the file at all. It reports a `SyntaxError` (a grammar mistake) and **nothing** prints, not even from the lines above.

| Last line starts with | Usual cause | First thing to check |
| --- | --- | --- |
| `NameError` | Misspelled name, or used before it was stored | Spelling and line order |
| `TypeError` | Mixed kinds of value, such as text plus number | The type of each value |
| `SyntaxError` | Missing quote or parenthesis | The marked line and the one above it |

### Faded Example

A new failure trace: the reply looks right, but a script reports it as wrong.

```text
INPUT    What is the delivery fee in pesos? Reply with the number only.
OUTPUT   50
TRUTH    50
SCRIPT   False
```

The faulty script stored `correct_fee = 50` and compared it with the raw reply.

> [!question] Faded step A: repair the check  
> Fill the three blanks in `fee_check.py` so that it prints `<class 'bool'>` and then `True`. Keep the raw reply unchanged.
>
> 
>
```python
reply = "50"
correct_fee = ______              # (1) a value that can match the reply
is_correct = reply ____ correct_fee   # (2) ask "are these the same?"
print(type(______))               # (3) show the kind of the answer
print(is_correct)
```

> [!check]- Answer & Why
>
> 
>
```python
reply = "50"
correct_fee = "50"
is_correct = reply == correct_fee
print(type(is_correct))
print(is_correct)
```
>
> 1. `"50"`, in quotes. The reply is text, so the expected value must be text too.
> 2. `==` compares. A single `=` would try to store, and Python would reject this line.
> 3. `is_correct`. It holds the result of a comparison, so its type is `bool`.
>
> Another route is `int(reply) == 50`. It works for `"50"`, but it stops with an error if the model replies `50 pesos`.

> [!question] Faded step B: locate the fault  
> This script gives the traceback below. State (1) what printed before the stop, (2) the line at fault, and (3) the smallest change that makes it show `60`.
>
> 
>
```python
reply = "50"
print("Checking the fee reply")
print(reply + 10)
print("Check finished")
```
>
> 
>
```text
File "/home/you/aieng/fee_total.py", line 3, in <module>
  print(reply + 10)
        ~~~~~~^~~~
TypeError: can only concatenate str (not "int") to str
```

> [!check]- Answer & Why
>
> 1. `Checking the fee reply` had already appeared. `Check finished` never did.
> 2. Line 3, which adds a number to text.
> 3. Change it to `print(int(reply) + 10)`. Converting at the point of calculation gives `60` and leaves the stored raw reply as it was.

### Boundary Conditions & Failure Modes

#### Holding a messy raw reply

A reply that contains quote marks or runs over several lines breaks ordinary `"..."`. Wrap it in three quotes. Add `r` in front so that backslashes are kept as written.

```python
reply = r"""The button says "Return".
Path: C:\new"""
```

This still fails if the reply itself contains three quote marks in a row, or ends with one.

#### When the procedure misleads or stalls

| Situation | What happens | What to do |
| --- | --- | --- |
| Invisible space: `"5 "` against `"5"` | `==` gives `False` although they look alike | Compare `len("5 ")`, which is `2`, with `len("5")`, which is `1`. `len` counts characters |
| `in` check: `"14" in reply` | It finds those characters **anywhere**, even inside `114` | Treat `True` as "the characters appear", not "the reply is right" |
| `int("50 pesos")` | `ValueError`: the text is not a plain whole number | Look at the raw text before converting |
| Script named `types.py` or after another part of Python | Confusing output or errors, because your file is picked up in place of Python's own | Use a specific name such as `five_types.py` |
| `can't open file` message | Wrong folder or wrong file name; this is not a traceback | `cd` to the right folder; check for a hidden `.txt` ending |
| Output does not change after an edit | The file was not saved | Save, then run again |
| Prompt shows `>>>` and your command fails | You are inside Python, not the terminal | Type `exit()` first |

#### What one reply can tell you

Inspecting one reply tells you about **that reply only**. A few good replies checked by hand do not show that the assistant is reliable. A public leaderboard (a ranked table comparing models) does not show that a model will state *your* shop's policy correctly. Later units build the tools for checking many replies from your own task.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Without running it, write (1) every line of normal output, (2) the line number and error type where it stops, and (3) a one-line fix that makes that line show `14`.
>
> 
>
```python
reply = "7"
days = 7
print("start")
print(reply + reply)
print(days + days)
print(reply == days)
print(reply + days)
print("finished")
```

> [!check]- Answer & Why
>
> 1. `start`, `77`, `14`, `False`.
> 2. It stops at line 7 with a `TypeError`. `reply` is text and `days` is a number, so Python will not add them.
> 3. `print(int(reply) + days)`. After this fix, `finished` also prints.
>
> Lines 3 to 6 ran normally. The fault is local to line 7.

> [!question] Transfer: no error message  
> The shop's policy is 14 days. What does this script print, is there a traceback, and what has gone wrong?
>
> 
>
```python
reply = "We no longer use the 14-day rule. You have 30 days."
says_14 = "14" in reply
print(says_14)
```

> [!check]- Answer & Why  
> It prints `True`, with no traceback. The reply is still wrong: it tells the customer 30 days.
>
> There are two faults. The **model** gave wrong information, and the **check** let it through because it only looked for the characters `14`. A script that runs without errors has done what you wrote, which may be less than what you meant.

### Retention Anchors

**Decision triggers**

| When you see | Do this |
| --- | --- |
| A suspicious reply | Store it raw in a variable before inspecting it |
| A comparison that "should" be `True` | Check both types, then look for extra spaces with `len` |
| A traceback | Read the last line, then the line number |

**Invariants**

- Quotes make text: `"5"` is not `5`.
- `=` stores; `==` asks.
- Lines run from top to bottom.
- An error while running keeps the earlier output and skips the rest.
- A `SyntaxError` stops the file before any line runs.

**Error traps**

- "There is an error, so everything is broken." Find the one line first.
- "No error, so the result is right." The check may be too weak.
- "This reply looked good, so the system works." You have seen one reply.
