## Tokens and Inverted-Index Posting Lists

### Advance Organizer

**Goal.** Build a word-to-document lookup table from scratch, then answer two-word searches without reopening any document text.

**What you need.** From ch00.it02: a dictionary lookup jumps straight to the value stored under a key, without walking through the other entries. You also need loops, functions, and set intersection (the items two sets share).

**When this applies.** Use it when you search the same collection of documents many times for exact words. For a single search through one small file, reading the file from top to bottom is enough.

**Scope.** This unit covers exact word matching only. Deciding which match is best, and other ways of searching, come later.

Here is the collection used throughout. Each document is a record with an ID and some text.

```python
records = [
    {"id": 1, "text": "Refund claims need a receipt."},
    {"id": 2, "text": "The printer is out of toner."},
    {"id": 3, "text": "Keep your receipt for the printer warranty."},
    {"id": 4, "text": "Refunds are paid within 10 days."},
    {"id": 5, "text": "Refund denied: the printer was damaged."},
    {"id": 6, "text": "Lunch is served at noon."},
]
```

> [!question] Entry Prediction  
> A first attempt at search checks each text in turn. (`.lower()` makes a lowercase copy, and `in` asks whether one piece of text appears inside another.)
>
> 
>
```python
hits = []
for record in records:
    if "refund" in record["text"].lower():
        hits.append(record["id"])
```
>
> Which IDs end up in `hits`? How many texts does the program read? What happens on the next search?

> [!check]- Answer & Why  
> `hits` is `[1, 4, 5]`.
>
> The program reads **all 6 texts**, including documents 2, 3, and 6, which have nothing to do with refunds. The next search reads all 6 again.
>
> Document 4 matched only because the letters `refund` sit inside `Refunds`. The same rule would let a search for `ton` match `toner`. This code compares runs of characters, not words.

### Conceptual Why + Worked Example

#### The idea: do the reading before anyone asks

It is easy to assume that keyword search must reread every document for every query (a **query** is what the user searches for). The program above does that, but it is only one design.

Think of the index at the back of a textbook. To find "friction", you look up the word and get page numbers. You do not reread the book.

Your records map **ID to text**. We will build the reverse, **word to IDs**. That reversal is why it is called an **inverted index**.

Three terms describe it:

- A **token** is one piece of text treated as a single unit for matching. Here it is an unbroken run of letters or digits. A **tokenizer** is the function that cuts text into tokens.
- A **posting list** is the sorted list of IDs of the documents that contain one particular token. A token used as a lookup key is called a **term**.
- The **inverted index** is a dictionary that maps each term to its posting list.

```mermaid
flowchart TB
    subgraph BUILD["Build: done once, reads every text"]
        D["Records: ID and text"] --> T["Tokenize each text"]
        T --> I["Index: term to posting list"]
    end
    subgraph SEARCH["Search: done per query, reads no document text"]
        Q["Two query words"] --> QT["Same tokenizer"]
        QT --> L["Look up two posting lists"]
        L --> M["Merge with AND or OR"]
        M --> R["Matching IDs"]
    end
    I --> L
```

#### Step 1: Write the tokenizer

```python
def tokenize(text):
    cleaned = ""
    for ch in text.lower():          # lowercase, so "Refund" equals "refund"
        if ch.isalnum():             # True for a letter or a digit
            cleaned = cleaned + ch
        else:
            cleaned = cleaned + " "  # punctuation becomes a gap
    return cleaned.split()           # cut at the gaps into a list
```

`tokenize("Refund denied: the printer was damaged.")` returns `["refund", "denied", "the", "printer", "was", "damaged"]`.

**Why:** matching is exact. Without this cleanup, `Refund`, `refund`, and `receipt.` (with its period) would not match the plain words a user types.

#### Step 2: Build the index

```python
def build_index(records):
    index = {}
    # lambda r: r["id"] is a tiny function that returns a record's ID
    for record in sorted(records, key=lambda r: r["id"]):
        for term in set(tokenize(record["text"])):   # each term once per document
            if term not in index:
                index[term] = []                     # first sighting: new list
            index[term].append(record["id"])
    return index
```

**Why each choice matters** (assuming every record has a unique ID):

- Visiting records in ID order means every posting list comes out **sorted**.
- `set(...)` removes repeats, so one document cannot appear twice in a list.

Part of the finished index:

| Term | Posting list |
| --- | --- |
| `receipt` | `[1, 3]` |
| `printer` | `[2, 3, 5]` |
| `refund` | `[1, 5]` |
| `refunds` | `[4]` |
| `the` | `[2, 3, 5]` |
| `is` | `[2, 6]` |

#### Step 3: Fetch a posting list for a query word

```python
def postings(index, word):
    terms = tokenize(word)              # same tokenizer as the build
    if len(terms) != 1:
        raise ValueError("expected exactly one token, got " + str(terms))  # stop loudly
    return index.get(terms[0], [])      # unknown term: empty list, no crash
```

**Why:** the index stores cleaned tokens, so the query must be cleaned the same way.

#### Step 4: Merge two lists

**AND** keeps documents that contain both terms (set intersection). **OR** keeps documents that contain at least one (called the **union**).

Because both lists are sorted, you can walk them together with one position marker in each. Suppose the current ID in list `a` is smaller than the current ID in list `b`. Everything later in `b` is larger still, so that ID from `a` **cannot appear in `b`**. You can move past it for good.

```python
def merge_and(a, b):
    i, j, result = 0, 0, []
    while i < len(a) and j < len(b):   # repeat while both lists have entries left
        if a[i] == b[j]:               # in both: keep it
            result.append(a[i])
            i, j = i + 1, j + 1
        elif a[i] < b[j]:              # a's ID is too small: move past it
            i = i + 1
        else:                          # b's ID is too small: move past it
            j = j + 1
    return result

def merge_or(a, b):
    i, j, result = 0, 0, []
    while i < len(a) and j < len(b):
        if a[i] == b[j]:               # in both: keep it once
            result.append(a[i])
            i, j = i + 1, j + 1
        elif a[i] < b[j]:              # in a only: still counts for OR
            result.append(a[i])
            i = i + 1
        else:                          # in b only
            result.append(b[j])
            j = j + 1
    return result + a[i:] + b[j:]      # a[i:] means "from position i to the end"
```

#### Step 5: Run `receipt` and `printer`

```python
index = build_index(records)
a = postings(index, "receipt")    # [1, 3]
b = postings(index, "printer")    # [2, 3, 5]
print(merge_and(a, b))            # [3]
print(merge_or(a, b))             # [1, 2, 3, 5]
```

The AND merge, one comparison at a time:

| Compare `a` with `b` | Decision | AND result so far |
| --- | --- | --- |
| 1 with 2 | 1 is smaller: move in `a` | `[]` |
| 3 with 2 | 2 is smaller: move in `b` | `[]` |
| 3 with 3 | equal: keep, move both | `[3]` |
| `a` is used up | stop | `[3]` |

The search used two dictionary lookups and three comparisons. It opened **no document text**. Documents 4 and 6 contain neither term and never appeared. Document 5 was never even compared, because no match was possible once `a` ran out.

To show the matching text, use the ID-to-record dictionary from ch00.it02. The inverted index finds the IDs, and that dictionary turns IDs back into records.

In Python, `set(a) & set(b)` gives the same documents as `merge_and`, and it is a perfectly good choice in a script. Learn the merge because it shows what sorted order buys you: one pass, sorted output, and an early stop.

### Faded Example

A new collection:

| ID | Text |
| --- | --- |
| 10 | Reset your password. |
| 11 | Password rules: use 12 characters. |
| 12 | Reset the router, then wait. |
| 13 | Your router password is on the label. |

> [!question] Faded Step 1: Build the lists  
> Write the posting lists for `password`, `router`, and `reset`.

> [!check]- Answer & Why
>
> - `password`: `[10, 11, 13]`
> - `router`: `[12, 13]`
> - `reset`: `[10, 12]`
>
> `Password` in document 11 counts because the tokenizer lowercases it. Each list is in ID order because the build visits records in that order.

> [!question] Faded Step 2: Trace `password AND router`  
> The first comparison is done for you. Finish the trace.
>
| Compare | Decision | Result |
| --- | --- | --- |
| 10 with 12 | 10 is smaller: move in `password` | `[]` |
| ? | ? | ? |

> [!check]- Answer & Why
>
| Compare | Decision | Result |
| --- | --- | --- |
| 11 with 12 | 11 is smaller: move in `password` | `[]` |
| 13 with 12 | 12 is smaller: move in `router` | `[]` |
| 13 with 13 | equal: keep, move both | `[13]` |
>
> Both lists are now used up. You always move past the **smaller** ID, since it can no longer find a partner. Moving past the larger one could skip a real match.

> [!question] Faded Step 3: Finish `reset OR router`  
> After 10 with 12, the result is `[10]`. What happens next, and what does the last line of `merge_or` add?

> [!check]- Answer & Why  
> The next comparison is 12 with 12, so 12 is added **once** and both markers move. The result is `[10, 12]`.
>
> The `reset` list is now used up, so the loop stops. The last line adds the leftover `[13]`, giving `[10, 12, 13]`.
>
> OR must keep leftovers because a document needs only one of the terms. AND drops them because they cannot have a partner.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| `refund` and `refunds` | They are different terms, so searching `refund` misses document 4. | Add a tokenizer rule for word endings, and test it: blindly cutting a final `s` turns `is` into `i`. |
| Different words, same meaning | `money back` does not match `refund`. | Exact word matching cannot solve this by itself. |
| Build and query use different cleanup | A lowercase index searched with `Refund` returns nothing, with no error. | Use one tokenizer function for both. |
| Unsorted posting list | `merge_and([3, 1], [1, 3])` returns `[3]` and silently loses 1. | Keep lists sorted, or sort them after building. |
| Symbols carry meaning | `C++` and `C#` both become `c`. | Choose tokenizer rules that fit your documents. |
| Phrases | The index does not record word order, so it cannot tell `paid refund` from `refund paid`. | Also store word positions, which this unit does not build. |
| A very common term | Its list may hold nearly every ID, so the search still handles nearly every document. | Expect the biggest savings from rare terms. |
| Text written without spaces between words, such as Chinese | A whole run of characters becomes one token. | Use a tokenizer designed for that language. |

**When an expected document is missing,** print `tokenize(document_text)` and `tokenize(query_word)`. If the token you expect is not in both, the cause is the tokenizer. If it is in both, check how the index was built and merged.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> Start with an empty file. Without looking above, write `tokenize`, `build_index`, `postings`, `merge_and`, and `merge_or`. Use these records, which are deliberately out of ID order:
>
> 
>
```python
records = [
    {"id": 8, "text": "Screen flickers after update."},
    {"id": 3, "text": "Battery drains fast after the Update!"},
    {"id": 5, "text": "The screen is cracked."},
    {"id": 2, "text": "Update the app. Update it twice."},
]
```
>
> Predict by hand first, then run your code.
>
> 1. The posting lists for `update`, `after`, and `screen`.
> 2. `update AND after`
> 3. `screen OR after`
> 4. `screen AND keyboard`
> 5. For `screen AND after`, which document does the search never touch?

> [!check]- Answer & Why
>
> 1. `update`: `[2, 3, 8]`. `after`: `[3, 8]`. `screen`: `[5, 8]`. Document 2 says "Update" twice but is listed once.
> 2. `[3, 8]`. ID 2 is smaller than 3, so it is passed over, and then two matches follow.
> 3. `[3, 5, 8]`. ID 8 is in both lists but appears once.
> 4. `[]`. `keyboard` has an empty list, so the AND loop never runs.
> 5. Document 2. It is in neither list. The answer is `[8]`.
>
> If your lists came out as `[8, 3, 2]` or similar, you skipped sorting by ID, and your merges may silently lose matches.

> [!question] Transfer: Error Codes  
> A support team has these records:
>
| ID | Text |
| --- | --- |
| 1 | Error ERR-4012 on startup. |
| 2 | ERR-77 logged in ticket 4012. |
| 3 | No error found. |
>
> A user wants the code `ERR-4012`.
>
> 1. What does `postings(index, "ERR-4012")` do with the current tokenizer?
> 2. A teammate suggests searching `err AND 4012` instead. What is returned?
> 3. Design a fix. What else has to happen after you change the code?

> [!check]- Answer & Why
>
> 1. It stops with a `ValueError`, because the code splits into `err` and `4012`.
> 2. `[1, 2]`. Document 2 is wrong: it contains both pieces, but from unrelated places. AND says nothing about tokens being next to each other.
> 3. Keep hyphens inside tokens, and trim them from the ends:
>
> 
>
```python
def tokenize(text):
    cleaned = ""
    for ch in text.lower():
        if ch.isalnum() or ch == "-":
            cleaned = cleaned + ch
        else:
            cleaned = cleaned + " "
    tokens = []
    for piece in cleaned.split():
        token = piece.strip("-")   # remove hyphens at either end
        if token != "":
            tokens.append(token)
    return tokens
```
>
> Then **rebuild the index** and use the new function for queries too. Searching `ERR-4012` now returns `[1]`.
>
> The trade-off: `out-of-date` also becomes one token, so searching `date` no longer finds it. A tokenizer rule that helps one kind of search can hurt another.

### Retention Anchors

**Decision trigger.** Many exact-word searches over the same documents call for building an inverted index first.

**The model in one line.** Tokenize once, store term to sorted IDs, then look up and merge.

**Invariants** (things that must always stay true):

- Documents and queries go through the same tokenizer.
- Each posting list is sorted and has no repeated IDs.
- In a merge, move past the smaller ID.
- A search touches only documents listed under at least one query term.

**Error traps:**

- "Keyword search rereads everything." Scanning does; an index lookup does not.
- Forgetting the leftovers in OR.
- Treating an empty result as proof that no document is relevant. It shows only that the exact tokens did not match as requested.
