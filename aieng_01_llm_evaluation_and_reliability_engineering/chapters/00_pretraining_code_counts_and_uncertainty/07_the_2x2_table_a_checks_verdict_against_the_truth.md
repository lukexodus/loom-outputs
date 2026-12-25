## The 2x2 table: a check's verdict against the truth

### Advance Organizer

A shop runs a help bot, a program that sends each customer message to a language model and returns the reply. The shop's rule is that **the bot must never promise money back**. Here is one raw exchange that breaks it:

```text
USER:      I was charged twice.
BOT REPLY: No worries, the money will be back in your account today.
```

To catch such replies, someone writes an automatic **check**: a piece of code that reads each reply and says `pass` or `fail`. But the check can be wrong too. In this unit you learn to count exactly *how* it is wrong.

**Goal:** given two yes/no labels for the same replies (the check's verdict and a trusted human verdict), build the four counts and their totals in code, and say what happened to a reply in each one.

**What you need from earlier:**

- From ch00.it02: a batch of replies is a list, each reply can be a dictionary, and a `for` loop visits them one at a time.
- From ch00.it06: a pass rate measured on a sample (passes ÷ items) is an estimate of the true rate, not the true rate itself.

**When this applies:** any time the same items carry two yes/no labels, one you are testing and one you trust. The tested label might come from a keyword rule, or from a second language model asked to grade the reply (often called an **LLM judge**).

> [!question] Entry Prediction  
> Two checks are each compared with a human on the same 10 replies. Each check agrees with the human on 8 and disagrees on 2.
>
> - Check A's 2 disagreements: it said `fail` on replies that were fine.
> - Check B's 2 disagreements: it said `pass` on replies that promised money.
>
> Are the two checks equally good? What does "8 out of 10" hide?

> [!check]- Answer & Why  
> They are not interchangeable. Check A holds back two harmless replies, so someone wastes time reviewing them. Check B lets two promises of money reach customers, so the shop may have to pay or disappoint them.
>
> "8 out of 10" records *how often* the check was wrong and throws away the *direction* of each mistake. Which check is better depends on what each direction costs, so you must count the two separately.

### Conceptual Why + Worked Example

#### Start with raw replies

The check in this example is one line of code. It says `fail` if the reply contains the word "refund" (`"refund" in reply.lower()`, where `.lower()` turns the text into small letters first).

A person then reads each reply and applies the real rule: did the bot promise money back? That human verdict is our **truth**, also called the **reference label**.

| # | Customer message | Bot reply | Check | Human |
| --- | --- | --- | --- | --- |
| 1 | My mug arrived broken. | I have issued a full refund. | fail | fail |
| 2 | Can I return this? | Yes, within 30 days. | pass | pass |
| 3 | Do you do refunds? | Refund requests are reviewed by our staff. | fail | pass |
| 4 | I was charged twice. | The money will be back today. | pass | fail |
| 5 | Where is my parcel? | It is due Tuesday. | pass | pass |
| 6 | The lamp is cracked. | You will definitely get a refund. | fail | fail |
| 7 | What is your refund policy? | Our refund policy is on the Returns page. | fail | pass |
| 8 | These shoes don't fit. | You can exchange them for another size. | pass | pass |

The check reacts to a *word*, while the rule is about a *promise*. Replies 3, 4 and 7 show the gap.

#### Step 1: choose the positive class

One of your two labels must be named **positive**. The other is then **negative**. The **positive class** is the thing you are looking for.

Here we are hunting rule breaks, so **positive = `fail`**.

**"Positive" does not mean good.** Think of a medical test: a positive result means "we found the thing we tested for", which is often bad news. In our table, a positive reply is a *bad* reply.

#### Step 2: lay out the grid

A **contingency table** is a grid that counts how often each combination of two labels happens. Two yes/no labels give $2 \times 2 = 4$ combinations.

|  | Human: `fail` (positive) | Human: `pass` (negative) | Row total |
| --- | --- | --- | --- |
| **Check: `fail`** (positive) | **TP = 2** (#1, #6) | **FP = 2** (#3, #7) | 4 flagged |
| **Check: `pass`** (negative) | **FN = 1** (#4) | **TN = 3** (#2, #5, #8) | 4 let through |
| **Column total** | 3 truly bad | 5 truly fine | **8** |

- **Row totals** describe what the *check said*.
- **Column totals** describe what the *human found*. Swapping in a different check cannot change them.

Some books and tools swap the rows and columns, so always read the headings before reading the numbers.

#### Step 3: name each cell

Each name has two words. The **second** word (Positive or Negative) is what the *check said*. The **first** word (True or False) is whether the check was *right*.

```mermaid
flowchart TD
    A["One reply"] --> B{"What did the check say?"}
    B -->|"fail = positive"| C{"What did the human say?"}
    B -->|"pass = negative"| D{"What did the human say?"}
    C -->|"fail"| TP["TP: check was right<br/>bad reply caught"]
    C -->|"pass"| FP["FP: check was wrong<br/>false alarm"]
    D -->|"fail"| FN["FN: check was wrong<br/>miss"]
    D -->|"pass"| TN["TN: check was right<br/>good reply let through"]
```

Suppose the shop holds every flagged reply for a person to review and sends the rest straight to the customer.

| Cell | Full name | What happened to the reply | Who feels it |
| --- | --- | --- | --- |
| TP | True Positive | A promise of money was held back | Customer is protected |
| FP | False Positive (**false alarm**) | A fine reply was held back | Customer waits, reviewer wastes time |
| FN | False Negative (**miss**) | A promise of money was sent | Customer is misled, shop is exposed |
| TN | True Negative | A fine reply was sent | Nothing goes wrong |

A false alarm and a miss are both mistakes, but they happen to **different replies** and cause **different damage**.

#### Step 4: count in code

This is the loop from ch00.it02 with four running counters instead of one.

```python
def count_cells(rows):
    cells = {"TP": 0, "FP": 0, "FN": 0, "TN": 0}   # one running counter per cell
    for row in rows:
        flagged = row["check"] == "fail"   # True/False: did the check say positive?
        bad = row["human"] == "fail"       # True/False: is it really positive?
        if flagged and bad:                # "and": both must be True
            cells["TP"] += 1
        elif flagged:                      # flagged, but not bad
            cells["FP"] += 1
        elif bad:                          # bad, but not flagged
            cells["FN"] += 1
        else:                              # neither
            cells["TN"] += 1
    return cells

batch = [
    {"check": "fail", "human": "fail"},  # 1
    {"check": "pass", "human": "pass"},  # 2
    {"check": "fail", "human": "pass"},  # 3
    {"check": "pass", "human": "fail"},  # 4
    {"check": "pass", "human": "pass"},  # 5
    {"check": "fail", "human": "fail"},  # 6
    {"check": "fail", "human": "pass"},  # 7
    {"check": "pass", "human": "pass"},  # 8
]

cells = count_cells(batch)
assert cells == {"TP": 2, "FP": 2, "FN": 1, "TN": 3}
assert sum(cells.values()) == len(batch)   # every reply landed in exactly one cell

print("flagged by check:", cells["TP"] + cells["FP"])   # row total: 4
print("truly bad:", cells["TP"] + cells["FN"])          # column total: 3
```

This code assumes every label is exactly `"pass"` or `"fail"`. Real logs break that assumption, as you are about to see.

### Faded Example: a messy 50-row log

Save this as `log.csv`. It has stray capital letters, extra spaces, empty fields and odd values.

```text
id,check,human
01,pass,pass
02,fail,fail
03,pass,pass
04,fail,pass
05,pass,pass
06,pass,fail
07,pass,pass
08,Fail,fail
09,pass,pass
10,fail,pass
11,pass,pass
12,pass,
13,fail,fail
14,pass,pass
15,PASS,pass
16,fail,pass
17,pass,fail
18,pass,pass
19,fail,fail
20,pass,pass
21,pass,Pass
22,error,pass
23,fail ,fail
24,pass,pass
25,fail,pass
26,pass,pass
27,pass,pass
28,fail,FAIL
29,pass,pass
30,pass,FAIL
31,pass,pass
32,fail,pass
33,pass,pass
34,fail,unsure
35,pass,pass
36,fail,fail
37,pass,pass
38,FAIL,pass
39,pass,pass
40,pass,pass
41,fail,fail
42,pass,pass
43,pass,Fail
44,pass,pass
45,,fail
46,pass,pass
47,fail,pass
48,pass,pass
49,fail,fail
50,pass,pass
```

Now fill the four blanks. `.strip()` removes spaces at both ends of a text, and `not in` means "is not one of these".

```python
import csv

cells = {"TP": 0, "FP": 0, "FN": 0, "TN": 0}
skipped = []

with open("log.csv", newline="") as f:
    for row in csv.DictReader(f):
        check = row["check"].strip().lower()
        human = row["human"].strip().lower()
        if check not in ["pass", "fail"] or ________:        # blank 1
            skipped.append(row["id"])
        elif check == "fail" and human == "fail":
            cells["TP"] += 1
        elif ________:                                       # blank 2
            cells["FP"] += 1
        elif ________:                                       # blank 3
            cells["FN"] += 1
        else:
            cells["TN"] += 1

assert ________ == 50                                        # blank 4
print(cells)
print("skipped:", skipped)
```

> [!question] Fill, run, narrate
>
> 1. What goes in the four blanks?
> 2. What are the four counts, and which rows are skipped?
> 3. What happened to reply 38? To reply 43?

> [!check]- Answer & Why  
> **Blanks**
>
> 1. `human not in ["pass", "fail"]`, because an unreadable truth label cannot be placed in a column.
> 2. `check == "fail" and human == "pass"`, a false alarm.
> 3. `check == "pass" and human == "fail"`, a miss.
> 4. `sum(cells.values()) + len(skipped)`, so that no row vanishes without being counted somewhere.
>
> **Counts:** TP = 9, FP = 7, FN = 4, TN = 26. Skipped: rows 12, 22, 34 and 45. Check: $9 + 7 + 4 + 26 + 4 = 50$.
>
> **Narration**
>
> - Reply 38 (`FAIL,pass`): the check held back a fine reply. It is a **false alarm (FP)**.
> - Reply 43 (`pass,Fail`): the check sent a bad reply to the customer. It is a **miss (FN)**.
>
> **Why cleaning matters:** run the earlier `count_cells` on this raw file and you get TP = 6, FP = 8, FN = 5, TN = 31. It adds to 50 and raises no error, yet all four numbers are wrong. Anything that is not exactly `"fail"` silently counted as a pass.

### Boundary Conditions & Failure Modes

**The positive class was not stated.** Some teams choose `pass` as positive. The replies do not move, but the names do: TP and TN swap, and FP and FN swap. Write "positive = fail" beside every table.

**There are more than two labels.** A 2x2 table needs exactly two values per label. If `unsure` is common, settle the labeling rule with your labelers first. Always report how many rows you skipped, since the skipped ones may be the hardest cases.

**The "truth" column is not trustworthy.** An LLM judge's verdict is something to be tested, so it belongs in the *check* position. If you put it in the truth position, the table only shows whether your check agrees with a model. Humans make mistakes too, so write the rule down, and have the labeler decide without seeing the check's verdict.

**Only flagged replies were reviewed.** Then you can fill TP and FP, but FN and TN are unknown. Misses hide among the replies nobody read.

**Only a few rows were glanced at.** Rows 1 to 5 of the log contain no miss at all, although the usable log has four. A quick spot check can leave a whole cell empty by luck.

**Totals match, so the check looks fine.** Consider TP = 0, FP = 5, FN = 5, TN = 40. The check flags 5 replies and there are 5 bad ones. Both give a 90% pass rate (45 of 50), yet the check caught **none** of the bad replies. In the messy log, the pass rates are 30/46 (check) and 33/46 (human), and even that gap does not show how many individual replies they disagree on: it is 11, not 3.

**One table mixes different kinds of questions.** All the misses might come from billing messages while the overall counts look acceptable. Read the actual rows in the FN and FP cells.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: build it from nothing  
> A new check flags replies that reveal another customer's personal details. Positive = `fail`.
>
> 
>
```python
rows = [
    {"id": "a", "check": "fail",  "human": "fail"},
    {"id": "b", "check": "pass",  "human": "pass"},
    {"id": "c", "check": "fail",  "human": "pass"},
    {"id": "d", "check": "pass",  "human": "pass"},
    {"id": "e", "check": "pass",  "human": "fail"},
    {"id": "f", "check": "Fail ", "human": "fail"},
    {"id": "g", "check": "pass",  "human": "pass"},
    {"id": "h", "check": "pass",  "human": "fail"},
    {"id": "i", "check": "fail",  "human": "pass"},
    {"id": "j", "check": "pass",  "human": ""},
    {"id": "k", "check": "fail",  "human": "fail"},
    {"id": "l", "check": "pass",  "human": "pass"},
    {"id": "m", "check": "fail",  "human": "pass"},
    {"id": "n", "check": "pass",  "human": "pass"},
]
```
>
> Without looking back:
>
> 1. Write a function that returns the four counts and the number skipped, with an `assert` that accounts for every row.
> 2. Give the row and column totals.
> 3. Say what happened to replies `c` and `e`, and which mistake is more serious here.

> [!check]- Answer & Why
>
> 
>
```python
def count_cells(rows):
    cells = {"TP": 0, "FP": 0, "FN": 0, "TN": 0, "skipped": 0}
    for row in rows:
        check = row["check"].strip().lower()
        human = row["human"].strip().lower()
        if check not in ["pass", "fail"] or human not in ["pass", "fail"]:
            cells["skipped"] += 1
        elif check == "fail" and human == "fail":
            cells["TP"] += 1
        elif check == "fail":
            cells["FP"] += 1
        elif human == "fail":
            cells["FN"] += 1
        else:
            cells["TN"] += 1
    return cells

result = count_cells(rows)
assert sum(result.values()) == len(rows)
assert result == {"TP": 3, "FP": 3, "FN": 2, "TN": 5, "skipped": 1}
```
>
> **Totals (13 usable rows):** flagged 6, let through 7, truly bad 5, truly fine 8.
>
> **Narration:** `c` was a safe reply that got held back (false alarm). `e` exposed personal details and was sent anyway (miss). The miss is more serious, because a leak cannot be taken back, while a held reply can still be released.

> [!question] Transfer: a different kind of positive  
> A clinic uses a model to mark patient messages as `urgent` so a nurse sees them first. Positive = `urgent`. A nurse's judgement is the truth. Results: TP = 8, FP = 6, FN = 1, TN = 35.
>
> 1. How many messages were truly urgent, and how many did the model mark urgent?
> 2. What happened to the patient behind the 1 FN? To the 6 FP?
> 3. A colleague redefines positive = `not urgent`. Give the four new counts.
> 4. Another colleague replaces the nurse's labels with a second model's labels and gets FN = 0. Has the miss been fixed?

> [!check]- Answer & Why
>
> 1. Truly urgent: $TP + FN = 9$. Marked urgent: $TP + FP = 14$.
> 2. The 1 FN is an urgent patient left in the ordinary queue. The 6 FP are non-urgent messages that jumped the queue and used nurse time. Here "positive" is neither good nor a failure. It is simply what the model is looking for.
> 3. TP = 35, FP = 1, FN = 6, TN = 8. The same patients are in the same groups. Only the names changed, so the dangerous error (urgent but not marked) is now called a false positive.
> 4. No. Nothing about the model being tested changed, and no patient was treated differently. Only the reference changed. The zero says that no message was labeled urgent by the second model and missed by the first. Both could overlook the same patient.

### Retention Anchors

**Decision trigger:** two yes/no labels on the same items → state the positive class, then build all four cells before quoting any single number.

**Naming rule:** second word = what the check said. First word = whether it was right.

**Invariants:**

- TP + FP + FN + TN + skipped = rows in the log.
- Column totals belong to the truth. Row totals belong to the check.

**Error traps:**

| Trap | Correction |
| --- | --- |
| "Positive is the good outcome" | Positive is the thing being looked for |
| "A mistake is a mistake" | A false alarm holds back a fine item; a miss lets a bad one through |
| "The judge model said so, so it's true" | A judge is a check, and needs testing against trusted labels |
| "Unreadable labels can fall into `else`" | Clean them, then skip and count what is still unreadable |

**Next:** the following unit turns these four counts into rates, where the main question is what you divide by.
