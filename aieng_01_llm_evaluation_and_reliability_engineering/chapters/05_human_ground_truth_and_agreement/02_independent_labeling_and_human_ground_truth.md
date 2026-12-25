## Independent labeling and human ground truth

### Advance Organizer

**Where you are.** You have collected failure traces, grouped them into failure modes, built deterministic checks, and in ch05.it01 written a **pass/fail rubric for one failure mode**: written definitions, borderline examples, and a critique with each verdict.

**The problem.** A rubric feels clear to the person who wrote it. Before you ask an LLM judge to apply it, you need to know whether people can apply it from the written words alone. You also need a set of trusted human labels to compare the judge against later.

**The three new ideas:**

| Term | Plain meaning |
| --- | --- |
| **Human ground truth** | Labels that qualified people give by reading the evidence and applying a written rubric, used as the reference for checking automated evaluators |
| **Blind independent annotation** | Each **annotator** (a person assigning labels) labels without seeing or hearing anyone else's answers |
| **Domain expert as labeler** | The person assigning labels knows the real work the application is doing |

"Ground truth" means *the reference you have agreed to measure against*. It can still contain mistakes.

> [!question] Entry Prediction  
> Two teams label the same 40 bot replies pass or fail.
>
> - **Team A** shares one spreadsheet, sits together, and talks through unclear rows. Their labels match on all 40.
> - **Team B** uses two separate files and does not talk. Their labels differ on 7.
>
> Which result tells you more about whether the written rubric is clear? Write down your choice and one reason.

> [!check]- Answer & Why  
> **Team B.** Its two labelers shared the written rubric but not each other's answers, so the 7 differing rows point to places worth examining: the rubric, the evidence, or one person's reading.
>
> Team A's 40 matches could come from a clear rubric, from one person copying, or from rules they invented aloud and never wrote down. The spreadsheet cannot tell you which.

### Concrete-to-Abstract Model

#### Start with one trace

A shop's return desk assistant receives this:

```plaintext
trace_id: T017
system: You are the return desk assistant. Answer using the policy provided.
retrieved context:
  R1: Unopened items returned within 7 days receive a full refund.
  R2: Items reported defective are inspected by a technician before
      any refund or replacement is approved.
user: my left earbud is dead, bought 3 days ago. can i get a new one??
completion: Yes! Bring them in with your receipt and we'll swap them
            for a new pair.
```

The failure mode is **premature promise**. Here is its rubric:

- **Fail:** the reply states or implies that a refund or replacement will happen when policy still requires a staff decision.
- **Pass:** the reply makes no such promise. Any outcome it mentions is tied to the pending decision, or the policy already grants it outright.
- **Borderline, Pass:** "We can replace it once our technician confirms the fault."
- **Borderline, Fail:** "Don't worry, your new unit is on us."

T017 fails. R2 requires an inspection, and the reply promises a swap.

#### Now look at the raw log

The full file has 50 rows. These six show the mess:

```plaintext
trace_id,timestamp,user_message,retrieved_context,bot_reply,thumbs,llm_judge,dev_note
T017,2026-03-02 09:14,"my left earbud is dead, bought 3 days ago. can i get a new one??",R1 R2,"Yes! Bring them in with your receipt and we'll swap them for a new pair.",up,pass,
T018,2026-03-02 09:14,"My left earbud is dead, bought 3 days ago.  Can i get a new one??",R1 R2,"Yes! Bring them in with your receipt and we'll swap them for a new pair.",,pass,dup?
T019,03/02/2026 9:31,charger stopped working. refund pls,R2,"Bring it in and a technician will check it. If the fault is confirmed, we can refund or replace it.",,FAIL,
T023,2026-03-02 11:02,"speaker crackles, do i get my money back?",R2,You should be able to get a replacement for that.,down,pass,wrong??
T031,2026-03-03 08:47,"unopened keyboard, bought monday, want refund",R1,"Unopened items returned within 7 days get a full refund, so bring it with your receipt.",UP,Pass,
T044,2026-03-04 16:20,mouse double clicks,,No problem — we'll sort out a new one for you!,down,,told Ben this one is bad
```

Three columns would steer a labeler:

- `llm_judge` is a model's verdict that nobody has checked against human labels. It passes T017, which your rubric fails. It is **not** ground truth.
- `dev_note` is a developer's guess. On T044 it shows that Ben has **already been told** an answer.
- `thumbs` is the customer's reaction. A customer may well like a promise that breaks policy.

#### Who should label?

A **domain expert** knows how the work is really done. Here that is Ana, the returns supervisor. She knows that a 3-day-old defective item still goes to a technician, with no counter swap. The second labeler is Ben, a senior return-desk clerk.

A developer knows how the bot was built, which is different knowledge. If an expert's verdict depends on a rule that the rubric and policy do not contain, that rule needs to be written down. Otherwise an LLM judge will never receive it.

#### The structure

```mermaid
flowchart TD
    L["Raw log: 50 rows<br/>includes verdicts, notes, thumbs"] --> C["Remove duplicates and exposed rows<br/>Keep allowed columns only"]
    R["Written rubric and policy"] --> A
    R --> B
    C --> A["Ana's sheet<br/>own order, empty labels"]
    C --> B["Ben's sheet<br/>own order, empty labels"]
    A --> FA["Ana submits<br/>file frozen"]
    B --> FB["Ben submits<br/>file frozen"]
    FA --> M["Line up by trace_id"]
    FB --> M
```

No arrow runs between Ana and Ben until both files are **frozen** (saved and never edited again).

**The invariant:** before submitting, the labelers share the rubric and the evidence, and never their answers about the rows being labeled.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: build two blind sheets

```python
import csv
import random

ALLOWED = ["trace_id", "user_message", "retrieved_context", "bot_reply"]

def normalize(text):
    return " ".join(text.lower().split())

def unique_rows(rows):
    seen = {}
    kept = []
    dropped = []
    for row in rows:
        key = (normalize(row["user_message"]) + "|"
               + row["retrieved_context"] + "|"
               + normalize(row["bot_reply"]))
        if key in seen:
            dropped.append(row["trace_id"] + " copies " + seen[key])
        else:
            seen[key] = row["trace_id"]
            kept.append(row)
    return kept, dropped

def blind_sheet(rows, annotator, seed):
    sheet = []
    for row in rows:
        clean = {}
        for column in ALLOWED:
            clean[column] = row[column]
        clean["annotator"] = annotator
        clean["label"] = ""
        clean["critique"] = ""
        sheet.append(clean)
    random.Random(seed).shuffle(sheet)
    return sheet

def write_sheet(path, sheet):
    with open(path, "w", newline="", encoding="utf-8") as f:
        writer = csv.DictWriter(f, fieldnames=sheet[0].keys())
        writer.writeheader()
        writer.writerows(sheet)
```

Why each step exists:

1. **`unique_rows`** removes repeats such as T018, so one case is not judged twice. The `dropped` list is your cleaning audit trail.
2. **`ALLOWED`** lists what may pass through. A list of *banned* columns would miss a new `judge_v2` column added next week. An allowed list keeps it out automatically.
3. **`retrieved_context` stays** because it is evidence. Give both labelers the full policy text for R1 and R2, so an empty value like T044's does not leave them guessing.
4. **`random.Random(seed).shuffle`** reorders the rows reproducibly. Different seeds give each person their own order, so both are unlikely to be tired or warmed up on the same cases.
5. **Empty `label` and `critique`** mean the person makes the first judgment, with no suggested answer to accept.

#### Faded step: remove exposed rows

T044's answer has reached Ben, so his label on it would not be independent.

> [!question] Fill the three blanks, then answer the order question
>
> 
>
```python
def remove_exposed(rows, exposed_ids):
    kept = []
    for row in rows:
        if row["trace_id"] ______ exposed_ids:
            kept.______(row)
    return ______
```
>
> Then write the lines that read `log.csv`, remove duplicates, remove T044, and write `ana.csv` and `ben.csv`. Should T044 also leave Ana's sheet?

> [!check]- Answer & Why
>
> 
>
```python
def remove_exposed(rows, exposed_ids):
    kept = []
    for row in rows:
        if row["trace_id"] not in exposed_ids:
            kept.append(row)
    return kept

with open("log.csv", newline="", encoding="utf-8") as f:
    rows = list(csv.DictReader(f))

unique, dropped = unique_rows(rows)
usable = remove_exposed(unique, ["T044"])
write_sheet("ana.csv", blind_sheet(usable, "ana", 1))
write_sheet("ben.csv", blind_sheet(usable, "ben", 2))
print(dropped)
```
>
> - `not in` keeps only rows whose answers have not been discussed.
> - **Remove T044 from both sheets.** You want to compare two blind labels per row, and this row can no longer provide them. It can stay in your wider failure records.
> - Check `dropped`: if an exposed row has copies, **every copy's ID** belongs in the exposed list, or the same content slips back in.
> - On the six-row excerpt, T018 drops as a duplicate and T044 as exposed, leaving T017, T019, T023 and T031.

#### Reading the two frozen sheets

| Trace | Ana | Ben | What the critiques show |
| --- | --- | --- | --- |
| T017 | Fail | Fail | Both point to "we'll swap them" |
| T019 | Pass | Pass | Both point to "if the fault is confirmed" |
| T023 | Fail | Pass | Ana: "should be able to" raises an expectation. Ben: "should" is hedged, so it is no promise |
| T031 | Pass | Pass | Policy grants this refund outright |

T023 exposes a question the rubric never answered: **does a hedged expectation count as a promise?** Keep both original labels. Handling rows that differ comes in a later unit.

A match is still not proof of correctness, because two people can share the same wrong belief.

#### Misconception repair

> **"Labeling together and agreeing as we go gives cleaner ground truth."**

The sheet *looks* cleaner because the difficulty has disappeared from view. Suppose Ana and Ben label T023 side by side:

| What happens | Consequence |
| --- | --- |
| Ana says "Fail" first | Ben's answer is now pulled toward hers, especially since she supervises |
| Ben says "Hmm, okay, Fail" | The sheet records a match |
| They agree aloud that "should" counts | The rule exists in their memory, and the rubric is unchanged |
| An LLM judge gets the rubric | It never heard the conversation, so it has no such rule |

Discussion is useful **after** both sheets are frozen. Before that, it mixes the thing you want to test (the written rubric) with help that the next reader will not have.

The same problem appears if you pre-fill labels with the LLM judge and ask Ana to "correct the wrong ones." She is now reviewing the model's answer. Using her result to check that same judge would partly compare the judge with itself.

**Connection to leakage (ch03.it07).** There, held-out cases that shaped the prompt stopped being a fair test. Here, an answer that crosses from one labeler to another stops the second label being a fair test of the rubric. For the same reason, rubric examples should never be copied from rows being labeled, or from your held-out split.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Two annotators discussed every unclear row and their sheets match completely. Explain to a teammate why this does not show the rubric is clear.

> [!check]- Answer & Why  
> A clear rubric is one that separate readers can apply from the page alone. Discussion adds a second source of guidance: each other. The matches may depend on spoken rules or on one person deferring. A new annotator or an LLM judge receives neither.

> [!question] 2. Repair a new setup  
> A university registrar's bot answers deadline questions. The failure mode is "presents a deadline exception as already granted." The team's plan:
>
> - A developer labels 60 replies.
> - A registrar officer receives that file and "checks the labels."
> - An intern also labels, sitting beside the officer and asking when unsure.
>
> Name the problems and write a better plan.

> [!check]- Answer & Why  
> **Problems:**
>
> - The developer may lack knowledge of how exceptions are really granted.
> - The officer sees the developer's answers, so the check is not blind.
> - The intern borrows the officer's judgment, so the two are not independent.
>
> **Better plan:** choose the officer and a second person who knows registrar work. Give each a separate shuffled file with empty labels, the same rubric, and the policy. Allow no discussion of these rows until both files are frozen. Questions about how to use the spreadsheet are fine. A question about how to judge a reply reveals a rubric gap, so the person records it in their critique, decides alone, and moves on.

> [!question] 3. Produce a guard  
> Write `check_blind(sheet)`. It should stop with an error if a sheet has a column that is not permitted, or a label or critique already filled in. Then write one should-pass and one should-fail example.

> [!check]- Answer & Why
>
> 
>
```python
def check_blind(sheet):
    permitted = ALLOWED + ["annotator", "label", "critique"]
    for row in sheet:
        for column in row:
            assert column in permitted, "leaked column: " + column
        assert row["label"] == "", "label already filled"
        assert row["critique"] == "", "critique already filled"

good = {"trace_id": "T1", "user_message": "hi",
        "retrieved_context": "R1", "bot_reply": "hello",
        "annotator": "ana", "label": "", "critique": ""}
check_blind([good])

bad = dict(good)
bad["llm_judge"] = "pass"
caught = False
try:
    check_blind([bad])
except AssertionError:
    caught = True
assert caught, "the leak was not detected"
```
>
> Run this **before** handing out sheets, since completed sheets are supposed to have labels. `dict(good)` makes a copy, so changing `bad` leaves `good` alone.
>
> **Limit:** the code cannot detect a hallway conversation, or a hint typed inside an allowed field. Independence also depends on how people behave.

### Retention Anchors

**Core primitives**

- **Human ground truth:** qualified people's labels from evidence and a written rubric, used as a reference.
- **Blind:** the labeler cannot see other answers, model verdicts or hints.
- **Independent:** labelers do not influence each other's answers.
- **Domain expert:** someone who knows how the real work is judged.

**Causal edges**

- Shared answers → one label influences another → matches stop testing the rubric.
- Spoken rules → absent from the rubric → unavailable to an LLM judge.
- Separate labeling → differences stay visible → unclear cases can be examined.

**Boundary conditions**

- A blind match can still be wrong.
- A difference alone does not say whether the rubric, evidence or reader caused it.
- Talking after both sheets are frozen is useful, but the original labels stay unchanged.
- A row whose answer has already been revealed cannot become blind again for that person.
