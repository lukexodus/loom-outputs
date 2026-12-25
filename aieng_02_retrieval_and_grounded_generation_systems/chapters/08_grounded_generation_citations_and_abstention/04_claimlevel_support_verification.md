## Claim-Level Support Verification

### Advance Organizer

**Where you are.** Your pipeline now retrieves authorized chunks, builds a prompt from them, and gets back an answer with citation markers.

**Two refreshers:**

- A **faithful** answer says only what the supplied evidence supports, a **correct** answer matches reality, and a **complete** answer covers everything the question asked.
- **Mechanical citation checks** use plain code to confirm that each cited ID was in this request's context, that quotes and numbers appear in the cited text, and that no claim is left uncited.

**The problem.** Those checks can all pass while the cited text still does not say what the answer says. Deciding that requires reading for meaning. In this unit you give that reading task to a second model call, and then measure how often that second call gets it wrong.

Three terms come first:

- A **claim** is a statement in the answer that could be true or false.
- A **verifier** is the second model call that checks a claim.
- A **hand label** is the verdict a person writes after reading the same material.

> [!question] Entry Prediction  
> The model was given this chunk under the ID `C7`:
>
> > **Refund policy > Annual plans.** Annual plans may be refunded in full within 30 days of purchase. After 30 days, no refund is issued.
>
> It answered: *"Annual plans can be refunded in full within 30 days of purchase, and the same applies to monthly plans [C7]."*
>
> Which mechanical check catches the problem: the cited-ID check, number matching, uncited-claim detection, or none of them? If you asked a model for **one** yes/no verdict on the whole sentence, what would be awkward about that?

> [!check]- Answer & Why  
> **None of them.** `C7` was in the context, "30" appears in `C7`, and the sentence carries a citation. The invented part (monthly plans) adds no new number or quotation for code to match.
>
> A single verdict is awkward because the sentence is **half supported**. "Yes" hides the invention, and "no" throws suspicion on the true half without telling you which part failed.

### Concrete-to-Abstract Model

#### The concrete case

This is the **confident hallucination** from Chapter 1 in a harder-to-spot form. The statement about monthly plans is fluent and specific, and it now has a real citation beside it. A reader is likely to trust it *more* because of the marker.

The repair takes two moves. First, break the sentence into its separate facts:

| # | Claim | Cites | Hand label |
| --- | --- | --- | --- |
| 1 | Annual plans can be refunded in full within 30 days of purchase. | C7 | SUPPORTED |
| 2 | Monthly plans can be refunded in full within 30 days of purchase. | C7 | NOT_SUPPORTED |

Second, check each row against the text of `C7` and nothing else.

#### Idea 1: Atomic claims

An **atomic claim** is one fact that can receive one verdict. ("Atomic" means you do not need to split it further.) A good atomic claim:

- **States one fact.** "A and B" usually becomes two claims.
- **Stands alone.** "The same applies to monthly plans" is rewritten so it makes sense without the sentence before it.
- **Keeps its conditions.** Do not split "refunded within 30 days" into "can be refunded" and "within 30 days". The limit is part of the fact, just as a column header is part of a table value.
- **Keeps the citation markers** of the sentence it came from.

#### Idea 2: Support check against cited text only

The verifier receives **the claim and the text of the chunks that claim cites**. It does not receive the other retrieved chunks or the rest of the answer, and it is told not to use outside knowledge.

The reason is that you are asking a narrow question: *does the cited text back this claim?*

- If you pass **all retrieved chunks**, a claim that cites the wrong chunk can pass because some other chunk supports it. The broken citation stays hidden.
- If you let it use **general knowledge**, a claim that sounds true can pass with no support in your documents.

#### The structure

```mermaid
flowchart TD
    A["Answer with citation markers"] --> B["Split into atomic claims, keep markers"]
    B --> C{"Mechanical checks pass for this claim?"}
    C -- "No" --> D["Record the failure, no model call"]
    C -- "Yes" --> E["Look up only the cited chunks by ID"]
    E --> F["Verifier call: rules + cited text + one claim"]
    F --> G["SUPPORTED, NOT_SUPPORTED, or NO_VERDICT"]
    G --> H["Compare with hand labels on a sample"]
    H --> I["Count verifier errors in each direction"]
```

The cheap code checks run first, so you spend model calls only on questions code cannot settle.

#### The stage contract

| Part | Content |
| --- | --- |
| Input | The answer, plus the ID-to-text map used to build this request's prompt |
| Output | One record per claim: claim, cited IDs, verdict |
| **Invariant** | **Every claim gets its own verdict, decided from exactly the text it cites** |

Because the text comes from this request's authorized context, verification gives no reason to fetch anything new. The verifier is still one more stage that handles chunk text, so its logs and traces must follow the same access rules as the rest of the pipeline.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: build the check

**Step 1: Split.** Use the two claims in the table above. You can split by hand or with a model call. *Why check the splitter:* if it drops a claim or a condition, the verifier never sees the thing that was wrong.

**Step 2: Write the rules.** Keep instructions, evidence, and claim separate, and demand output your code can parse. *Why define both verdicts:* "Is this OK?" leaves the model to decide what "OK" means.

**Step 3: Call and parse.** Here `call_model` is your own function: it takes a prompt string, sends one request to a model, returns the reply text, and raises `TimeoutError` if the request times out.

```python
RULES = """Decide whether the EVIDENCE supports the CLAIM.
Use only the EVIDENCE. Do not use anything you know from elsewhere.
SUPPORTED: the EVIDENCE states or directly implies every part of the CLAIM.
NOT_SUPPORTED: any part of the CLAIM is missing or contradicted.
Reply with exactly one word: SUPPORTED or NOT_SUPPORTED."""

def verify_claim(claim, cited_ids, context_by_id, call_model):
    if not cited_ids:
        return "UNCITED"
    if any(cid not in context_by_id for cid in cited_ids):
        return "BAD_CITATION"

    evidence = "\n\n".join(f"[{cid}] {context_by_id[cid]}" for cid in cited_ids)
    prompt = f"{RULES}\n\nEVIDENCE:\n{evidence}\n\nCLAIM:\n{claim}"

    try:
        reply = call_model(prompt).strip()
    except TimeoutError:
        return "NO_VERDICT"
    if reply in ("SUPPORTED", "NOT_SUPPORTED"):
        return reply
    return "NO_VERDICT"
```

The reasons behind the design:

- **All cited chunks go into one call**, because a claim may need two of them together.
- **The text is exactly what the answering model saw**, including the heading path. In `C7`, "Annual plans" in the heading tells the reader what the rule covers.
- **A timeout or a rambling reply is `NO_VERDICT`**. It must never be counted as support by accident.
- **Cost grows with claims.** Six cited claims mean six extra calls.

#### Misconception repair: "A second model call is an infallible fact checker"

Both halves of that belief are wrong.

**It is not infallible.** The verifier is also a next-token predictor reading a prompt. It can pass a plausible addition, overlook a "not", confuse two similar identifiers, or lean on training knowledge even though you told it not to. The instruction "use only the EVIDENCE" is a request, and your code cannot enforce it.

**It is not a fact checker.** It checks support, not truth. If `C7` is an outdated policy, claim 1 is correctly marked SUPPORTED and is still wrong in the real world.

So the verifier's verdict is a measurement with error, and you have to find out how large that error is.

#### Idea 3: Verifier error

**Verifier error** is a verdict that differs from a careful hand label. It comes in two directions:

- **False pass:** the hand label is NOT_SUPPORTED, but the verifier says SUPPORTED. An unsupported claim gets through.
- **False flag:** the hand label is SUPPORTED, but the verifier says NOT_SUPPORTED. A good claim is accused.

Hand labels must follow the **same rules as the verifier**: read only the claim and its cited text. Write your label before looking at the verdict, so the verdict does not steer you.

#### Worked example: count the errors

Suppose you hand-label 40 claims and then run the verifier on them. These numbers are illustrative.

|  | Verifier: SUPPORTED | Verifier: NOT_SUPPORTED | Total |
| --- | --- | --- | --- |
| **Hand: SUPPORTED** | 28 | 2 (false flags) | 30 |
| **Hand: NOT_SUPPORTED** | 3 (false passes) | 7 | 10 |

1. **Overall error:** $(3+2)/40 = 12.5\%$.
2. **False-pass rate**, out of the claims that are truly unsupported: $3/10 = 30\%$.
3. **False-flag rate**, out of the claims that are truly supported: $2/30 \approx 6.7\%$.

*Why report all three:* "12.5% wrong" sounds moderate, yet 3 of every 10 unsupported claims in this sample got through. A fake verifier that always says SUPPORTED would score only 25% overall error here while catching nothing.

Also notice that the verifier reported 31 supported claims against your 30. Totals that nearly match can hide 5 wrong individual verdicts, so compare **claim by claim**.

```python
def count_errors(rows):
    """Each row is a dict with keys "hand" and "verifier"."""
    counts = {"supported": 0, "not_supported": 0,
              "false_pass": 0, "false_flag": 0, "no_verdict": 0}
    for row in rows:
        hand, verdict = row["hand"], row["verifier"]
        if verdict == "NO_VERDICT":
            counts["no_verdict"] += 1
            continue
        if hand == "SUPPORTED":
            counts["supported"] += 1
            if verdict == "NOT_SUPPORTED":
                counts["false_flag"] += 1
        else:
            counts["not_supported"] += 1
            if verdict == "SUPPORTED":
                counts["false_pass"] += 1
    return counts
```

Pass in only rows that reached the verifier. `UNCITED` and `BAD_CITATION` come from your code, so they are not verifier verdicts.

#### Faded practice: a table chunk

> [!question] Complete the check  
> Chunk `C3`, with its header intact:
>
> **API limits > Rate limits**
>
| Plan | Requests per minute | Bursts allowed |
| --- | --- | --- |
| Basic | 60 | No |
| Pro | 600 | Yes |
>
> Answer: *"Pro allows 600 requests per minute with bursts, and Basic allows 60 requests per minute with bursts [C3]."*
>
> The first two atomic claims are done for you:
>
> 1. "Pro allows 600 requests per minute." Hand label: SUPPORTED.
> 2. "Pro allows bursts." Hand label: SUPPORTED.
>
> **Your turn:** write claims 3 and 4 and label them. Then suppose the verifier returns SUPPORTED for all four. Name the error type and compute the overall error and false-pass rate.

> [!check]- Answer & Why  
> 3. "Basic allows 60 requests per minute." **SUPPORTED.**  
> 4. "Basic allows bursts." **NOT_SUPPORTED**, because the Basic row says No.
>
> The verdict on claim 4 is a **false pass**. Overall error is $1/4 = 25\%$, and the false-pass rate is $1/1 = 100\%$.
>
> **Why the mechanical checks miss it:** both numbers are in the chunk and the citation is valid. **Why splitting helps:** claim 4 isolates the single wrong cell. **Why to be careful with the rate:** it rests on one unsupported claim, so it shows that this error happens but says little about how often.

#### Probe the verifier on purpose

Use a **minimal-pair probe**: keep the evidence fixed and change one thing in the claim. For `C3`, try "Basic allows bursts" against "Basic does not allow bursts". The two verdicts should differ. Build similar pairs for swapped numbers, swapped plan names, and added conditions. Report these probe results separately from your sample of real answers, because you chose the probes to be hard.

### Exit Check (Production & Transfer)

> [!question] Part 1: Locate the failure  
> A maintenance assistant makes the claim "Pump P-40 may run dry for 2 minutes" and cites `C5`. The verifier says NOT_SUPPORTED. Your trace shows that `C5` describes pump P-400, while `C2`, also in the context, says "P-40: dry running up to 2 minutes is permitted."
>
> Was the verifier wrong? Which pipeline stage failed? Explain why the verifier's design leads to this verdict.

> [!check]- Answer & Why  
> **The verifier was right.** The cited text does not support the claim, and a hand labeler following the same rules would also say NOT_SUPPORTED.
>
> **Generation failed**, specifically in attaching the citation. Retrieval delivered the needed passage, and the answering model pointed at a look-alike identifier.
>
> **Why the design matters:** the verifier saw only `C5`. Had you given it the whole context, it could have passed the claim using `C2`, and a reader clicking the citation would have landed on the wrong pump.
>
> Note that the verdict alone does not locate the failing stage. You needed the trace. If the supporting passage had been absent from the context, you would follow the trace further back to find where it was lost: chunking, the two indexes, fusion, reranking, the access filter (which may have excluded it correctly), or packing.

> [!question] Part 2: Review a teammate's report  
> A teammate sends the verifier one request containing the user's question, all retrieved chunks, and the full answer, and gets one verdict per answer. They then test a corrected per-claim version on 50 hand-labeled claims: 45 supported and 5 unsupported. It makes 3 false passes and 1 false flag. They write: "92% of verdicts are right, so our answers are now fact-checked."
>
> Explain what the first design gets wrong, compute the three error figures for the second, and rewrite the conclusion.

> [!check]- Answer & Why  
> **First design:** one verdict cannot describe a mix of supported and unsupported claims. Passing all chunks hides wrong citations. The question and the rest of the answer are extra material that can pull the verifier toward accepting something the cited text does not say.
>
> **Figures:**
>
> - Overall error: $4/50 = 8\%$
> - False-pass rate: $3/5 = 60\%$
> - False-flag rate: $1/45 \approx 2.2\%$
>
> **Better conclusion:** "On 50 labeled claims, the verifier missed 3 of 5 unsupported claims and wrongly flagged 1 of 45 supported ones. It checks support by cited text, not real-world truth. We need more unsupported examples before trusting the false-pass figure."
>
> **Why:** the 92% is dominated by the many supported claims. With only 5 unsupported claims, each one moves the false-pass rate by 20 percentage points.

### Retention Anchors

**Core primitives**

- **Atomic claim:** one standalone fact, with its conditions and citation markers kept.
- **Support check:** one claim plus only its cited text, giving one verdict.
- **Verifier error:** a false pass or a false flag, counted against hand labels.

**Causal edges**

- Mixed sentence → one verdict cannot fit → split it.
- Extra chunks or outside knowledge → unsupported citations can pass.
- Mostly supported sample → low overall error can hide a high false-pass rate.

**Boundary conditions**

- SUPPORTED means "backed by the cited text", not "true" or "complete".
- NOT_SUPPORTED does not say which stage failed; read the trace.
- NO_VERDICT is never support.
- Error rates describe the verifier, model, rules, and kind of claims you tested. Measure again when any of these changes.
