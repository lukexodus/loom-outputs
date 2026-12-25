## Abstention When Evidence Is Insufficient

> **[Inference] This label covers the whole unit.** The company, documents and numbers are invented teaching examples. The design rules are engineering reasoning rather than a published standard, so test them on your own system.

### Advance Organizer

**Where you are.** Your pipeline can retrieve permitted chunks, build a prompt, and demand citations. This unit covers what it should say when those chunks **do not contain what was asked**.

**The problem it solves.** Search returns the *nearest* chunks even when none is *relevant*. You therefore usually have some text to put in the prompt, whether or not it answers the question.

**What you need first:**

- **How Post-Filtering Leaks (ch07.it03):** if you search everything, take the top k, and only then remove forbidden chunks, restricted documents still affect what the user gets.
- **Faithful, Correct, and Complete Differ (ch08.it02):** *faithful* means supported by the evidence, *correct* means true in reality, and *complete* means covering everything asked.

**New words:**

- To **abstain** is to say you cannot answer from the available evidence, without guessing.
- The **permitted context** is the set of chunks in this request's prompt that this user is allowed to read.

The next unit (ch08.it06) asks how strict the abstention decision should be.

> [!question] Entry Prediction  
> Maria works in support. She asks, "Is a price increase planned?" The only document saying yes is readable by finance staff alone. Which reply should she get?
>
> - A. "You don't have access to the finance document about this."
> - B. "No price increase is planned."
> - C. "I couldn't find information that answers this in the documents available to you."
> - D. "Yes, but I can't share details."

> [!check]- Answer & Why  
> **C.** A reveals that a finance document on this topic exists. D reveals the restricted fact itself. B states something no permitted evidence supports, and here it is also false. C reports only what Maria's own search can support.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one user, three documents

Maria belongs to the groups `staff` and `support`.

| ID | Who may read | Content |
| --- | --- | --- |
| D1 | staff | Refund policy v3: annual plans can be refunded within 30 days of purchase. |
| D2 | support | Error E-4021: payment gateway timeout. Retry after 5 minutes. |
| D3 | finance | Refunds above $500 need CFO approval. Prices rise 12% in March. |

An **ask** is one separate thing the question requests. One question can hold several.

| Maria's question | Supported by D1 or D2? | Response |
| --- | --- | --- |
| "How long is the annual-plan refund window?" | The one ask: yes (D1) | **Answer:** 30 days [D1] |
| "How long is that window, and who approves refunds above $500?" | First: yes. Second: no | **Partial answer:** 30 days [D1], and say the approver was not found |
| "What does error E-4012 mean?" | No. D2 is about E-40**21** | **Abstain** |

The third row is the look-alike identifier trap. D2 looks very close to the question, but it is about a different code.

#### Representational: the decision path

```mermaid
flowchart TD
    Q["Question"] --> R["Search only what this user may read"]
    U["Verified user and groups"] --> R
    R --> C["Permitted context"]
    C --> S["Split question into asks and check support for each"]
    S --> D{"Which asks are supported?"}
    D -->|"All"| A["Answer with citations"]
    D -->|"Some"| P["Partial: cite covered asks, name uncovered asks"]
    D -->|"None"| N["Abstain with a fixed sentence"]
```

#### Abstract: the rule

Let $A$ be the set of asks in the question. Let $S$ be the asks in $A$ that some chunk in the permitted context supports.

| Condition | Plain words | Response |
| --- | --- | --- |
| $S = A$ (with at least one ask) | everything is supported | answer |
| $S$ is non-empty but smaller than $A$ | something is supported | partial answer |
| $S$ is empty | nothing is supported | abstain |

**Supports** means the chunk states the needed fact about the *same* thing, with the same identifier, version and conditions. Sharing a topic is not enough.

> [!question] Checkpoint  
> The context says, "Enterprise customers get phone support." The user asks, "Do Basic customers get phone support?" What is the response?

> [!check]- Answer & Why  
> **Abstain.** The sentence says Enterprise customers get it. It does not say that *only* they get it, so it settles nothing about Basic. The reply may report the Enterprise fact with a citation, provided it says plainly that this does not answer the Basic question.

### First-Principles Mechanism & Misconceptions

#### Why the response step needs its own rule

Top-k search sorts chunks and keeps the first k. Sorting always produces a first place, even when every candidate is useless.

[Inference, based on observed patterns of language model behavior] Given related but insufficient text, a model often writes a fluent answer anyway. An instruction to abstain reduces this but does not guarantee it.

#### Unanswerable query cases

A query is **unanswerable for this request** when the permitted context supports none of its asks. The causes differ, even when the reply is the same.

| Cause | Example | What the engineer should do |
| --- | --- | --- |
| Not in the corpus | Nobody ever wrote it down | Add a source, if one should exist |
| Not permitted | The fact is only in D3 | Nothing, if the permission is intended |
| Exact identifier missed | Dense search returns E-4012's look-alikes | Check lexical (BM25) retrieval and its tokenizer |
| Evidence damaged | A fixed-size split cuts table values from their headers | Fix chunking |
| Evidence ranked out | The right chunk falls below the final cutoff | Check candidate depth, fusion and reranking |
| Near miss only | Only an outdated or other-region policy is retrieved | Check versions and metadata, then retrieval |

The pipeline failures in this table are why dense search does not replace BM25, and why fixed-size splitting is not a safe default.

#### Separate the generator's decision from retrieval's success

| Where is the evidence? | System response | Verdict |
| --- | --- | --- |
| In the permitted context | Answers from it | Working |
| In the permitted context | Abstains | Generation problem |
| Permitted in the corpus, missing from context | Abstains | Right response for this context, but retrieval failed |
| Permitted in the corpus, missing from context | Answers anyway | Retrieval and generation both failed |
| No permitted document has it | Abstains | Working |
| No permitted document has it | Answers anyway | Generation problem (ungrounded claim) |

#### Misconception 1: "Abstaining is always a system failure"

**Predict.** A system is built never to abstain. What does it say about E-4012?

**Refute.** It must report E-4021's meaning or invent one. Maria might then follow the wrong repair steps.

**Repair.** Abstention is a correct output when support is missing. It can still *point to* a retrieval failure, so record the cause in your trace and keep restricted text out of that trace.

#### Refusals that reveal nothing restricted

Use a two-worlds test. In world 1, the restricted documents exist. In world 2, they were never written. **The user should not be able to tell which world they are in.**

$$
\text{information in } R(q, u, D) = \text{information in } R(q, u, V_u)
$$

Here $R$ is the response, $q$ the question, $u$ the user, $D$ the whole corpus, and $V_u$ only the documents $u$ may read. Wording may vary between runs, but what the user can learn should not.

#### Misconception 2: "Saying that a restricted file exists reveals nothing"

**Predict.** An employee asks about layoffs and reads, "You lack access to *March Restructuring Plan*." What did they learn?

**Refute.** They learned that a plan exists, its subject and its likely timing, without reading a word of its contents. By asking many questions, they could map other hidden topics.

**Repair.** Make the reply depend only on the question and the permitted context.

| Reply | Problem | Safe? |
| --- | --- | --- |
| "You lack permission to view the finance memo." | Reveals existence and topic | No |
| "3 matching results are hidden." | Reveals a count | No |
| "There is no such document." | Unsupported claim, possibly false | No |
| "I couldn't find information that answers this in the documents available to you." | Same sentence for every full abstention | Yes |

The phrase "available to you" is safe because it appears every time. A fixed sentence does not signal whether anything is hidden.

[Inference] If your organization deliberately lets some users see restricted *titles* so they can request access, record that as its own permission. Do not let the model decide it.

#### Worked example

Maria asks: "A customer bought an annual plan 10 days ago. Can they get a refund, and are prices changing next month?"

| Step | What you do | Why |
| --- | --- | --- |
| 1. Retrieve | Filter *during* search, so only D1 and D2 are eligible | D3 cannot enter the prompt or take a top-k slot |
| 2. Split | Ask a: refund eligibility. Ask b: price change | One supported ask must not carry an unsupported one |
| 3. Check support | a: D1 gives 30 days, and 10 is within 30. b: nothing | Each ask needs its own evidence |
| 4. Choose | Partial answer | $S$ holds a but not b |
| 5. Word it | See below | Name the gap using Maria's words, not a hidden document's |

> Yes. Annual plans can be refunded within 30 days of purchase, and 10 days is within that window [D1]. I couldn't find information about a price change next month in the documents available to you.

In code, with no framework:

```python
ABSTAIN = ("I couldn't find information that answers this "
           "in the documents available to you.")

def compose(asks, findings):
    """asks: strings taken from the user's question.
    findings: ask -> (sentence, chunk_id), holding ONLY asks already
    judged supported by this request's permitted context."""
    covered = [f"{findings[a][0]} [{findings[a][1]}]"
               for a in asks if a in findings]
    missing = [a for a in asks if a not in findings]
    if not covered:
        return "abstain", ABSTAIN
    if missing:
        note = (" Not found in the documents available to you: "
                + "; ".join(missing) + ".")
        return "partial", " ".join(covered) + note
    return "answer", " ".join(covered)
```

This function only assembles the reply. Judging support still needs the citation and support checks you already know.

#### Faded example: your turn

> [!question] Complete steps 3 to 5  
> Maria asks: "What is the refund window for a **monthly** plan, and how long should we wait before retrying after E-4021?"
>
> 1. Retrieve: D1 and D2 are in the permitted context.
> 2. Split: (a) monthly-plan refund window; (b) E-4021 retry wait.
> 3. Check support: ___
> 4. Choose: ___
> 5. Word it: ___

> [!check]- Answer & Why  
> 3. (a) is **not supported**, because D1 covers annual plans only. (b) is supported by D2.  
> 4. **Partial answer.**  
> 5. "After E-4021, retry after 5 minutes [D2]. I couldn't find the refund window for monthly plans in the documents available to you."
>
> Reusing "30 days" would attach a real number to the wrong plan. A citation to D1 would not make that claim supported.

### Contrasting Cases

| Case | Permitted context | Good response | Why |
| --- | --- | --- | --- |
| **Conflict** | One policy says 30 days, another says 14, and neither is marked current | Answer by reporting both, with citations, and say they conflict | There is evidence, but it does not settle one value |
| **Wrong premise** | User asks the amount of the cancellation fee; the policy says there is no fee | Answer: there is no fee, with a citation | Evidence that corrects a premise is support |
| **Near miss** | User asks about E-4012; only E-4021 is present | Abstain; optionally say a *different* code, E-4021, is documented [D2] | The pointer uses permitted text and is clearly labeled |
| **Non-example** | Nothing on the refund window | "I'm not certain, but it's probably 30 days." | This is a guess with a disclaimer, **not** an abstention |

### Exit Check (Unassisted Production)

Answer each before opening its block.

> [!question] 1. Mechanism recall  
> Why does a non-empty retrieved context not show that a question is answerable?

> [!check]- Answer & Why  
> Top-k search returns the highest-ranked chunks relative to the others. Being nearest does not make a chunk relevant, and being relevant to the topic does not mean it states the requested fact.

> [!question] 2. Discrimination  
> Answer, partial, or abstain?
>
> - (i) Asked: warranty length for model X200. Context: warranty length for model X2000.
> - (ii) Asked: warranty length and start date for X200. Context: "X200 warranty: 2 years."
> - (iii) Asked: does X200 have a 1-year warranty? Context: "X200 warranty: 2 years."

> [!check]- Answer & Why  
> (i) **Abstain:** it is a different model. (ii) **Partial:** the length is supported, the start date is not. (iii) **Answer:** no, it is 2 years. The evidence directly corrects the premise.

> [!question] 3. Novel transfer  
> A lawyer asks, "What is the notice period in the Orion contract, and has Orion disputed an invoice?" She may read the contract, which says 60 days (chunk C7). The dispute is recorded only in a file she cannot read. Write the reply.

> [!check]- Answer & Why  
> "The notice period is 60 days [C7]. I couldn't find information about an Orion invoice dispute in the documents available to you."
>
> It answers the supported ask. It neither denies the dispute nor hints at the hidden file. The reply would read the same if that file did not exist.

> [!question] 4. Spiral link: post-filtering (ch07.it03)  
> k = 3. Three restricted chunks rank 1 to 3. A permitted chunk with the answer ranks 4th. The system post-filters and then abstains, using the safe fixed sentence. Does anything still leak? What is the fix?

> [!check]- Answer & Why  
> **Yes, potentially.** The restricted chunks fill all three slots, and filtering leaves nothing. In a world without them, the permitted chunk would rank 1st and the user would get an answer. The *decision to abstain* therefore depends on restricted documents, however neutral the wording is. It also loses recall.
>
> **Fix:** apply the authorization predicate during retrieval, in both the BM25 path and the dense path. Then test with canary documents that adding restricted material does not change the permitted context:
>
> 
>
```python
assert context_ids(q, user, full_corpus) == context_ids(q, user, permitted_only)
```
>
> A mismatch needs investigating. Besides post-filtering, corpus-wide term statistics or a shared approximate index can change which permitted chunks come back. Passing this check does not rule out timing side channels.

### Retention Anchors

**Primitives**

- **Ask:** one thing the question requests.
- **Support:** the permitted context states that fact about the right thing.
- **Three responses:** answer (all asks), partial (some), abstain (none).

**Causal edges**

- Top-k always ranks something first → a filled context can still lack evidence.
- Support is judged per ask → one citation cannot cover the whole question.
- Reply varies with hidden documents → the user can learn about them.
- Post-filtering crowds out permitted chunks → even a neutral abstention can leak.

**Refuted misconceptions**

- ~~Abstaining is always a system failure.~~ It is correct when support is missing, though it may expose a retrieval failure to fix.
- ~~Saying a restricted file exists reveals nothing.~~ Existence, topic and count are all information.
