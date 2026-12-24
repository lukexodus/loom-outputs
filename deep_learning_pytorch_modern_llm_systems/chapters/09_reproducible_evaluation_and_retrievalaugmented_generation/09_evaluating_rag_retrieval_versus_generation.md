## Evaluating RAG: Retrieval Versus Generation

### Advance Organizer

**Where you are.** You can assemble a system that uses **RAG** (retrieval-augmented generation: look up text first, then let a language model answer using it). This unit is about finding *which part* broke when it answers badly.

**Prerequisite refreshers**

- **ch09.it08:** A grounded RAG pipeline splits documents into passages, retrieves some for a question, packs them into a token budget, and asks the model to answer from them with citations or abstain.
- **ch09.it05:** Error analysis reads individual failures, groups them into slices, and checks whether the evaluation itself can be trusted.

**Terms used here**

| Term | Plain meaning |
| --- | --- |
| Retriever | The part that picks passages for a question |
| Generator | The language model that writes the answer |
| Context | The passages that actually reach the model, after the budget cut |
| Gold passage | A passage a human marked as containing the correct answer |
| Reference answer | The answer your evaluation set treats as correct |
| Ablation | Remove or replace one part, rerun, and see what changes |
| Oracle | A perfect stand-in; here, the gold passage chosen by hand instead of by the retriever |

**Problem solved.** A score such as "60% correct" tells you how often the system fails, but not what to repair.

> [!question] Entry Prediction  
> A library help bot is asked: "How many days can an undergraduate keep a borrowed laptop?" It answers **14 days**. The reference answer is **3 days**. Which part do you fix?
>
> (A) the retriever (B) the generator (C) the reference answer (D) you cannot tell yet
>
> Commit to a letter, then name **one extra run** you would make.

> [!check]- Answer & Why  
> **(D).** The wrong final answer is consistent with all of A, B and C. The retriever may have missed the right passage, the model may have misread a right passage, or "3 days" may be outdated.
>
> A useful extra run hands the model the correct passage yourself. If it now answers correctly, the generator *can* do the task when given good evidence, so you next check whether retrieval supplied that evidence. You must also confirm that "3 days" is really correct.

### Concrete-to-Abstract Model

**The concrete case**

The corpus has three passages:

| ID | Text |
| --- | --- |
| D1 | "First-degree students: loaner computers are due back after 3 days." |
| D2 | "Graduate students may keep a borrowed laptop for 14 days." |
| D3 | "Any student may keep a borrowed book for 21 days." |

The retriever keeps the top two and returns D2 and D3. D1 is the gold passage, but it says "first-degree students" and "loaner computers" where the question says "undergraduate" and "laptop". A word-matching scorer such as BM25 can easily miss it.

**The structure: where you can intervene**

```mermaid
flowchart LR
    Q[Question] --> R[Retriever and context assembly]
    C[(Corpus)] --> R
    R -->|normal run| G[Generator]
    O[Gold passage picked by hand] -->|oracle-context run| G
    Q -->|no-context run| G
    G --> A[Answer]
    A --> S{Matches reference?}
    H[Human audit of reference and source] --> S
```

**Three runs, one question**

| Run | What the model receives | What it tests |
| --- | --- | --- |
| Normal RAG | Question + retrieved context | The whole system |
| **No-context ablation** | Question only | What the model says without any lookup |
| **Oracle-context ablation** | Question + gold passage | What the generator does with correct evidence |

Keep the model, scorer and decoding settings the same in all runs. Use greedy decoding (always take the highest-scoring next token) so that sampling randomness is less likely to explain a difference.

The oracle run uses the same prompt as the normal run and changes only the passages. The no-context run must also drop the "answer only from the sources" instruction, or the model may simply abstain. It therefore changes two things, so treat it as a reference point rather than a clean one-part swap.

**The invariant**

> Change the input to one stage while holding the rest fixed. A change in the outcome is then evidence about the stage you changed.

**Failure attribution by stage**

**Failure attribution by stage** means assigning each bad result to the place that prevented a correct one. Ask these questions in order:

| Order | Question | If the answer points to a fault |
| --- | --- | --- |
| 1 | Is the reference answer right? | **reference** |
| 2 | (For a wrong answer) Does the corpus contain a correct passage? | **source** |
| 3 | Does the oracle run succeed? If not, was the gold passage also missing from context? | **generation**, or **retrieval+generation** |
| 4 | Oracle succeeds: was the gold passage in context? | No: **retrieval**. Yes: **generation** |

The order matters. A wrong reference makes every later "correct" or "wrong" label meaningless. A wrong source would make a model that copies it faithfully look like a failing generator.

"Retrieval" here covers everything that decides what reaches the model: splitting into passages, ranking, and the token-budget cut.

**Faithfulness to evidence**

**Faithfulness to evidence** asks a different question: *is each claim in the answer supported by the context the model was given?*

A **claim** is one short statement that can be checked on its own.

$$
\text{faithfulness}=\frac{\text{claims supported by the context}}{\text{all claims in the answer}}
$$

A human judges support, or a model grader that you have validated against human judgments. An abstention ("I don't know") makes no factual claim, so record it separately instead of dividing by zero.

Faithfulness and correctness are independent:

|  | Correct | Wrong |
| --- | --- | --- |
| **Faithful** | The goal | The source is wrong, or a true passage about something else was repeated accurately |
| **Unfaithful** | Right from the model's memory or a guess | Invented or misread |

### Worked -> Faded Practice + Misconception Repair

**Example: the laptop question traced**

The outputs below are illustrative, written to show the reasoning.

**Step 1: Normal run.** Context is D2, D3. The model answers: "An undergraduate may keep a laptop for 14 days [D2]. Books may be kept for 21 days [D3]."  
*Why record the context IDs?* Without them you cannot later tell whether the model ever saw D1.

**Step 2: Audit the yardstick.** A person checks the current library policy: 3 days is right, and D1 states it.  
*Why first?* This rules out the reference and source faults.

**Step 3: No-context run.** The model answers "7 days". Wrong.  
*Why run it?* It shows the model does not already answer this correctly on its own.

**Step 4: Oracle run.** Context is D1 only. The model answers "3 days [D1]". Correct.  
*Why does this matter?* The generator can connect "first-degree students" to "undergraduate" when D1 is in front of it.

**Step 5: Attribute.** The oracle run succeeds and D1 was absent from the normal context, so the fault is **retrieval**.

**Step 6: Score faithfulness separately.**

- "Undergraduate, laptop, 14 days [D2]" is **not** supported, because D2 is about graduate students.
- "Books, 21 days [D3]" is supported.

Faithfulness is $1/2=0.5$. A citation is only a pointer; you still have to check that the cited text says what the answer says.

This also exposes a second weakness: without D1, the model should have abstained on the laptop question. The *main* attribution stays retrieval, since fixing it gets the right answer here, but log the failure to abstain as well.

**Example: the three runs in code**

The model is replaced by scripted outputs, so this runs anywhere. In a real system, `generate` would call your model.

```python
def correct(answer, reference):
    return answer.strip().lower() == reference.strip().lower()

# Stand-in model: the short answer it gives for each context
SCRIPT = {None: "7 days", ("D2", "D3"): "14 days", ("D1",): "3 days"}

def generate(question, passage_ids):
    key = None if passage_ids is None else tuple(passage_ids)
    return SCRIPT[key]

def run_three(question, context_ids, gold_id, reference):
    arms = {"rag": context_ids, "none": None, "oracle": [gold_id]}
    return {name: correct(generate(question, ids), reference)
            for name, ids in arms.items()}

result = run_three("How long can an undergraduate keep a laptop?",
                   ["D2", "D3"], "D1", "3 days")
assert result == {"rag": False, "none": False, "oracle": True}
```

**Faded practice 1: diagnose by hand**

> [!question] Same question, new retriever  
> The retriever now returns D1 **and** D2. The model still answers "14 days". The oracle run (D1 only) answers "3 days". The reference and source are unchanged.
>
> 1. Which stage gets the blame?
> 2. Is the claim "an undergraduate may keep a laptop for 14 days" supported?

> [!check]- Answer & Why
>
> 1. **Generation.** The gold passage reached the model, and the model succeeds when D1 is alone. It failed when a similar, competing passage was also present. The oracle run alone does not show this: you need to check the normal run's context too.
> 2. **No.** D2 gives 14 days to *graduate* students. The words appear in the context, but the statement about undergraduates does not follow from it.
>
> Possible repairs include clearer labels on passages or less competing text in context. Test each by rerunning; neither is guaranteed to work.

**Faded practice 2: complete the attribution function**

> [!question] Fill the three blanks
>
> 
>
```python
def attribute(reference_ok, source_ok, gold_in_context,
              rag_ok, oracle_ok):
    if not reference_ok:
        return "reference"
    if rag_ok:
        return "pass"
    if not source_ok:
        return "source"
    if not oracle_ok:
        return "generation" if ______ else "retrieval+generation"
    if ______:
        return "retrieval"
    return ______
```

> [!check]- Answer & Why
>
> 
>
```python
def attribute(reference_ok, source_ok, gold_in_context,
              rag_ok, oracle_ok):
    if not reference_ok:
        return "reference"
    if rag_ok:
        return "pass"
    if not source_ok:
        return "source"
    if not oracle_ok:
        return "generation" if gold_in_context else "retrieval+generation"
    if not gold_in_context:
        return "retrieval"
    return "generation"

assert attribute(True, True, False, False, True) == "retrieval"
assert attribute(True, True, True, False, True) == "generation"
assert attribute(True, True, True, False, False) == "generation"
assert attribute(True, True, False, False, False) == "retrieval+generation"
assert attribute(True, False, True, False, False) == "source"
assert attribute(False, True, True, False, False) == "reference"
assert attribute(True, True, True, True, True) == "pass"
```
>
> - **First blank:** if the oracle run fails, the generator has a fault. If the gold passage was also missing, retrieval has one too.
> - **Second blank:** good evidence works, but it never arrived.
> - **Third blank:** good evidence works alone and did arrive, yet the normal run failed.
>
> The no-context result is deliberately not an input. It helps you interpret what retrieval contributes, but it does not locate the fault.

**Reading the no-context result**

| No-context | Normal RAG | What you can say |
| --- | --- | --- |
| Wrong | Right | The supplied context likely helped |
| Right | Right | **Cannot tell** whether the context was used |
| Right | Wrong | Adding context (or the grounded prompt) hurt |
| Wrong | Wrong | Look at the oracle run and the audits |

**Misconception 1: "A correct answer proves the system used the retrieved evidence"**

Suppose the bot answers "21 days" for a book loan, with citation [D3]. The no-context run *also* says "21 days". The model may have read D3, or it may have given a common loan period from memory.

To probe this, edit the supplied passage in a test copy so it says **28 days**, and rerun. This is an oracle-context run with deliberately altered evidence.

- If the answer becomes 28, the context influenced it. It is faithful to the edited text, even though the real policy says 21.
- If it stays 21, the model did not follow the evidence on this example.

**Misconception 2: "Every wrong answer is a model problem"**

Here is an illustrative tally from 100 questions with 40 marked wrong:

| Attribution | Count | Share of 40 | First repair to try |
| --- | --- | --- | --- |
| retrieval | 22 | 55% | Passage splitting, ranking, budget |
| generation | 9 | 22.5% | Prompt, context layout, model |
| reference | 6 | 15% | Correct the evaluation set |
| source | 3 | 7.5% | Correct the corpus |

Fine-tuning the model first would aim at under a quarter of these.

The six reference faults are measurement faults. If all six answers prove correct on rescoring, accuracy moves from $0.60$ to $0.66$ with no change to the system. Save the fixed set as a new version and rescore every system you compare. Audit some passing answers too, since a wrong reference can also reward a wrong answer.

These shares are estimates from a sample. Bootstrapping the 40 failures (resample them with replacement and recompute) gives a 95% interval for the retrieval share of roughly 40% to 70%. Say "about half", not "exactly 55%".

**Boundary conditions**

- **The gold passage must be sufficient.** If a careful person could not answer from the oracle context alone, fix the labels or the passage splitting before blaming the model.
- **Some questions need several passages.** The oracle context must include all of them, and "gold in context" means all arrived.
- **One run is one observation.** If generation is random, repeat runs and compare rates.
- **Faithful is not the same as true.** An accurate quotation of a wrong policy is still wrong.

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> A teammate says: "The oracle run is correct, so our generator is fine and every remaining failure is retrieval." Explain what is wrong with this, using the three runs.

> [!check]- Answer & Why  
> The oracle run shows the generator succeeds with **clean, correct evidence**. The real system may give it the gold passage *along with* competing passages. If the gold passage is in the normal context and the answer is still wrong, the failure is in generation. One oracle success also covers only that question, and says nothing about whether the reference or source was audited.

> [!question] New setting: a software documentation bot  
> Question: "What is the default request timeout?" The current product uses **60 seconds**, and the reference says 60. The corpus has:
>
> - P2 (old version 1 page): "The default timeout is 30 seconds."
> - P7 (current page): "Unless configured, a request is abandoned after 60 seconds."
>
| Run | Context | Answer |
| --- | --- | --- |
| Normal RAG | P2 | 30 seconds [P2] |
| No-context | none | 30 seconds |
| Oracle | P7 | 60 seconds |
>
> 1. Is the normal answer faithful? Is it correct?
> 2. Attribute the failure.
> 3. Two runs agree on 30. Does that confirm it?
> 4. How does your attribution change if P7 does not exist in the corpus?
>
> Write your answers before opening the key.

> [!check]- Answer & Why
>
> 1. **Faithful, but wrong.** P2 supports the claim, but P2 describes an old version.
> 2. **Retrieval.** A correct passage exists, the oracle run succeeds with it, and it was missing from context.
> 3. **No.** The model's stored knowledge and the retrieved page can both be outdated. Agreement is not an audit against the current product.
> 4. **Source.** No ranking change can retrieve a page that is not there. Add the current documentation and mark or remove the outdated page.
>
> Changing the generator is not the first repair here: it reported what it was shown.

### Retention Anchors

**Key Points**

- **Three runs:** normal RAG, no-context, oracle-context.
- **Attribution order:** reference, then source, then oracle result, then whether gold reached the context.
- **Two separate measurements:** correctness compares with the reference; faithfulness compares with the supplied context.

**Causal edges**

- Gold missing from context + oracle succeeds → retrieval fault.
- Gold present + answer wrong → generation fault (given a sound reference and source).
- Oracle fails → generation fault, plus retrieval fault if gold was also missing.
- Wrong source + faithful model → confidently cited wrong answer.

**Boundary conditions**

- A correct answer does not show that evidence was used.
- An oracle result is only as good as the gold labels.
- Faithful does not mean true.

**Next Steps**

In ch09.it10, the capstone, you will build the system and its evaluation report unaided. Before moving on, take ten failures from your own pipeline, save each one's context IDs, run the two ablations, and attribute each failure by hand before letting the function do it.
