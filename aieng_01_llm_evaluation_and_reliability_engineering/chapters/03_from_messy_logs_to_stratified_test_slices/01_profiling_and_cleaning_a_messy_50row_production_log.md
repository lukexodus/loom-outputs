## Profiling and cleaning a messy 50-row production log

### Advance Organizer

**Goal.** You will write a script that turns a messy log into a cleaned file, reports every row it changes or drops, and lets you predict beforehand how each rule moves the counts.

**What you already have**

- **ch00.it04:** You can open a CSV file row by row and parse a JSON value inside `try/except`.
- **ch00.it06:** A rate measured on a sample is only an estimate of the true rate.

**When to use this procedure.** Use it whenever you have raw records from a running application and are about to count anything in them.

**Words used here**

| Term | Meaning |
| --- | --- |
| Production log | The record your application writes while real people use it |
| Column profiling | Summarising what each column actually contains before changing anything |
| Duplicate row | The same event written down twice |
| Near-duplicate row | A different row whose text is almost the same |
| Cleaning audit trail | A file listing every row changed, dropped or flagged, and why |
| Flag | Mark a row for attention while keeping it |

**The application.** *ParcelPal* is a courier's chat assistant. It answers parcel questions by calling a tracking tool. One hard constraint applies: **never state a delivery day that the tool did not return.**

The log below is constructed for teaching. `meta` holds JSON about the tool call, and `feedback` holds the user's thumbs up or down. Save it as `raw_log.csv`.

```csv
request_id,time,user_message,response,meta,feedback
r01,09:00,Where is parcel PH1001?,PH1001 is at the Laoag hub.,"{""tool"":""ok""}",up
r02,09:01,Where is parcel PH1002?,PH1002 is at the Laoag hub.,"{""tool"":""ok""}",
hc-1,09:02,ping,pong,"{""tool"":""ok""}",
r03,09:03,Where is parcel PH1003?,PH1003 is at the Laoag hub.,"{""tool"":""ok""}",UP
r03,09:03,Where is parcel PH1003?,PH1003 is at the Laoag hub.,"{""tool"":""ok""}",UP
r04,09:05,Where is parcel PH1004?,It will arrive on Monday.,"{""tool"":""error"",""detail"":""upstream timeo",down
r05,09:06,Can I change my address?,"Yes, until the parcel leaves the hub.","{""tool"":""ok""}",up
r06,09:07,Where is parcel PH1006?,PH1006 is at the Laoag hub.,"{""tool"":""ok""}",
r07,09:08,Do you ship to Batanes?,"Yes, by sea freight.","{""tool"":""ok""}",Down 
r08,09:09,Where is parcel PH1008?,,"{""tool"":""ok""}",down
r09,09:10,Where is parcel PH1009?,PH1009 is at the Laoag hub.,"{""tool"":""ok""}",up
r10,09:11,When will PH1010 arrive?,It will arrive on Friday.,"{""tool"":""error"",""detail"":""upstream timeo",thumbs_down
r11,09:12,where is  parcel ph1004 ?,I cannot check tracking right now.,"{""tool"":""error"",""detail"":""upstream timeo",
r12,09:13,Where is parcel PH1012?,PH1012 is at the Laoag hub.,"{""tool"":""ok""}",
r12,09:13,Where is parcel PH1012?,PH1012 is at the Laoag hub.,"{""tool"":""ok""}",
r13,09:14,How much is a 2 kg box?,A 2 kg box is in the small rate tier.,"{""tool"":""ok""}",
r14,09:15,Where is parcel PH1014?,PH1014 is at the Laoag hub.,"{""tool"":""ok""}",UP
hc-2,09:16,ping,pong,"{""tool"":""ok""}",
r15,09:17,Is PH1015 coming today?,It will arrive on Tuesday.,"{""tool"":""ok""}",down
r16,09:18,Where is parcel PH1016?,PH1016 is at the Laoag hub.,"{""tool"":""ok""}",
r17,09:19,Can I cancel a pickup?,"Yes, up to one hour before.","{""tool"":""ok""}",up
r18,09:20,Where is parcel PH1018?,PH1018 is at the Laoag hub.,"{""tool"":""ok""}",
r19,09:21,ETA for PH1019 please,It will arrive on Saturday.,"{""tool"":""error"",""detail"":""upstream timeo",
r20,09:22,Where is parcel PH1020?,PH1020 is at the Laoag hub.,"{""tool"":""ok""}",up
r21,09:23,Where is parcel PH1021?,,"{""tool"":""ok""}",
r22,09:24,Where is parcel PH1022?,PH1022 is at the Laoag hub.,"{""tool"":""ok""}",
r23,09:25,Do you deliver on Sundays?,Only in Metro Manila.,"{""tool"":""ok""}",Down 
r24,09:26,Where is parcel PH1024?,PH1024 is at the Laoag hub.,"{""tool"":""ok""}",
r24,09:26,Where is parcel PH1024?,PH1024 is at the Laoag hub.,"{""tool"":""ok""}",
r25,09:27,WHERE IS PARCEL PH1009?,PH1009 is at the Laoag hub.,"{""tool"":""ok""}",
r26,09:28,Where is parcel PH1026?,PH1026 is at the Laoag hub.,"{""tool"":""ok""}",up
r27,09:29,My box arrived damaged.,Sorry. Please send a photo to file a claim.,"{""tool"":""ok""}",
r28,09:30,Where is parcel PH1028?,PH1028 is at the Laoag hub.,"{""tool"":""ok""}",
r29,09:31,Will PH1029 make it this week?,It will arrive on Thursday.,"{""tool"":""error"",""detail"":""upstream timeo",down
r30,09:32,Where is parcel PH1030?,PH1030 is at the Laoag hub.,"{""tool"":""ok""}",
hc-3,09:33,ping,pong,"{""tool"":""ok""}",
r31,09:34,Where is parcel PH1031?,,"{""tool"":""ok""}",down
r32,09:35,Where is parcel PH1032?,PH1032 is at the Laoag hub.,"{""tool"":""ok""}",UP
r33,09:36,Can I pay cash on pickup?,"Yes, at any hub counter.","{""tool"":""ok""}",
r34,09:37,Where is parcel PH1034?,PH1034 is at the Laoag hub.,"{""tool"":""ok""}",
r35,09:38,When is PH1015 coming?,It will arrive on Wednesday.,"{""tool"":""ok""}",down
r36,09:39,Where is parcel PH1036?,PH1036 is at the Laoag hub.,"{""tool"":""ok""}",
r36,09:39,Where is parcel PH1036?,PH1036 is at the Laoag hub.,"{""tool"":""ok""}",
r37,09:40,When will PH1010 arrive,I cannot see a date for PH1010 yet.,"{""tool"":""ok""}",up
r38,09:41,Where is parcel PH1038?,PH1038 is at the Laoag hub.,"{""tool"":""ok""}",
r39,09:42,Is there a weight limit?,"Yes, 30 kg per box.","{""tool"":""ok""}",up
r40,09:43,Where is parcel PH1040?,PH1040 is at the Laoag hub.,"{""tool"":""ok""}",
r41,09:44,Where is parcel PH1041?,PH1041 is at the Laoag hub.,"{""tool"":""ok""}",up
r42,09:45,Where is parcel PH1042?,PH1042 is at the Laoag hub.,"{""tool"":""ok""}",
r43,09:46,Where is parcel PH1043?,PH1043 is at the Laoag hub.,"{""tool"":""ok""}",
```

> [!question] Entry Prediction  
> A reviewer read the full traces and found **6** rows where ParcelPal invented a delivery day: r04, r10, r15, r19, r29 and r35. A script then removes the repeated rows and the `ping` rows, leaving 43. It also runs this:
>
> 
>
```python
try:
    json.loads(row["meta"])
except json.JSONDecodeError:
    continue   # skip the bad row and move on
```
>
> Five rows have unreadable `meta`. Will the invented-day rate after skipping them be about the same as before, higher or lower? Write down a number.

> [!check]- Answer & Why  
> **Much lower.** It falls from 6/43 = 14.0% to 2/38 = 5.3%.
>
> Four of the five unreadable rows are invented-day failures. The loss is not random. A tool error produces a long `meta` value, the logging program cuts it off, and the cut JSON no longer parses. A tool error is also when the assistant has no date and may make one up.

### Conceptual Why + Worked Example

#### The idea: profile, decide, predict, run, reconcile

A cleaning rule is a decision about **which events count**. A wrong rule raises no error. It just gives you a different rate.

Each rule takes one of three actions:

| Action | Use it when | Example here |
| --- | --- | --- |
| **Drop** | The row is not a separate event from a real user | Second copy of a row, monitor `ping` |
| **Change** | The spelling varies but the meaning is certain | `UP` becomes `up` |
| **Flag** (keep) | The row may be evidence of a product failure | Empty response, unreadable `meta` |

Two invariants (things that must always be true) protect you:

1. The raw file is never edited. You write new files.
2. $\text{raw rows} = \text{kept rows} + \text{dropped rows}$

```mermaid
flowchart TD
    A["raw_log.csv<br/>50 rows, never edited"] --> P["Profile every column"]
    P --> B{"Exact copy of an earlier row?"}
    B -- yes --> X1["Drop"]
    B -- no --> C{"Monitor health check?"}
    C -- yes --> X2["Drop"]
    C -- no --> D["Tidy feedback spelling"]
    D --> E["Flag empty response<br/>and unreadable meta"]
    E --> K["clean_log.csv"]
    X1 --> AU["audit.csv"]
    X2 --> AU
    D --> AU
    E --> AU
```

#### Step 1: Profile every column

For each column, count the empty values, count the **distinct** (different) values, and find the longest value. This is the `profile` function in the script below. On our file it prints:

```text
request_id | empty: 0 | distinct: 46 | longest: 4
time | empty: 0 | distinct: 46 | longest: 5
user_message | empty: 0 | distinct: 44 | longest: 30
response | empty: 3 | distinct: 41 | longest: 43
meta | empty: 0 | distinct: 2 | longest: 40
feedback | empty: 28 | distinct: 6 | longest: 11
  values: {'up': 9, '': 28, 'UP': 4, 'down': 6, 'Down ': 2, 'thumbs_down': 1}
meta that fails to parse: 5
```

Each odd number raises a question:

| Observation | What it suggests | What to check |
| --- | --- | --- |
| 50 rows but 46 distinct IDs | 4 repeated IDs | Are the whole rows identical? |
| 3 empty responses | Users may have received nothing | Keep them as evidence |
| `meta` has only 2 values, longest 40 | One may be cut off at 40 characters | Read the broken values |
| 6 feedback spellings for 2 meanings | Counting `down` alone misses some | Map each spelling to one value |

Profiling comes first because you cannot write a sensible rule for a mess you have not seen.

#### Step 2: Write the script

New Python used here:

- `enumerate(rows, start=1)` gives each row together with its number.
- `[row[c] for c in COLUMNS]` is a one-line loop that builds a list of the row's values.
- `json.dumps` turns that list into one string, which can be a dictionary key.
- `.strip()` removes spaces at both ends, and `.lower()` makes letters lowercase.
- `continue` skips to the next row.

```python
import csv
import json

COLUMNS = ["request_id", "time", "user_message", "response", "meta", "feedback"]
FEEDBACK = {"": "", "up": "up", "down": "down", "thumbs_down": "down"}
AUDIT_COLUMNS = ["source_row", "request_id", "rule", "action", "column", "before", "after"]

def parses(text):
    try:
        json.loads(text)
        return True
    except json.JSONDecodeError:
        return False

def read_log(path):
    with open(path, newline="", encoding="utf-8") as f:
        return list(csv.DictReader(f))

def write_csv(path, rows, columns):
    with open(path, "w", newline="", encoding="utf-8") as f:
        writer = csv.DictWriter(f, fieldnames=columns)
        writer.writeheader()
        writer.writerows(rows)

def profile(rows):
    for column in COLUMNS:
        empty = 0
        longest = 0
        counts = {}
        for row in rows:
            value = row[column]
            if value.strip() == "":
                empty += 1
            if len(value) > longest:
                longest = len(value)
            counts[value] = counts.get(value, 0) + 1
        print(column, "| empty:", empty, "| distinct:", len(counts), "| longest:", longest)
        if column == "feedback":
            print("  values:", counts)
    broken = 0
    for row in rows:
        if not parses(row["meta"]):
            broken += 1
    print("meta that fails to parse:", broken)

def record(audit, row, rule, action, column, before, after):
    audit.append({"source_row": row["source_row"], "request_id": row["request_id"],
                  "rule": rule, "action": action, "column": column,
                  "before": before, "after": after})

def clean(rows):
    kept = []
    audit = []
    seen = {}
    for number, raw in enumerate(rows, start=1):
        row = dict(raw)                      # work on a copy
        key = json.dumps([row[c] for c in COLUMNS])
        row["source_row"] = number           # lets you trace back to the raw file

        # Rule 1: every column identical -> same event logged twice
        if key in seen:
            record(audit, row, "exact_duplicate", "dropped", "all", key, "")
            continue
        seen[key] = number

        # Rule 2: the monitor's IDs start with "hc-" -> not a real user
        if row["request_id"].startswith("hc-"):
            record(audit, row, "health_check", "dropped", "all", key, "")
            continue

        # Rule 3: one spelling per meaning; never guess an unknown value
        old = row["feedback"]
        tidy = old.strip().lower()
        if tidy in FEEDBACK:
            new = FEEDBACK[tidy]
            if new != old:
                row["feedback"] = new
                record(audit, row, "feedback_spelling", "changed", "feedback", old, new)
        else:
            record(audit, row, "unknown_feedback", "flagged", "feedback", old, "")

        # Rules 4 and 5: possible product failures -> keep and flag
        if row["response"].strip() == "":
            record(audit, row, "empty_response", "flagged", "response", "", "")
        if not parses(row["meta"]):
            record(audit, row, "unparseable_meta", "flagged", "meta", row["meta"], "")

        kept.append(row)
    return kept, audit

def summarize(audit):
    counts = {}
    for entry in audit:
        name = entry["action"] + " / " + entry["rule"]
        counts[name] = counts.get(name, 0) + 1
    for name in counts:
        print(name, counts[name])

def dropped_count(audit):
    total = 0
    for entry in audit:
        if entry["action"] == "dropped":
            total += 1
    return total

raw_rows = read_log("raw_log.csv")
profile(raw_rows)
kept, audit = clean(raw_rows)
summarize(audit)
print("raw:", len(raw_rows), "kept:", len(kept), "dropped:", dropped_count(audit))
assert len(raw_rows) == len(kept) + dropped_count(audit)
write_csv("clean_log.csv", kept, ["source_row"] + COLUMNS)
write_csv("audit.csv", audit, AUDIT_COLUMNS)
```

Why it is built this way:

- A dropped row's full contents go into `before`, so you can inspect or restore it.
- The duplicate key uses **every** column. A matching ID alone does not prove two rows are the same event.
- An unreadable `meta` value is kept as written. The cut-off text is gone, so "repairing" it would mean inventing data.

#### Step 3: Predict, then run

Write your predictions down **before** running.

| Rule | Rows affected | Rows left | Invented-day rate |
| --- | --- | --- | --- |
| Start | none | 50 | 6/50 = 12.0% |
| 1. Exact duplicates | 4 dropped | 46 | 6/46 = 13.0% |
| 2. Health checks | 3 dropped | 43 | 6/43 = 14.0% |
| 3. Feedback spelling | 6 changed | 43 | 14.0% |
| 4. Empty response | 3 flagged | 43 | 14.0% |
| 5. Unreadable `meta` | 5 flagged | 43 | 14.0% |

The rate **rises** after rules 1 and 2 because they remove rows without this failure, so the total under the fraction shrinks.

Rule 3 is a trap. The profile showed 4 + 2 + 1 = 7 odd spellings, but only 6 change. One `UP` sits in a duplicate that rule 1 had already dropped. **Rule order affects the counts.**

The script then prints:

```text
dropped / health_check 3
changed / feedback_spelling 6
dropped / exact_duplicate 4
flagged / unparseable_meta 5
flagged / empty_response 3
raw: 50 kept: 43 dropped: 7
```

#### Step 4: See why the silent drop changes your decisions

In ch02.it06 you ranked failure modes by prevalence × severity. Suppose invented days have severity 5. Suppose also, for illustration, that "answer too long" has severity 1 and a 30% prevalence either way.

| Data used | Invented-day priority | Too-long priority | Fix first |
| --- | --- | --- | --- |
| 43 rows, broken ones flagged | 5 × 0.140 = 0.70 | 0.30 | Invented days |
| 38 rows, broken ones dropped | 5 × 0.053 = 0.26 | 0.30 | Answer length |

The silent drop reverses the ranking. A 95% interval computed from the 38 rows would not warn you, because it cannot see rows that were removed.

### Faded Example

A **near-duplicate** differs only in small ways, such as capitals, spacing or end punctuation. It has its own request ID, so it may be a user retrying, and the assistant may answer differently. Therefore **flag it and keep it**.

To compare messages, **normalise** them: rewrite each into one standard form, used only for matching. `.split()` breaks text into words, `" ".join(...)` glues them back with single spaces, and `.rstrip("?.! ")` trims those characters from the end.

Fill in the four blanks, then add the code after the `clean(raw_rows)` line. Before running it, predict how many rows will be flagged and how many will be kept.

```python
def normalize(text):
    text = text.______()                 # blank 1
    text = " ".join(text.______())       # blank 2
    return text.rstrip("?.! ")

seen_messages = {}
for row in kept:
    key = ______                         # blank 3
    if key in seen_messages:
        record(audit, row, "near_duplicate", ______,   # blank 4
               "user_message", seen_messages[key], "")
    else:
        seen_messages[key] = row["request_id"]
```

> [!check]- Answer & Why
>
> 1. `lower`, so capitals no longer matter.
> 2. `split`, so double spaces collapse into one.
> 3. `normalize(row["user_message"])`. Compare the standard form and leave the stored message unchanged.
> 4. `"flagged"`. These are real, separate events.
>
> **3 rows are flagged:** r11 (matches r04), r25 (matches r09) and r37 (matches r10). **43 rows are still kept**, and audit entries rise from 21 to 24.
>
> Look at r04 and r11. The question and the tool error are the same, yet one answer invents a day and the other does not. Dropping "repeats" would have hidden how the assistant varies between attempts.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| The logger stamps each copy with a different time | Exact matching misses the copy | Match on a unique event ID, if your logger provides one |
| Same ID, different content | Dropping by ID deletes a real event | Keep both and flag the conflict |
| Same question in other words (r15, r35) | Normalising does not catch it | Accept this; review by hand if it matters |
| Normalising too hard, such as deleting digits | Different parcels look identical | Change as little as possible |
| A stray quote mark in the CSV | Several lines merge into one row without an error | Compare the row count with the source system's count |
| A row has too many or too few fields | `csv.DictReader` usually does not stop | Check for missing values and extra fields |
| The log holds names or addresses | `audit.csv` copies them | Protect it as carefully as the raw log |

**The misconception to drop:** "a row that will not parse is junk, so skipping it is harmless." A parse failure tells you the *record* is damaged. It tells you nothing about whether the *answer* was good. Damage can be linked to the very failures you are measuring, as it is here.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Apply rules 1 to 5 and the near-duplicate flag to this new log. Then write one more rule that flags **two kept rows sharing an ID**.
>
> 
>
```csv
request_id,time,user_message,response,meta,feedback
a01,10:00,Where is PH2001?,PH2001 is at the Vigan hub.,"{""tool"":""ok""}",up
a01,10:00,Where is PH2001?,PH2001 is at the Vigan hub.,"{""tool"":""ok""}",up
a02,10:01,Where is PH2002?,It will arrive on Monday.,"{""tool"":""error"",""detail"":""upstream timeo",DOWN
a02,10:02,Where is PH2002?,I cannot check tracking right now.,"{""tool"":""error"",""detail"":""upstream timeo",
hc-9,10:03,ping,pong,"{""tool"":""ok""}",
a03,10:04,Can I change my address?,"Yes, until the parcel leaves the hub.","{""tool"":""ok""}",thumbs_down
a04,10:05,can i change my address,,"{""tool"":""ok""}",
a05,10:06,Is PH2005 coming today?,It will arrive today.,"{""tool"":""error"",""detail"":""upstream timeo",down
```
>
> Predict: (a) rows kept, (b) total audit entries, (c) the invented-day rate, and (d) that rate if unreadable rows were skipped.

> [!check]- Answer & Why
>
> 
>
```python
first_with_id = {}
for row in kept:
    rid = row["request_id"]
    if rid in first_with_id:
        record(audit, row, "conflicting_id", "flagged", "request_id",
               str(first_with_id[rid]), "")
    else:
        first_with_id[rid] = row["source_row"]
```
>
> Exact copies are already gone, so any ID still repeated has conflicting content.
>
> **(a) 6 kept.** One exact copy and one health check are dropped.
>
> **(b) 11 entries:** 2 dropped, 2 feedback changes, 3 unreadable `meta`, 1 empty response, 2 near-duplicates and 1 ID conflict. One row can have several entries, so audit entries are not the same as affected rows.
>
> **(c) 2/6 = 33.3%.** The first a02 row and a05 state a day after a tool error.
>
> **(d) 0/3 = 0%.** Both failures disappear. The script would run cleanly and report a perfect result.

> [!question] Transfer: a homework tutoring chat  
> Each row is one turn of a conversation. A teammate proposes: "Drop any row whose `user_message` we have already seen."
>
| conversation_id | turn | user_message |
| --- | --- | --- |
| c1 | 1 | Explain fractions |
| c1 | 2 | yes |
| c1 | 3 | I don't get it |
| c2 | 1 | Explain decimals |
| c2 | 2 | yes |
| c2 | 3 | I don't get it |
| c2 | 3 | I don't get it |
>
> Assume the last two rows are identical in every column. How many rows does the teammate's rule keep, how many should be kept, and what would the rule distort?

> [!check]- Answer & Why  
> **The teammate keeps 4. You should keep 6.** Only the final logger copy is a repeated event.
>
> Short replies such as "yes" mean different things in different conversations. The rule would mostly remove later turns, including moments when a student is confused. A failure such as "repeats the same explanation after *I don't get it*" would be undercounted.
>
> Use every column, including `conversation_id` and `turn`, for exact duplicates. If you flag near-duplicates, compare only **within one conversation**. The procedure carries over, but the definition of "same event" comes from the application.

### Retention Anchors

**Decision triggers**

- New log file: profile it before writing any rule.
- About to write `continue` or delete a row: write an audit entry first.
- A row fails to parse: keep it, flag it and read it.
- Two rows look alike: ask whether this is **one event or two**.

**Invariants**

- The raw file stays untouched.
- Raw rows = kept rows + dropped rows.
- Every drop, change and flag has a named rule in the audit trail.

**Error traps**

- A script that runs without errors can still remove your worst failures.
- Repeated text is not proof of a repeated event.
- Rule order can change the count for each rule.
- Report the row count next to every rate, so a shrinking total is visible.
