## Heterogeneous Files into One Block Model

### Advance Organizer

**Goal.** Turn HTML, Markdown and PDF files into one list of labeled pieces, where each piece says exactly where it came from, and spot when that conversion damaged the content.

**Prerequisites**

- **ch00.it02, Dictionaries, JSON Records, and Top-k:** a record is a dictionary with named fields, which you can save as JSON and look up by ID.
- **ch01.it07, Unaided Build: The Naive End-to-End Baseline:** you built a pipeline that splits text, retrieves chunks and puts them into a prompt.

**When this applies.** Use it when your documents arrive in more than one format and you need to show where an answer came from. In the two-path picture from ch01.it05, this is the first stage of the **offline ingestion path**, before anything is chunked or indexed.

A **parser** is a program that reads a file and works out its parts. The stage contract for this unit is:

| Part | Content |
| --- | --- |
| Input | One file and its document ID |
| Output | A list of blocks, plus a list of problems |
| Invariant | Every block points to an exact range of text, and known losses are reported |

### The failure to predict

A PDF page shows a small fee table. The program that created the PDF happened to write it **one column at a time**.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 510 155" role="img" aria-label="Fee table with each cell numbered in the order the PDF draws it" font-family="sans-serif" font-size="13" fill="currentColor">  
<title>PDF draw order in a fee table (svg_diagram)</title>  
<text x="10" y="20">Small numbers = order in which the file draws each string (svg_diagram)</text>  
<g fill="none" stroke="currentColor">  
<rect x="10" y="35" width="490" height="105" />  
<path d="M160 35V140 M350 35V140 M10 70H500 M10 105H500" />  
</g>  
<g font-size="10">  
<text x="16" y="49">1</text><text x="16" y="84">2</text><text x="16" y="119">3</text>  
<text x="166" y="49">4</text><text x="166" y="84">5</text><text x="166" y="119">6</text>  
<text x="356" y="49">7</text><text x="356" y="84">8</text><text x="356" y="119">9</text>  
</g>  
<text x="36" y="58">Code</text><text x="36" y="93">BP-101</text><text x="36" y="128">BP-110</text>  
<text x="186" y="58">Permit</text><text x="186" y="93">Sari-sari store</text><text x="186" y="128">Food stall</text>  
<text x="376" y="58">Fee (PHP)</text><text x="376" y="93">500</text><text x="376" y="128">750</text>  
</svg>

> [!question] Entry Prediction  
> You call a PDF library's plain "extract text" function on this page. What are the first three lines? Will you be able to tell what BP-110 costs?

> [!check]- Answer & Why  
> The first three lines are `Code`, `BP-101`, `BP-110`. In a test with `pypdf`, the full output was:
>
> 
>
```
Code, BP-101, BP-110, Permit, Sari-sari store, Food stall, Fee (PHP), 500, 750
```
>
> (shown here with commas in place of line breaks).
>
> The extractor followed the order in which the strings were stored. The **reading order** (the order a person would read) and the row links exist only visually. `750` is now far from `BP-110` before any splitting has happened.

### Conceptual Why + Worked Example

#### Why PDF and HTML lose things

A PDF is mainly instructions for placing characters on a page. It carries no information saying what is a header, table or paragraph, and a table is typically just text placed at fixed positions. The PDF standard does not define a reading order for extracted text. [Extract Text from a PDF +2](https://pypdf.readthedocs.io/en/4.1.0/user/extract-text.html)

HTML is different. It is **markup**: text wrapped in **tags** such as `<table>` that name each part. The structure is there, but you lose it if you delete the tags and keep only the words.

**Extraction loss** is any information a person could see in the original that your parser's output no longer holds: order, row and column links, separations between words, or whole passages.

The misconception to drop is that extracted PDF text preserves reading order and table structure. It might for one file and fail for the next.

#### The common shape: typed blocks

A **typed block** is one piece of a document plus a label saying what kind of piece it is. We use five labels: `heading`, `paragraph`, `list`, `table`, `code`.

```json
{"doc_id": "renew", "type": "paragraph", "text": "Renew in January.",
 "start": 10, "end": 27}
```

`start` and `end` are **source offsets**: character positions in the saved source text. They give **provenance**, meaning a way to trace a piece back to its origin. We use a half-open range: the character at `start` is included and the one at `end` is not. So `source[start:end]` in Python returns exactly that range. [w3c.github.io](https://w3c.github.io/epub-specs/epub34/annotations/)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 524 130" role="img" aria-label="Offsets over a short string: heading covers 0 to 6, paragraph covers 7 to 11, newline at 6 is in neither" font-family="monospace" font-size="14" fill="currentColor">  
<title>Half-open source offsets (svg_diagram)</title>  
<text x="100" y="18">heading [0, 6)</text><text x="360" y="18">paragraph [7, 11)</text>  
<path d="M20 34V26H284V34 M328 34V26H504V34" fill="none" stroke="currentColor" />  
<g fill="none" stroke="currentColor">  
<rect x="20" y="40" width="484" height="36" />  
<path d="M64 40V76 M108 40V76 M152 40V76 M196 40V76 M240 40V76 M284 40V76 M328 40V76 M372 40V76 M416 40V76 M460 40V76" />  
</g>  
<g text-anchor="middle">  
<text x="42" y="63">#</text><text x="86" y="63">␠</text><text x="130" y="63">F</text><text x="174" y="63">e</text><text x="218" y="63">e</text><text x="262" y="63">s</text><text x="306" y="63">\n</text><text x="350" y="63">P</text><text x="394" y="63">a</text><text x="438" y="63">y</text><text x="482" y="63">.</text>  
<g font-size="11">  
<text x="20" y="92">0</text><text x="64" y="92">1</text><text x="108" y="92">2</text><text x="152" y="92">3</text><text x="196" y="92">4</text><text x="240" y="92">5</text><text x="284" y="92">6</text><text x="328" y="92">7</text><text x="372" y="92">8</text><text x="416" y="92">9</text><text x="460" y="92">10</text><text x="504" y="92">11</text>  
</g>  
</g>  
<text x="20" y="118" font-size="12">Numbers mark the gaps between characters. (svg_diagram)</text>  
</svg>

Access-control data stays on the document record. Each block keeps `doc_id`, so you can look that record up.

```json
{"fees": {"tenant": "bayan-a", "acl": ["treasury-staff"], "path": "fees.html"}}
```

```mermaid
flowchart LR
  H[HTML file] --> PH[HTML parser]
  M[Markdown file] --> PM[Markdown parser]
  P[PDF file] --> PP[PDF text extractor]
  PH --> B[One block list]
  PM --> B
  PP --> B
  B --> C{Problems found?}
  C -- no --> N[Next pipeline stage]
  C -- yes --> R[Report for a person to inspect]
```

#### Worked step 1: Markdown, counting offsets

Markdown marks structure with characters at the start of a line. So we read line by line and keep a **running accumulator** called `offset`. All code in this unit goes in one file, `blocks.py`, and assumes Python.

```python
from html.parser import HTMLParser
import pypdf

def make(doc_id, kind, text, start, end, **extra):
    return {"doc_id": doc_id, "type": kind, "text": text,
            "start": start, "end": end, **extra}

def parse_markdown(doc_id, src):
    lines = src.splitlines(keepends=True)   # keep "\n" so lengths add up
    blocks, offset, i = [], 0, 0
    while i < len(lines):
        line = lines[i]
        if not line.strip():                # blank: count it, emit nothing
            offset += len(line); i += 1; continue
        j = i + 1                           # j = first line NOT in this block
        if line.startswith("```"):          # test first: "#" inside code is code
            kind = "code"
            while j < len(lines) and not lines[j].startswith("```"):
                j += 1
            j = min(j + 1, len(lines))      # include the closing fence
        elif line.startswith("#"):
            kind = "heading"
        elif line.startswith("- "):
            kind = "list"
            while j < len(lines) and lines[j].startswith("- "):
                j += 1
        else:
            kind = "paragraph"
            while (j < len(lines) and lines[j].strip()
                   and not lines[j].startswith(("#", "- ", "```"))):
                j += 1
        chunk = "".join(lines[i:j])
        start, end = offset, offset + len(chunk.rstrip("\r\n"))
        blocks.append(make(doc_id, kind, src[start:end], start, end))
        offset += len(chunk); i = j         # advance by ALL characters used
    return blocks
```

Here `end` leaves out the trailing newline, but `offset` counts it. Mixing those up shifts every later block.

For this input:

```python
md = "# Renewal\nRenew in January.\n\n- Old permit\n- Receipt\n\n```\nfee = 500\n```\n"
```

the result is:

| type | start | end | what happened to `offset` next |
| --- | --- | --- | --- |
| heading | 0 | 9 | 10 (newline counted) |
| paragraph | 10 | 27 | 28, then 29 after the blank line |
| list | 29 | 51 | 52, then 53 after the blank line |
| code | 53 | 70 | 71, the length of the whole string |

This is a teaching parser for a small subset of Markdown, not all of it.

#### Worked step 2: HTML, keeping rows and cells

Python's built-in `HTMLParser` calls your functions when it meets a start tag, text, or an end tag. Its `getpos()` method reports the current line and offset within that line, so we convert that pair into one position in the whole string. [docs.python.org](https://docs.python.org/3.1/library/html.parser.html)

```python
class HTMLBlocks(HTMLParser):
    KINDS = {"h1": "heading", "h2": "heading", "p": "paragraph",
             "ul": "list", "pre": "code", "table": "table"}

    def __init__(self, doc_id, src):
        super().__init__()
        self.doc_id, self.src = doc_id, src
        # position where each line begins
        self.line_starts = [0] + [i + 1 for i, c in enumerate(src) if c == "\n"]
        self.blocks, self.dropped = [], []
        self.open, self.in_cell = None, False

    def pos(self):                              # (line, column) -> offset
        line, col = self.getpos()
        return self.line_starts[line - 1] + col

    def handle_starttag(self, tag, attrs):
        if self.open is None:
            if tag in self.KINDS:               # a new block begins at "<"
                self.open = {"tag": tag, "start": self.pos(),
                             "parts": [], "rows": []}
        elif tag == "tr":
            self.open["rows"].append([])        # keep rows as rows
        elif tag in ("td", "th"):
            self.open["rows"][-1].append("")    # keep cells as cells
            self.in_cell = True

    def handle_data(self, data):
        if self.open is None:
            if data.strip():
                self.dropped.append(data.strip())   # never drop silently
        elif self.open["tag"] == "table":
            if self.in_cell:
                self.open["rows"][-1][-1] += data
        else:
            self.open["parts"].append(data)

    def handle_endtag(self, tag):
        if tag in ("td", "th"):
            self.in_cell = False
        if self.open and tag == self.open["tag"]:
            start = self.open["start"]
            end = self.src.index(">", self.pos()) + 1   # just past "</...>"
            kind, extra = self.KINDS[tag], {}
            if kind == "table":
                extra["rows"] = self.open["rows"]
                text = "\n".join(" | ".join(r) for r in extra["rows"])
            else:
                text = "".join(self.open["parts"]).strip()
            self.blocks.append(make(self.doc_id, kind, text, start, end, **extra))
            self.open = None

def parse_html(doc_id, src):
    p = HTMLBlocks(doc_id, src)
    p.feed(src); p.close()
    problems = [f"text outside any block: {t!r}" for t in p.dropped]
    if p.open:
        problems.append(f"<{p.open['tag']}> never closed")
    return p.blocks, problems
```

For HTML, `source[start:end]` returns the **markup** of the block, while `text` holds the cleaned words. Both are useful: one for proof, one for later processing.

#### Worked step 3: PDF, claiming only what you know

Plain extraction gives no reliable block types. So emit one block per page and mark its layout as unchecked. Do not label something `table` on a guess.

```python
def parse_pdf(doc_id, path):
    blocks, problems = [], []
    for n, page in enumerate(pypdf.PdfReader(path).pages, start=1):
        text = page.extract_text()
        if not text.strip():
            problems.append(f"page {n}: no text extracted (scan or blank?)")
            continue
        blocks.append(make(doc_id, "paragraph", text, 0, len(text),
                           page=n, extractor=f"pypdf {pypdf.__version__}",
                           layout_verified=False))
    return blocks, problems
```

PDF offsets point into the **extracted text of one page**, not into the PDF file. That is why the record also stores the page number and extractor version.

#### Worked step 4: Check, then trace a gold span

```python
def check(blocks, src):
    problems, prev_end = [], 0
    for b in blocks:
        if not prev_end <= b["start"] < b["end"] <= len(src):
            problems.append(f"bad or overlapping range: {b['start']}-{b['end']}")
        if b["type"] == "table" and len({len(r) for r in b["rows"]}) > 1:
            problems.append("ragged table: rows differ in cell count")
        prev_end = b["end"]
    return problems
```

Use `check` on one Markdown or HTML source at a time. Now run it on the fee table:

```python
from blocks import *

src = """<h1>Permit Fees</h1>
<p>Fees are paid yearly.</p>
<table>
<tr><th>Code</th><th>Permit</th><th>Fee (PHP)</th></tr>
<tr><td>BP-101</td><td>Sari-sari store</td><td>500</td></tr>
<tr><td>BP-110</td><td>Food stall</td><td>750</td></tr>
</table>
"""
blocks, problems = parse_html("fees", src)
print([(b["type"], b["start"], b["end"]) for b in blocks])
# [('heading', 0, 20), ('paragraph', 21, 49), ('table', 50, 239)]
print(problems, check(blocks, src))     # [] []

gs = src.index("750"); ge = gs + 3      # gold evidence span: 217 to 220
print([b["type"] for b in blocks if b["start"] <= gs and ge <= b["end"]])
# ['table']
```

The gold span sits in a table block whose rows still link `BP-110` to `750`. If no block covered it, or the row link were gone, the fault would be in parsing. Changing the retriever would not repair it.

When reading a real file, use `open(path, encoding="utf-8", newline="")`. The `newline=""` setting stops Python from converting line endings, which would move your offsets relative to the file's text.

### Faded Example

Add **pipe tables** to `parse_markdown`. The second line of such a table is a divider, not data. Fill in the three blanks.

```python
        elif line.startswith("|"):
            kind = "table"
            while j < len(lines) and ______:                     # (1)
                j += 1
        # ... other branches ...
            while (j < len(lines) and lines[j].strip()
                   and not lines[j].startswith(("#", "- ", "```", ______))):   # (2)
                j += 1
        # ... chunk, start, end as before ...
        extra = {}
        if kind == "table":
            extra["rows"] = [[c.strip() for c in l.strip().strip("|").split("|")]
                             for n, l in enumerate(lines[i:j]) if ______]      # (3)
        blocks.append(make(doc_id, kind, src[start:end], start, end, **extra))
```

> [!question] Fill the blanks, then predict  
> Complete (1), (2) and (3). Then give `start` and `end` of the table block for `"Fees\n| Code | Fee |\n|---|---|\n| A1 | 500 |\n"`.

> [!check]- Answer & Why
>
> 1. `lines[j].startswith("|")`: the table continues while lines keep its marker.
> 2. `"|"`: without it, a paragraph directly above the table swallows the table lines, and its structure is lost.
> 3. `n != 1`: this removes the divider by its position. Removing every line made of dashes could also delete a real data row that uses `-` to mean "none".
>
> The table block is `start = 5`, `end = 42`. `Fees\n` takes 5 characters. The three table lines take 15, 10 and 13, giving 43 in total, and `end` leaves out the final newline. The rows are `[["Code", "Fee"], ["A1", "500"]]`.

### Boundary Conditions & Failure Modes

An empty problem list means only that **these checks** found nothing. It does not show that the parse is correct.

| Situation | What goes wrong | Caught by the code? | Response |
| --- | --- | --- | --- |
| Scanned page | An image-only page may yield little or no text | Only if fully empty | Use OCR (software that reads text from images), then spot-check it |
| Two-column PDF page | Lines from both columns can interleave | No | Compare with the displayed page |
| Valid HTML omitting `</p>` or `</li>` | This parser gets no end-tag call for implicitly closed elements | Unclosed outer block is reported; inner cases may not be | Use a parser that follows browser HTML rules |
| `<li>ID</li><li>Form</li>` | Text becomes `IDForm` | No | Add separators at item and line-break tags |
| Nested list or table | The inner end tag closes the outer block early | Sometimes, as outside text | Track nesting depth |
| Unclosed Markdown code fence | The rest of the file becomes `code` | No | Report a missing closing fence |
| Source file edited later | Saved offsets point to the wrong text | No | Parse again; offsets are derived data and can go stale [pypdf.readthedocs.io](https://pypdf.readthedocs.io/en/6.18.0/user/extract-text.html)[docs.python.org](https://docs.python.org/3.1/library/html.parser.html) |

**Does "layout" extraction fix PDFs?** `pypdf` offers `extract_text(extraction_mode="layout")`. In a test on the column-drawn table, it lined the values up in visual rows, but still returned one string with spaces and no cells. On a two-column prose page drawn row by row, **both** plain and layout modes put left and right column text in alternating or shared lines.

So layout mode can help one case and leave another broken. Inspect it on your own files.

The tests in this unit used Python 3.12.3 and `pypdf` 6.21.4. Other extractors or versions may give different output.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted: blocks by hand  
> Source: `"# Fees\n\nPay yearly.\n- ID\n- Form\n"`. Without running code, list each block's type, `start` and `end`. Which block holds the evidence `yearly`?

> [!check]- Answer & Why
>
| type | start | end |
| --- | --- | --- |
| heading | 0 | 6 |
| paragraph | 8 | 19 |
| list | 20 | 31 |
>
> The heading line uses positions 0 to 6 including its newline, and position 7 is the blank line. The paragraph ends at the list marker even with no blank line between them. `yearly` is at 12 to 18, inside the paragraph.

> [!question] Transfer 1: a merged cell  
> A cell can span two rows. What rows does this unit's parser produce, what does `check` say, and what wrong reading could follow?
>
> 
>
```html
<table>
<tr><th>Office</th><th>Permit</th><th>Fee</th></tr>
<tr><td rowspan="2">Treasury</td><td>Stall</td><td>750</td></tr>
<tr><td>Cart</td><td>300</td></tr>
</table>
```

> [!check]- Answer & Why  
> The rows are `['Office','Permit','Fee']`, `['Treasury','Stall','750']`, `['Cart','300']`. `check` reports a ragged table.
>
> The parser ignored `rowspan`, so `Cart` slid under `Office` and `300` under `Permit`. The offsets are still correct, which shows that **good provenance does not imply good extraction**. Either copy the spanned value into the next row at the right column, or stop and report the table. Padding the short row at the end would hide the error and keep the wrong columns.

> [!question] Transfer 2: the highlight is shifted  
> Your Python parser reports `start=2, end=5` for `Fee` in `"📌 Fee: 500"`. A TypeScript viewer runs `text.slice(2, 5)`. What does it show, and why?

> [!check]- Answer & Why  
> It shows `" Fe"`. Python counts **code points** (Unicode's numbered characters), so `📌` counts as 1. JavaScript strings count UTF-16 units, and this emoji takes 2. The same emoji has a different length in the two languages.  
> [lists.w3.org](https://lists.w3.org/Archives/Public/public-annotation/2015Apr/0168.html)  
> Agree on one unit for stored offsets. To read code-point offsets in TypeScript, use `Array.from(text).slice(start, end).join("")`.

### Retention Anchors

**Decision triggers**

- New file format: write a parser that outputs the same block record.
- Wrong or missing answer: find the gold span in the blocks **before** blaming retrieval or generation.
- PDF table or multiple columns: inspect the output against the displayed page.

**Invariants**

- Each block has a type, a `doc_id` and a half-open source range.
- State what the offsets count and which text they point into.
- Report what you could not parse.

**Common error traps**

- "The text extracted, so the structure survived."
- "The offsets are right, so the content is right."
- "No problems reported, so nothing was lost."
- Adding `len(line.strip())` to `offset`, which silently shifts every later block.
