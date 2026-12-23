## Names Point to Objects

**Refresher (from ch00.it01):** you save code in a `.py` file and run it from its folder with `python file.py`, while a REPL is a live session where you type one line at a time.

### Advance Organizer

**Where this fits:** this is unit 2 of 72, still in pre-training on the language core.

**The problem it solves:** almost every Python program gives names to things and then uses those names. If your picture of a name is wrong, you can read a script, feel sure of the output, and be wrong. Here you build a picture you can draw by hand and keep using.

**What you will be able to do:** type a short script from memory, draw what each line changes, and predict the output before running it.

> [!question] Entry Prediction  
> `print(...)` shows on screen the value of whatever is inside the parentheses. Commit to both answers before going on.
>
> 
>
```python
a = 5
b = a
a = 8
print(a)
print(b)
```
>
> 1. What two lines of output appear?
> 2. Just after line 2, does Python hold **one** number 5 or **two**?

> [!check]- Answer & Why
>
> 1. `8`, then `5`.
> 2. **One.** Line 2 gives the same 5 a second name. It does not make a copy.
>
> If you got question 1 right but answered "two", that is worth noticing. A wrong picture can still predict this output. You will run a test below that tells the two pictures apart.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: tags tied to items

Picture a workshop table with items on it. You tie a paper tag reading `x` to one item. You can tie a second tag, `y`, to **the same item**. Still one item, now with two tags. Moving tag `x` to another item leaves tag `y` where it was.

In Python:

- An **object** is a thing Python holds while your program runs, such as a number or a piece of text. These are the items.
- A **name** is a word you choose to refer to an object. These are the tags.

Every object has two features you care about now:

- A **value**: its content, such as five, or the letters `hello`.
- A **type**: what kind of thing it is.

| You write | Type name in Python | Plain meaning |
| --- | --- | --- |
| `5` | `int` | whole number (integer) |
| `"hello"` | `str` | text (string), written inside quotes |
| `2.5` | `float` | number with a decimal point |

#### Run it: ask an object its type

Save this as `types_demo.py` and run it. `type(x)` reports the type of the object that `x` refers to. Anything after `#` is a note for humans, which Python ignores.

```python
x = 5               # a whole number
greeting = "hello"  # text
price = 2.5         # a number with a decimal point

print(x)
print(type(x))
print(greeting)
print(type(greeting))
print(price)
print(type(price))
```

Output:

```text
5
<class 'int'>
hello
<class 'str'>
2.5
<class 'float'>
```

Read `<class 'int'>` as "the type is `int`". **Class** is another word Python uses for type.

#### Representational: draw the arrows

The line `x = 5` is called **binding**: it attaches the name `x` to the object 5. Read `=` as "now refers to". Draw it like this:

```text
x ──> [int 5]
```

The box is the **object**. The name sits outside it and points in.

#### Worked Example: draw after every line

Type this into `trace.py`. Here `+` is ordinary addition.

```python
score = 5
best = score
score = score + 1
print(score)
print(best)
```

**Line 1: `score = 5`**

```text
score ──> [int 5]
```

*Why:* Python takes the object on the right and attaches the name on the left to it. `score` is new, so it comes into being now.

**Line 2: `best = score`**

```text
score ──> [int 5]
best  ─────┘
```

*Why:* the right side is a name, so Python follows its arrow and finds the object 5. It attaches `best` to that same object. The arrow goes to the **object**, never to the name `score`.

**Line 3: `score = score + 1`**

```text
score ──> [int 6]
best  ──> [int 5]
```

*Why, in order:*

1. Work out the right side first. `score` currently leads to 5, and 5 + 1 gives 6.
2. Move the `score` arrow to the object 6.
3. Touch nothing else. `best` still points at 5.

Moving an existing name to a different object is called **rebinding**.

**Lines 4 and 5** follow each arrow and show the value:

```text
6
5
```

The last two states side by side:

```mermaid
flowchart LR
    subgraph S1["After line 2: best = score"]
        a1(["name: score"]) --> o1["object<br/>type int, value 5"]
        b1(["name: best"]) --> o1
    end
    subgraph S2["After line 3: score = score + 1"]
        a2(["name: score"]) --> o3["object<br/>type int, value 6"]
        b2(["name: best"]) --> o2["object<br/>type int, value 5"]
    end
```

#### Abstract: the rule

For any line shaped `name = right side`:

1. **Get one object** from the right side, using the arrows as they are now.
2. **Point** the name on the left at that object.
3. **Leave every other arrow alone.**

Four facts follow:

- A name refers to exactly one object at any moment.
- One object can have many names.
- `new_name = old_name` does not copy anything.
- Rebinding one name never moves another.

#### Faded Example

> [!question] Finish the drawings  
> Lines 1 and 2 are drawn for you. Draw lines 3, 4 and 5, then predict the output.
>
> 
>
```python
cups = 3          # line 1
spare = cups      # line 2
cups = cups + 4   # line 3
mug = spare       # line 4
spare = "empty"   # line 5
print(cups)
print(spare)
print(mug)
```
>
> 
>
```text
After line 1:   cups  ──> [int 3]

After line 2:   cups  ──> [int 3]
                spare ─────┘

After line 3:   ?
After line 4:   ?
After line 5:   ?
```

> [!check]- Answer & Why
>
> 
>
```text
After line 3:   cups  ──> [int 7]
                spare ──> [int 3]

After line 4:   cups  ──> [int 7]
                spare ──> [int 3]
                mug   ─────┘

After line 5:   cups  ──> [int 7]
                spare ──> [str "empty"]
                mug   ──> [int 3]
```
>
> Output:
>
> 
>
```text
7
empty
3
```
>
> `mug` was attached to the **object** that `spare` referred to at line 4. It did not attach to `spare` itself, so rebinding `spare` later has no effect on `mug`.

### First-Principles Mechanism & Misconceptions

#### Why it works this way

Python keeps objects, and separately keeps a record of which name leads to which object, much like a contact list leads from a name to a phone. Binding writes or updates one entry in that record.

This explains why the right side goes first: there must be an object in hand before a name can be attached to it.

#### Misconception 1: "A variable is a box holding its own copy"

A **variable** is the common word for a name like `x`. The box picture says `b = a` puts a second copy of the value into a second box.

To test this you need a way to tell objects apart. `id(a)` gives the **identity number** of the object that `a` refers to. Two objects that exist at the same time always have different identity numbers.

> [!question] Predict
>
> 
>
```python
a = 5000
b = a
print(id(a))
print(id(b))
a = a + 1
print(id(a))
print(id(b))
```
>
> The script prints four long numbers. Which of the four will match each other? Decide, then run it.

> [!check]- Answer & Why  
> **Refute:** the 1st, 2nd and 4th match. The 3rd is different. The actual digits vary between computers and runs, so compare only which ones are equal.
>
> The box picture expects the 1st and 2nd to differ, since it claims there are two copies. They are identical: there is **one object with two names**.
>
> **Repair:**
>
> 
>
```text
after b = a:        a ──> [int 5000] <── b

after a = a + 1:    a ──> [int 5001]
                    b ──> [int 5000]
```
>
> Only `a` moved. `b` still leads to the original object, so its identity number is unchanged.

**Why this matters later:** with numbers and text, the box picture often predicts the right printed output, so it can hide for a long time. Later you will meet objects whose contents can be changed. A change made through one name is then visible through every name attached to that object. The tag picture predicts this; the box picture does not.

#### Misconception 2: "`x = x + 1` is impossible"

> [!question] Predict  
> In algebra, try to solve $x = x + 1$ for $x$. Then predict what this script does:
>
> 
>
```python
x = 10
x = x + 1
print(x)
```

> [!check]- Answer & Why  
> **The algebra:** subtracting $x$ from both sides gives $0 = 1$, so no number satisfies it.
>
> **Refute:** the script runs and prints `11`.
>
> **Repair:** Python's `=` is not a claim that two sides are equal. It is an **instruction**, carried out in time order:
>
| Moment | What happens | `x` leads to |
| --- | --- | --- |
| before line 2 | nothing yet | 10 |
| right side | read `x`, add 1, get 11 | 10 |
| binding | move `x` | 11 |
>
> The `x` on the right means the object **before** the move. The `x` on the left is the name about to be moved.

Because `=` is an instruction, it has a direction. `x = 5` works. `5 = x` is rejected, and Python will not run the file, because `5` is not a name that can be attached to anything.

#### Boundary conditions

- **A name must be bound before you read it.** If `total = total + 1` is the first line to mention `total`, Python stops with an error: there is no arrow to follow.
- **Names last only for one run.** Each `python file.py` starts without any names you made in earlier runs or in a REPL.
- **Do not use `id` to ask whether two values match.** Two equal values written separately may or may not be one shared object. The guarantee you can rely on is that `b = a` shares.
- **Naming rules:** use letters, digits and underscores, and do not start with a digit. Capitals matter, so `Total` and `total` are different names.
- **Avoid reusing `print`, `type` or `id` as your own names.** They are names too. After `print = 5`, the name `print` no longer shows things on screen in that run.

### Contrasting Cases

| Code | What the right side is | Result |
| --- | --- | --- |
| `second = first` | a name: follow its arrow | `second` shares the object `first` has |
| `second = "first"` | text in quotes | `second` refers to the letters f-i-r-s-t |
| `n = 10` | a whole number | prints `10`, type `int` |
| `t = "10"` | text | also prints `10`, type `str` |
| `10 = n` (non-example) | the left side is not a name | rejected, nothing runs |

**Same name, different types** is allowed:

```python
item = 7
print(type(item))    # <class 'int'>
item = "seven"
print(type(item))    # <class 'str'>
```

The type belongs to the **object**, not to the name. `item` moved from an `int` object to a `str` object. Being allowed does not make it a good habit: a name that keeps one kind of meaning is easier to read.

### Exit Check (Unassisted Production)

Close your notes and scroll no higher than this heading. Answer each before opening it.

> [!question] 1. Mechanism recall  
> List the three steps Python performs for `name = right side`. Then say what `b = a` copies.

> [!check]- Answer & Why
>
> 1. Get one object from the right side.
> 2. Point the left name at it.
> 3. Leave every other arrow alone.
>
> `b = a` copies **no object**. It attaches a second name to the same one. The order matters because a line such as `a = a + 1` reads the old arrow before moving it.

> [!question] 2. Discrimination  
> Draw the final arrows and predict the output.
>
> 
>
```python
city = "Oslo"
town = city
place = "city"
city = "Lima"
print(town)
print(place)
print(city)
```

> [!check]- Answer & Why
>
> 
>
```text
city  ──> [str "Lima"]
town  ──> [str "Oslo"]
place ──> [str "city"]
```
>
> Output:
>
> 
>
```text
Oslo
city
Lima
```
>
> `town = city` had no quotes, so Python followed the arrow to "Oslo". `place = "city"` had quotes, so it is just four letters with no link to the name `city`.

> [!question] 3. Write it from a blank file  
> Create `prices.py` and write, from memory, a script that:
>
> 1. binds `price` to 40
> 2. binds `original` to the same object
> 3. raises `price` by 5, using its current value
> 4. shows `price`, then `original`, then the type of `price`
>
> Draw the arrows after each of the first three lines and write your predicted output. Only then run it.

> [!check]- Answer & Why
>
> 
>
```python
price = 40
original = price
price = price + 5
print(price)
print(original)
print(type(price))
```
>
> 
>
```text
line 1:   price ──> [int 40]
line 2:   price ──> [int 40] <── original
line 3:   price ──> [int 45]     original ──> [int 40]
```
>
> Output:
>
> 
>
```text
45
40
<class 'int'>
```
>
> `price = 45` would give the same output here, but it ignores requirement 3: it would be wrong if the starting price changed. If `original` showed 45 in your prediction, you drew its arrow to the name `price` instead of to the object.

> [!question] 4. Novel transfer: the broken swap  
> Someone wants to exchange what two names refer to:
>
> 
>
```python
left = "tea"
right = "coffee"
left = right
right = left
print(left)
print(right)
```
>
> Predict the output, explain the failure with arrows, and write a working version using only single `name = name` lines.

> [!check]- Answer & Why  
> It prints `coffee` twice. After `left = right`, both names lead to "coffee", and no name leads to "tea" any more, so you cannot get it back. `right = left` then changes nothing.
>
> The fix is to keep an arrow on "tea" before moving `left`:
>
> 
>
```python
left = "tea"
right = "coffee"
spare = left    # spare holds on to "tea"
left = right    # left moves to "coffee"
right = spare   # right moves to "tea"
print(left)     # coffee
print(right)    # tea
```

> [!question] 5. Spiral link: REPL and script  
> In a REPL you type `x = 5`, then `x`, and you see `5`. You exit. What happens when you run each of these files with `python file.py`?
>
> File A:
>
> 
>
```python
x = 5
x
```
>
> File B:
>
> 
>
```python
print(x)
```

> [!check]- Answer & Why  
> **File A** runs and shows nothing. A REPL displays the value of a line like `x` for you, but a script shows only what you ask it to, for example with `print`.
>
> **File B** stops with an error saying that `x` is not defined. The binding lived in the REPL session and ended with it. A script run starts without it.

### Retention Anchors

**Primitives**

- **Object:** a thing with a type and a value, plus an identity number that tells it apart.
- **Name:** a tag that refers to one object.
- **Binding (`=`):** attach the left name to the right side's object.
- **Rebinding:** move an existing name to a different object.

**Causal edges**

- Right side first → the old arrow can be used to choose the new object.
- `b = a` → one object with two names.
- Rebind `a` → `b` stays put.
- Quotes → literal text; no quotes on a word → follow that name's arrow.

**Refuted**

- ✗ "A variable is a box with its own copy." Matching `id` numbers show one shared object.
- ✗ "`x = x + 1` is impossible." `=` is an instruction carried out in order, not an equation.

**Review tomorrow:** from a blank file, rewrite the swap from question 4 and draw the arrows after every line.

**Next (ch00.it03):** more ways to work out the right side, how to compare values, and how to make a program choose between paths.
