## Chunking Tables and Code

### Advance Organizer

**Goal.** Split long tables and code files into chunks that still make sense when retrieved alone, and add checks that stop the run when they don't.

**Refresher (ch02.it03).** Structure-first chunking cuts between typed blocks, packs whole blocks greedily up to a token budget, and uses a fallback split for any block too big to fit.

**When this applies.** A `table` or `code` block is larger than your budget, so it must be cut *inside*. In ch01.it02, The Table Cut in Half, you saw what an unplanned cut does.

**Defaults used here.** Code is Python. A "token" is counted as one space-separated piece of text, so you can check every number by hand. In a real pipeline, use your encoder's tokenizer.

**Three terms first:**

- A **caption** is the table's title line.
- **Units** say what a number measures, such as kPa (kilopascals, a pressure unit).
- An **assertion** is a line of code that stops the program with an error if a condition is false.

### Entry Prediction

A PDF page holds this table. Plain text extraction returns:

```text
Table 2: Pump operating limits
Model Max flow Max pressure Max temp
L/min kPa °C
P-100 40 600 80
P-100A 45 550 90
P-110 60 600 70
P-200 90 800 80
P-310 120 70
P-400 150 1000 65
```

A fixed-size splitter set to 19 tokens makes two chunks. Chunk 2 is:

```text
P-100A 45 550 90 P-110 60 600 70 P-200 90 800 80 P-310 120 70 P-400 150 1000 65
```

> [!question] Predict before reading on  
> Only chunk 2 is retrieved. What is the maximum pressure of pump P-310? Would pasting the header lines back on top fully fix the problem?

> [!check]- Answer & Why  
> **It cannot be determined from chunk 2.** No column names or units survive, so `70` could be anything.
>
> **Pasting the header back is not enough.** P-310 has two numbers for three numeric columns, because one cell was blank in the original table and the plain text left no trace of it. Is `70` the pressure or the temperature? Position was the only link between a value and its column, and that link is broken. The header words are ambiguous too: `Max flow Max pressure Max temp` does not mark where one column name ends and the next begins.
>
> A model may still give a confident answer. That answer would be an ungrounded claim.

So the belief that **raw extracted table text is enough for a model to align values with columns** is false. The alignment has to be written into the chunk.

### Conceptual Why + Worked Example

#### Step 1: Start from cells, not from flat text

Your parser must hand the chunker a table block that still knows its cells:

```python
table = {
    "caption": "Table 2: Pump operating limits",
    "columns": ["Model", "Max flow", "Max pressure", "Max temp"],
    "units":   ["",      "L/min",    "kPa",          "°C"],
    "rows": [
        ["P-100",  "40",  "600",  "80"],
        ["P-100A", "45",  "550",  "90"],
        ["P-110",  "60",  "600",  "70"],
        ["P-200",  "90",  "800",  "80"],
        ["P-310",  "120", "",     "70"],   # blank cell is kept
        ["P-400",  "150", "1000", "65"],
    ],
}
```

The empty string `""` records *which* cell is blank. The flat text lost exactly this.

#### Step 2: Header repetition across row groups

A **row group** is a run of neighboring rows that goes into one chunk. **Header repetition** means every row group gets its own copy of the caption and the header line with units. Call that copied part the **preamble**.

```mermaid
flowchart TD
    T["Table block with cells"] --> C{"One cell per column in every row?"}
    C -->|No| E["Stop with an error"]
    C -->|Yes| P["Preamble: caption + header with units"]
    P --> A["Chunk 1: preamble + rows 1-2"]
    P --> B["Chunk 2: preamble + rows 3-4"]
    P --> D["Chunk 3: preamble + rows 5-6"]
    A --> V["Assert the output"]
    B --> V
    D --> V
```

**Why copy it?** Each chunk is retrieved on its own. Anything needed to read a row must be inside the same chunk as the row.

**The budget arithmetic.** Let $B$ be the budget, $H$ the preamble's token count, and $r$ the tokens in one row. When all rows are the same length, the rows per chunk are $(B - H) / r$, rounded down. Here $B = 32$, $H = 18$, and $r = 7$, so each chunk holds $14 / 7 = 2$ rows.

The preamble is large here only because the budget is tiny. With $B = 200$, the same preamble is 9% of the chunk and 26 rows fit.

#### Step 3: The code, with reasons

```python
def count_tokens(text):
    return len(text.split())          # stand-in for a real tokenizer

def header_line(table):
    names = []
    for name, unit in zip(table["columns"], table["units"]):
        names.append(f"{name} ({unit})" if unit else name)   # unit sits beside its name
    return " | ".join(names)

def row_line(row):
    return " | ".join(cell if cell else "(blank)" for cell in row)   # blanks stay visible

def chunk_table(table, budget):
    width = len(table["columns"])
    # zip() silently drops extra items, so check lengths first
    assert len(table["units"]) == width, "units list does not match columns"
    preamble = [table["caption"], header_line(table)]
    chunks, group = [], []
    for row in table["rows"]:
        assert len(row) == width, f"expected {width} cells: {row}"
        assert not any("|" in c or "\n" in c for c in row), f"bad cell: {row}"
        line = row_line(row)
        # can this row fit even by itself? If not, never cut it silently
        assert count_tokens("\n".join(preamble + [line])) <= budget, f"row cannot fit: {line}"
        if count_tokens("\n".join(preamble + group + [line])) > budget:
            chunks.append("\n".join(preamble + group))   # close the full group
            group = []
        group.append(line)
    if group:
        chunks.append("\n".join(preamble + group))       # do not forget the last group
    return chunks
```

With a budget of 32, the third chunk is:

```text
Table 2: Pump operating limits
Model | Max flow (L/min) | Max pressure (kPa) | Max temp (°C)
P-310 | 120 | (blank) | 70
P-400 | 150 | 1000 | 65
```

Now `70` is clearly a temperature, and the pressure is visibly missing.

#### Step 4: Enforce it on the output

The assertions above guard the **input**. This function guards the **output**, which is the stage's invariant: what must always be true after chunking.

```python
def check_table_chunks(table, chunks, budget):
    header = header_line(table)
    seen = []
    for chunk in chunks:
        lines = chunk.split("\n")
        assert lines[0] == table["caption"], "caption missing"
        assert lines[1] == header, "header or units missing"
        assert len(lines) > 2, "chunk has no rows"
        assert count_tokens(chunk) <= budget, "chunk over budget"
        seen.extend(lines[2:])
    assert seen == [row_line(r) for r in table["rows"]], "rows lost, repeated or reordered"
```

The final line matters most. A chunker that drops the last group would pass every per-chunk check.

#### Step 5: Row-as-sentence serialization

**Serialization** means writing structured data out as a line of text. In **row-as-sentence serialization**, each row becomes a self-contained statement with every value labeled:

```text
Table 2: Pump operating limits. Model: P-310; Max flow: 120 L/min; Max pressure: not stated; Max temp: 70 °C.
```

Build it in this order:

1. **Caption first**, so the row says what it is about.
2. **`name: value` pairs**, so no value depends on its position.
3. **Unit after each value**, so `120` cannot be mistaken for another quantity.
4. **"not stated" for blanks**, so a gap is reported instead of skipped.

The cost is repeated words. All six rows take 114 tokens as sentences, against 96 for the three grouped chunks.

A reasonable starting choice: use sentences when queries ask about one item ("limits of P-310"), and row groups when readers need neighboring rows side by side. Test both on your own queries. Neither layout guarantees that a question such as "which pump has the highest flow?" retrieves *every* row.

#### Step 6: Code split at function boundaries

Code has the same problem. Cutting this file every 16 tokens leaves a last chunk reading only `return kpa > LIMIT_KPA`, with no function name and no line showing where `kpa` came from.

```python
LIMIT_KPA = 600

# Convert a gauge reading from bar to kPa.
def bar_to_kpa(bar):
    return bar * 100

# True when the reading is above the limit.
def over_limit(bar):
    kpa = bar_to_kpa(bar)
    return kpa > LIMIT_KPA
```

A **code split at function boundaries** cuts just before each function begins. Python's built-in `ast` module reads source code into a **syntax tree**, a structured list of what the file contains, including the line where each function starts.

```python
import ast

def split_by_function(source):
    lines = source.splitlines(keepends=True)       # keep newlines: nothing may change
    cuts = {0, len(lines)}
    for node in ast.parse(source).body:            # top-level items only
        if isinstance(node, (ast.FunctionDef, ast.AsyncFunctionDef, ast.ClassDef)):
            # a decorator is an @ line that modifies the function below it
            first = min([node.lineno] + [d.lineno for d in node.decorator_list])
            start = first - 1                      # ast counts from 1, lists from 0
            while start > 0 and lines[start - 1].startswith("#"):
                start -= 1                         # keep the comment with its function
            cuts.add(start)
    cuts = sorted(cuts)
    pieces = ["".join(lines[a:b]) for a, b in zip(cuts, cuts[1:])]
    assert "".join(pieces) == source, "split lost or changed text"
    return pieces
```

The file yields three pieces: the constant, `bar_to_kpa` with its comment, and `over_limit` with its comment. Then greedy-pack neighboring pieces up to your budget, as in ch02.it03.

**Why top-level items only?** A function defined inside another function stays with the outer one, which holds the names it may depend on. A class (a named bundle of functions and data) is also kept whole.

### Faded Example

> [!question] Part A: Fill the three blanks
>
> 
>
```python
def row_to_sentence(table, row):
    assert len(table["columns"]) == len(table["units"]) == ____(1)____, f"misaligned row: {row}"
    parts = []
    for name, unit, cell in zip(table["columns"], table["units"], row):
        if not cell:
            value = ____(2)____
        elif unit:
            value = ____(3)____
        else:
            value = cell
        parts.append(f"{name}: {value}")
    return f"{table['caption']}. " + "; ".join(parts) + "."
```

> [!check]- Answer & Why
>
> 1. `len(row)`. `zip` stops at the shortest list without complaint, so a short row would silently lose its last columns.
> 2. `"not stated"`. Skipping the pair would hide that the table has this column at all. Writing `0` would invent a fact.
> 3. `f"{cell} {unit}"`. The sentence has no header line, so the unit must travel with the value.

> [!question] Part B: Where does `split_by_function` cut?
>
> 
>
```python
import time

def log(msg):
    print(msg)

@retry
# Download one page.
def fetch(url):
    return url
RETRIES = 3
```
>
> List the pieces. Where does `RETRIES = 3` end up?

> [!check]- Answer & Why
>
> 1. `import time` and the blank line.
> 2. All of `log`, with its trailing blank line.
> 3. From `@retry` through `RETRIES = 3`.
>
> The cut for `fetch` is before `@retry`, because the decorator changes how the function behaves. `RETRIES = 3` rides with `fetch` because this splitter cuts only where functions or classes *begin*. No text is lost, but loose code between functions can land in a piece where it does not belong.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | Response |
| --- | --- | --- |
| Parser returns only flat text | The chunker cannot know which cell was blank | Fix extraction first; repeating headers cannot repair it |
| Two header rows or merged cells | One `columns` list does not describe the grid | Flatten to one full name per column before chunking |
| A footnote explains a `*` in a cell | The marker becomes an orphaned reference | Add the needed note to the preamble and count its tokens |
| One row plus preamble exceeds budget | No valid row group exists | Raise an error, or try a tested row-level fallback that keeps labels |
| One function exceeds budget | Boundary splitting returns an oversized piece | Fallback-split inside it, and repeat the `def` line on each later part |
| Syntax error or another language | `ast.parse` fails | Catch the error and use a logged fallback, or a parser for that language |
| Table has no rows | No chunks are produced, so the caption vanishes | Decide explicitly: error, or a caption-and-header chunk |

**What the checks do not prove.**

- `check_table_chunks` uses the same `header_line` and `row_line` functions as the chunker. A bug inside them passes both. Keep at least one test with an expected line typed by hand.
- No assertion here compares the cells with the original PDF. Spot-check extraction against the source.
- Running `python -O` removes `assert` statements. For checks that must always run, use `if ...: raise ValueError(...)`.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: courier rates  
> Caption: `Table 5: Courier rates, prices in PHP`  
> Header: `Zone | Base fee | Extra per kg | Delivery time (days)`  
> Rows: `A | 80 | 20 | 1`, `B | 120 | 35 | 3`, `C | 180 | 50 | 5`, `D | 250 | 70 | 7`, `E | 300 | 90 | 9`
>
> Count tokens as space-separated pieces, including each `|`. The budget is 34.
>
> 1. How many chunks are produced, and which rows does each hold?
> 2. Row C arrives as `["C", "180", "5"]`. What happens, and why is that better than continuing?
> 3. A new chunker passes every per-chunk check but never emits row E. Which assertion catches it?

> [!check]- Answer & Why
>
> 1. The caption is 7 tokens and the header is 12, so $H = 19$. Each row is 7. Two rows give $19 + 14 = 33$, which fits. Three give $40$, which does not. Result: **three chunks** holding A–B, C–D, and E. Each repeats the caption and header. The PHP unit travels inside the caption.
> 2. The width assertion stops the run (expected 4 cells). Continuing could put `5`, a delivery time, under "Extra per kg". The result would look valid and be wrong.
> 3. `seen == [...]`, "rows lost, repeated or reordered". Only a check across all chunks can notice a missing row.

> [!question] Transfer: rows that group other rows  
> A table has the caption `Table 7: Dock load limits` and columns `Dock | Max load (kg)`. Its body reads:
>
> `North building` (one cell spanning the width), `D1 | 500`, `D2 | 800`, `South building` (spanning), `D1 | 300`, `D2 | 900`
>
> Your budget forces a cut between `South building` + `D1` and `D2`. What breaks, how do you fix it, and what do you assert?

> [!check]- Answer & Why  
> **What breaks.** The last chunk holds `D2 | 900` with the caption and header, but nothing says "South". Both buildings have a D2, so the row is now ambiguous. The spanning row works like a second header.
>
> **Fix.** Before chunking, copy the building name down into a new `Building` column on every row, then drop the spanning rows. The existing row-group and sentence code now handles it. Repeating the spanning label after the header in each chunk also works, if you start a new group whenever the label changes.
>
> **Assert.** Every output row has a non-empty building, and the ordered list of (building, dock, load) triples equals a hand-checked expected list. A row count alone would not catch D2 being assigned to the wrong building.

### Retention Anchors

**Decision triggers**

- Table bigger than the budget: repeat the caption, headers, and units in every row group.
- Queries about single items: consider row-as-sentence.
- Source code: cut at function boundaries, then pack.

**Invariants**

- Every row is readable using only its own chunk.
- Every row appears exactly once, in order.
- Every chunk is within budget.
- Joining the code pieces rebuilds the source exactly.

**Error traps**

- "The extracted text has the headers somewhere." They must be in the *same chunk*, and blank cells must still be marked.
- "Overlap will carry the header over." Overlap copies neighboring text, which for a later chunk is usually more rows.
- "The assertions passed, so the table is correct." They check the chunker, not the parser.
