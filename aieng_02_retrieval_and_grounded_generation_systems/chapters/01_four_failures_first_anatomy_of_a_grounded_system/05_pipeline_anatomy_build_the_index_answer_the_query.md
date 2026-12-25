## Pipeline Anatomy: Build the Index, Answer the Query

### Advance Organizer

You have now seen four ways a question-answering system can go wrong:

1. **Confident hallucination:** a fluent claim with no evidence behind it.
2. **Table cut in half:** values separated from their headers.
3. **Exact-ID miss:** a look-alike identifier is returned in place of the right one.
4. **Silent permission leak:** restricted text reaches someone who should not see it.

This unit gives you the map that all four sit on. The system is a **pipeline**, which means a chain of steps where each step's output is the next step's input. Each step is called a **stage**.

The map solves a practical problem. A wrong answer shows up at the *end* of the chain, but its cause may be much earlier. To fix it, you need to know where to look.

> [!question] Entry Prediction  
> A user asks, "How many months of warranty does pump PX-200 have?" The system replies "36 months." The correct answer is 12.
>
> Which part is at fault?
>
> - (a) The language model
> - (b) Some step before the language model
> - (c) You cannot tell from the answer alone
>
> Commit to a choice and write one sentence explaining it.

> [!check]- Answer & Why  
> **(c).** The same "36 months" can come from several causes. A table may have been cut so the numbers lost their column names. Search may have fetched the sheet for the look-alike model PX-2000. Or the right text may have reached the model and the model misread it.
>
> If you chose (a), keep that reasoning in mind. This unit tests it.

### Intuition to Formalism (Concreteness Fading)

#### A concrete scenario

A company called Acme runs a help desk assistant. The same system also holds documents for another customer, Globex. Each customer is a **tenant**, and neither may see the other's data.

| Chunk ID | Text (shortened) | Tenant | Groups allowed (ACL) |
| --- | --- | --- | --- |
| a1 | "PX-200 data sheet. Warranty: 12 months." | Acme | support, sales |
| b1 | "PX-2000 data sheet. Warranty: 36 months." | Acme | support, sales |
| c1 | "PX-200 dealer discount and warranty terms." | Acme | sales-managers |
| d1 | "PX-200 service note. Warranty: 24 months." | Globex | support |

Priya works in Acme's **support** group. She asks, "What is the warranty on PX-200?"

Two very different kinds of work are needed to answer her.

- **Work done before she asks.** Read the files, cut them into chunks, and store them in a searchable form. This is the **offline ingestion path**. "Offline" means no user is waiting for it. "Ingestion" means taking documents in. It runs when documents are added, changed, or removed.
- **Work done while she waits.** Search, choose evidence, write an answer, and check it. This is the **online query path**. It runs once for every question.

#### Why two paths?

Reading and encoding every document again for each question would repeat the same work many times and make users wait. So the system does that work ahead of time and saves the result, called the **index**.

This has a price you met in *Services, Copies, and Staleness*. The documents and their permissions are the **source of truth**. The index is a **derived copy**, so it can fall behind.

#### The picture

```mermaid
flowchart TB
    subgraph OFF["Offline ingestion path: runs when documents change"]
        direction LR
        S[("Documents and ACLs<br/>source of truth")] --> P["1 Parse"] --> C["2 Chunk"] --> I["3 Index"]
    end
    IDX[("Index: posting lists and vectors<br/>each entry tagged with tenant and ACL<br/>derived copy")]
    subgraph ON["Online query path: runs on every question"]
        direction LR
        Q["Question and<br/>user identity"] --> R["4 Retrieve<br/>lexical and dense<br/>permitted chunks only"] --> F["5 Fuse"] --> RR["6 Rerank"] --> G["7 Generate"] --> V["8 Verify"] --> A["Cited answer<br/>or abstention"]
    end
    I --> IDX
    IDX --> R
```

The two paths meet at only one place: the index. The offline path writes it, and the online path reads it.

#### Stage contracts

A **stage contract** is a short statement of what a stage promises. It has three parts:

- **Input:** what the stage receives.
- **Output:** what it hands to the next stage.
- **Invariant:** a condition that must be true every time, for every document and every question.

The contracts below are a sensible starting design, not an industry standard. Some systems merge or skip stages.

| Stage | Input | Output | Invariant (the promise) |
| --- | --- | --- | --- |
| **1 Parse** (read a file into plain text) | Source file and its labels | Text with document ID, tenant, ACL | The content is preserved and the labels are unchanged |
| **2 Chunk** | Parsed text and labels | Chunks with ID, tenant, ACL | Values stay with the words that explain them, and every chunk keeps its document's labels |
| **3 Index** | Chunks | Posting lists and vectors | Every current chunk can be found by its terms and by its vector |
| **4 Retrieve** | Question, user identity, index | A lexical list and a dense list | Only permitted chunks are returned, and text that answers the question is in at least one list |
| **5 Fuse** (merge the lists into one) | Two ranked lists | One ranked list | Nothing is invented or repeated, and strong candidates from either list survive |
| **6 Rerank** (reorder the few candidates with a slower, more careful scorer) | Question and merged list | A shorter list | Text that answers the question survives the cut |
| **7 Generate** | Question and chunks, placed in the prompt | Draft answer naming its chunk IDs | Every claim comes from the supplied chunks, or the model **abstains** (says it cannot answer) |
| **8 Verify** | Draft and supplied chunks | Final answer or abstention | Each **citation** (a named source chunk) was supplied and supports its claim |

Some promises are easy for a script to check, such as "only permitted chunks." Others are harder, such as "this chunk supports this claim," which needs a person or another model, and either can be wrong.

#### Worked example: Priya's question, stage by stage

The offline path has already run: the four files were parsed, chunked, and indexed with their labels.

| Stage | What happens | Why |
| --- | --- | --- |
| 4 Retrieve, permission rule | Only a1 and b1 are searchable for Priya | c1 needs a group she lacks, and d1 belongs to another tenant |
| 4 Retrieve, lexical | Returns [a1, b1] | a1 shares both "PX-200" and "warranty" with the question, while b1 shares only "warranty" (assuming the tokenizer keeps "PX-200" as one term) |
| 4 Retrieve, dense | Returns [b1, a1] | In this example the two model numbers get very similar vectors, and the look-alike lands first |
| 5 Fuse | Returns [a1, b1] | Each chunk has one first place and one second place, so a fixed tie-break by ID decides |
| 6 Rerank | Keeps [a1, b1] | Reading the question beside each chunk, the scorer puts the exact model first |
| 7 Generate | "12 months [a1]" | a1 states this for PX-200 |
| 8 Verify | Passes | a1 was supplied and says what the answer says |

#### From the example to the rule

The permission rule in stage 4 can be written as two small functions. `assert` is a Python statement that stops the script with an error if a condition is false.

```python
def permitted(chunk, user):
    same_tenant = chunk["tenant"] == user["tenant"]
    shared_groups = set(chunk["allowed"]) & set(user["groups"])
    return same_tenant and len(shared_groups) > 0

def check_retrieve_output(results, user):
    for chunk in results:
        assert permitted(chunk, user), "leak: " + chunk["id"]
```

Use `permitted` to limit what gets searched. `check_retrieve_output` is only an alarm that tests the promise afterward.

Now the general rule. Number the stages 1 to 8. The **origin** of a failure is the earliest stage that

$$
\text{received good input} \quad \text{and} \quad \text{produced output that breaks its invariant.}
$$

The place where you *notice* a failure is often not its origin.

### First-Principles Mechanism & Misconceptions

#### Why errors travel forward

Each online stage works only with what it is handed. The generator does not browse the index. It predicts text from its prompt and from patterns learned in training.

So if the answering text is missing from the prompt, the model cannot quote it. It can abstain, or it can produce an ungrounded guess. A later stage can **catch** an earlier error, for example by abstaining, but it usually cannot **restore** lost information.

#### Worked placement: the table cut in half

The source table has the header `Model | Max pressure (bar) | Warranty (months)` and the row `PX-200 | 10 | 12`. (A bar is a unit of pressure.) Fixed-size splitting puts the header in one chunk and the row in the next. The system answers "10 months."

| Stage | Input good? | Output keeps the promise? | Reasoning |
| --- | --- | --- | --- |
| 1 Parse | Yes | Yes | Header and rows are both present in the text |
| **2 Chunk** | **Yes** | **No** | The row no longer says which number is the warranty. **This is the origin.** |
| 3 to 6 | No | Damage carried forward | They store, find, and rank the damaged chunk |
| 7 Generate | No | No | It guesses "10." **This is where you notice.** It should also have abstained. |

> [!question] Faded Example: place the other three  
> For each case, name the origin stage and the promise that broke.
>
> 1. **Exact-ID miss.** The system built vectors only, with no posting lists. For "PX-200" it returns only the PX-2000 chunk. The chunks themselves are fine.
> 2. **Permission leak.** Chunks carry correct ACLs. The system searches everything, and c1's text goes into Priya's prompt. A filter only hides c1 from the source list shown on screen.
> 3. **Hallucination.** The prompt contains a1 and b1, both correct. The model adds, "It also includes free on-site repair." Neither chunk says so.

> [!check]- Answer & Why
>
> 1. **Stage 3, Index.** Its input (good chunks) was fine, but the chunks cannot be found by their terms. The symptom appears at retrieve. The repair touches both paths: build posting lists offline and search them online. If posting lists existed and retrieve never used them, the origin would be stage 4.
> 2. **Stage 4, Retrieve.** The labels were right, so the offline path is not at fault. Retrieve returned a chunk Priya may not see. Hiding the source on screen does nothing, because the restricted text has already reached the model and can appear in its answer.
> 3. **Stage 7, Generate.** It received good evidence and added an unsupported claim. Stage 8 also failed, because it should have stopped that claim. Generate is the origin, and verify is the missed catch.

#### Misconception: "Every bad answer is the language model's fault"

> [!question] Predict  
> A team finds that the assistant keeps answering "36 months" for PX-200. They switch to a larger, more capable model. In the failing runs, the prompt contains b1 but not a1. Will the switch fix it?

> [!check]- Answer & Why  
> **Not reliably.** The text stating 12 months never reaches either model. The larger model might abstain more sensibly, which is an improvement, but it still has no evidence for "12 months." The missing chunk has to be fixed upstream.

**Refute.** A bad *answer* tells you that something in the chain failed. It does not tell you which stage.

**Repair.** First ask one question: **did the generator receive text that actually answers the question, in a readable form, and that this user may see?**

- **No:** look at stages 1 to 6. This is a failure to deliver evidence.
- **Yes, and the answer is still wrong:** look at stages 7 and 8. This is a failure to use or check evidence.

A header-less row counts as "No," even though the number is technically in the prompt.

#### Three tempting shortcuts, placed on the map

**"Dense search understands meaning, so it replaces lexical search."** Dense search can match "guarantee length" to "warranty" even with no shared word. It can also confuse PX-200 with PX-2000. Lexical search has roughly the opposite strengths. Keeping both gives each a chance to cover the other, though neither guarantees success.

**"Splitting every N tokens is a safe default."** It is simple and predictable in size, but it cuts wherever the count runs out, including between a header and its row. That breaks stage 2's promise before any question is asked.

**"Filtering after top-k is just as good."** Suppose the search over all four chunks ranks them [d1, c1, b1, a1] and keeps the top 3.

| Design | Candidates | What Priya gets |
| --- | --- | --- |
| Take top 3, then filter | d1, c1, b1 | Only b1. The correct a1 is lost. |
| Restrict to permitted chunks, then search | b1, a1 | b1 and a1 |

Filtering late can lose permitted results. It is also a security risk, because any step that sees the unfiltered list receives restricted text. Asking for a larger top-k lowers the chance of losing results but does not remove either problem in general. Note that filtering first does not fix the look-alike order: b1 still ranks above a1 in the dense list.

### Contrasting Cases

The first three cases show the **same wrong answer**, "36 months," with different origins.

|  | What you find | Origin | Why |
| --- | --- | --- | --- |
| **Case A** | a1 is in neither the lexical nor the dense list, though it is indexed for both | Retrieve | Good index, but the answering chunk was not returned |
| **Case B** | a1 is in the merged list, but rerank keeps only b1 | Rerank | It received the right chunk and dropped it |
| **Case C** | The prompt holds a1 and b1, and the model reads the figure from b1 | Generate | The evidence arrived, but the claim is not supported for PX-200 |

Now two **non-examples**, cases that look like pipeline failures but are not:

| Situation | Why no stage broke its promise |
| --- | --- |
| The source data sheet itself wrongly says 36 months, and the system reports 36 with a citation | The answer is faithful to the source of truth. The document needs correcting. |
| A user asks about a PX-900, no document mentions it, and the system says it cannot find an answer | Abstaining is the promised behavior |

The first non-example shows a limit: grounding ties an answer to evidence. It does not make the evidence true.

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> List the eight stages in order, split them into the two paths, and name the three parts of a stage contract. What is the one thing both paths touch?

> [!check]- Answer & Why  
> **Offline ingestion:** parse, chunk, index. **Online query:** retrieve, fuse, rerank, generate, verify. A contract has an **input**, an **output**, and an **invariant**. Both paths touch the **index**.
>
> The split follows *when* the work happens. Offline work is done when documents change. Online work is done per question, so it adds to the time the user waits.

> [!question] 2. Discrimination  
> In both cases, a user sees text that only managers should see, and retrieve filters correctly using the ACLs stored in the index.
>
> - **Case X:** The source ACL has said "managers only" for a year. The index says "everyone."
> - **Case Y:** The source ACL was changed to "managers only" ten minutes ago. The index refreshes hourly and still says "everyone."
>
> Where does each originate?

> [!check]- Answer & Why  
> **Case X:** the offline path wrote a wrong label. Because the source has not changed in a year, ordinary delay cannot explain it. Compare the outputs of parse, chunk, and index to find the first one where the label differs.
>
> **Case Y:** staleness. The derived copy has not caught up with the source of truth. The hourly refresh allows a staleness window of up to about an hour, plus processing time. For permissions that may be too long, so you could update ACL changes immediately or check the source of truth at query time.
>
> In both cases, a correct filter reading wrong labels still leaks.

> [!question] 3. Novel transfer  
> A university assistant is asked, "What is the late fee for course CS-101?" The answer is wrong. You find:
>
> - The correct chunk is first in the lexical list.
> - It is missing from the dense list.
> - Fuse places it sixth in the merged list and passes only the top five to rerank.
>
> Name the origin, and say whether changing the language model would help.

> [!check]- Answer & Why  
> **Origin: stage 5, Fuse.** Retrieve kept its promise, because the answering chunk was in at least one list. Fuse received it at rank 1 and pushed a strong candidate below the cut. Rerank never saw it.
>
> Changing the language model would not restore the chunk. The dense miss is worth noting, but one list finding the chunk is what the two-search design allows for.

> [!question] 4. Spiral link: the confident hallucination  
> A system states a refund rule with full confidence. The refund document was never retrieved, and the rule appears in no supplied chunk. A teammate says, "Hallucination means this is purely a model problem." How do you respond?

> [!check]- Answer & Why  
> There are two kinds of failure here. **The origin is upstream:** the document was not delivered, so check whether it was parsed, chunked, and indexed, and whether retrieve should have returned it. **The catch also failed:** generate should have abstained, and verify should have rejected an unsupported claim.
>
> Fix both. Repairing only the model leaves the user without the right answer. Repairing only the search leaves the system ready to invent the next time evidence is missing. This differs from closed-book answering, where no stage supplies evidence at all.

### Retention Anchors

**Primitives**

- **Offline ingestion path:** parse → chunk → index, run when documents change.
- **Online query path:** retrieve → fuse → rerank → generate → verify, run per question.
- **Stage contract:** input, output, invariant.

**Causal edges**

- Chunking that separates values from headers → damaged evidence → wrong or unsupported answer.
- Missing or unused lexical search → higher risk of look-alike ID confusion.
- Permission filter applied late, or wrong labels in the index → restricted text reaches later stages.
- Missing evidence plus no abstention → confident ungrounded claim.

**Refuted misconceptions**

- "Every bad answer is the model's fault." Find the earliest stage with good input and broken output.
- "Dense search replaces lexical search." They fail in different ways.
- "Fixed-size splitting is a safe default." It can cut meaning apart.
- "Filtering after top-k is equivalent." It can lose permitted results and expose restricted text.

**One line to keep:** *Where you notice a failure is not necessarily where it began.*
