## Code You Will Write: Values, Collections, and Functions

### Advance Organizer

**Goal.** By the end, you can predict by hand what a short function returns. You can also start from a blank file and write a function that pulls one value out of grouped data.

**Prerequisite refresher.** You can create, edit and save a plain text file. A **script** is a plain text file containing instructions for the computer to run from top to bottom.

**Setup assumption.** This unit uses the Python programming language, version 3, and assumes it is installed.

**When the procedure applies.** A program receives a bundle of information, such as an order with a customer and some items, and needs one specific piece of it.

**Why this matters for agents.** An **agent** is a program that asks an AI model what to do next and then does it. A **tool** is a piece of your code that the agent is allowed to use. A **trace** is a written record of what happened, step by step. Here is a simplified, made-up trace of an agent failing:

```text
goal    : tell the customer which city order A-17 ships to
step 1  : agent uses tool get_city
screen  : Batac
step 2  : agent receives from the tool: None
step 3  : agent replies: "Your order ships to None."
```

The correct city appeared on the screen, yet the agent never got it. This unit explains why.

---

> [!question] Entry Prediction  
> Reading hints: `def` starts a named set of instructions, the indented line belongs to it, `*` means multiply, and `=` stores something under a name.
>
> 
>
```python
def double_a(number):
    print(number * 2)

def double_b(number):
    return number * 2

first = double_a(5)
second = double_b(5)
```
>
> Write down (1) what appears on the screen, (2) what `first` holds, and (3) what `second` holds.

> [!check]- Answer & Why
>
> 1. The screen shows `10` **once**.
> 2. `first` holds `None`, which is Python's value for "nothing here".
> 3. `second` holds `10`.
>
> `print` shows something to a person looking at the screen. `return` hands something back to the code that asked for it. `double_a` displays 10 but hands back nothing. `double_b` hands back 10 but displays nothing.

---

### Conceptual Why + Worked Example

#### 1. Values and variables

A **value** is one piece of information. A **variable** is a name you attach to a value so you can use it later.

```python
city = "Batac"
quantity = 3
price = 12.5
paid = True
```

| Kind of value | Example | How to recognize it |
| --- | --- | --- |
| Text (programmers say **string**) | `"Batac"` | Has quotation marks |
| Whole number | `3` | Digits only |
| Decimal number | `12.5` | Has a decimal point |
| **Boolean** (a yes/no value) | `True`, `False` | Capital first letter, no quotes |

In algebra, `=` states that two sides are equal. In Python, `=` is an instruction: **work out the right side, then store it under the name on the left**.

```python
quantity = 3
quantity = quantity + 1
```

As an equation, the second line has no solution. As an instruction, it takes 3, adds 1, and stores 4.

Quotation marks matter. `3` is a number you can calculate with. `"3"` is text that happens to look like a number.

#### 2. Lists and dictionaries

A **list** holds values in order, inside square brackets. You ask for a value by its **position**, and positions start at **0**.

```python
items = ["rice", "salt", "oil"]
print(items[0])
print(items[1])
```

This shows `rice`, then `salt`. Position counts how many steps you are from the start, so the first item is zero steps away.

A **dictionary** holds labelled values, inside curly braces. Each label is called a **key**. You ask for a value by its key.

```python
customer = {"name": "Ana", "city": "Batac"}
print(customer["city"])
```

This shows `Batac`.

| Container | Written with | You ask by | Question it answers |
| --- | --- | --- | --- |
| List | `[ ]` | Position number | "What is at position 1?" |
| Dictionary | `{ }` | Key | "What is stored under `city`?" |

#### 3. Containers inside containers

A value in a list or dictionary can itself be a list or dictionary. This is called **nesting**.

```python
order = {
    "id": "A-17",
    "paid": True,
    "customer": {"name": "Ana", "city": "Batac"},
    "items": [
        {"name": "rice", "quantity": 2},
        {"name": "salt", "quantity": 1},
    ],
}
```

The same data drawn as a tree. Each arrow is **one pair of square brackets**.

```mermaid
flowchart TD
    O["order: dictionary"]
    O -->|"['id']"| I["'A-17'"]
    O -->|"['paid']"| P["True"]
    O -->|"['customer']"| C["dictionary"]
    O -->|"['items']"| L["list"]
    C -->|"['name']"| CN["'Ana'"]
    C -->|"['city']"| CC["'Batac'"]
    L -->|"[0]"| A["dictionary"]
    L -->|"[1]"| B["dictionary"]
    A -->|"['name']"| AN["'rice'"]
    A -->|"['quantity']"| AQ["2"]
    B -->|"['name']"| BN["'salt'"]
    B -->|"['quantity']"| BQ["1"]
```

To reach `salt`, follow the arrows and copy their labels in order: `order["items"][1]["name"]`.

> [!question] Quick Trace  
> What does `order["items"][0]["quantity"]` give you? What kind of value do you hold after each pair of brackets?

> [!check]- Answer & Why
>
| Expression so far | What you hold |
| --- | --- |
| `order` | dictionary |
| `order["items"]` | list |
| `order["items"][0]` | dictionary (the rice entry) |
| `order["items"][0]["quantity"]` | the number `2` |
>
> The kind of thing you hold decides what goes in the next brackets: a key for a dictionary, a position for a list.

#### 4. Functions: inputs and return values

A **function** is a named set of instructions that you can use repeatedly.

```python
def line_total(price, quantity):
    total = price * quantity
    return total

amount = line_total(12.5, 4)
```

- `def line_total(...)` **defines** the function. The instructions are recorded but not yet run.
- `price` and `quantity` are **inputs** (also called **parameters**): names that receive values each time the function is used.
- The indented lines are the **body**. Indent them by four spaces.
- `line_total(12.5, 4)` **calls** the function, which means runs it. Inputs are filled in order.
- `return total` ends the function and hands the value back. The call is effectively replaced by `50.0`, which is then stored in `amount`.

This is the difference behind the failing trace:

```mermaid
flowchart LR
    A["Code that calls get_city"] -->|"gives the order as input"| F["get_city body"]
    F -->|"print(city)"| S["Screen: a person can read it"]
    F -->|"return city"| R["Caller: the program can use it"]
```

> [!question] Diagnose the Trace  
> The agent's tool was written like this. Why did the agent receive `None`?
>
> 
>
```python
def get_city(order_data):
    print(order_data["customer"]["city"])
```

> [!check]- Answer & Why  
> The function has no `return`, so it hands back `None`. It did find `Batac`, but sent it only to the screen. The fix is to replace the `print` line with `return order_data["customer"]["city"]`.

#### 5. Running a script and reading its output

1. Save your file with a name ending in `.py`, for example `first.py`.
2. Open a **terminal**, a window where you type commands. On Windows, look for "Terminal" or "PowerShell"; on macOS or Linux, "Terminal".
3. Move to your file's folder: type `cd`, a space, the folder's location in quotation marks, then press Enter.
4. Type `python first.py` and press Enter. If that command is not found, try `python3 first.py` (or `py first.py` on Windows).

The screen shows what your script **prints**, plus any error reports. Returned values stay invisible unless you print them. A script with no `print` can run correctly and show nothing.

#### 6. Worked example

**Task:** write a function that returns the name of the second item in an order.

```python
# Lines starting with # are notes for people. Python ignores them.

# Step 1: write sample data first, so you can see its shape.
order = {
    "id": "A-17",
    "items": [
        {"name": "rice", "quantity": 2},
        {"name": "salt", "quantity": 1},
    ],
}

# Step 2: define a function with one input.
def second_item_name(order_data):
    items = order_data["items"]   # ask by key: we now hold a list
    second = items[1]             # position 1: we now hold a dictionary
    name = second["name"]         # ask by key: we now hold text
    return name                   # hand the text back

# Step 3: call it, keep the result, then show it.
result = second_item_name(order)
print(result)
```

Output:

```text
salt
```

**Why each choice works**

| Choice | Reason |
| --- | --- |
| Data written first | You trace a route you can see instead of guessing it |
| Input named `order_data` | It is the function's own name for whatever you pass in |
| One step per line | If a step is wrong, you can print that step and inspect it |
| `return`, not `print`, inside | Other code can use the answer |
| `print` outside | A person can check the answer |

Once you understand the steps, `return order_data["items"][1]["name"]` does the same job in one line.

---

### Faded Example

Create `first.py`, copy the full `order` from section 3, and add each function below it. Fill every `____` before running.

> [!question] Step A: fill three blanks
>
> 
>
```python
def shipping_city(order_data):
    customer = order_data[____]
    city = customer[____]
    ____ city

print(shipping_city(order))
```

> [!check]- Answer & Why
>
> 
>
```python
def shipping_city(order_data):
    customer = order_data["customer"]
    city = customer["city"]
    return city
```
>
> Output: `Batac`. Both lookups use keys, in quotes, because both containers are dictionaries. `return` passes the city to `print`, which displays it.

> [!question] Step B: write the body  
> Return **double** the quantity of the **first** item.
>
> 
>
```python
def double_first_quantity(order_data):
    first = ____
    quantity = ____
    ____

print(double_first_quantity(order))
```

> [!check]- Answer & Why
>
> 
>
```python
def double_first_quantity(order_data):
    first = order_data["items"][0]
    quantity = first["quantity"]
    return quantity * 2
```
>
> Output: `4`. The first item is at position `0`. Its quantity is the number 2, so multiplying gives 4.

---

### Boundary Conditions & Failure Modes

#### Loud failures: Python stops and reports

```python
customer = {"name": "Ana", "city": "Batac"}
print(customer["town"])
```

The report looks similar to this (layout varies by version):

```text
Traceback (most recent call last):
  File "first.py", line 2, in <module>
    print(customer["town"])
KeyError: 'town'
```

Python calls this report a **traceback**. Read the **last line first** to learn what went wrong, then the line number to learn where.

| Mistake | Last line mentions |
| --- | --- |
| Key that does not exist (keys are case-sensitive) | `KeyError` |
| Position past the end of a list | `IndexError` |
| Using a key on a list, such as `items["name"]` | `TypeError` |
| Adding text to a number, `"3" + 1` | `TypeError` |
| Missing or uneven indentation | `IndentationError` |

#### Quiet failures: no report, wrong result

- **Missing `return`:** the caller gets `None`. The script may fail later, far from the real mistake, or show `None` to a customer.
- **Number stored as text:** `"3" * 2` gives `"33"`, not `6`.
- **Wrong position:** `items[1]` when you meant the first item gives a valid but wrong item.
- **Lines after `return`:** they never run, because `return` ends the function.

Quiet failures are especially risky in agents, because the next step may accept the wrong value and act on it.

**Limit of this procedure.** It assumes you know the shape of the data and that every key and position you need is present. Handling data that varies comes in the next unit.

---

### Exit Check (Unassisted Problem & Transfer)

Do these without looking back.

> [!question] 1. Predict by hand
>
> 
>
```python
def mystery(box):
    first = box["counts"][0]
    print(box["label"])
    return first + box["counts"][2]

answer = mystery({"label": "pens", "counts": [4, 7, 5]})
print(answer * 2)
```
>
> What appears on the screen, in order?

> [!check]- Answer & Why
>
> 
>
```text
pens
18
```
>
> The call runs first, so `pens` is printed from inside the function. Position 0 holds 4 and position 2 holds 5, so the function returns 9. The last line shows 9 × 2. The `print` in the middle does not end the function or change what is returned.

> [!question] 2. Write from a blank file  
> Create `loans.py`. Type in this data, then write a function with **two inputs**, the record and a position, that returns the title of the book in the loan at that position. Call it for the second loan and print the result.
>
> 
>
```python
record = {
    "member": "Lito",
    "loans": [
        {"book": {"title": "Noli", "pages": 400}, "returned": True},
        {"book": {"title": "Fili", "pages": 350}, "returned": False},
    ],
}
```

> [!check]- Answer & Why
>
> 
>
```python
def loan_title(record_data, position):
    loan = record_data["loans"][position]
    return loan["book"]["title"]

print(loan_title(record, 1))
```
>
> Place this below the data. The output is `Fili`. The second loan is at position `1`. `position` has no quotes because it is a variable holding a number, while `"loans"`, `"book"` and `"title"` are literal keys.

> [!question] 3. Transfer: repair a new failure  
> An agent wants the first reading from the **south** station so it can double it. The screen shows `31`, then an error report.
>
> 
>
```python
stations = [
    {"name": "north", "values": [28, 29]},
    {"name": "south", "values": [31, 30]},
]

def south_first(data):
    print(data[1]["values"][0])

result = south_first(stations)
print(result * 2)
```
>
> Explain why `31` appears **and** the script still fails. Repair it and predict the new output.

> [!check]- Answer & Why  
> The function prints `31` but returns `None`. The failure happens on the last line, where Python cannot multiply `None` by 2 and reports a `TypeError`. The **cause** is inside the function, while the **symptom** appears later.
>
> 
>
```python
def south_first(data):
    return data[1]["values"][0]
```
>
> The new output is `62`. The `31` no longer appears, because nothing prints it. Here the outer container is a list, so the first brackets take a position instead of a key.

---

### Retention Anchors

**Decision triggers**

| When you need to... | Use |
| --- | --- |
| Keep one value for later | A variable |
| Keep things in order | A list, asked by position |
| Keep labelled things | A dictionary, asked by key |
| Reuse steps and get an answer back | A function with `return` |
| See what a value is | `print` |

**Invariants (always true)**

- List positions start at `0`.
- Each pair of brackets moves one level into the data.
- Defining a function does not run it. Calling it does.
- A function that finishes without returning a value gives back `None`.
- `print` is for people reading the screen. `return` is for the code that called the function.

**Error traps**

- "I saw it on the screen, so the program has it." Check for `return`.
- "`"3"` and `3` are the same." One is text and one is a number.
- "No error means correct." Compare the output with your hand prediction.

**Three-question routine before running any function:** What goes in? What route do the brackets follow? What comes back?
