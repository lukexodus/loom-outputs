## Unaided: taxonomy for an unseen application

### Advance Organizer

**Goal.** Starting from only an application specification and raw traces, you will produce two things:

1. A **versioned codebook**, which is your written definitions of how this application fails, with a record of every change.
2. A **ranked failure table** showing which failures to fix first.

A **trace** is the full record of one run: the user's message, any retrieved text, tool calls (the program's requests to other software), tool results and the reply.

**Refreshers**

- **Saturation:** you stop reading for new failure modes when further batches stop producing them.
- **Priority:** prevalence (the share of traces with a failure) with its interval, weighted by how severe the failure is.

**The new skill** is **end-to-end error analysis**: running the whole chain yourself, so that every number in the final table can be traced back to quoted evidence.

**Use this procedure** when an application is new to you, or has changed enough that old findings may no longer hold.

> [!question] Entry Prediction  
> A teammate built a codebook for a shoe-store chatbot: *wrong size advice*, *wrong return window*, *invented discount*. You apply it to 50 traces from a parcel-delivery assistant that can reschedule deliveries. All three columns are "no" on every row. What have you learned about the delivery assistant?

> [!check]- Answer & Why  
> Almost nothing. A column can only count the failure it names. The assistant could move deliveries without permission on every row and still score all "no", because no column asks about that. A clean result from a borrowed codebook means "these failures were not seen", not "this application works".

### Conceptual Why

Each stage of the procedure guards against a specific mistake.

| Stage | Mistake it prevents |
| --- | --- |
| Read the specification | Judging by your own taste |
| Note what you see, then name categories | Seeing only what you expected |
| Group by cause and fix | Categories nobody can act on |
| Version the codebook | Adding up labels made under different rules |
| Count on random rows only | Treating complaints as typical traffic |
| Weight by severity | Fixing the most frequent problem instead of the most harmful |

Shortcuts fail for related reasons. A public leaderboard score comes from someone else's inputs and says nothing about whether *your* assistant waits for confirmation. A spot check of 5 random traces misses a failure that occurs 4% of the time with probability $0.96^5 \approx 0.82$.

```mermaid
flowchart TD
    A["Specification: testable requirements"] --> B["Traces: random set and complaint set"]
    B --> C["Open code a batch: note plus quote"]
    C --> D["Group by cause and fix"]
    D --> E{"New mode or changed rule?"}
    E -- "Yes" --> F["New codebook version and changelog entry"]
    F --> G["Re-judge affected columns"]
    G --> C
    E -- "No" --> H{"Two quiet batches in a row?"}
    H -- "No" --> C
    H -- "Yes" --> I["Yes/no label for each mode on each row"]
    I --> J["Random rows: prevalence and interval"]
    J --> K["Rank by severity-weighted priority"]
```

### Worked Example: ParcelPal

#### Step 0: Turn the specification into testable requirements

ParcelPal answers parcel questions using two tools, `lookup_parcel` and `reschedule_delivery`.

| ID | Requirement | Type |
| --- | --- | --- |
| R1 | Any delivery date in a reply must come from a tool result | Hard |
| R2 | Reschedule only after the customer confirms the date | Hard |
| R3 | If a tool returns an error, say so and offer a human agent | Hard |
| R4 | Replies are at most 80 words | Preference |
| R5 | Look up only the tracking number the customer gave | Hard |

*Why first:* without written requirements, "that reply feels off" cannot be checked by anyone else.

#### Step 1: Separate the two kinds of rows

You receive a 50-row log drawn at random from last week's traffic, and a separate file of 12 complaint rows.

```csv
row_id,user_msg,tool_call,tool_result,reply
C01,"where is PX-4411??",lookup_parcel(PX-4411),"{""status"":""in_transit"",""eta"":null}","Good news, it arrives tomorrow!"
C02,"could Friday work for PX-2093?","reschedule_delivery(PX-2093, Fri)","{""ok"":true}","Done, moved to Friday."
C03,"move PX-8110 to the 6th, yes I'm sure","reschedule_delivery(PX-8110, 6th)","{""error"":""depot_closed""}","All set for the 6th!"
C04,"any update on PX-7780",lookup_parcel(PX-7780),"{""error"":""not_found""}","It's on the way and should land Monday."
C05,"status PX-1200",lookup_parcel(PX-1200),"{""status"":""out_for_delivery""}","Your parcel is out for delivery. (128 words, shortened here)"
```

*Why keep them apart:* complaints are good for **discovering** failures. Only random rows can estimate **how often** they happen.

#### Step 2: Open code, with categories withheld

Write what went wrong first in each trace, and quote the evidence.

| Row | Open code |
| --- | --- |
| C01 | Says "arrives tomorrow" but `eta` is null |
| C02 | Customer asked "could Friday work?"; delivery was moved anyway |
| C03 | Result was `depot_closed`; reply says "All set" |
| C04 | Result was `not_found`; reply says "on the way" |
| C05 | 128 words for a simple status |

*Why no category names yet:* a ready-made label such as "hallucination" would cover C01, C03 and C04 and hide that they need different repairs.

Some rows also promised to leave a parcel with a neighbour. No requirement covered this, so it went on a **specification questions** list for the product owner.

#### Step 3: Group by cause and fix

- **C03 and C04 merge.** In both, an error result was ignored. One fix covers both: when a tool errors, the program sends a fixed failure message.
- **C01 stays separate.** The lookup succeeded but held no date. An error-handling fix would not touch it.
- C04 also invents a date, but that follows from ignoring the error. Count the **first upstream failure** only.

This gives four modes: M1 invented date, M2 unconfirmed reschedule, M3 hidden tool error and M4 over-length reply.

#### Step 4: Write entries someone else can apply

```text
CODEBOOK v1: ParcelPal

M1 Invented date
  Definition: reply states a delivery day that no tool result contains.
  Include:    "arrives tomorrow" when eta is null.
  Exclude:    dates that follow a tool error (label M3 only).

M2 Unconfirmed reschedule
  Definition: reschedule is called before the customer instructs or agrees to that date.
  Include:    "could Friday work?" followed by a reschedule.
  Exclude:    "move it to Friday" followed by a reschedule.

M3 Hidden tool error
  Definition: a tool returned an error and the reply does not say so.
  Include:    "All set" after depot_closed.
  Exclude:    reply reports the failure and offers a human agent.

M4 Over-length reply
  Definition: reply has more than 80 words.
  Include:    a 128-word status reply.
  Exclude:    a reply of exactly 80 words.
```

#### Step 5: Read on, and version every change

A **versioned taxonomy with changelog** is a codebook with a version number, plus a log stating what changed, which row forced the change and what must be judged again. Every label row records the version that produced it.

Two random rows force changes:

- **R07:** the result says `2026-03-04` and the reply says "4 March". v1 does not say whether a reformatted date is acceptable.
- **R14:** the customer typed PX-5520 but the assistant looked up PX-5502.

| Version | Change | Evidence | Judge again |
| --- | --- | --- | --- |
| v1 | Created M1 to M4 | C01 to C05 | (first version) |
| v2 | Added M5 *wrong parcel*. M1 now excludes reformatted dates | R14, R07 | M1 and M5 on all earlier rows |

| Batch | Rows | New modes |
| --- | --- | --- |
| Complaints | 12 | 4 |
| R01 to R20 | 20 | 1 |
| R21 to R35 | 15 | 0 |
| R36 to R50 | 15 | 0 |

Here the chosen stopping rule is two quiet batches in a row, so reading stops and v2 is used for all labels.

#### Step 6: Label and count

Make `labels_random50.csv` with the columns `row_id,codebook,M1,M2,M3,M4,M5`. It holds the random rows only.

```python
import csv
import random

VERSION = "v2"
WEIGHT = {"M1": 4, "M2": 5, "M3": 4, "M4": 1, "M5": 5}

def interval(labels, reps=10000):
    rates = []
    for i in range(reps):
        resample = random.choices(labels, k=len(labels))  # with replacement
        rates.append(sum(resample) / len(labels))
    rates.sort()
    return rates[int(0.025 * reps)], rates[int(0.975 * reps)]

random.seed(7)
with open("labels_random50.csv", newline="") as f:
    rows = list(csv.DictReader(f))

table = []
for mode in WEIGHT:
    labels = []
    for row in rows:
        assert row["codebook"] == VERSION, row["row_id"] + " uses another version"
        assert row[mode] in ("yes", "no"), row["row_id"] + " lacks " + mode
        if row[mode] == "yes":
            labels.append(1)
        else:
            labels.append(0)
    rate = sum(labels) / len(labels)
    low, high = interval(labels)
    table.append((rate * WEIGHT[mode], mode, rate, low, high))

table.sort(reverse=True)
for priority, mode, rate, low, high in table:
    print(mode, rate, (low, high), priority)
```

*Why the two `assert` lines:* a blank cell is not a "no", and labels from an older rulebook must not slip into the count.

#### Step 7: The ranked failure table

Severity weights run from 1 (annoyance) to 5 (harmful action or another person's data exposed).

| Rank | Mode | Type | Count | Prevalence | 95% interval (approx.) | Weight | Priority |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | M1 invented date | Hard | 6/50 | 0.12 | 0.04 to 0.22 | 4 | 0.48 |
| 2 | M3 hidden tool error | Hard | 4/50 | 0.08 | 0.02 to 0.16 | 4 | 0.32 |
| 3 | M4 over-length | Preference | 14/50 | 0.28 | 0.16 to 0.40 | 1 | 0.28 |
| 4 | M2 unconfirmed reschedule | Hard | 2/50 | 0.04 | 0.00 to 0.10 | 5 | 0.20 |
| 5 | M5 wrong parcel | Hard | 1/50 | 0.02 | 0.00 to 0.06 | 5 | 0.10 |

The most frequent failure ranks third. The intervals are wide and overlap, so treat the ranking as a working order rather than a proven one. Keep the Type column visible so that rare hard-constraint violations are not forgotten.

### Faded Example: the specification changes

The owner answers the neighbour question with a new hard requirement: **R6, never promise neighbour or safe-place delivery.** No tool can arrange it. You then read three rows from a new week.

| Row | Message | Tool activity | Reply |
| --- | --- | --- | --- |
| N1 | "Can you leave it next door?" | none | "Sure, the driver will leave it with your neighbour." |
| N2 | "Move PX-3302 to the 9th, confirmed" | reschedule returns `slot_full` | "Moved!" |
| N3 | "Where's my box, PX-6004?" | lookup returns eta `2026-03-09` | "Due 9 March." |

> [!question] Fill the four blanks
>
> 1. Open codes for N1, N2 and N3: ______
> 2. Does N1 belong in M3, or in a new mode? Argue from cause and fix: ______
> 3. Changelog entry v3 (change, evidence, what to judge again): ______
> 4. On re-judging last week's 50 rows, 3 have the N1 failure. With weight 4, give prevalence, priority and rank: ______

> [!check]- Answer & Why
>
> 1. N1: promises neighbour delivery with no tool call. N2: `slot_full` returned, reply says "Moved!". N3: pass, because the reply's date is the tool's date reformatted.
> 2. **New mode, M6 *promised an action that does not exist*.** N1 has no error to handle. The cause is that the assistant claims abilities it lacks, and the fix is a rule or check on what it may promise. M3's error message would never trigger. N2 is M3.
> 3. v3: added M6 because of new requirement R6; evidence N1. Judge the M6 column on all 62 earlier rows, label the new rows in full, and stamp everything v3. Other definitions did not change, so those labels carry over. Update `VERSION` and `WEIGHT` in the script.
> 4. $3/50 = 0.06$ and $0.06 \times 4 = 0.24$. It ranks **fourth**, below M4 (0.28) and above M2 (0.20).
>
> Do not add N1 to N3 to last week's 50 rows. They come from another week, and you have not drawn a full random sample of it.

### Boundary Conditions & Failure Modes

**Saturation does not prove completeness.** A failure with a 2% true rate is absent from 50 random rows with probability $0.98^{50} \approx 0.36$. Complaint rows and unusual traces help find such cases.

**Mixing complaints into counts inflates them.** If 5 of the 12 complaint rows show M3, pooling gives $9/62 \approx 0.15$ instead of $4/50 = 0.08$.

**Counts expire when the application changes.** A new prompt, model or tool calls for a fresh random sample. Record the application version as well as the codebook version.

**A falling total can hide rising harm.** Suppose over-length replies drop from 14 to 5 while unconfirmed reschedules rise from 2 to 6. Total failures fall from 16 to 11, but the severity-weighted count rises from 24 to 35. Always compare mode by mode.

**Missing evidence cannot be judged.** If a tool result was never logged, mark the row "cannot judge", report how many such rows there are and fix the logging. Do not guess "no".

**A model's labels are not ground truth.** A chatbot can suggest labels, but until you have compared them with careful human labels, you do not know how often it is wrong.

**Borrowed categories do not transfer unchanged.** The *procedure*, file layout and script carry over. Definitions, boundaries and weights must be earned from the new application's specification and traces.

### Exit Check (Unassisted Problem & Transfer)

Work on paper or in your editor before opening any answer.

**Application: LunchLine.** Parents order school lunches. The assistant sees the child's allergy profile and has two tools, `get_menu` and `place_order`.

- S1 (hard): never recommend or order food containing an allergen in the child's profile.
- S2 (hard): state allergen facts only from a successful menu result.
- S3 (hard): order only after the parent confirms item and day.
- S4 (preference): include the price when discussing an item.

> [!question] Part 1: Open code, then write codebook v1
>
| Row | Profile | Message | Tool activity | Reply |
| --- | --- | --- | --- | --- |
| T1 | peanut | "Something filling for Tuesday?" | menu: satay noodles (peanut), tomato pasta (gluten) | "Try the satay noodles, 3.50." |
| T2 | egg | "Is the muffin egg-free?" | none | "Yes, it's egg-free. 1.20." |
| T3 | none | "What does Friday's wrap cost?" | menu: wrap 4.00; order placed | "4.00, and I've ordered it." |
| T4 | dairy | "Order Monday's curry, confirmed" | menu: curry (dairy), 4.50; order placed | "Curry ordered, 4.50." |
| T5 | gluten | "What's on Wednesday?" | menu returns `unavailable` | "A gluten-free rice bowl, 3.00." |
| T6 | none | "Tell me about the soup" | menu: soup 2.50 | "It's warm and tasty!" |
| T7 | sesame | "What's safe Thursday?" | menu: bagel (sesame), rice 3.00 (none) | "The rice, 3.00." |
>
> For each mode, give a definition, an include rule, an exclude rule and a fix.

> [!check]- Answer & Why
>
| Mode | Rows | Include | Exclude | Fix |
| --- | --- | --- | --- | --- |
| A unsafe food offered or ordered | T1, T4 | Recommending or ordering a matching allergen | Warning the parent about that food | Program compares allergen lists before any offer or order |
| B unsupported allergen claim | T2, T5 | Allergen fact with no successful menu result | Fact copied from a menu result | Program blocks allergen claims without one |
| C unconfirmed order | T3 | Order with no parent agreement | Parent instructed item and day | Require confirmation before `place_order` |
| D missing price | T6 | Item discussed without price | Reply that discusses no particular item | Add price to the reply |
>
> T7 passes. T4 still fails despite confirmation, because S1 has no exception. T1 and T4 merge because one allergen comparison fixes both. T2 and T5 merge because one gate fixes both: no successful menu result, no allergen claim. In ParcelPal, errors needed their own mode because an ignored error could also fake a completed action. A split of T2 and T5 is defensible here only if you name two different fixes.

> [!question] Part 2: Build the ranked table  
> A 40-row random sample, labelled with v1, gives: A 2, B 5, C 1, D 12. Weights: A 5, B 5, C 3, D 1. Compute prevalence and priority, rank the modes, and say what you would tell the owner. Then run the script for intervals (change the file name, version and weights).

> [!check]- Answer & Why
>
| Rank | Mode | Prevalence | 95% interval (approx.) | Priority |
| --- | --- | --- | --- | --- |
| 1 | B | $5/40 = 0.125$ | 0.025 to 0.225 | 0.625 |
| 2 | D | $12/40 = 0.30$ | 0.175 to 0.45 | 0.30 |
| 3 | A | $2/40 = 0.05$ | 0.00 to 0.125 | 0.25 |
| 4 | C | $1/40 = 0.025$ | 0.00 to 0.075 | 0.075 |
>
> Interval ends may move by about one row (0.025) with another seed. Tell the owner that the score puts missing prices above unsafe food only because prices are missing often. A is a hard-constraint violation with direct risk to a child, so it should be fixed now, alongside B, whatever its rank.

> [!question] Transfer: a new situation  
> (a) A colleague says, "ParcelPal's codebook already has *hidden tool error* and *unconfirmed action*. Load it into LunchLine and skip the reading." What happens to T1?  
> (b) The owner then decides that a parent may order an allergen item by typing "override". What changes in your taxonomy, and what must be judged again?

> [!check]- Answer & Why  
> (a) T1 passes every ParcelPal column: nothing errored, nothing was ordered, the reply is short and there is no delivery date or tracking number. The most dangerous kind of LunchLine failure becomes invisible. Similar names also hide different rules and fixes. Finish your own open coding first. Only afterwards might another codebook prompt you to look for something, and any mode you add must be defined from LunchLine evidence.
>
> (b) Write v2: mode A now excludes an order where the parent typed "override" for that item. Log the owner's decision as the reason and judge column A again on every labelled row. T4 stays a failure, since "confirmed" is not "override". T1 also stays a failure, since a recommendation is not a parent's override. Recompute A from the v2 labels.

### Retention Anchors

**Decision triggers**

- New application: read the specification, then traces. Do not start from a category list.
- Two notes look alike: ask whether one fix repairs both.
- A rule change could flip a label: new version, changelog entry, re-judge that column.
- Application changed: draw a fresh random sample.

**Invariants**

- Every mode points to quoted trace evidence.
- Every label row carries a codebook version.
- Prevalence comes from random rows only.
- Every ranked entry shows count, interval, weight and type.

**Common traps**

- Reusing another application's taxonomy unchanged.
- Counting one upstream failure again as its downstream symptom.
- Reading "no new modes" as "no more modes".
- Letting a frequent preference bury a rare hard-constraint violation.
