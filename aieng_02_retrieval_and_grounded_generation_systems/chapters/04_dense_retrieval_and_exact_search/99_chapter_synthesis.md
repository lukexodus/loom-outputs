## Chapter 4 Synthesis: Dense Retrieval and Exact Search

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Training: pull matching pairs, push non-matches"] --> B["Encoder learns which differences matter"]
    B --> C["Paraphrases tend to land close"]
    B --> D["Unrewarded details may blur: IDs, numbers, not"]

    E["Encoding contract: role, format, token limit, model version, length 1"] --> F["Table: one vector per chunk ID"]
    B --> F

    F --> G["Permission filter: choose allowed rows"]
    G --> H["Exact search: score every allowed row, keep top k"]

    E -. "broken or truncated input" .-> I["Gold chunk missing or mis-scored"]
    D --> J["Near-twin can outrank the gold chunk"]
    C --> H

    H --> K["Diagnose: find gold rank, probe minimal pairs"]
    I --> K
    J --> K

    H --> L["Scoreboard per query type: BM25, dense, union"]
    M["BM25: matches shared terms"] --> L
    D -. "reason to keep a lexical path" .-> M
```

### Side-by-Side Discrimination Table

A **gold chunk** is a chunk that really contains the evidence the query needs.

| Confusable pair | The first one | The second one | What goes wrong if you mix them up |
| --- | --- | --- | --- |
| **Nearest** vs **relevant** | Highest score among allowed rows. Exact search guarantees this. | Contains the needed evidence. Only reading the evidence shows this. | You trust a top result just because the search was exact. |
| **Similarity score** vs **agreement** | Compare it with other scores from the same encoder. | Whether two texts claim the same thing. | "Can" and "cannot" score close, and you treat them as saying the same thing. |
| **Dense** vs **BM25** | Helps when the wording differs but the meaning matches. | Helps when exact rare terms, such as IDs, must match. | Paraphrases are missed by BM25 alone, or codes are blurred by dense alone. |
| **Same vector size** vs **same space** | Lets the dot product run. | Makes the dot product meaningful. | Mismatched models produce poor rankings with no error. |
| **Filter before** vs **after top-k** | Forbidden rows are never scored. | Forbidden rows compete, then get removed. | Allowed evidence is crowded out, and the list comes back short or empty. |
| **Cut to fit** vs **re-chunk** | Drops the text past the limit. | Splits the text so all of it is encoded. | The evidence at the end silently disappears. |
| **Pipeline miss** vs **encoder miss** | Missing row, truncation, wrong setup, or permission error. | Everything is set up correctly, but a foil still scores higher. | You replace the model when the gold chunk was never fully encoded. |
| **Union recall** vs **final top-k recall** | What either retriever put into the candidate set. | What survives into the list you actually use. | You report a ceiling as if users received it. |

### Interleaved Practice Set

> [!question] Problem 1: The quiet upgrade  
> A team updates the model revision in the query service. The stored chunk vectors are unchanged. Both revisions output 768 numbers, and nothing crashes. Results get much worse, and most top scores fall below the team's cutoff of 0.80. A teammate proposes lowering the cutoff to 0.60.
>
> What is wrong with this proposal, and what would you do instead?

> [!check]- Answer & Why  
> **The cutoff is not the root problem.** Queries and chunks may now be in different spaces. Equal vector size does not show they are compatible.
>
> **Fix:**
>
> 1. Unless the publisher documents that both revisions share one space, rebuild the whole table with the new revision (or roll the query service back).
> 2. Apply the correct role format and normalize all vectors to length 1.
> 3. Check that every row matches one chunk ID and that over-limit inputs appear on the rejected list.
> 4. Rerun flat search on queries with known gold chunks.
> 5. Choose any cutoff again from the new scores.
>
> **Why:** a score is only read against other scores from the same setup. The old 0.80 does not automatically carry over, and 0.60 would only let more badly ranked results through.

> [!question] Problem 2: The meal allowance  
> A user asks, "What is the **2025** meal allowance?" All vectors have length 1. The query vector is $q = (0.6, 0.8)$, and $k = 2$.
>
| Chunk | Content | Vector | User allowed? |
| --- | --- | --- | --- |
| c1 | Parking rules | (1, 0) | Yes |
| c2 | Executive allowance | (0.8, 0.6) | No |
| c3 | **2025** meal allowance (gold) | (0, 1) | Yes |
| c4 | Executive 2025 allowance | (0.6, 0.8) | No |
| c5 | **2024** meal allowance | (0.28, 0.96) | Yes |
>
> 1. What is returned if you filter **after** top-k?
> 2. What is returned if you filter **before** scoring?
> 3. Is there still a problem after fixing the filter?

> [!check]- Answer & Why  
> The dot products are c1 = 0.600, c2 = 0.960, c3 = 0.800, c4 = 1.000 and c5 = 0.936. The forbidden scores are shown only to explain the faulty pipeline.
>
> 1. **Filter after:** the top 2 are c4 and c2. Both are removed, so the user gets **nothing**.
> 2. **Filter before:** only c1, c3 and c5 are scored. The result is **c5, then c3**.
> 3. **Yes.** The wrong year ranks first. The gold chunk is at rank 2, with a margin of $0.800 - 0.936 = -0.136$ against its near-twin.
>
> **Why:** fixing permissions fixes *which rows compete*. It does not make the encoder sensitive to the year. A year field check can enforce "2025". BM25 can also help if the year appears in the chunk text, but test it.

> [!question] Problem 3: Who wins the scoreboard?  
> Each query has one gold chunk. These are the top-k results by query type.
>
| Query type | Queries | Both found | BM25 only | Dense only | Neither |
| --- | --- | --- | --- | --- | --- |
| Identifier | 20 | 8 | 9 | 1 | 2 |
| Paraphrase | 80 | 40 | 4 | 28 | 8 |
>
> 1. Compute BM25, dense and union recall overall.
> 2. Next month, 80% of queries are identifiers and 20% are paraphrases. Assume recall within each type stays the same. Which single retriever wins?

> [!check]- Answer & Why
>
| Query type | BM25 | Dense | Union |
| --- | --- | --- | --- |
| Identifier | 17/20 = 0.85 | 9/20 = 0.45 | 18/20 = 0.90 |
| Paraphrase | 44/80 = 0.55 | 68/80 = 0.85 | 72/80 = 0.90 |
| **Overall** | **0.61** | **0.77** | **0.90** |
>
> With the new mix:
>
> - BM25: $0.8(0.85) + 0.2(0.55) = 0.79$
> - Dense: $0.8(0.45) + 0.2(0.85) = 0.53$
>
> **The winner changes from dense to BM25**, although neither retriever changed.
>
> **Caution:** the union can hold up to $2k$ candidates. Compare it with each retriever alone at $2k$ before deciding the second retriever is worth keeping. The union's 0.90 is also not the recall of a final top-k list.

> [!question] Problem 4: Two complaints about returns  
> **Complaint A:** a rule in the last paragraph of a long policy chunk is never retrieved.
>
> **Complaint B:** the encoder confuses "can be returned" with "cannot be returned". A teammate ran this probe:
>
| Query | "Opened items can be returned" | "Opened items cannot be returned" |
| --- | --- | --- |
| Items that can be returned | **0.83** | 0.81 |
| Items that cannot be returned | **0.84** | 0.82 |
>
> The teammate says, "The first test passed, so the encoder handles negation." What do you check for A, and what do you conclude for B?

> [!check]- Answer & Why  
> **A:** check that the chunk has a row, then count its tokens in the exact stored format. If it is over the limit, re-chunk and encode every piece. If it was read in full, run flat search and find its rank. A larger model is not the first step.
>
> **B:** the probe **fails**. The margins are $+0.02$ and $-0.02$. The "can" passage wins for both queries, so passing one direction may only reflect a preference for that passage. For conditions that matter, keep a lexical path and add an explicit check of the rule. BM25 alone may not handle negation either.

### Novel Transfer Challenge

> [!question] The railway depot assistant  
> A maintenance assistant searches repair manuals. After an encoder upgrade, the nightly job re-encoded **only manuals edited last week**. Some manuals are restricted to certain depots, and that filter runs after top-5.
>
> A technician asks, "Can I lubricate seal **SL-208**?" The top result says, "Lubricate seal **SL-280** before fitting," with a score of 0.91. A supervisor says, "0.91 is high, and we use exact search, so it is reliable."
>
> What should happen to this answer, what would you repair and in what order, and how would you show the system improved?

> [!check]- Answer & Why  
> **The answer now:** do not use it. The evidence is about a different seal. The assistant should say it has no verified instruction for SL-208. Neither 0.91 nor exact search shows relevance.
>
> **Repair order:**
>
> 1. **Permissions:** filter before scoring, so forbidden rows never compete.
> 2. **Shared space:** rebuild the *whole* table with the new encoder, unless compatibility with the old one is documented.
> 3. **Coverage:** check row and ID alignment, token limits and rejected chunks.
> 4. **Diagnosis:** find the SL-208 gold chunk's rank with flat search. If there is no gold chunk, the gap is in the corpus or ingestion.
> 5. **Encoder behavior:** probe SL-208 against SL-280 in both directions. Also probe "lubricate" against "do not lubricate".
> 6. **Safeguards:** add a lexical path for part numbers, and require the cited evidence to name the requested part.
>
> **Proof of improvement:** use the same queries, chunks and permission rules before and after. Report BM25, dense and union recall with bucket counts for each query type: part numbers, numeric values, negations and paraphrases. Also check the final top-k list and whether wrong-part evidence still reaches answers.
>
> **Why the order matters:** model comparisons made on a leaking filter or a half-rebuilt table measure those faults too.
