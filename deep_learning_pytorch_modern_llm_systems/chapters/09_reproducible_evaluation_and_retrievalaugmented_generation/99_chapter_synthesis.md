## Chapter 9 Synthesis: Reproducible Evaluation and Retrieval-Augmented Generation

**[Inference] This label covers the entire response.** I built this sheet from your retention anchors, and I cannot verify this against the full chapter text. All scenarios and numbers are invented for practice.

### Cross-Unit Mental Model Map

**[Inference] Check these words first, because the map depends on them:**

- **Manifest:** the record of the settings used in a run.
- **Paired:** systems A and B answer the same questions, and you compare them question by question.
- **δ (delta):** the smallest gain worth acting on.
- **Gold chunk:** a chunk labelled as containing the needed answer.
- **Packing:** choosing which retrieved chunks fit into the prompt.
- **Ablation:** rerunning with one part removed or replaced, to see its effect.

```mermaid
flowchart TD
    subgraph SYS["System under test"]
        D["Source documents"] --> C["Chunking: what can be found"]
        C --> R["BM25 or dense retrieval: what ranks first"]
        R --> P["Packing: what the model sees"]
        P --> G["Cited answer, or abstain"]
    end
    PL["Plan fixed first: questions, metric, decision rule"] --> H["Harness: logs by example ID plus manifest"]
    G --> H
    H --> S["Scorers: NEM, F1, validated judge"]
    H --> RM["Retrieval metrics: recall at k, MRR"]
    S --> PD["Paired per-example differences"]
    PD --> CI["Bootstrap: interval for the gain"]
    PD --> PV["Sign-flip test: p-value"]
    CI --> DEC["Apply the planned rule and delta"]
    PV --> DEC
    V["Validity audit: contamination and slices"] --> DEC
    DEC --> REP["Report: results, scope, unknowns"]
    S --> AB["No-context and oracle-context runs"]
    AB --> AT["Attribute each failure"]
    RM --> AT
    AT --> FX["Fix using dev data only"]
    FX -.-> SYS
```

**The chain in one sentence:** freeze the plan, log the run, score each example, measure uncertainty, check validity, then decide.

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when... | Use the second when... | Failure if confused |
| --- | --- | --- | --- |
| **NEM vs F1** | The cleaned answer must match exactly | Partial word overlap deserves credit | Extra words look like total failure, or a wrong answer earns credit for shared words |
| **Bootstrap interval vs sign-flip test** | You ask how large the gain might be | You ask how unusual the gain is if A/B labels are swappable | A p-value gets read as a gain size |
| **Statistical vs practical significance** | You apply the planned p-value cutoff | You compare the gain and interval with δ | A tiny gain gets shipped, or "not shown" becomes "equal" |
| **Dev vs test** | You are choosing or tuning | The choices are frozen | The test score becomes inflated |
| **Average vs slice** | You summarise the whole mix | You check particular groups | A small group's failure stays hidden |
| **BM25 vs dense** | Exact codes and names matter | Paraphrases matter | Missed synonyms, or lost identifiers |
| **ANN recall vs retrieval recall** | You compare approximate search with exact search | You compare retrieval with gold labels | Faithfully copying exact search gets mistaken for good retrieval |
| **recall@k vs MRR** | You ask whether gold is within the top k | You ask how early the first gold appears | Ranking changes inside the top k go unnoticed |
| **Retrieved vs packed** | You evaluate the ranking | You evaluate what the model saw | Generation gets blamed for text it never received |
| **Correctness vs faithfulness** | You compare with the reference answer | You compare with the supplied context | A cited but wrong answer passes |
| **No-context vs oracle-context** | You test what the model does without evidence | You test what it does with gold evidence | The source of a failure is misread |

### Interleaved Practice Set

Write your answer before opening each one.

> [!question] 1. The answer was retrieved, so why did it fail?  
> Five questions each have one gold chunk. Its ranks are **1, 3, 2, not retrieved, 1**.
>
> The model window is 1,000 tokens. You reserve 200 for the reply, the fixed text uses 150, and the question uses 50. There is no history. Each chunk costs 250 tokens including separators, and chunks are packed in rank order.
>
> (a) Compute recall@3 and MRR.  
> (b) In how many questions does the gold chunk reach the model?  
> (c) The second question (rank 3) fails normally but succeeds with oracle context. Where is the fault?

> [!check]- Answer & Why  
> **[Inference]** This assumes recall@k here means the share of questions with gold in the top k.
>
> **(a)** Four of five gold chunks are in the top 3, so recall@3 = **0.80**.
>
> MRR = (1 + 1/3 + 1/2 + 0 + 1) / 5 ≈ **0.57**
>
> **(b)** The chunk budget is 1000 − 200 − 150 − 50 = **600 tokens**. Only two chunks fit. Gold reaches the model when its rank is 1 or 2, which is **3 of 5** questions.
>
> **(c)** It is a **retrieval-side fault**, specifically at packing, assuming the reference and source are sound. The chunk was retrieved but never seen.
>
> Possible fixes to try on dev data are better ranking or a different chunk size. Recheck that answer spans stay intact after re-chunking.

> [!question] 2. A big gain on a small test  
> Systems A and B answer the same 10 independent questions, scored 0 or 1. B wins 5, ties 5, and loses 0.
>
> The plan said: adopt B only if the two-sided sign-flip p < 0.05 **and** the mean gain is at least δ = 0.05.
>
> A colleague says, "The bootstrap interval is above zero, so ship it." The 95% percentile interval is about [0.2, 0.8]. What do you decide?

> [!check]- Answer & Why  
> **[Inference]** **Do not adopt B under the planned rule.**
>
> The mean gain is 5/10 = 0.50, which clears δ. For the p-value, flipping a tie changes nothing. Only the five wins matter, and only "all five positive" or "all five negative" are as extreme as what you saw:
>
> p = 2 / 2⁵ = **0.0625**
>
> This is not below 0.05.
>
> The bootstrap and the sign-flip test use different procedures, so they can disagree on small samples. Switching to whichever one says yes changes the rule after looking.
>
> Report the gain, the interval and p, and say improvement was **not shown under the planned rule**. A follow-up should have its own plan and more independent examples.

> [!question] 3. The average went up  
> You replace BM25 with dense retrieval.
>
| Slice | Questions | BM25 correct | Dense correct |
| --- | --- | --- | --- |
| General | 90 | 72 | 81 |
| Product codes | 10 | 8 | 3 |
>
> The plan said: switch only if overall accuracy rises by at least 2 points and no slice falls by more than 5 points.
>
> (a) Do you switch?  
> (b) What must the new run's manifest and setup reflect?  
> (c) You now want to improve code questions and retest on these 100. What is the problem?

> [!check]- Answer & Why  
> **[Inference]**
>
> **(a)** **No.** Overall accuracy rises from 80% to 84%, but the product-code slice falls from 80% to 30%. The slice is small, so this 50-point drop barely holds back the average. Read those failures, noting that 10 questions give only a rough estimate of the slice.
>
> **(b)** Record the new retriever, encoder and rebuilt index. Choose the abstention threshold τ (the score cutoff for using retrieved text) again, using dev data.
>
> **(c)** Once these results guide your changes, the 100 questions have become **dev data**. A final claim needs a fresh test set.

> [!question] 4. Two comforting signals  
> A user asks about a refund period. The reference says "30 days". The retrieved document is outdated and says "14 days". The model answers "14 days [S1]".
>
> Separately, your LLM judge agrees with blind human labels on 45 of 50 outputs. Humans marked 45 of the 50 as correct.
>
> (a) Is the answer faithful? Is it correct? Where is the fault?  
> (b) Is 90% agreement enough to trust the judge?  
> (c) For another output, "within 30 days", give NEM and word-level F1 against "30 days".

> [!check]- Answer & Why  
> **[Inference]**
>
> **(a)** It is **faithful** to S1 and **incorrect** against the reference, assuming the reference is current. The fault is in the **source**. The citation shows where the claim came from, not that it is true.
>
> **(b)** **No.** A baseline that always says "pass" also agrees on 45 of 50. Check how many of the 5 human-failed outputs the judge catches, and how many good outputs it wrongly fails.
>
> **(c)** Assuming cleaning does not delete the word "within", **NEM = 0**. F1 uses 2 shared words, 3 produced and 2 expected:
>
> F1 = (2 × 2) / (3 + 2) = **0.80**

### Novel Transfer Challenge

> [!question] The elevator repair assistant  
> A company builds an assistant that reads a fault report, retrieves manuals and past repair tickets, and suggests a fix.
>
> The team reports 92% correctness and calls it "ready for all buildings". You learn that:
>
> - The 200 test tickets come from 20 elevators, 10 per elevator, with repeated faults.
> - The search index includes the closed versions of those same tickets, with the fixes written in them.
> - Many reports contain exact fault codes.
> - They changed the encoder but kept the old τ.
> - An unchecked LLM judge scored the answers.
> - They bootstrapped individual tickets.
>
> Redesign the evaluation. What do you fix first, and what can the team claim today?

> [!check]- Answer & Why  
> **[Inference]** This is one reasonable design, not the only one.
>
> 1. **Remove the leak first.** Exclude test tickets, their closed versions and close copies from the index. Splitting by date can help, so that retrieval uses only information available when the fault was reported. Better statistics cannot repair leaked answers.
> 2. **Freeze the plan.** Set the questions, metric, baseline, δ, slices and decision rule before the final run. Use fresh test data if the old results influence changes.
> 3. **Tune on dev data.** Rebuild the index for the new encoder and choose τ again. Compare against BM25 under the same question IDs and budgets.
> 4. **Validate the judge.** Use blind human labels and a trivial baseline, and check errors for each system.
> 5. **Respect the groups.** Resample the 20 elevators, keeping each one's tickets together. If you run a sign-flip test, flip the labels for a whole elevator together. If elevators share faults or manuals, they may not be fully independent either.
> 6. **Inspect slices and failures.** Report fault-code cases separately with their counts. Use no-context and oracle-context runs to attribute failures. Check the manuals and reference fixes too.
> 7. **Limit the claim.** Log outputs and manifests, and state which elevators, dates, models and configuration were tested.
>
> **Today's claim:** the 92% is not reliable evidence of performance on new faults, because answers were available in the index. It does not tell you that the system performs badly. Its true performance is **unknown**, and "ready for all buildings" is unsupported.

**Checkpoint:** you are ready to move on if you can explain, without notes, why each of these is false: "retrieved means seen", "cited means true", and "a higher average means better for everyone".
