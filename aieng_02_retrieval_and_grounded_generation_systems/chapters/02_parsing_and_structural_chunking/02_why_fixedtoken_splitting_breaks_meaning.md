## Why Fixed-Token Splitting Breaks Meaning

### Advance Organizer

You are on the **offline ingestion path**, the work done before any user asks a question:

parse files into blocks → **split into chunks** → index the chunks → (later) retrieve and answer

Three refreshers:

- **The table cut in half** (ch01.it02): a split can leave table values in a chunk that no longer has their column headers.
- **Gold evidence and Recall@k** (ch01.it06): you mark the source text that answers a question, then check whether retrieval brought it back in its top $k$ results.
- **One block model** (ch02.it01): different file types become typed blocks (heading, paragraph, list, table, code) with source offsets.

A **fixed-size splitter** cuts after every $S$ tokens. It counts and never reads, so a cut can land anywhere. This unit teaches you to predict, from the cut positions alone, what will break.

To keep the arithmetic visible, this unit treats each word or number as one token and ignores punctuation. Real tokenizers often split more finely, but the position rules are the same.

### Entry Prediction

> [!question] Commit before reading on  
> A document contains this text:
>
> *"The Falcon router is sold only to business customers. Its warranty lasts 24 months from delivery. The Heron router ships with a wall mount."*
>
> It is split every 12 tokens. A user asks: **"How long is the Falcon warranty?"**
>
> 1. If search picks the one chunk sharing the most words with the question, can the model answer?
> 2. If each chunk repeats the last 4 tokens of the one before it, is the problem fixed?
>
> Write down yes or no for each, with one reason.

> [!check]- Answer & Why  
> **1. No.** The first chunk ends at "Its warranty lasts". It matches "Falcon" and "warranty" but holds no number. The number sits in the next chunk, which names neither.
>
> **2. No.** Repeating 4 tokens puts "Its warranty lasts 24 months" together, but that chunk still does not say *whose* warranty. The next section shows this token by token.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: cut the router text

The text has 24 tokens. Here are the positions that matter:

| Token | 2 | 9 | 10 | 12 | 13 | 14 |
| --- | --- | --- | --- | --- | --- | --- |
| Word | Falcon | customers | Its | lasts | 24 | months |

With $S = 12$ and no repetition:

| Chunk | Positions | Text |
| --- | --- | --- |
| C1 | 1–12 | The Falcon router is sold only to business customers Its warranty lasts |
| C2 | 13–24 | 24 months from delivery The Heron router ships with a wall mount |

The fact "lasts 24 months" has been cut apart. This is **boundary damage**: a chunk boundary separates pieces of text that need each other to be understood.

A model given only C1 has no number. It should say it does not know. If it supplies a number anyway, that is an ungrounded claim.

#### Add overlap

**Overlap** means each new chunk starts by repeating the last $O$ tokens of the previous chunk. The distance from one chunk's start to the next is the **step**, $T = S - O$.

With $S = 12$ and $O = 4$, the step is 8:

| Chunk | Positions | Text |
| --- | --- | --- |
| C1 | 1–12 | The Falcon router is sold only to business customers Its warranty lasts |
| C2 | 9–20 | customers Its warranty lasts 24 months from delivery The Heron router ships |
| C3 | 17–24 | The Heron router ships with a wall mount |

"Lasts 24 months" is now whole in C2. But C2 says "**Its** warranty", and "Falcon" is not there.

This is an **orphaned reference**: a chunk holds a pointing word or phrase ("it", "this limit", "see above") without the thing it points to. The only router named in C2 is Heron, so a model could attach the 24 months to the wrong product.

#### Representational: see the spans and the cuts

A **span** is an unbroken run of tokens. The **needed span** is the shortest run holding everything required to understand the answer. Here it runs from "Falcon" (token 2) to "months" (token 14), which is 13 tokens.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 285" role="img" aria-label="Chunk ranges with and without overlap compared with a 3-token span and a 13-token span (svg_diagram)" width="100%" font-family="sans-serif" font-size="12" fill="currentColor">  
<title>Chunk boundaries versus needed spans (svg_diagram)</title>  
<text x="8" y="18" font-weight="bold">Boundaries versus spans (svg_diagram)</text>  
<text x="8" y="44">token</text>  
<g text-anchor="middle">  
<text x="111" y="44">1</text><text x="134" y="44">2</text><text x="295" y="44">9</text><text x="364" y="44">12</text><text x="387" y="44">13</text><text x="410" y="44">14</text><text x="479" y="44">17</text><text x="548" y="44">20</text><text x="640" y="44">24</text>  
</g>  
<text x="8" y="68">short span</text>  
<rect x="353" y="55" width="69" height="18" fill="`#d97706`" fill-opacity="0.6" stroke="`#d97706`" />  
<text x="430" y="68">tokens 12–14</text>  
<text x="8" y="93">needed span</text>  
<rect x="123" y="80" width="299" height="18" fill="`#dc2626`" fill-opacity="0.45" stroke="`#dc2626`" />  
<text x="430" y="93">tokens 2–14</text>  
<text x="8" y="132">overlap 0</text>  
<g fill="`#2563eb`" fill-opacity="0.18" stroke="`#2563eb`">  
<rect x="100" y="117" width="276" height="22" /><rect x="376" y="117" width="276" height="22" />  
<rect x="100" y="162" width="276" height="22" /><rect x="284" y="189" width="276" height="22" /><rect x="468" y="216" width="184" height="22" />  
</g>  
<g text-anchor="middle">  
<text x="238" y="132">C1: 1–12</text><text x="514" y="132">C2: 13–24</text>  
<text x="190" y="177">C1: 1–12</text><text x="422" y="204">C2: 9–20</text><text x="560" y="231">C3: 17–24</text>  
</g>  
<text x="8" y="177">overlap 4</text>  
<line x1="376" y1="50" x2="376" y2="146" stroke="currentColor" stroke-width="2" stroke-dasharray="5 4" />  
<text x="8" y="268">With overlap 4, C2 holds the short span. No chunk holds the needed span.</text>  
</svg>

#### Abstract: the containment rule

A span from token $a$ to token $b$ is **intact** if one chunk starts at or before $a$ and ends at or after $b$. Otherwise it is **severed**.

Let the span length be $L = b - a + 1$. Its length tells you which of three zones it is in:

| Span length | Result | Why |
| --- | --- | --- |
| $L \le O + 1$ | Intact wherever it falls | The overlap is wide enough to cover any cut |
| $O + 1 < L \le S$ | Depends on position | It fits in a chunk, but a chunk must start in the right place |
| $L > S$ | Severed wherever it falls | It is longer than any chunk |

For the router text, $O + 1 = 5$. The 3-token span is guaranteed to survive. The 13-token needed span exceeds $S = 12$, so it cannot survive.

### First-Principles Mechanism & Misconceptions

#### Why the guarantee stops at $O + 1$

Picture the unluckiest span. It begins just before the next chunk starts, which is $T - 1$ tokens into the current chunk. The room left in the current chunk is:

$$
S - (T - 1) = S - T + 1 = O + 1
$$

A span no longer than that still fits. A span one token longer runs off the end, and the next chunk starts too late to catch its first token.

**Overlap changes where chunks start. It never makes a chunk longer.** That one sentence explains why overlap cannot help when $L > S$.

#### Check it yourself

This code applies the containment rule with no libraries:

```python
def chunk_ranges(n_tokens, size, overlap):
    if overlap >= size:
        raise ValueError("overlap must be smaller than size")
    ranges = []
    start = 1
    while True:
        end = min(start + size - 1, n_tokens)
        ranges.append((start, end))
        if end == n_tokens:
            return ranges
        start = start + (size - overlap)

def is_intact(span, ranges):
    first, last = span
    for start, end in ranges:
        if start <= first and last <= end:
            return True
    return False

ranges = chunk_ranges(24, 12, 4)
print(ranges)                        # [(1, 12), (9, 20), (17, 24)]
print(is_intact((12, 14), ranges))   # True
print(is_intact((2, 14), ranges))    # False
```

#### Faded example: you finish it

> [!question] Faded step  
> Use $S = 100$ and $O = 20$.
>
> Done for you: the step is $T = 80$, so chunks cover 1–100, 81–180, 161–260, 241–340. The guarantee covers lengths up to $O + 1 = 21$.
>
| Span | Length | Intact? |
| --- | --- | --- |
| A: 75–95 | 21 | Yes, inside 1–100 (guaranteed) |
| B: 90–108 | ? | ? |
| C: 70–105 | ? | ? |
| D: 150–260 | ? | ? |

> [!check]- Answer & Why
>
> - **B: length 19, intact** in 81–180. It is within the guarantee.
> - **C: length 36, severed.** Chunk 1–100 ends too early and chunk 81–180 starts too late. A span of the same length at 85–120 would survive, so position decided this.
> - **D: length 111, severed.** It exceeds $S = 100$. Chunk 161–260 holds most of it but misses tokens 150–160.

#### Misconception: "Adding overlap makes fixed-size chunking safe"

> [!question] Predict  
> A table has an 8-token header followed by 30 rows of 8 tokens each. You use $S = 64$ and $O = 16$. How many rows share a chunk with the header? Would raising $O$ to 48 change that number?

> [!check]- Answer & Why  
> **Refute: 7 rows, and raising the overlap changes nothing.**
>
> Only the first chunk (tokens 1–64) contains the start of the header. It holds the 8 header tokens and then $(64 - 8) / 8 = 7$ rows. The other 23 rows are severed from their headers.
>
> For row 20, which occupies tokens 161–168, the needed span runs from token 1 to token 168. That is far longer than 64.

**Repair** the belief this way: overlap is a **partial patch**. It reliably protects only spans of at most $O + 1$ tokens. Before trusting it, ask how long the needed span is for your documents and questions.

Overlap also has limits and costs that the table above does not show:

- **Broken chunks remain.** Overlap may add one good copy, but partial chunks still sit in the index and can outrank it. In the router case, C1 still matches the question best and still has no number.
- **More to store.** The router text grew from 24 stored tokens to 32, and from 2 vectors to 3.
- **Boundaries move.** Changing $O$ changes where chunks start. A span in the "depends on position" zone can be rescued, while another that used to be intact gets severed.

#### Where the failure shows up versus where it starts

A boundary problem often looks like a bad model answer. Use your per-stage trace record to check the stages in order:

```mermaid
flowchart TD
    A["Wrong or missing answer"] --> B{"Is the needed text in the extracted blocks?"}
    B -- No --> C["Extraction loss"]
    B -- Yes --> D{"Is the whole needed span inside one chunk?"}
    D -- No --> E["Chunking: boundary damage"]
    D -- Yes --> F{"Was that chunk in the top k sent to the model?"}
    F -- No --> G["Retrieval failure"]
    F -- Yes --> H{"Does the answer follow from that chunk?"}
    H -- No --> I["Generation failure"]
    H -- Yes --> J["Check the gold label and the source"]
```

A severed span can still be answered if every needed piece happens to reach the top $k$. That is luck, not a guarantee. When scoring Recall@k, also check whether a "hit" chunk holds the **whole** gold span or only touches part of it.

### Contrasting Cases

| Case | What the cut does | Does overlap help? |
| --- | --- | --- |
| **Short fact:** "Refunds are issued within 14 ✂ days" | A number loses its unit | Yes, if the needed span is at most $O + 1$ tokens |
| **List with a lead-in:** "Never do the following during an update:" … ✂ … "unplug the device" | A later chunk reads like an instruction to unplug | Only if a chunk happens to hold both, or $O$ covers the whole distance |
| **Distant reference:** a term is defined 3,000 tokens before "eligible customers get a refund", with $S = 500$ | The reader cannot know who is eligible | No. The needed span is longer than $S$ |
| **Non-example:** a cut falls between two complete, independent FAQ entries | Nothing on one side needs the other | No damage to repair |
| **Non-example:** the whole span is in one chunk that search did not return | Nothing was split | Not the cure. This is a retrieval failure |

A boundary is harmful only when it separates things that depend on each other.

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Which spans does overlap $O$ always protect? Why can no overlap setting protect a span longer than $S$?

> [!check]- Answer & Why  
> It always protects spans of at most $O + 1$ tokens, because that is the room left for a span that starts just before the next chunk begins. It cannot protect spans longer than $S$ because overlap only changes where chunks start. Each chunk still holds at most $S$ tokens.

> [!question] 2. Discrimination  
> Name the failing stage in each trace.
>
> - **P:** The gold span is whole in chunk 14. The top 5 does not include chunk 14.
> - **Q:** Chunk 14 is in the top 5 and says the free plan allows 5 GB. The answer says 50 GB.
> - **R:** A retrieved chunk holds the table row "Gamma 40 500". The header is in a chunk that was not retrieved. The answer swaps the two column meanings.

> [!check]- Answer & Why
>
> - **P: retrieval.** The chunk was usable but was not returned.
> - **Q: generation.** The right evidence arrived and the answer contradicts it.
> - **R: chunking.** The values were severed from their headers. The model also erred by guessing when it should have said it could not tell, but the first cause is the cut.

> [!question] 3. Novel transfer  
> An operations guide is split with $S = 200$ and $O = 40$. The warning "never run the next command on the live system" starts at token 310. The command occupies tokens 355–362.
>
> Is the command intact? Is the warning-plus-command span intact? What smallest overlap would **guarantee** a span of that length survives?

> [!check]- Answer & Why  
> The step is 160, so the chunks are 1–200, 161–360, 321–520, and so on.
>
> - **Command: intact** in 321–520. Its length is 8, well within $O + 1 = 41$.
> - **Warning plus command (310–362): severed.** Its length is 53. Chunk 161–360 ends too early and chunk 321–520 starts too late.
> - **Guarantee:** $53 \le O + 1$, so $O \ge 52$.
>
> The risk is a chunk that contains the command without its warning. $O = 50$ would happen to save this span (a chunk would start at 301), but only because of where it sits.

> [!question] 4. Spiral link: your naive baseline  
> Your end-to-end baseline (ch01.it07) splits a price table with a 12-token header and 40 rows of 10 tokens each, using $S = 128$ and $O = 32$. Explain the "table cut in half" failure (ch01.it02) with numbers. Which rows stay with the header?

> [!check]- Answer & Why  
> Only the first chunk holds the start of the header. After 12 header tokens it has 116 tokens left, enough for **11 complete rows**. Rows 12–40, which is 29 rows, are severed from the header.
>
> Overlap cannot change this: for any row past 11, the span from the header to that row is longer than 128 tokens. A question about one of those rows may retrieve the right numbers with nothing saying what they mean.

### Retention Anchors

**Primitives**

- **Boundary damage:** a cut separates text that needs to be read together.
- **Orphaned reference:** the pointer is in the chunk and its target is not.
- **Overlap:** a partial patch with step $T = S - O$.

**Causal edges**

- Splitter counts tokens without reading → a cut can fall inside any dependency.
- $L \le O + 1$ → always intact.
- $O + 1 < L \le S$ → position decides.
- $L > S$ → always severed.
- Severed evidence → missing or misleading context → may look like a model failure.

**Refuted**

- ~~"Overlap makes fixed-size chunking safe."~~ It protects short spans. It does not rescue long tables or distant references.

Fixed-size splitting still works as a baseline to measure against. Next, you will build chunks that use the document's typed blocks to decide where boundaries go.
