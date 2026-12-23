## Chapter 1 Synthesis: Core Data Structures from a Blank File

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    REF["Names and slots hold references"]
    MUT{"Can the object change?"}
    REF --> MUT

    MUT -->|"yes: list, dict, set"| ALIAS["Mutation is visible through every alias"]
    ALIAS --> COPY["Choose: share, shallow copy, or deep copy"]
    COPY --> SLICE["List slice makes a new outer list only"]

    MUT -->|"no: str, tuple"| SAFE["The object's own slots stay fixed"]
    SAFE --> HASH["Hashable if all contents are hashable"]
    HASH --> LOOKUP["Fast average lookup by hash"]
    LOOKUP --> DICT["dict: count and group by key"]
    LOOKUP --> SET["set: seen it before?"]

    TEXT["Line of text"] --> PARSE["strip, split, unpack, convert"]
    PARSE --> LOOP["Iterate: for, enumerate, zip"]
    LOOP --> DICT
    LOOP --> SET
    LOOP --> BUILD{"Need the values again?"}
    BUILD -->|"yes"| COMP["List comprehension"]
    BUILD -->|"one pass"| GEN["Generator expression"]

    DICT --> SORT["sorted with a tuple key"]
    COMP --> SORT
    SORT --> REPORT["Ordered report"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | How it fails |
| --- | --- | --- | --- |
| `items.sort()` vs `sorted(items)` | You want this list reordered | You need the original order too, or a result to assign | `x = items.sort()` binds `x` to `None` |
| `b = a` vs `b = a[:]` | Both names should see changes | The outer lists should change independently | Expecting `=` to copy |
| Shallow vs deep copy | Items are immutable, or sharing them is intended | Nested mutable data must be independent | A change to an inner list shows up in the "backup" |
| `pop(i)` vs `remove(x)` | You know the position | You know the value | `pop(2)` and `remove(2)` mean different things |
| `list` vs `set` for `in` | You need order or duplicates | You need many membership checks | A list gets slower as it grows |
| `list` vs `tuple` | The collection will change | It is a fixed record or a compound key | A list used as a key raises `TypeError` |
| `get(k, 0)` vs `if k not in d` | Counting or totaling | Grouping into lists | `get(k, []).append(x)` never stores a new list |
| List comprehension vs generator | You need `len`, indexing, or a second pass | Values are consumed once | A used-up generator looks empty |
| Comprehension vs plain loop | Building one collection | Updating several things or printing | Side effects hide inside a comprehension |
| `zip(a, b)` vs `zip(a, b, strict=True)` | Stopping at the shorter one is intended | The lengths must match | Data is dropped silently |

### Interleaved Practice Set

Commit to an answer before opening each check.

> [!question] 1. The report that agrees with itself too much  
> Predict both printed lines, then fix the code.
>
> 
>
```python
readings = [("north", 7), ("south", 3), ("north", 9), ("south", 5)]
template = []
groups = {}
for ward, value in readings:
    if ward not in groups:
        groups[ward] = template
    groups[ward].append(value)

top = groups["north"].sort()
print(groups["south"])
print(top)
```

> [!check]- Answer & Why  
> Output:
>
> 
>
```plaintext
[3, 5, 7, 9]
None
```
>
> Both keys refer to the **same** list, so all four values land in it. `sort()` reorders that shared list in place and returns `None`.
>
> Fix: use `groups[ward] = []`, which creates a new list each time that line runs, and `top = sorted(groups["north"])`. Then `groups["south"]` is `[3, 5]` and `top` is `[7, 9]`.
>
> A quick check catches this bug: the group lengths should add up to 4, but the broken version gives 8.

> [!question] 2. The vanishing names  
> What does this print, and why?
>
> 
>
```python
line = "  ana,bo,ana,cy  \n"
names = (part.upper() for part in line.strip().split(","))
unique = set(names)
total = len(list(names))
print(len(unique), total)
```

> [!check]- Answer & Why  
> It prints `3 0`.
>
> `set(names)` consumes the whole generator and keeps `ANA`, `BO`, and `CY`. The later `list(names)` finds nothing left.
>
> You need two passes, so build a list: `names = [part.upper() for part in line.strip().split(",")]`. It then prints `3 4`.

> [!question] 3. The backup that half worked  
> Predict both printed lines.
>
> 
>
```python
week = [["am", 4], ["pm", 6]]
backup = week[:]
row = week[0]

week[0] = ["am", 0]
week[1][1] += 1
row[1] += 10

print(backup)
print(week)
```

> [!check]- Answer & Why
>
> 
>
```plaintext
[['am', 14], ['pm', 7]]
[['am', 0], ['pm', 7]]
```
>
> The slice copied only the outer list.
>
> - `week[0] = ...` replaces a slot in `week`, so `backup` still points to the old first row.
> - `week[1][1] += 1` changes a row that both outer lists share.
> - `row` still refers to the old first row, which now only `backup` also holds.
>
> For an independent snapshot, use `copy.deepcopy(week)` before making changes (after `import copy`).

> [!question] 4. Blank file: rank the wards  
> Write `rank_wards(lines)`. Each line is `ward,minutes` or blank. Return `(ward, mean)` pairs, highest mean first, with ties in name order.
>
> 
>
```python
lines = ["east,10\n", "west,30\n", "\n", "east,50\n",
         "north,30\n", "south,45\n"]
```
>
> Write the expected result by hand before you write the function.

> [!check]- Answer & Why
>
> 
>
```python
def rank_wards(lines):
    totals = {}
    counts = {}
    for line in lines:
        text = line.strip()
        if not text:
            continue
        ward, minutes = text.split(",")
        totals[ward] = totals.get(ward, 0) + int(minutes)
        counts[ward] = counts.get(ward, 0) + 1
    means = [(ward, totals[ward] / counts[ward]) for ward in totals]
    return sorted(means, key=lambda pair: (-pair[1], pair[0]))

assert rank_wards(lines) == [
    ("south", 45.0), ("east", 30.0), ("north", 30.0), ("west", 30.0)
]
```
>
> Keep totals and counts while reading, and divide only after the loop. The key `(-mean, name)` handles both sort directions at once.

### Novel Transfer Challenge

> [!question] Relief distribution desk  
> Scanners send one line per claim: `household_id,barangay,packs`, with occasional blank lines. The feed is a generator, so you can read it **only once**.
>
> Write `process(lines)` to return two things:
>
> 1. `(barangay, total_packs)` pairs, largest total first, ties by name.
> 2. Rejected claims as `(household_id, barangay)` tuples, in arrival order.
>
> Only a household's **first** claim counts, even if a later one names another barangay.
>
> 
>
```python
raw = ["H01,Rizal,2\n", "H02,Mabini,3\n", "\n",
       "H01,Rizal,2\n", "H03,Rizal,1\n", "H02,Rizal,4\n"]
feed = (line for line in raw)
```
>
> Before coding, name the structure you will use for each job and explain why. Then say what changes if the rule becomes "one claim per household **per barangay**."

> [!check]- Answer & Why
>
| Job | Structure | Reason |
| --- | --- | --- |
| Remember who has claimed | `set` | Constant-time membership on average |
| Total packs per barangay | `dict` | Key to running total |
| Keep rejections in order | `list` of tuples | Order matters and each record is fixed |
>
> 
>
```python
def process(lines):
    seen = set()
    packs = {}
    rejected = []
    for line in lines:
        text = line.strip()
        if not text:
            continue
        household, barangay, count = text.split(",")
        if household in seen:
            rejected.append((household, barangay))
            continue
        seen.add(household)
        packs[barangay] = packs.get(barangay, 0) + int(count)
    ranking = sorted(packs.items(), key=lambda pair: (-pair[1], pair[0]))
    return ranking, rejected

assert process(feed) == (
    [("Mabini", 3), ("Rizal", 3)],
    [("H01", "Rizal"), ("H02", "Rizal")],
)
```
>
> A single loop does all the work, so nothing needs a second pass over the feed. The raw lines are not stored, but `seen`, `packs`, and `rejected` can still grow with the input.
>
> **Rule change:** remember the tuple `(household, barangay)` in `seen`, for both the check and the `add`. `H02,Rizal,4` is then accepted, giving `[("Rizal", 7), ("Mabini", 3)]`, and only the repeated `H01` claim is rejected.
