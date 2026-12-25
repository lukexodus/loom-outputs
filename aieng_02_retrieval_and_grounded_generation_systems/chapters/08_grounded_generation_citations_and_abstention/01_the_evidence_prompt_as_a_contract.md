## The Evidence Prompt as a Contract

### Advance Organizer

**Goal.** Write two small functions. A **prompt builder** turns a question and a set of chunks into one prompt. A **parser** (a program that turns plain text into structured data) turns the model's response into a list of **claims**, each with the chunk IDs it cites. In this unit, a claim is one sentence that the answer asserts.

**What you already have**

- The **generator** is a black box that takes text and predicts what text comes next.
- A model can state an **ungrounded claim** (one that no supplied evidence backs) in a confident voice, as in the hallucination failure case.
- **Context assembly** gives you deduplicated, ordered, ID-labeled chunks that fit a token budget.

**When to use this procedure.** Use it when retrieval has finished and your program must know which chunk each sentence of the answer points to.

---

> [!question] Entry Prediction  
> A colleague builds the prompt by gluing strings together:
>
> 
>
```text
Use only the context to answer.
Model PX-200: warranty 24 months from delivery.
Can I extend the warranty? Yes, contact sales before it ends.
How long is the warranty on the PX-200?
```
>
> The program must show the user which document each sentence of the answer came from. What will go wrong? Name at least two problems before opening the answer.

> [!check]- Answer & Why
>
> 1. **There are no IDs.** The model has nothing to point to.
> 2. **There are no boundaries.** The third line is a frequently-asked question inside a document, but it looks just like the user's question on the fourth line.
> 3. **The answer has no fixed shape.** Your program has no reliable rule for splitting free prose into sentences and sources.
> 4. **"Use only the context" is a request.** Nothing in your code makes the model obey it.

---

### Conceptual Why + Worked Example

#### The contract in one picture

A **stage contract** states a stage's input, output, and invariant (something that must always be true). Here there are three stages, and only two of them are your code.

```mermaid
flowchart LR
    A["Authorized, packed chunks"] --> B["Builder: your code"]
    Q["User question"] --> B
    I["Fixed instructions"] --> B
    B --> P["Prompt with three sections"]
    P --> M["Model: asked, not forced"]
    M --> R["Response text"]
    R --> S["Parser: your code"]
    S --> C["Claims with cited IDs"]
    S --> U["Unparsed lines"]
```

| Stage | Input | Output | Invariant |
| --- | --- | --- | --- |
| Builder | question, chunks | prompt | each chunk sits in its own block under its own ID |
| Model | prompt | response text | **none that your code can promise** |
| Parser | response text | claims, unparsed lines | every non-blank line lands in exactly one of the two lists |

#### Idea 1: Separate instructions, evidence, and question

Give each kind of text its own labeled section. The labels are **delimiters**: marker strings that show where a section starts and ends.

- **Instructions** say how to answer. You write them once.
- **Evidence** is the material to answer from. It changes with every request.
- **Question** is what the user asked.

Many model APIs have a separate "system message" field meant for instructions; use it when it exists. This unit builds one string so you can see every part.

The delimiters are ordinary text. They help the model tell the sections apart, but they do not lock anything.

#### Idea 2: Put a citation marker on each claim

A **citation marker** is a chunk ID in square brackets, such as `[c_7f2a]`, placed right after the sentence it belongs to.

| Style | Example | Can your program tell which source goes with which sentence? |
| --- | --- | --- |
| One list at the end | `Sources: c_7f2a, c_c403` | No |
| A marker on each claim | `...from delivery. [c_7f2a]` | Yes |

#### Idea 3: Ask for a parseable output format

A format is **parseable** when a fixed rule can read it. Our rule is:

1. One sentence per line.
2. Each line ends with one or more markers, after the period.
3. Each ID gets its own brackets.
4. No greeting, heading, or summary.

You could ask for JSON instead. One missing quote can make a whole JSON response fail to load, while in a line format one bad line stays one bad line. Some APIs can force output to match a JSON schema (a description of the required fields). That controls the shape of the output, not whether its content is true.

#### Worked example, step 1: the builder

```python
import html

INSTRUCTIONS = """Answer the question using only the text inside <evidence>.
Write one sentence per line.
After each sentence's period, add the ID of every block it came from.
Put each ID in its own square brackets.
Line shape: Sentence. [ID]
Write nothing else."""

def build_prompt(question, chunks):
    blocks = []
    for chunk in chunks:
        safe_text = html.escape(chunk["text"], quote=False)
        blocks.append(f'<block id="{chunk["id"]}">\n{safe_text}\n</block>')
    evidence = "\n".join(blocks)
    safe_question = html.escape(question, quote=False)
    return (
        f"<instructions>\n{INSTRUCTIONS}\n</instructions>\n"
        f"<evidence>\n{evidence}\n</evidence>\n"
        f"<question>\n{safe_question}\n</question>"
    )
```

| Choice | Why |
| --- | --- |
| `html.escape` | **Escaping** rewrites characters with special meaning. `<` becomes `&lt;`, so document text containing `</block>` cannot end its block early. |
| Only `id` and `text` are copied | Tenant names, ACLs, and other metadata have no job in the answer. |
| `Line shape` uses a placeholder | A realistic example fact or ID could be copied into an answer. |
| Chunks arrive ready | Permission filtering, reranking, deduplication, and packing happened earlier. |

The instructions and tags also use tokens. With made-up numbers: an 8,000-token window, minus 120 for instructions, 30 for the question, 50 for tags, and 500 reserved for the response, leaves $8000 - 120 - 30 - 50 - 500 = 7300$ tokens for chunk text.

#### Worked example, step 2: the prompt and a response

The question is "How long is the warranty on the PX-200, and what do I send to claim it?" The evidence section of the built prompt is:

```text
<evidence>
<block id="c_7f2a">
Warranty / Pumps. Model PX-200: 24 months from delivery.
</block>
<block id="c_19be">
Warranty / Pumps. Model PX-210: 12 months from delivery.
</block>
<block id="c_c403">
Claims. Send the serial number and delivery note to the service desk.
</block>
</evidence>
```

Here is a response that follows the format (written for this example):

```text
The PX-200 warranty lasts 24 months from delivery. [c_7f2a]
To claim, send the serial number and delivery note to the service desk. [c_c403]
```

The PX-210 chunk is a look-alike. Because each sentence carries a marker, you can see that the warranty sentence points to the PX-200 block and not its neighbor.

#### Worked example, step 3: the parser

The parser reads each line **from the right**, peeling off one marker at a time.

```python
def is_chunk_id(s):
    return s.startswith("c_") and s[2:].isalnum()   # letters and digits only

def parse_response(response_text):
    claims, unparsed = [], []
    for line in response_text.splitlines():
        line = line.strip()
        if line == "":
            continue
        rest, ids = line, []
        while rest.endswith("]") and "[" in rest:
            start = rest.rfind("[")              # position of the last "["
            chunk_id = rest[start + 1:-1]        # text between the brackets
            if not is_chunk_id(chunk_id):
                break
            ids.insert(0, chunk_id)              # front: keeps left-to-right order
            rest = rest[:start].rstrip()         # cut the marker off
        if ids and rest:
            claims.append({"text": rest, "cited_ids": ids})
        else:
            unparsed.append(line)                # keep it; never drop silently
    return claims, unparsed
```

On the response above, `unparsed` is empty and `claims` is:

```json
[
  {"text": "The PX-200 warranty lasts 24 months from delivery.",
   "cited_ids": ["c_7f2a"]},
  {"text": "To claim, send the serial number and delivery note to the service desk.",
   "cited_ids": ["c_c403"]}
]
```

Protect both functions with hand-computed golden tests:

```python
claims, unparsed = parse_response("A. [c_a1]\n\nB. [c_a1][c_b2]\nC [c_b2].")
assert claims == [{"text": "A.", "cited_ids": ["c_a1"]},
                  {"text": "B.", "cited_ids": ["c_a1", "c_b2"]}]
assert unparsed == ["C [c_b2]."]

prompt = build_prompt("How?", [{"id": "c_a1", "text": "Type </block> here."}])
assert prompt.count("</block>") == 1
```

#### The misconception: "I told it to use only the evidence, so it will"

The same prompt could also produce this response:

```text
The PX-200 warranty lasts 24 months from delivery. [c_7f2a]
The warranty also covers worn seals. [c_7f2a]
```

Both lines parse cleanly. Yet block `c_7f2a` says nothing about seals. The second sentence is an ungrounded claim wearing a citation.

The model is still a next-token predictor. Your instructions make some outputs more likely, but they remove none of its ability to write from training memory. **A marker is text the model wrote. It shows where the model pointed, not that the chunk says so.**

The same limit applies to permissions. "Do not reveal other tenants' data" is also only a request. Restricted chunks must be excluded **before** the builder runs, by your authorization predicate.

#### Where did a wrong answer come from?

Open the trace record and look for the **gold evidence span** (the source passage that holds the right answer).

| What the prompt contained | What the answer did | Look first at |
| --- | --- | --- |
| Gold span missing | anything | chunking, recall, ranking, or the final cutoff |
| Gold span present and readable | said something else | generation: the prompt and the model |

No prompt wording can restore a value that fixed-size splitting cut away from its header, or an exact ID that retrieval never found.

---

### Faded Example

A new corpus holds IT policies. Fill in blanks 1 to 4, then answer part 5.

```python
# inside build_prompt
for chunk in chunks:
    safe_text = ______                 # (1)
    blocks.append(______)              # (2)

# inside parse_response, within the while loop
    if not is_chunk_id(chunk_id):
        break
    ______                             # (3) record the ID in the right order
    ______                             # (4) remove the marker from the line
```

> [!question] Part 5  
> After filling the blanks, what are `claims` and `unparsed` for this response?
>
> 
>
```text
Laptops are replaced every 4 years. [c_a1]
Loan laptops come from the IT desk. [c_a1] [c_b2]
Report damage within 2 days [c_b2].
```

> [!check]- Answer & Why  
> **(1)** `html.escape(chunk["text"], quote=False)`. Document text must not be able to imitate your delimiters.
>
> **(2)** `f'<block id="{chunk["id"]}">\n{safe_text}\n</block>'`. The ID must be visible to the model, or it cannot cite it.
>
> **(3)** `ids.insert(0, chunk_id)`. You read right to left, so each new ID goes in front.
>
> **(4)** `rest = rest[:start].rstrip()`. Without this, the loop would read the same marker forever.
>
> **(5)** `claims` has two entries:
>
> - "Laptops are replaced every 4 years." citing `["c_a1"]`
> - "Loan laptops come from the IT desk." citing `["c_a1", "c_b2"]`
>
> `unparsed` holds the third line. It ends with a period, not `]`, so it breaks the agreed shape.

---

### Boundary Conditions & Failure Modes

| What happens | Parser result | What to remember |
| --- | --- | --- |
| `[c_a1, c_b2]` in one pair of brackets | line is unparsed | One ID per pair. |
| "Here is your answer:" | line is unparsed | The model ignored "write nothing else". |
| Two sentences on one line, each with a marker | one claim; the first marker stays inside `text` | The parser trusts line breaks. |
| A table or code block in the answer | many unparsed lines | This format suits sentences, not layouts. |
| Response cut off at the output limit | last line may be unparsed, or lack a second ID | Record why generation stopped, if the API reports it. |
| Wrong or unsupported sentence with a neat marker | parses as a claim | Parsing checks shape only. |

It is tempting to loosen the parser until everything passes. Each loosening makes it guess what the model meant. Keep the rule strict, keep the unparsed lines in the trace record, and count how often they occur.

This contract covers only how evidence goes in and how answers come out. It does not settle whether a claim is right.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: run the parser by hand  
> Give `claims` and `unparsed` for this response.
>
> 
>
```text
Set the switch to position [2]. [c_9d]
Error E-41 means low pressure. [c_9d][c_e1]
See the service manual [c_e1].
The setting is shown in footnote [6]
```

> [!check]- Answer & Why  
> `claims`:
>
> - text "Set the switch to position [2].", IDs `["c_9d"]`
> - text "Error E-41 means low pressure.", IDs `["c_9d", "c_e1"]`
>
> `unparsed`: the last two lines.
>
> In line 1, `[2]` stays in the text because the line's ending is read first, and after `[c_9d]` is removed the rest ends with a period. Line 2 works without a space between markers. Line 3 ends with a period. Line 4 ends with `]`, but `6` is not a chunk ID.

> [!question] Transfer 1: a shared assistant for many customers  
> A teammate puts chunks from all tenants into the prompt, labels each block with its tenant, and adds the instruction "Use only Acme blocks." Test responses parse cleanly and cite only Acme chunks. Is this safe to ship? What would you change?

> [!check]- Answer & Why  
> **No.** Other tenants' text has already reached the prompt, and it may also reach logs and traces. The instruction cannot guarantee that the model ignores it, and clean test responses do not show that every response will be clean. An answer could use restricted text while citing an Acme block.
>
> Apply the authorization predicate during retrieval, so the builder only ever receives chunks this user may read. Then test with canary documents and check every stage boundary, including the built prompt.

> [!question] Transfer 2: find the failing stage  
> A user asks for the PX-300 warranty. The only block containing the right value reads "24 months from delivery", with no model name. Its header "PX-300" ended up in a different chunk that was not retrieved. The answer gives 12 months and cites a PX-210 block. Should you fix the prompt first?

> [!check]- Answer & Why  
> **No.** Start with chunking. The prompt never held readable evidence linking PX-300 to 24 months, because the value was severed from its header. Cut at structural boundaries or repeat the header with the value, then rerun the same query.
>
> The model also gave an unsupported answer, which is a real generation-side problem. But a stricter instruction cannot supply the missing link. The parsed marker helped you see which wrong block the answer pointed to.

---

### Retention Anchors

**Decision triggers**

- Your program must connect sentences to sources: use per-claim markers.
- You are about to glue document text into a prompt: separate the sections and escape the text.
- An answer is wrong: check whether the gold span was in the prompt before editing instructions.

**Invariants**

- Every block has its own ID.
- Every non-blank response line ends up in `claims` or `unparsed`.
- Only authorized chunks reach the builder.

**Error traps**

- "I instructed it, so it is guaranteed."
- "It has a citation, so it is supported."
- "It parsed, so it is right."

**One sentence to keep:** your code controls what goes into the prompt and what counts as readable output, while the model is only asked to behave in between.
