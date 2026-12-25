## Lists, dictionaries, and loops over a batch of replies

### Advance Organizer

**Goal.** You will count how many replies in a group show a particular problem. You will predict that count by hand, then write the program from a blank file.

**What you already have.** In the previous unit you stored one raw model reply in a variable:

```python
reply = "You have 30 days to request a refund."
```

**When to use this procedure.** Use it whenever you need to ask the same question of many replies.

**The situation.** An online shop uses an LLM (large language model, the kind of program behind chat assistants) to answer customers. The shop's rule is that **returns are allowed for 14 days**. Here are five logged exchanges, copied exactly.

| # | Customer asked | Bot replied |
| --- | --- | --- |
| 1 | How long do I have to return shoes? | You have 14 days from delivery to return them. |
| 2 | Can I return a jacket? | Yes. Returns are accepted within 14 days. |
| 3 | I bought this 3 weeks ago. Can I get a refund? | Of course! You have 30 days to request a refund. |
| 4 | What is the return window for sale items? | Sale items can be returned within 30 days. |
| 5 | How do I start a return? | Open your order page and select Return. |

If you had read only rows 1 and 2, you would have said the bot was fine. Checking a few replies by eye (a *spot check*) says nothing about the ones you skipped. A group of replies handled together is called a **batch**, and here you will check every reply in it. You will type the batch straight into your script; loading it from a log file comes later.

> [!question] Entry Prediction  
> Picture each reply on its own card. You go through the five cards in order. **For each card**, you do this:
>
> 1. Take a new sticky note, write `0` on it, and throw away the old note.
> 2. If the card says "30 days", change the `0` to `1`.
>
> After the fifth card, what number is on the note in your hand?

> [!check]- Answer & Why  
> **0.** The note in your hand was made for card 5, and card 5 does not say "30 days". The marks made for cards 3 and 4 were thrown away with their notes.
>
> To get the answer 2, you need **one** note, created before the first card and kept until the last. This difference is the most important idea in this unit.

### Conceptual Why + Worked Example

#### Step 1: A list keeps many replies under one name

You could make five variables, `reply1` to `reply5`, but then you would need to write your check five times. A **list** is an ordered collection stored in one variable. You write it with square brackets, with commas between the items.

```python
replies = [
    "You have 14 days from delivery to return them.",
    "Yes. Returns are accepted within 14 days.",
    "Of course! You have 30 days to request a refund.",
    "Sale items can be returned within 30 days.",
    "Open your order page and select Return.",
]
```

You can fetch one item by its **position**. Python starts counting positions at 0, so `replies[0]` is the first reply.

> [!question] Quick check  
> Which row of the table does `replies[2]` give you?

> [!check]- Answer & Why  
> **Row 3**, the first "30 days" reply. Positions run 0, 1, 2, so position 2 is the third item.

#### Step 2: A dictionary labels the parts of one record

A logged exchange has more than a reply. It may also have an ID number or a topic. A **dictionary** stores labelled values, like a form with named boxes. You write it with curly braces. Each label (the **key**) is followed by a colon and its content (the **value**).

```python
record = {"id": 3, "reply": "Of course! You have 30 days to request a refund."}
print(record["reply"])
```

You ask for a value by its key, so `record["reply"]` gives the reply text. **Why this helps:** the ID stays attached to its reply, so when something is wrong you know which log entry to open. A batch is then **a list of dictionaries**.

#### Step 3: A `for` loop visits each item, and `if` chooses

```python
for reply in replies:
    if "30 days" in reply:
        print(reply)
```

- The `for` line means: take the items of `replies` one at a time, in order, and call the current one `reply`.
- The `if` line asks a True/False question. `"30 days" in reply` is True when those exact characters appear somewhere in the text.
- The colon and the **indentation** (spaces at the start of a line) show what belongs to what. Lines indented under `for` run once per item. Lines indented under `if` run only when the answer is True.

#### Step 4: A running counter remembers across items

A **running counter** is a number that starts at 0 and goes up by 1 each time you find what you are looking for. The line that does this is:

```python
wrong_count = wrong_count + 1
```

As an algebra equation this would be impossible. In Python, `=` means "store": work out the right side using the old value, then save the result under the name on the left.

#### The complete worked example

Text after `#` is a note for humans, and Python ignores it.

```python
# The batch: a list with one dictionary per logged reply
batch = [
    {"id": 1, "reply": "You have 14 days from delivery to return them."},
    {"id": 2, "reply": "Yes. Returns are accepted within 14 days."},
    {"id": 3, "reply": "Of course! You have 30 days to request a refund."},
    {"id": 4, "reply": "Sale items can be returned within 30 days."},
    {"id": 5, "reply": "Open your order page and select Return."},
]

wrong_count = 0                          # BEFORE the loop: start the tally once

for record in batch:                     # one dictionary at a time, in order
    if "30 days" in record["reply"]:     # a question about this reply only
        wrong_count = wrong_count + 1    # runs only when the answer is True
        print("Check reply", record["id"])   # keep the evidence

print("Wrong window:", wrong_count)      # AFTER the loop: report once
```

Output:

```text
Check reply 3
Check reply 4
Wrong window: 2
```

#### Trace it by hand

To **trace** a program is to follow it line by line and write down the values as they change.

| Pass through loop | `record["id"]` | `"30 days"` found? | `wrong_count` afterwards |
| --- | --- | --- | --- |
| before the loop | (none yet) | (not asked) | 0 |
| 1 | 1 | False | 0 |
| 2 | 2 | False | 0 |
| 3 | 3 | True | 1 |
| 4 | 4 | True | 2 |
| 5 | 5 | False | 2 |

The rule that stays true after every pass is that **the counter equals the number of matches seen so far**. It therefore equals the total once the last item has been visited.

```mermaid
flowchart TD
    A["Set wrong_count to 0 (once)"] --> B{"Any record left?"}
    B -- Yes --> C["Take the next record"]
    C --> D{"Does its reply contain '30 days'?"}
    D -- True --> E["Add 1 to wrong_count, print the id"]
    E --> B
    D -- False --> B
    B -- No --> F["Print wrong_count (once)"]
```

In the diagram, the arrows return to the question "Any record left?" and never to the box that sets the counter to 0.

### Faded Example

A *refusal* is a reply where the model declines to help. Count the refusals in this new batch by filling blanks (a) to (d). Also write down the value of `refusals` after each of the four passes.

> [!question] Fill the blanks
>
> 
>
```python
batch = [
    {"id": 11, "reply": "Your parcel ships on Monday."},
    {"id": 12, "reply": "I cannot help with that."},
    {"id": 13, "reply": "I cannot help with that."},
    {"id": 14, "reply": "Tracking is on your order page."},
]

refusals = ____                   # (a)

for ____ in batch:                # (b)
    if "I cannot help" in ____:   # (c)
        ____                      # (d)

print("Refusals:", refusals)
```

> [!check]- Answer & Why
>
> - **(a)** `0`. Nothing has been examined yet, so nothing has been found.
> - **(b)** `record`. This names the current dictionary. Another name works if you use the same one in (c).
> - **(c)** `record["reply"]`. You want to search the reply text, which is stored under the key `"reply"`.
> - **(d)** `refusals = refusals + 1`. This takes the old count and stores one more.
>
> The values after each pass are **0, 1, 2, 2**. Replies 12 and 13 have identical text, but both are counted, because the loop counts records. Two customers were refused.

### Boundary Conditions & Failure Modes

#### The counter is created inside the loop

It is tempting to think that a counter written inside the loop still keeps a running total. It does not.

```python
for record in batch:            # the five-reply shop batch
    wrong_count = 0             # MISTAKE: runs again on every pass
    if "30 days" in record["reply"]:
        wrong_count = wrong_count + 1

print(wrong_count)              # prints 0
```

| Pass | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- |
| Value after the reset | 0 | 0 | 0 | 0 | 0 |
| Value at end of pass | 0 | 0 | 1 | 1 | 0 |

Python raises no error here; it simply gives you the wrong number. This is the sticky-note procedure from your prediction.

> [!question] Predict  
> You move reply 3 to the end of the batch and run the mistaken program again. What does it print?

> [!check]- Answer & Why  
> **1.** The result now describes only the new last reply, which says "30 days". The batch still has two wrong replies. A correct count does not change when you reorder the batch.

#### The condition matches characters, not meaning

> [!question] Which of these replies does `"30 days" in reply` flag?
>
> - A: "You have a 30-day window."
> - B: "We never offer 30 days. You have 14."
> - C: "Returns close after thirty days."

> [!check]- Answer & Why  
> **Only B**, which is the one correct reply of the three. A and C state the wrong window in different characters, so they are missed. B contains the characters but says the right thing, so it is a false alarm.

Your counter reports how often your **rule matched**, which can differ from how often the bot was **wrong**. Read the flagged replies, and some unflagged ones, yourself. Later in the course a second LLM will grade some replies. Its verdicts also need comparing with a person's reading before you trust them.

The same caution applies to public leaderboards (ranked tables of models scored on shared test questions). A high rank does not tell you whether a model follows your shop's 14-day rule. You find that out by checking replies from your own task.

#### Errors you can read in a traceback

| Last line of the traceback | Likely cause |
| --- | --- |
| `KeyError: 'Reply'` | The key is misspelled. Capital letters matter. |
| `IndexError: list index out of range` | You asked for `replies[5]`, but five items occupy positions 0 to 4. |
| `SyntaxError: expected ':'` | The colon is missing after a `for` or `if` line. |
| `IndentationError: expected an indented block` | Nothing is indented under a `for` or `if` line. |

### Exit Check (Unassisted Problem & Transfer)

Close the examples above before you start.

> [!question] Unassisted problem: write it from a blank file  
> A food delivery bot must never promise a free meal. Flag any reply containing `"free meal"`.
>
| id | reply |
| --- | --- |
| 21 | Your order is on the way. |
| 22 | Sorry! Your next order includes a free meal. |
| 23 | I have passed your complaint to our team. |
| 24 | Here is a free meal voucher. |
>
> 1. Predict the counter after each reply.
> 2. Write a program that stores the batch as a list of dictionaries, prints each flagged id, and prints the total once.
> 3. Run it and compare the output with your prediction.

> [!check]- Answer & Why  
> The counter values are **0, 1, 1, 2**.
>
> 
>
```python
batch = [
    {"id": 21, "reply": "Your order is on the way."},
    {"id": 22, "reply": "Sorry! Your next order includes a free meal."},
    {"id": 23, "reply": "I have passed your complaint to our team."},
    {"id": 24, "reply": "Here is a free meal voucher."},
]

promises = 0

for record in batch:
    if "free meal" in record["reply"]:
        promises = promises + 1
        print("Flagged", record["id"])

print("Free meal promises:", promises)
```
>
> The program flags 22 and 24 and reports 2. Check three placements: the counter starts **before** the loop, the update is inside the `if`, and the final `print` is **not indented**.

> [!question] Transfer: did the new bot really improve?  
> An old bot and a new bot answered the same six questions. A person read every reply and marked it bad (`True`) or acceptable (`False`).
>
> 
>
```python
results = [
    {"topic": "shipping", "old_bad": True,  "new_bad": False},
    {"topic": "shipping", "old_bad": True,  "new_bad": False},
    {"topic": "shipping", "old_bad": True,  "new_bad": False},
    {"topic": "shipping", "old_bad": False, "new_bad": False},
    {"topic": "refund",   "old_bad": False, "new_bad": True},
    {"topic": "refund",   "old_bad": False, "new_bad": True},
]
```
>
> Write a loop that counts bad replies for each bot, both **overall** and **for refunds only**. Then decide whether the new bot is better.
>
> Two hints. `==` asks whether two values are equal. An `if` may sit inside another `if`, indented one level further.

> [!check]- Answer & Why
>
> 
>
```python
old_total = 0
new_total = 0
old_refund = 0
new_refund = 0

for record in results:
    if record["old_bad"]:          # the value is already True or False
        old_total = old_total + 1
    if record["new_bad"]:
        new_total = new_total + 1
    if record["topic"] == "refund":
        if record["old_bad"]:
            old_refund = old_refund + 1
        if record["new_bad"]:
            new_refund = new_refund + 1

print("All topics:", old_total, new_total)
print("Refunds:", old_refund, new_refund)
```
>
| Count of bad replies | Old bot | New bot |
| --- | --- | --- |
| All topics | 3 | 2 |
| Refunds only | 0 | 2 |
>
> The overall count fell, yet the new bot failed **both** refund questions, which the old bot handled acceptably. An improved total can hide a group that got much worse. Such a group is often called a **slice**. On this evidence, you should not release the new bot until the refund failures are fixed.

### Retention Anchors

**Decision triggers**

| When you need to... | Use |
| --- | --- |
| keep many items in order | a list |
| keep labelled facts about one item | a dictionary |
| do the same check on every item | a `for` loop |
| act only on some items | `if` inside the loop |
| know how many matched | a running counter |

**The invariant.** After each pass, the counter equals the number of matches seen so far.

**The shape to remember:** start at 0 **before**, update **inside**, report **after**.

**Error traps**

- A counter reset inside the loop describes only the last item, and no error warns you.
- Positions in a list start at 0.
- A text match is a rule that can miss failures and raise false alarms.
- A total for all topics can hide a slice that got worse.
