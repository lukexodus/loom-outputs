## Faithful, Correct, and Complete Differ

### Advance Organizer

Your pipeline can now find chunks, rank them, and place them in a prompt as labeled evidence. This unit answers the next question: **when an answer comes out, in what ways can it still be bad?**

"Good answer" hides several separate properties. If you treat them as one, you will fix the wrong stage, for example by rewriting the prompt when the real problem is an out-of-date index.

**Refreshers**

- **Chunk records (ch02.it06):** each chunk carries a stable ID, a document version, and the access-control list (ACL) and tenant inherited from its document.
- **Evidence prompt (ch08.it01):** the prompt separates instructions, ID-labeled evidence, and the question, and asks for a citation marker on each claim in a parseable format.

> [!question] Entry Prediction  
> An employee asks, in December 2026: *"What is the daily meal allowance on business trips, and what do I need to claim it?"*
>
> The prompt holds one chunk, ranked first:
>
> `[H-12]` *Employee Handbook, effective 1 January 2024:* "The daily meal allowance is $25. Claims require a travel order and official receipts."
>
> The model answers: *"The allowance is $25 per day. You need a travel order and official receipts. [H-12]"*
>
> The answer repeats the chunk accurately and cites it. **Is it necessarily right?** Commit to yes or no, with one reason.

> [!check]- Answer & Why  
> **No.** The answer reports the chunk accurately, but the chunk may no longer describe the rule in force. Suppose a finance memo raised the allowance to $40 in July 2026 and was never retrieved. Then the employee gets a neatly cited, wrong number. Accuracy to the chunk and accuracy about the world are two different comparisons.

### Intuition to Formalism

#### Concrete: one question, four answers

The company's documents actually contain two relevant chunks:

| ID | Document | Effective date (when the rule starts to apply) | Text |
| --- | --- | --- | --- |
| `H-12` | Employee Handbook | 1 Jan 2024 | Daily meal allowance is $25. Claims require a travel order and official receipts. |
| `M-07` | Finance Memo | 1 Jul 2026 | Daily meal allowance is $40. This replaces the amount in the Handbook. |

A full answer needs three items: **the amount**, **the travel order**, and **the receipts**.

| Answer | Chunks in prompt | What the model says |
| --- | --- | --- |
| A | `H-12` only | $25; travel order and receipts `[H-12]` |
| B | `H-12` only | $40; travel order and receipts `[H-12]` |
| C | both | $40 `[M-07]` |
| D | both | $40 since July 2026 `[M-07]`, replacing the Handbook's $25 `[H-12]` `[M-07]`; travel order and receipts `[H-12]` |

#### Representational: three separate comparisons

Each property compares the answer with a **different** thing.

```mermaid
flowchart TD
    Q["Question"] --> N["Items a full answer needs"]
    A["Answer"] -->|"FAITHFUL: supported by?"| E["Evidence in this prompt"]
    A -->|"CORRECT: matches?"| W["How things actually stand"]
    A -->|"COMPLETE: covers?"| N
    W -.->|"written down, sometimes late or wrongly"| E
```

Look at the dotted arrow. Evidence is a **copy** of reality, and a copy can lag behind or contain mistakes. That gap is why the first two comparisons can disagree.

#### Worked example: grading answer A

1. **List the needed items before judging the answer:** amount, travel order, receipts. Doing this first stops the answer from defining its own target.
2. **Faithful?** For each claim, find where the evidence says it. `H-12` states all three. **Yes.**
3. **Correct?** Compare with the source of truth (the authoritative record, here including the memo). The amount in force is $40, not $25. **No.**
4. **Complete?** All three items are addressed, so 3/3. **Yes.** Completeness asks whether an item is addressed. Whether its value is right belongs to step 3.

**Verdict: faithful but stale** (*stale* means it was once right and has since been replaced).

#### Worked example: grading answer C

1. **Needed items:** the same three.
2. **Faithful?** `M-07` says $40. **Yes.**
3. **Correct?** $40 is in force. **Yes.**
4. **Complete?** Only the amount appears: 1/3. **No.** The travel order and receipts were in the prompt, so the model left them out.

**Verdict: supported but incomplete.** The employee could travel without a travel order and have the claim rejected.

> [!question] Faded Example: grade answer B  
> Steps 1 is done: amount, travel order, receipts. The prompt held only `H-12`. Fill in faithful, correct, and complete for answer B, then name the verdict.

> [!check]- Answer & Why
>
> - **Faithful: No.** `H-12` says $25, so nothing supplied supports $40. One unsupported claim is enough to fail this check for the answer as a whole.
> - **Correct: Yes.** $40 is the amount in force.
> - **Complete: Yes.** All three items are addressed.
>
> **Verdict: true but unsupported.** The model was right by training memory or luck, and you cannot tell which. The `[H-12]` marker makes it worse, because a reader who opens that chunk finds a different number.

#### Abstract: the invariant rules

| Property | Rule | Compared against | Who can judge it |
| --- | --- | --- | --- |
| **Faithfulness to evidence** | Every claim is supported by the supplied evidence | The prompt's evidence blocks | Anyone holding the prompt and answer |
| **Correctness against reality** | Every claim matches how things actually stand, at the time asked about | The source of truth | Someone who has the authoritative record |
| **Completeness** | Every needed item is addressed | What the question requires | Someone who has listed those items |

The three are judged **independently**. Passing one tells you nothing certain about the others.

Faithful does not mean copied word for word. A rewording is fine, and so is a result the evidence forces, such as "3 days × $40 = $120". A plausible extra detail that the evidence never states is not.

### First-Principles Mechanism & Misconceptions

#### Why grounding cannot promise truth

A language model predicts next tokens from its prompt and its training. Supplying evidence pushes those predictions toward the evidence. Nothing in that process compares the evidence with the world. A grounded answer is true only when **all** of these hold:

- the evidence is right and current,
- the evidence is about the thing asked,
- the model reports it accurately.

> [!question] Predict  
> A colleague says: "We cite every claim from retrieved documents, so our answers are true." Give one way this fails even when the documents are all current.

> [!check]- Answer & Why  
> **Refute:** retrieval can deliver current text about the *wrong thing*. A user asks about form `TR-7`, and dense retrieval returns the chunk for look-alike `TR-17`. The model reports it faithfully. The answer is wrong for the question asked. A table row cut off from its header can do similar damage by leaving the model to guess what a number means.
>
> **Repair:** "Grounding lets me trace a claim to a source. Truth also depends on that source being current, relevant, and intact." For identifiers, this is why you keep BM25 with identifier-preserving tokenization beside dense search.

In **ch01.it01**, the confident hallucination had no evidence behind it. Grounding attacks that failure. A faithful, stale answer sounds just as confident, and its citation makes it look *more* trustworthy.

#### Why rank is not recency

> [!question] Predict  
> `H-12` and `M-07` are both retrieved. `H-12` ranks first in BM25 and first in dense search. `M-07` ranks third in BM25 and second in dense search. Using Reciprocal Rank Fusion with $k = 60$, which comes out on top? Does that make it the current one?

> [!check]- Answer & Why
>
> $$
> H\text{-}12: \frac{1}{61} + \frac{1}{61} \approx 0.0328 \qquad M\text{-}07: \frac{1}{63} + \frac{1}{62} \approx 0.0320
> $$
>
> **Refute:** the older `H-12` wins. The formula uses only rank positions. No date appears anywhere in it.
>
> **Repair:** BM25, dense similarity, and cross-encoder scores estimate how well text **matches the query**. Unless you deliberately add date handling, none of them knows which document is in force. An old handbook that repeats the question's wording can easily outrank a short new memo.

#### Conflicting or outdated sources

A **conflict** is two sources giving incompatible answers about the same subject, for the same **scope** (the people, places, or cases a statement covers). An **outdated** source is one that a later rule has replaced.

The rule: **do not silently pick one. Surface the disagreement and cite both.**

```mermaid
flowchart TD
    A["Two evidence blocks give different values"] --> B{"Same subject and same scope?"}
    B -->|"No"| C["Not a conflict: give each value with its scope"]
    B -->|"Yes"| D{"Does the evidence show one has replaced the other?"}
    D -->|"Yes"| E["Give the replacing value as current, mention the old one, cite both"]
    D -->|"No"| F["Give both with their dates, say it is unsettled, cite both"]
```

"Newer" alone does not show replacement. A later upload date may belong to a draft or to a scan of an old policy. A document version number orders versions of **one** document. It cannot rank a handbook against a memo.

For the model to do any of this, each evidence block must show what it needs:

```plaintext
[H-12 | Employee Handbook | effective 2024-01-01]
The daily meal allowance is $25. ...

[M-07 | Finance Memo | effective 2026-07-01]
The daily meal allowance is $40. This replaces the amount in the Handbook.
```

Add the effective date as metadata during ingestion, and put an instruction in the prompt to report disagreements with both IDs. The instruction makes that behavior more likely but does not guarantee it.

#### Which stage failed?

Find the gold evidence span for the **current** rule, then follow it through the per-stage trace.

| What the trace shows | Where to fix |
| --- | --- |
| New document missing from the index, or old version still served | Ingestion and freshness |
| Value or date separated from the text that gives it meaning | Chunking |
| Intact chunk absent from first-stage candidates | Recall |
| Found, but cut at the final cutoff or removed as a near-duplicate | Ranking and context assembly |
| Present in the prompt, then ignored or misreported | Generation |

Two versions of a rule may differ by a single number, so near-duplicate removal can delete exactly the chunk that would have revealed the conflict.

#### Boundary conditions

- **An omission can also make an answer incorrect.** If the rule is "$40, only for overnight trips" and the answer says "$40 per trip day," dropping the condition changes what is being claimed. Mark it incomplete **and** incorrect.
- **Judge within the asker's permissions.** If `M-07` is restricted from this user, it must not enter the prompt or the answer. The user may then receive the old $25. The fix is to correct the document's ACL or publish the rule where the user may read it, never to bypass the filter.
- **Filter during the search.** Removing restricted chunks after top-k can leave too few allowed chunks and cause incomplete answers, on top of exposing restricted text to earlier stages.

### Contrasting Cases

| Case | Evidence and answer | Faithful | Correct | Complete | Lesson |
| --- | --- | --- | --- | --- | --- |
| Look-alike form | Asked about `TR-7`; answer reports the `TR-17` deadline accurately | Yes | No | No | Faithful to the wrong document; the question about `TR-7` is still open |
| Lucky addition | Answer adds a true office location that no chunk mentions | No | Yes | Yes | Truth does not supply support |
| Half a list | Two requirements in evidence; answer gives one | Yes | Yes | No | True sentences can still leave the user stuck |

Now compare a real conflict with a look-alike that is not one.

|  | Evidence | Good answer |
| --- | --- | --- |
| **Conflict** | `P-1`: "Visitor passes last 1 day." `P-4`: "Visitor passes last 7 days." Same site, no dates | "The sources disagree: 1 day `[P-1]` versus 7 days `[P-4]`. Neither shows which is current." |
| **Not a conflict** | `P-1`: "Visitor passes last 1 day." `P-5`: "Contractor passes last 7 days." | "Visitor passes last 1 day `[P-1]`; contractor passes last 7 days `[P-5]`." |

In the second row the numbers differ because the **scopes** differ. Announcing a conflict there would confuse the reader.

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> Name what faithfulness, correctness, and completeness are each compared against. Then explain why a perfectly faithful answer can be false.

> [!check]- Answer & Why  
> Faithfulness is compared with the **evidence in the prompt**, correctness with **how things actually stand** (judged from the source of truth), and completeness with **what the question needs**. A faithful answer can be false because evidence is a copy that may be outdated, wrong, or about a different thing, and generation does not compare that copy with the world.

> [!question] 2. Discrimination  
> The prompt holds `[L-1]`: "Leave requests must be filed 5 working days ahead and need the supervisor's signature." A user asks how to file leave. Grade each case.
>
> - **(i)** Rule unchanged. Answer: "File 5 working days ahead `[L-1]`."
> - **(ii)** Rule unchanged, and approval really takes 2 days. Answer: "File 5 working days ahead with your supervisor's signature `[L-1]`. Approval takes 2 days `[L-1]`."
> - **(iii)** The rule is now 3 days. Answer: "File 5 working days ahead with your supervisor's signature `[L-1]`."

> [!check]- Answer & Why
>
> - **(i) Supported but incomplete.** Faithful and correct, but the signature is missing.
> - **(ii) True but unsupported.** The approval time is correct, yet `L-1` never states it. The citation does not change that.
> - **(iii) Faithful but stale.** It reports `L-1` fully and accurately, but `L-1` has been replaced.

> [!question] 3. Novel transfer  
> A technician asks for the maximum load of hoist `HX-4`. First-stage candidates include:
>
> - `MAN-3` (2019): "Maximum load of hoist HX-4 is 500 kg."
> - `BUL-9` (2026): "Maximum load of hoist HX-4 is 400 kg."
>
> Near-duplicate removal drops `BUL-9`. The answer is "500 kg `[MAN-3]`," and 400 kg is the real current limit. Grade the answer, name the failing stage, and write what the answer should say once both chunks reach the prompt.

> [!check]- Answer & Why  
> **Grade:** faithful, incorrect, complete for the one item asked.
>
> **Stage:** context assembly. Retrieval found the right chunk, then deduplication removed it. Chunks with different values or dates must not be collapsed as duplicates. Changing the generation prompt cannot recover text the model never received.
>
> **Answer:** "The sources disagree: the 2019 manual gives 500 kg `[MAN-3]`; a 2026 bulletin gives 400 kg `[BUL-9]`. Neither states that it replaces the other. Confirm the rating before lifting."
>
> **Why not simply say 400 kg is current?** Nothing shown states replacement. A later date is a clue worth reporting, not proof. The system should show it and let the discrepancy be resolved at the source.

> [!question] 4. Spiral link  
> How does a faithful-but-stale answer differ from the confident hallucination of ch01.it01? Which fields from ch02.it06 chunk records help with staleness, and what can they not tell you?

> [!check]- Answer & Why  
> A hallucination of that kind has **no supporting evidence**. A stale answer has real evidence that **no longer holds**, so checking it against its source alone would not expose the problem.
>
> The **stable ID** lets you trace the answer to its chunk, and the **document version** lets you detect that an older version of the same document is still indexed. Neither says whether a **different** document has replaced it. That needs extra information, such as effective dates and explicit replacement statements. Inherited ACLs control who may see a source, not whether it is current.

### Retention Anchors

**Primitives**

- **Faithful:** supported by the supplied evidence.
- **Correct:** matches how things actually stand.
- **Complete:** covers every item the question needs.
- **Conflict:** same subject, same scope, incompatible answers.

**Causal edges**

- Evidence lags or errs → a faithful answer can be false.
- Model draws on training memory → a true claim can be unsupported.
- Needed text lost or skipped → an answer can be incomplete.
- Ranking measures query match → the top chunk may be the old one.
- Deduplication removes a differing version → the conflict becomes invisible.

**Refuted misconceptions**

- ~~A grounded answer is necessarily true.~~ Grounding ties claims to sources, and sources can be stale or off-target.
- ~~The top-ranked chunk is the most current one.~~ Rank reflects relevance signals. Currency needs its own evidence.
