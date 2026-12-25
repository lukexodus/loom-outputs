## Failure Case: The Table Cut in Half

A customer asks a company's assistant, "What is the cancellation fee on the Pro plan?" The answer is written in the company's own price table. The system finds the line about Pro and gives it to a capable model. That line reads `Pro 60 25 150`, and nothing says what any of the three numbers means.

### Advance Organizer

In ch01.it01 you saw a model that lacked the needed evidence produce a fluent but **ungrounded claim**, meaning a claim that no supplied text supports. The fix is to supply evidence. This second failure case shows how evidence can be supplied and still be useless.

Long documents are usually not handed to a model whole. They are first cut into pieces:

- A **chunk** is one piece cut from a document, stored and handed over as a unit.
- **Retrieval** is the step that picks which chunks the model gets to see.
- The chunk is the **unit of retrieval**: you get all of a chunk or none of it. Picking a chunk does not bring along the line that sat above it in the original.

The simplest way to cut is **fixed-size token splitting**: count off $N$ tokens, cut, count off the next $N$, cut, and continue to the end. (From ch00.it07: a *tokenizer* cuts text into small units called *tokens*.) The program doing this, the *splitter*, only counts. It does not know what a table is.

How retrieval picks chunks comes later. Here, assume it picks perfectly: **it always hands over the one chunk that contains the row you asked about.**

### Entry Prediction

Here is a whole document: a title, then a table. The first table line is the **header row**, which names the columns (the up-and-down lists). Each later line is a **row** about one plan. Prices are in US dollars.

```text
Home internet prices
Plan    Monthly  Setup  Cancel
Basic   20       50     80
Plus    35       40     120
Pro     60       25     150
Max     90       15     200
Ultra   120      0      250
```

To keep counting easy, this unit uses a toy tokenizer: **each word or number is one token**, and spaces and line breaks are not counted. Real tokenizers often break words into smaller pieces, so their counts differ, but the cutting works the same way.

> [!question] Commit before reading on  
> The splitter cuts every $N = 10$ tokens. The table holds 15 prices (5 plans × 3 columns), so there are 15 questions of the form "What is the ___ fee for ___?" (count Monthly as a fee).
>
> How many of the 15 can be answered from a single chunk? Write down a number.

> [!check]- Answer & Why  
> **2 of 15**: Basic's Monthly fee and Basic's Setup fee. Only the first chunk contains the column names, and it runs out partway through the first row. If you guessed much higher, you may have pictured the cuts falling neatly between rows, or the column names somehow staying with every piece. Neither happens.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete. Count and cut

The document has $3 + 4 + (5 \times 4) = 27$ tokens: 3 in the title, 4 in the header, and 4 in each of the 5 rows.

| Chunk | Token positions | Exactly what the chunk contains |
| --- | --- | --- |
| 1 | 1–10 | `Home internet prices Plan Monthly Setup Cancel Basic 20 50` |
| 2 | 11–20 | `80 Plus 35 40 120 Pro 60 25 150 Max` |
| 3 | 21–27 | `90 15 200 Ultra 120 0 250` |

Read chunk 2 as if it were all you had. It does not say these are internet prices, or even that they are prices. It begins with a stray `80` and ends with a plan name whose numbers are somewhere else.

#### Step 2: Representational. Where the column names went

```mermaid
flowchart TD
    D["One document, 27 tokens<br/>title, header, 5 rows"] --> S["Splitter: cut every 10 tokens"]
    S --> C1["Chunk 1<br/>title, header, part of Basic"]
    S --> C2["Chunk 2<br/>end of Basic, Plus, Pro, name Max"]
    S --> C3["Chunk 3<br/>numbers for Max, Ultra"]
    C1 --> Y["Column names present"]
    C2 --> X["Column names absent"]
    C3 --> X
```

This is the failure called **values severed from their headers**: a number survives, but the column name that says what it means is now in a different chunk. ("Severed" means cut off.)

#### Step 3: Worked example. Three questions, traced

To answer a price question, a chunk needs three things: **the column names**, **the row name**, and **the row's numbers up to the one you want** (so you can count across to the right column).

| Question | Chunk handed over | Column names? | Row name and number? | Result and reason |
| --- | --- | --- | --- | --- |
| Basic, Setup | 1 | Yes | Yes: `Basic 20 50` | **Answerable: 50.** Setup is the second number column, and 50 is the second number. |
| Pro, Cancel | 2 | No | Yes: `Pro 60 25 150` | **Unanswerable.** The row is whole, but nothing says which number is Cancel. |
| Max, Monthly | 2 (holds the name) | No | Name only | **Unanswerable.** The numbers are in chunk 3 and the column names in chunk 1. |

Count all 15 the same way:

- Basic: 2 answerable. Its Cancel fee, `80`, fell into chunk 2.
- Plus and Pro: 0 of 6. Their rows are whole but have no column names.
- Max: 0 of 3. The name and numbers are separated.
- Ultra: 0 of 3. The row is whole but has no column names.

That gives 2 answerable and 13 unanswerable.

#### Step 4: Abstract. The rule

> **A table value can be read from a chunk only if that same chunk also carries what is needed to say what the value means: its row name, its column name, and its place in the row.**

You can predict the damage before running anything. Suppose the header lands in chunk 1. Let $N$ be the chunk size, $T$ the number of tokens before the header, $H$ the tokens in the header, and $w$ the tokens in each row. The number of **complete rows that stay with the header** is

$$
r = \frac{N - T - H}{w}\quad\text{(rounded down, and never more than the table has)}
$$

In words: take the chunk size, subtract what is used up before the first row, and see how many whole rows fit in what is left. Here $(10 - 3 - 4)/4 = 0.75$, which rounds down to 0 complete rows.

#### Step 5: Faded example. You finish it

> [!question] Make the chunks bigger: $N = 15$  
> Same document. Given: $T = 3$, $H = 4$, $w = 4$, total 27 tokens.
>
> 1. Complete rows with the header: $r = (15 - 3 - 4)/4 = $ ___
> 2. Chunk 1 ends with the row for ___
> 3. Is any row split between two chunks? ___
> 4. How many of the 15 price questions are answerable? ___

> [!check]- Answer & Why
>
> 1. $r = 8/4 = 2$.
> 2. Chunk 1 ends with **Plus**: it holds the title, header, Basic and Plus, exactly 15 tokens.
> 3. **No.** Chunk 2 starts cleanly at `Pro` and holds Pro, Max and Ultra.
> 4. **6 of 15**: the three Basic and three Plus questions.
>
> Why this matters: every row is intact, yet 9 questions still fail. Splitting a row is one kind of damage, but **keeping rows whole is not enough**. The rows also need their column names.

### First-Principles Mechanism & Misconceptions

#### Why it happens

A number in a table does not carry its own meaning. `150` means "Pro's cancellation fee" only because of *where it sits*: on the Pro line, under Cancel. The header states that meaning once, at the top, for every row below.

A token counter cuts wherever the count says to, so it can separate the one line that explains from the many lines that depend on it. The model then works from its **context window**, the text it has in front of it. The header is not in that text.

#### Misconception: "Fixed-size splitting is a safe default; a capable model will work around it"

> [!question] Predict  
> A much stronger model receives only chunk 2 and is asked for Pro's **Setup** fee. Can better reasoning recover the right answer reliably?

> [!check]- Answer & Why  
> **No.** The missing fact is not hidden in chunk 2 for a clever reader to work out. It is absent. The proof is below.

**Refute.** Imagine a second company whose table has the same title and the same numbers, but whose columns are ordered differently:

|  | Company A | Company B |
| --- | --- | --- |
| Header (in chunk 1) | `Plan Monthly Setup Cancel` | `Plan Monthly Cancel Setup` |
| Chunk 2 | `80 Plus 35 40 120 Pro 60 25 150 Max` | `80 Plus 35 40 120 Pro 60 25 150 Max` |
| Pro's true Setup fee | **25** | **150** |

The two chunks are identical, character for character, but the correct answers differ. A reader who sees only chunk 2 cannot know which company it came from, so no reader, human or model, can be right for both.

A strong model might still guess, perhaps reasoning that cancellation fees are usually the largest number. The guess may even be correct for Company A. It is still an ungrounded claim, because it rests on an assumption and not on the supplied text, and it gives the wrong answer for Company B. The honest reply is "I cannot tell from this text."

**Repair.** The requirement is that every chunk holding rows must also hold the title and header. Cutting between rows and repeating those two lines gives:

| Repaired chunk | Contents | Tokens |
| --- | --- | --- |
| A | title + header + Basic, Plus | 15 |
| B | title + header + Pro, Max | 15 |
| C | title + header + Ultra | 11 |

Now all 15 price questions can be answered from one chunk each. The cost is storage: 41 tokens instead of 27, because the title and header are stored three times. This repair was done by hand; the point here is what a good cut must preserve.

#### Where the rule stops applying

- **All the needed chunks arrive together, in order.** If the model gets chunks 1 and 2 joined, the Pro row has its column names again. But retrieval that picks only the chunk mentioning Pro has no built-in reason to also pick chunk 1.
- **Each row names its own values.** A line such as `Pro: monthly 60, setup 25, cancel 150` needs no header, though a cut through the middle of it can still separate parts.
- **Questions that need no column name.** "Is there a plan called Pro?" can be answered from chunk 2.
- **Questions that need every row.** "Which plan has the lowest setup fee?" needs all five rows plus the header. The repair above does not solve this with one chunk.

### Contrasting Cases

Each case uses the same internet price table.

| Case | What changes | Result (out of 15) | What it teaches |
| --- | --- | --- | --- |
| A. Small chunks | $N = 10$ | 2 answerable | Rows are split and headers lost. |
| B. Shared edges | $N = 10$, and each new chunk repeats the previous chunk's last 3 tokens (often called *overlap*) | 2 answerable | Some split rows become whole again, but the header is not among the repeated tokens. |
| C. Big enough, lucky position | $N = 27$, table starts the document | 15 answerable | The whole table happens to fit in one chunk. |
| D. Big enough, unlucky position | $N = 27$, but 6 tokens of other text come first | 10 answerable | The cut now lands inside the table. |
| **Non-example** | Each plan written as a full sentence naming its fees, with cuts only between sentences | 15 answerable | No value depends on a distant header, so there is nothing to sever. |

Compare C with D. The chunk size and table are the same; only the text *before* the table changed. A splitter that happens to work on today's document can fail after someone adds one sentence to the introduction.

### Exit Check (Unassisted Production)

Answer from memory, writing your answer before opening each check.

> [!question] 1. Mechanism recall  
> In two sentences or fewer: why can fixed-size token splitting make a table value unreadable even though no text is deleted?

> [!check]- Answer & Why  
> The value's meaning comes from the column names in the header, and counting tokens can put the header and the value in different chunks. Since a chunk is retrieved as a unit, the model may receive the value without the header.
>
> "No text is deleted" describes the *stored collection*. What matters for an answer is what is in the *chunk supplied*.

> [!question] 2. Discrimination  
> Using the $N = 10$ chunks, which of these can be answered from the one chunk named?
>
> - (a) Chunk 1: "What is Basic's Monthly fee?"
> - (b) Chunk 2: "Which three numbers follow the name Plus?"
> - (c) Chunk 2: "What is Plus's Monthly fee?"
> - (d) Chunk 3: "What is Ultra's Setup fee?"

> [!check]- Answer & Why
>
> - (a) **Yes.** Header, row name and number are all present.
> - (b) **Yes.** It asks only what the text says, `35 40 120`, not what the numbers mean.
> - (c) **No.** It asks for meaning, and there is no column name. Guessing 35 because it comes first assumes a column order.
> - (d) **No.** The row `Ultra 120 0 250` is whole, but the header is absent. A `0` might look like a likely setup fee, but that is a guess.

> [!question] 3. Novel transfer  
> A document reads, in order:
>
> - an opening line: `New rates apply from January` (5 tokens)
> - a title: `Parking rates` (2 tokens)
> - a header: `Vehicle Hourly Daily Monthly` (4 tokens)
> - six rows of 4 tokens each, in this order: Bike, Motorcycle, Car, Van, Truck, Bus
>
> It is split with $N = 16$. (a) Which vehicles keep all their prices with the header? (b) What is the smallest $N$ that keeps the whole document in one chunk? (c) Someone adds 10 tokens to the opening line. What happens at that $N$?

> [!check]- Answer & Why  
> **(a) Only Bike.** $T = 5 + 2 = 7$, so $r = (16 - 7 - 4)/4 = 1.25$, which rounds down to 1. The first 16 tokens also include the word `Motorcycle`, but its numbers fall in the next chunk. So 3 of the 18 price questions are answerable.
>
> **(b) $N = 35$.** $5 + 2 + 4 + (6 \times 4) = 35$. Solving $6 = (N - 11)/4$ for $N$ gives the same value.
>
> **(c) The document becomes 45 tokens**, so at $N = 35$ it splits again. The last 10 tokens move to chunk 2, away from the header. Choosing $N$ to fit one version of one document is not a dependable fix.

> [!question] 4. Spiral link (ch00.it07)  
> Treat each of the three $N = 10$ chunks as its own document with ID 1, 2 or 3. Write the posting lists for `Monthly` and `Ultra`. What does `Monthly AND Ultra` return, and what does that tell you?

> [!check]- Answer & Why  
> `Monthly` → [1]. `Ultra` → [3]. Merging with AND keeps only IDs in both lists, so the result is **empty**.
>
> The document clearly states Ultra's monthly price, yet no single chunk contains both words. The split happened before the index was built, so the posting lists faithfully record the damage.
>
> `Monthly OR Ultra` returns [1, 3], which gathers both pieces in this tiny example. Chunk 3 still has no title or header saying which table it belongs to, so with many tables stored, pairing it with the right header would be a guess.

### Retention Anchors

**Primitives**

- **Chunk:** the piece of a document that is retrieved whole or not at all.
- **Fixed-size token splitting:** cut every $N$ tokens, regardless of what the text means.
- **Values severed from their headers:** the number is in one chunk and the name that explains it is in another.

**Causal chain**

counting ignores table layout → a cut separates rows from the header → the supplied chunk lacks the column names → the model must say it cannot tell, or guess

**Refuted misconceptions**

- "A capable model will work around it." Identical chunks can have different correct answers.
- "Keeping rows whole is enough." A whole row without column names is still unreadable.
- "Overlap or a bigger $N$ makes it safe." Overlap need not repeat the header, and added text can move where the cuts fall.

**The test to apply:** hand someone one chunk and nothing else. Can they say what each value means?
