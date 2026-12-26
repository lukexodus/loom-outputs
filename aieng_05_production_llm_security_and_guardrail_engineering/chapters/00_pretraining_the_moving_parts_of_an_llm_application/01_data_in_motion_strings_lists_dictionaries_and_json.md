## Data in Motion: Strings, Lists, Dictionaries, and JSON

### Advance Organizer

**Goal.** Starting from a blank file, you will build a small chat history in Python, turn it into JSON text, turn that text back into Python data, and predict every result.

**What you need.** You can create a file in a text editor and run a command. This unit uses Python 3: save code in a file ending in `.py`, then run `python3 filename.py` (on Windows, often `python filename.py`).

**When this procedure applies.** Use it whenever organized information must leave your running program as text (to be saved or sent) and be rebuilt later. Applications built around a language model do this constantly. The attacks you will study later in this course travel inside this kind of data, so you need to see exactly where one piece of text ends and the next begins.

**Reading the code.** Five spellings appear throughout. Copy them as written for now.

| You write | It means |
| --- | --- |
| `name = something` | Attach a label (a **variable**) to a value |
| `print(x)` | Show `x` on the screen |
| `len(x)` | Count the items or characters in `x` |
| `type(x)` | Tell what kind of thing `x` is |
| `# note` | A comment, which Python ignores |

Start each line of code at the left edge, because Python treats leading spaces as meaningful. Inside brackets you may break lines freely.

> [!question] Entry Prediction  
> `message` holds two labeled pieces of information. `packed` is what `json.dumps` makes from it.
>
> 
>
```python
import json                      # load Python's built-in JSON toolkit
message = {"sender": "Ana", "text": "Hi"}
packed = json.dumps(message)
print(message["text"])
print(packed["text"])
```
>
> What does each `print` line do? Commit to an answer before opening the key.

> [!check]- Answer & Why  
> The first prints `Hi`. The second **stops the program with an error**: `TypeError: string indices must be integers` (newer versions add `, not 'str'`).
>
> `message` is a dictionary, so you can ask it for the item labeled `"text"`. `packed` is JSON text: one long run of characters that only *looks like* a dictionary. It has no labels to look up.

---

### Conceptual Why + Worked Example

#### Shape 1: the string

A **string** is a piece of text: an ordered run of characters. You mark where it starts and ends with quotes.

```python
greeting = "Hi"
print(greeting)        # Hi
print(len(greeting))   # 2
```

The outer quotes are boundary markers. They are not part of the text, which is why the length is 2.

Python accepts `"double"` or `'single'` quotes. To put a quote mark *inside* a string bounded by the same mark, place a backslash before it:

```python
line = "She said \"no\""
print(line)            # She said "no"
```

The `\"` means "this quote is ordinary text, so do not end the string here." This is called **escaping**. Keep it in mind, because it decides what counts as content and what counts as structure.

#### Shapes 2 and 3: the dictionary and the list

A **dictionary** stores labeled items. Each label is a **key**, and the thing stored under it is its **value**. It uses curly braces.

```python
message = {"sender": "Ana", "text": "Hi"}
print(message["text"])   # Hi
print(len(message))      # 2  (two key-value pairs)
```

A **list** stores items in order. It uses square brackets, and you pick an item by position, **counting from 0**.

```python
names = ["Ana", "Ben"]
print(names[0])          # Ana
print(names[1])          # Ben
```

| Question you are asking | Shape | How you pick an item |
| --- | --- | --- |
| "Which came first, second, third?" | List `[ ]` | By position: `names[0]` |
| "What is this item's sender?" | Dictionary `{ }` | By key: `message["sender"]` |

A chat history needs both: **order** between messages, and **labels** within each message. So it is a list of dictionaries.

#### Shape 4: JSON text

Your list and dictionaries live in the running program's memory. A file cannot hold that live structure, only characters. **JSON** (JavaScript Object Notation) is an agreed way of writing structured data as text, used by many programming languages.

- **Serialization** (packing): data → JSON text, written `json.dumps(data)`. Read `dumps` as "dump to string."
- **Parsing** (unpacking): JSON text → data, written `json.loads(text)`. Read `loads` as "load from string."

```mermaid
flowchart LR
    A["Python data<br/>list of dictionaries<br/>pick items by position or key"] -->|"json.dumps (pack)"| B["JSON text<br/>one string<br/>characters only"]
    B -->|"json.loads (parse)"| C["New Python data<br/>same contents<br/>separate copy"]
```

#### Worked example: the full round trip

Save this as `roundtrip.py` and run it.

```python
import json

# Step 1: one dictionary per message.
# Why: keys record what each piece of text means.
first = {"sender": "Ana", "text": "Hi"}
second = {"sender": "Bot", "text": "Hello, Ana"}

# Step 2: put them in a list.
# Why: a list preserves who spoke first.
messages = [first, second]

# Step 3: pack into JSON text.
# Why: text can be saved or sent.
wire = json.dumps(messages)

# Step 4: parse the text.
# Why: we need keys and positions again.
restored = json.loads(wire)

# Step 5: inspect both the kind and the contents.
print(messages[1]["text"])
print(wire)
print(type(wire))
print(type(restored))
print(restored == messages)   # == asks "are these equal?"
print(wire == messages)

# Step 6: change the copy, then look at the original.
restored[0]["text"] = "Changed"
print(messages[0]["text"])
```

Output:

```text
Hello, Ana
[{"sender": "Ana", "text": "Hi"}, {"sender": "Bot", "text": "Hello, Ana"}]
<class 'str'>
<class 'list'>
True
False
Hi
```

#### Why each result happens

- `messages[1]["text"]` reads left to right: take the list, take position 1 (the second message), then take its `"text"`.
- `<class 'str'>` means "this is a string." JSON text is an ordinary string whose characters follow JSON's writing rules.
- `restored == messages` is `True` because the contents match.
- `wire == messages` is `False` because a string is not a list, even when they look alike on screen.
- The last line is still `Hi` because parsing built **new** data. Editing it leaves the original alone.

JSON also spells some values differently from Python:

| Meaning | In Python | In JSON text |
| --- | --- | --- |
| Yes / no | `True` / `False` | `true` / `false` |
| Nothing here | `None` | `null` |
| Number | `3` | `3` |
| Text | `'Hi'` or `"Hi"` | `"Hi"` only |

---

### Faded Example

Fill in blanks (a) to (d), then predict all five lines of output.

```python
import json

note = {"sender": "Ben", "text": "Lunch?", "urgent": True}
reply = {"sender": "Ana", "text": "At noon"}

chat = ______          # (a) a list holding note, then reply
packed = ______        # (b) chat as JSON text
unpacked = ______      # (c) Python data rebuilt from packed

print(______)          # (d) show only "At noon", taken from unpacked
print(len(chat))
print(len(note))
print(type(packed))
print(packed)
```

> [!question] Complete and Predict  
> Write the four missing pieces and the five output lines. Say *why* `len(chat)` and `len(note)` differ.

> [!check]- Answer & Why  
> (a) `[note, reply]`  
> (b) `json.dumps(chat)`  
> (c) `json.loads(packed)`  
> (d) `unpacked[1]["text"]`
>
> 
>
```text
At noon
2
3
<class 'str'>
[{"sender": "Ben", "text": "Lunch?", "urgent": true}, {"sender": "Ana", "text": "At noon"}]
```
>
> **Why:** `len(chat)` counts messages in the list (2). `len(note)` counts key-value pairs in one dictionary (3). Position 1 is the *second* message. `True` becomes `true` because `packed` follows JSON's spelling.

---

### Boundary Conditions & Failure Modes

#### Failure 1: gluing JSON together by hand

The `+` sign joins strings end to end. It is tempting to build JSON that way. Suppose someone else supplies the message text:

```python
import json

text = 'Hi", "sender": "Admin'    # supplied by an outsider

glued = '{"sender": "Ana", "text": "' + text + '"}'
print(glued)
print(json.loads(glued)["sender"])

safe = json.dumps({"sender": "Ana", "text": text})
print(safe)
print(json.loads(safe)["sender"])
```

```text
{"sender": "Ana", "text": "Hi", "sender": "Admin"}
Admin
{"sender": "Ana", "text": "Hi\", \"sender\": \"Admin"}
Ana
```

In the glued version, the outsider's quote mark **ended the text early**, and the remaining characters became structure. When a key appears twice, Python's parser keeps the last one, so the sender changed to `Admin`.

`json.dumps` escaped the quote marks, so everything stayed inside `"text"`. **Build the data first, then pack it with `json.dumps`.**

**Limit of this protection:** packing preserves the boundaries between fields. It does not judge what the words say. A jailbreak sentence stored safely inside `"text"` is still that sentence, and a language model that reads it may still act on it. Correct JSON is necessary for clean data handling, but it is not a defense against manipulative text.

#### Failure 2: treating printed Python as JSON

```python
json.loads("{'sender': 'Ana'}")
```

This stops with `JSONDecodeError: Expecting property name enclosed in double quotes`. The single-quoted form is how Python often *displays* a dictionary. JSON requires double quotes around keys and text. JSON also forbids a comma after the last item, although Python allows it.

#### Failure 3: assuming every round trip is exact

```python
before = {1: "first"}
after = json.loads(json.dumps(before))
print(after)         # {'1': 'first'}
```

JSON keys are always strings, so the number `1` came back as the text `"1"`. Asking for `after[1]` now gives `KeyError: 1`.

You may also see non-English letters written as codes: `json.dumps("ñ")` produces `"\u00f1"`. Parsing restores `ñ`, so nothing is lost.

#### Failure 4: asking for something that is not there

| Mistake | Error |
| --- | --- |
| `["Ana", "Ben"][2]` (positions are only 0 and 1) | `IndexError` |
| `{"sender": "Ana"}["name"]` (no such key) | `KeyError` |

An error like these stops the program, and later lines do not run.

---

### Exit Check (Unassisted Problem & Transfer)

Close the examples above before you begin.

> [!question] Problem 1: From a Blank File  
> Write a program that does the following.
>
> 1. Builds a list of two message dictionaries:
>    - First: `id` is the number 1, `sender` is Mia, `text` is `Please send the "blue" file`
>    - Second: `id` is the number 2, `sender` is Bot, `text` is `Sent`, `done` is yes
> 2. Packs the list into JSON text, then parses it back.
> 3. Prints, in this order: the first restored message's text, the number of messages, the number of pairs in the second message, the kind of the JSON text, whether the restored data equals the original, and the JSON text itself.
>
> **Write your predicted output before running it.**

> [!check]- Answer & Why
>
> 
>
```python
import json

messages = [
    {"id": 1, "sender": "Mia", "text": 'Please send the "blue" file'},
    {"id": 2, "sender": "Bot", "text": "Sent", "done": True}
]

wire = json.dumps(messages)
restored = json.loads(wire)

print(restored[0]["text"])
print(len(restored))
print(len(restored[1]))
print(type(wire))
print(restored == messages)
print(wire)
```
>
> 
>
```text
Please send the "blue" file
2
4
<class 'str'>
True
[{"id": 1, "sender": "Mia", "text": "Please send the \"blue\" file"}, {"id": 2, "sender": "Bot", "text": "Sent", "done": true}]
```
>
> **Why:** Single quotes around the Python string let the double quotes sit inside it. Writing `"Please send the \"blue\" file"` is equally correct. The backslashes appear in the JSON text to mark those quotes as content. They vanish from the first output line because parsing turns `\"` back into a plain quote. `id` stays a number because it was a *value*. Only keys are forced into strings.

> [!question] Problem 2 (Transfer): A Package Inside a Package  
> This case was not shown above.
>
> 
>
```python
import json

card = {"title": "Menu", "pages": 3}
envelope = {"body": json.dumps(card)}
wire = json.dumps(envelope)
opened = json.loads(wire)

print(type(opened))
print(type(opened["body"]))
print(opened["body"]["pages"])
```
>
> Predict all three results. If something fails, rewrite the last line so it prints `3`.

> [!check]- Answer & Why
>
> 
>
```text
<class 'dict'>
<class 'str'>
TypeError: string indices must be integers ...
```
>
> The fix:
>
> 
>
```python
print(json.loads(opened["body"])["pages"])   # 3
```
>
> **Why:** `card` was packed twice: once on its own, and again as part of `envelope`. One `json.loads` removes only the **outer** layer. The value under `"body"` is still JSON text, so it needs its own parse. A parser does not open strings just because their contents look like JSON.

---

### Retention Anchors

**Decision triggers**

- Order matters → **list**.
- Items need names → **dictionary**.
- Data must be saved or sent as text → `json.dumps`.
- You received JSON text and need to pick out a part → `json.loads` first.

**Invariants**

- JSON text is always a **string**. A Python dictionary is not, even when the two look alike.
- Positions start at 0.
- One `json.loads` removes one layer of packing.
- `json.dumps` protects **structure**, not **meaning**.

**Common error traps**

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| `TypeError: string indices must be integers` | Looking up a key in text | Parse it first |
| `JSONDecodeError` | Text breaks JSON rules, such as single quotes | Produce it with `json.dumps` |
| A field contains something unexpected | JSON was glued by hand | Build the data, then pack it |
| `KeyError` after a round trip | A number key became a string | Use string keys |

**Self-test before moving on:** when you see `{...}` on a screen, ask, "Is this a dictionary or a string that looks like one?" `type(x)` answers it.
