## Structure-First Chunking with a Token Budget

### Advance Organizer

**The failure to fix.** A fixed-size splitter cuts a shipping-fee table in half. One chunk holds the column names (`Method | Fee | Days`), and the next holds `Express | USD 25 | 2`. A user asks for the express fee, the second chunk is retrieved, and nothing in it says whether 25 is a fee, a weight or a day count.

**Goal.** Write a chunker that cuts where the document's own structure allows, and keeps each chunk within a size limit wherever its rules permit.

**What you already have.**

- From *Heterogeneous Files into One Block Model*: PDF, HTML and other files can all be parsed into one ordered list of typed blocks (heading, paragraph, list, table, code), each with source offsets (where it starts and ends in the text).
- From *Why Fixed-Token Splitting Breaks Meaning*: cutting every N tokens ignores meaning, so values lose their headers and references lose what they point to. Overlap only partly patches this.

**Three terms for this unit.**

- **Section:** a heading plus the blocks under it, up to the next heading. Here, a heading of *any* level starts a new section.
- **Token budget** ($B$): the most tokens you want in one chunk. Keep it at or below your encoder's input limit.
- **Oversized:** bigger than $B$.

**When this applies.** Use it when your parser can identify blocks reasonably well.

> [!question] Entry Prediction  
> A teammate says: "Structural chunking is easy. Make one chunk per heading."
>
> Your encoder accepts at most 256 tokens. One section has 700 tokens. Another is a heading with no text of its own, followed at once by a subheading. Predict what goes wrong in each.

> [!check]- Answer & Why  
> **The 700-token section** exceeds the encoder's limit. Depending on the model and library, you get an error or the extra text is silently dropped (*truncation*). If it is dropped, the vector reflects only the first 256 tokens. The other 444 cannot influence dense retrieval, even though they are still in your stored text.
>
> **The bare heading** becomes a chunk of a few tokens. It can match a query and take a top-k slot while containing no answer.
>
> **Why:** a heading tells you where a topic starts. It tells you nothing about how long the topic is.

### Conceptual Why + Worked Example

#### Three rules, in order of strength

| Rule | What it says | Why it works |
| --- | --- | --- |
| **Cuts at structural boundaries** | Always cut where a new section starts. Otherwise prefer to cut between blocks. | The author already grouped related text this way. |
| **Greedy packing up to a budget** | Keep adding the next block to the open chunk while the total stays at or below $B$. | Neighbors in a section often explain each other, so keep them together while there is room. |
| **Fallback split for oversized blocks** | If a paragraph cannot fit in a fresh chunk, cut it between sentences. | A sentence end is a much safer cut than the middle of a phrase. |

**Greedy** means you decide as each piece arrives and never go back to rearrange earlier chunks. A **fallback** is what you do only when the preferred method cannot work.

One extra rule protects headings: **never close a chunk that holds only headings.** A heading stays with the first content that follows it.

Lists, tables and code are not cut by this chunker. If one is too big, keep it whole and **flag it** (mark it as oversized). The next unit handles tables and code.

```mermaid
flowchart TD
    A["Next block"] --> B{"Is it a heading?"}
    B -->|Yes| C{"Open chunk has non-heading content?"}
    C -->|Yes| D["Close the chunk"]
    C -->|No| E["Add heading to open chunk"]
    D --> E
    B -->|No| F{"Paragraph too big for a fresh chunk?"}
    F -->|Yes| G["Pieces = its sentences"]
    F -->|No| H["Piece = the whole block"]
    G --> I{"Chunk has content AND next piece would exceed B?"}
    H --> I
    I -->|Yes| J["Close chunk, start a new one"]
    I -->|No| K["Add piece to open chunk"]
    J --> K
```

A "fresh chunk" includes any headings still waiting for content. The last two decision steps run once for each piece.

#### Worked example with $B = 100$

A support manual has been parsed into eight blocks. To keep the arithmetic clean, assume the blank space between blocks costs 0 tokens.

| # | Block | Tokens |
| --- | --- | --- |
| 1 | Heading: Refunds | 3 |
| 2 | Paragraph: who can get a refund | 40 |
| 3 | List: refund conditions | 35 |
| 4 | Paragraph: exception for opened items | 45 |
| 5 | Heading: Shipping fees | 4 |
| 6 | Table: method, fee, days | 60 |
| 7 | Heading: Account closure | 4 |
| 8 | Paragraph: five sentences of 30, 45, 35, 40, 20 | 170 |

**The walk, with the reason for each move:**

| Step | Arithmetic | Action and why |
| --- | --- | --- |
| Blocks 1, 2 | $3 + 40 = 43$ | Heading waits, then joins its first content. |
| Block 3 | $43 + 35 = 78$ | Fits, so pack it. |
| Block 4 | $78 + 45 = 123 > 100$ | Close **S1 (78)**. Block 4 starts a new chunk. |
| Block 5 | new section | Close **S2 (45)**, although it has room. Sections do not mix. |
| Block 6 | $4 + 60 = 64$ | Table fits with its heading. |
| Block 7 | new section | Close **S3 (64)**. |
| Block 8 | $4 + 170 = 174 > 100$ | Paragraph cannot fit, so use its sentences. |
| Sentences 1, 2 | $4 + 30 + 45 = 79$ | Pack them after the heading. |
| Sentence 3 | $79 + 35 = 114 > 100$ | Close **S4 (79)**. |
| Sentences 3, 4, 5 | $35 + 40 + 20 = 95$ | End of document: close **S5 (95)**. |

**Sanity check:** $78 + 45 + 64 + 79 + 95 = 361$, which equals the sum of the eight blocks. Nothing was lost or duplicated.

#### Same document, two sets of cuts

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 210" width="100%" role="img" aria-label="Fixed cuts fall inside blocks and mix sections; structural cuts do not">  
<title>Fixed-size versus structure-first cuts (svg_diagram)</title>  
<g font-family="sans-serif" font-size="12" fill="currentColor">  
<text x="90" y="18">Token positions 0 to 361 (svg_diagram). Dark slivers are headings.</text>  
<text x="5" y="53">Blocks</text><text x="5" y="103">Fixed 100</text><text x="5" y="153">Structure</text>  
</g>  
<g stroke="#333" stroke-width="1">  
<rect x="90" y="35" width="4.4" height="28" fill="#333" /><rect x="94.4" y="35" width="58" height="28" fill="`#dbe7f5`" /><rect x="152.4" y="35" width="50.7" height="28" fill="`#dbe7f5`" /><rect x="203.1" y="35" width="65.3" height="28" fill="`#dbe7f5`" /><rect x="268.4" y="35" width="5.8" height="28" fill="#333" /><rect x="274.2" y="35" width="87" height="28" fill="`#ffd8a8`" /><rect x="361.2" y="35" width="5.8" height="28" fill="#333" /><rect x="367" y="35" width="246.5" height="28" fill="`#dbe7f5`" />  
<rect x="90" y="85" width="145" height="28" fill="`#f6c6c6`" /><rect x="235" y="85" width="145" height="28" fill="`#f6c6c6`" /><rect x="380" y="85" width="145" height="28" fill="`#f6c6c6`" /><rect x="525" y="85" width="88.5" height="28" fill="`#f6c6c6`" />  
<rect x="90" y="135" width="113.1" height="28" fill="`#c9ebc9`" /><rect x="203.1" y="135" width="65.3" height="28" fill="`#c9ebc9`" /><rect x="268.4" y="135" width="92.8" height="28" fill="`#c9ebc9`" /><rect x="361.2" y="135" width="114.5" height="28" fill="`#c9ebc9`" /><rect x="475.7" y="135" width="137.8" height="28" fill="`#c9ebc9`" />  
</g>  
<g stroke="currentColor" stroke-width="1.5" stroke-dasharray="5 4"><line x1="268.4" y1="28" x2="268.4" y2="175" /><line x1="361.2" y1="28" x2="361.2" y2="175" /></g>  
<g font-family="sans-serif" font-size="12" fill="#111" text-anchor="middle">  
<text x="123" y="53">para</text><text x="178" y="53">list</text><text x="236" y="53">para</text><text x="318" y="53">table</text><text x="490" y="53">long paragraph</text>  
<text x="162" y="103">F1</text><text x="307" y="103">F2</text><text x="452" y="103">F3</text><text x="569" y="103">F4</text>  
<text x="147" y="153">S1: 78</text><text x="236" y="153">S2: 45</text><text x="315" y="153">S3: 64</text><text x="418" y="153">S4: 79</text><text x="545" y="153">S5: 95</text>  
</g>  
<text x="315" y="195" font-family="sans-serif" font-size="12" fill="currentColor" text-anchor="middle">Dashed lines: section boundaries</text>  
</svg>

F2 holds pieces of three sections. The fixed cuts at 100, 200 and 300 all land inside paragraphs. The table survived fixed splitting only by luck: add 40 tokens anywhere before it, and the cut at 200 lands inside it.

So **fixed-size splitting is not a safe default** when structure is available. Structure-first chunking makes five chunks instead of four, each inside one section.

#### The same procedure in code

Four Python details first:

- `text[a:b]` copies the characters from position `a` up to, but not including, `b`.
- `enumerate(text)` gives each character along with its position.
- `.isspace()` asks whether a character is blank space.
- `continue` skips straight to the next turn of the loop.

```python
def sentence_spans(text):
    spans = []                      # (start, end) of each sentence
    start = 0
    for i, ch in enumerate(text):
        at_end = i + 1 == len(text)
        if ch in ".!?" and (at_end or text[i + 1].isspace()):
            spans.append((start, i + 1))
            start = i + 1
            while start < len(text) and text[start].isspace():
                start += 1
    if start < len(text):           # leftover with no end mark
        spans.append((start, len(text)))
    return spans

def make_chunk(source, start, end, budget, count_tokens):
    text = source[start:end]
    n = count_tokens(text)
    return {"start": start, "end": end, "text": text,
            "tokens": n, "oversized": n > budget}

def chunk_blocks(source, blocks, budget, count_tokens):
    chunks = []
    start = None        # where the open chunk begins
    end = None          # where it currently ends
    has_body = False    # does it hold more than headings?

    for block in blocks:
        if block["type"] == "heading":
            if has_body:            # new section: cut here
                chunks.append(make_chunk(source, start, end,
                                         budget, count_tokens))
                start, has_body = None, False
            if start is None:
                start = block["start"]
            end = block["end"]
            continue

        # Where would a fresh chunk holding this block begin?
        fresh = block["start"]
        if start is not None and not has_body:
            fresh = start           # include waiting headings

        pieces = [(block["start"], block["end"])]
        too_big = count_tokens(source[fresh:block["end"]]) > budget
        if block["type"] == "paragraph" and too_big:
            pieces = []
            text = source[block["start"]:block["end"]]
            for a, b in sentence_spans(text):
                pieces.append((block["start"] + a, block["start"] + b))

        for piece_start, piece_end in pieces:
            if has_body and count_tokens(source[start:piece_end]) > budget:
                chunks.append(make_chunk(source, start, end,
                                         budget, count_tokens))
                start = None
            if start is None:
                start = piece_start
            end = piece_end
            has_body = True

    if start is not None:           # close the last chunk
        chunks.append(make_chunk(source, start, end,
                                 budget, count_tokens))
    return chunks
```

Each chunk is one unbroken slice of `source`, so its offsets still point back to the original text. The code counts the whole candidate slice, so any tokens used by blank space are included.

To try it, add this below. It counts words as a stand-in for tokens; in a real pipeline, pass a function that uses your encoder's tokenizer.

```python
def count_words(text):
    return len(text.split())

source = "Returns\n\nYou have 30 days. Keep the box. Refunds take one week."
blocks = [{"type": "heading", "start": 0, "end": 7},
          {"type": "paragraph", "start": 9, "end": len(source)}]

for c in chunk_blocks(source, blocks, 10, count_words):
    print(c["tokens"], c["oversized"], repr(c["text"]))
```

You should see an 8-word chunk (heading plus two sentences), then a 4-word chunk.

### Faded Example

Now $B = 80$. The first three steps are done for you.

| # | Block | Tokens |
| --- | --- | --- |
| 1 | Heading: Installation | 3 |
| 2 | Paragraph | 50 |
| 3 | Code | 40 |
| 4 | Paragraph | 20 |
| 5 | Heading: Troubleshooting | 4 |
| 6 | Heading: Error codes | 3 |
| 7 | Paragraph: sentences of 25, 40, 30, 35 | 130 |
| 8 | Table | 95 |

- Blocks 1 and 2: $3 + 50 = 53$. Open chunk is 53.
- Block 3: $53 + 40 = 93 > 80$. Close **C1 (53)**. Open chunk is 40.

> [!question] Fill the missing steps
>
> 1. What happens at block 4?
> 2. What happens at blocks 5 and 6?
> 3. How is block 7 divided?
> 4. What happens to block 8?

> [!check]- Answer & Why
>
> 1. $40 + 20 = 60 \le 80$, so pack it. Being code does not force a cut; the budget and section rules decide.
> 2. Block 5 starts a section, so close **C2 (60)**. At block 6 the open chunk holds only a heading, so do not close it. The two headings total 7.
> 3. $7 + 130 = 137 > 80$, so use sentences. $7 + 25 + 40 = 72$. Adding 30 gives 102, so close **C3 (72)**. Then $30 + 35 = 65$.
> 4. $65 + 95 > 80$, so close **C4 (65)**. The table becomes **C5 (95), flagged oversized**. It is not a paragraph, so the sentence fallback does not apply.
>
> **Check:** $53 + 60 + 72 + 65 + 95 = 345$, the sum of all blocks.

### Boundary Conditions & Failure Modes

**The structure is wrong or missing**

- **Parser errors pass through.** If PDF extraction turns a table into "paragraphs", the sentence fallback may chop it. Fix this in parsing.
- **No headings.** The chunker still packs whole blocks, but it has no section boundaries to respect.

**The sentence rule is crude**

- It wrongly cuts after abbreviations such as `e.g.` or `Dr.` when a space follows.
- Text with no end marks counts as one "sentence". If it is too big, it is flagged and left whole.

**Good structure does not guarantee complete meaning**

- In the worked example, the refund exception (S2) was separated from the refund conditions (S1). Retrieving only S1 could produce a confident answer that misses the exception.
- A sentence cut can leave "It" in one chunk and the thing it names in another.
- Later chunks of a split section do not contain the heading line.
- Short sections stay short, and greedy packing can leave a tiny final piece.

**Diagnosing a failed query.** Compare the offsets of the gold evidence span with your chunks:

```python
def inside_one_chunk(gold_start, gold_end, chunks):
    for c in chunks:
        if c["start"] <= gold_start and gold_end <= c["end"]:
            return True
    return False
```

If this returns `False`, the chunk boundaries divide the evidence. Better ranking cannot join it, although both halves might still be retrieved. If it returns `True`, check the trace next: was that chunk retrieved, did it reach the prompt, and did the model use it correctly? Also check whether it is flagged oversized, because the encoder may not have seen all of it.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Run the procedure ($B = 60$)  
> Blocks in order:
>
> 1. Heading (2)
> 2. Paragraph (30)
> 3. Heading (3)
> 4. Heading (2)
> 5. List (70)
> 6. Paragraph (50)
> 7. Heading (4)
> 8. Paragraph (58), made of sentences of 28 and 30
>
> List each chunk's blocks or sentences, its size, and whether it is flagged.

> [!check]- Answer & Why
>
| Chunk | Contents | Size | Flag |
| --- | --- | --- | --- |
| 1 | Blocks 1, 2 | 32 | no |
| 2 | Blocks 3, 4, 5 | 75 | **oversized** |
| 3 | Block 6 | 50 | no |
| 4 | Block 7, first sentence of 8 | 32 | no |
| 5 | Second sentence of 8 | 30 | no |
>
> **Why chunk 2:** the two headings must stay with their content, and this chunker does not cut lists.
>
> **The trap in block 8:** 58 fits the budget alone, but a fresh chunk must also hold the waiting heading: $4 + 58 = 62 > 60$. So the paragraph is split. Closing the heading by itself would strand it.
>
> **Check:** the sizes add to 219, matching the blocks.

> [!question] Problem 2: A new kind of corpus  
> You chunk automatic podcast transcripts. There are no headings, each speaker turn is one paragraph, and there is no punctuation. $B = 512$, which is also the encoder's limit, and the encoder truncates silently. One turn has 900 tokens.
>
> What does your chunker do with that turn? What is the risk, and what change would you make?

> [!check]- Answer & Why  
> **Behavior:** the turn is a paragraph that is too big, so the chunker tries sentences. With no end marks, it finds one 900-token piece, keeps it whole and flags it. Neighboring turns are not packed with it, because the total would exceed $B$.
>
> **Risk:** $900 - 512 = 388$ tokens never reach the encoder. A question answered only there can be missed by dense retrieval.
>
> **Change:** add a last-resort fallback for flagged prose that cuts at pauses or line breaks if the transcript records them, and otherwise by token count. Record which chunks used it. A token cut can still break meaning, but here it is preferable to silently dropping text. It stays limited to the pieces where no structural cut exists.
>
> **Also watch:** with no headings, a topic change does not force a cut, and a question and its answer in different turns can still land in different chunks.

### Retention Anchors

**Decision triggers**

| When you see | Do this |
| --- | --- |
| A heading, and the open chunk has content | Close the chunk. |
| A heading, and the open chunk has only headings or is empty | Keep the heading for what follows. |
| The next piece would exceed $B$, and the chunk has content | Close, then start a new chunk. |
| A paragraph too big for a fresh chunk | Pack it sentence by sentence. |
| A list, table, code block or single sentence too big | Keep it whole and flag it. |

**Invariants** (things that must always be true)

- Order is preserved, and all content appears in exactly one chunk.
- No chunk contains content from two sections.
- Every chunk is at most $B$ tokens **or** is flagged.

**Error traps**

- "One chunk per heading." Headings force cuts, but they do not set chunk size.
- Counting words when the encoder counts tokens.
- Ignoring the oversized flag.
- Assuming a clean boundary means the evidence is complete.

**One line to remember:** *cut at sections, pack whole blocks, split only oversized prose, and flag what still does not fit.*
