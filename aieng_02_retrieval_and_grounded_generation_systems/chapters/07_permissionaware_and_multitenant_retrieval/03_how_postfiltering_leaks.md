## How Post-Filtering Leaks

### Advance Organizer

You are in the permissions part of the retrieval map. In ch07.it02 you measured the **quality** cost of post-filtering: you search first, delete what the user may not read, and are left with too few results. This unit covers the **security** cost. Restricted information can escape even when the final answer is spotless.

Three quick refreshers:

- **ch06.it07:** each stage gets a time budget, and a timeout can trigger a fallback path or a skipped stage.
- **ch06.it08:** context assembly chooses which chunks fit in the prompt's token budget, and in what order.
- **ch07.it01:** a *principal* (a verified user plus their groups) may read a chunk only if one authorization rule says yes, and the default is no.

> [!question] Entry Prediction  
> Priya works at tenant Acorn. Her search matches three secret chunks belonging to tenant Birch. A post-filter removes all three, and the answer she reads contains only Acorn facts.
>
> In how many places did Birch's information still go, or have a visible effect? Choose **none**, **one**, or **several**, and name them.

> [!check]- Answer & Why  
> **Several.** Depending on the design, the text can reach the reranker and the logs. Its existence can show in result counts and response times. It can also shift the search scores. The filter cleans one list at one moment. It cannot undo what happened before that moment, or on other paths.

---

### Intuition to Formalism

#### Concrete: one clean answer

Acorn and Birch share one search index. Priya asks: **"What is the Heron budget?"**

To Acorn, "Heron" is a meeting room. To Birch, it is the secret codename for buying another company. The top five candidates are:

| Rank | ID | Owner | Text |
| --- | --- | --- | --- |
| 1 | B1 | Birch | "Project Heron: offer $40M for Cedar Labs." |
| 2 | A1 | Acorn | "Heron room refit budget: $12,000." |
| 3 | B2 | Birch | "Heron review: Cedar Labs is losing money." |
| 4 | A2 | Acorn | "Room booking rules." |
| 5 | B3 | Birch | "Heron announcement planned for March." |

The post-filter keeps A1 and A2. Priya reads: *"The Heron room refit budget is $12,000 [A1]."* The answer is correct, cited and clean.

#### Representational: follow the request

Four terms first:

- A **log** is a file where a running program writes down what happened.
- A **trace** is your per-stage trace record: what went into and came out of each stage for one request.
- A **sink** is any place data lands, such as a file, a service or a screen.
- A **side channel** is a way to learn something from *how* a system behaves rather than from what it says.

```mermaid
flowchart TD
    Q[Priya's query] --> S[BM25 + ANN search over all tenants]
    S -->|"leak: Birch words shift BM25 statistics"| F[Rank fusion]
    F --> R[Cross-encoder reranker]
    R -->|"leak: reads B1, B2, B3"| P{Post-filter}
    R -.->|"leak: text written down"| L[(Logs and traces)]
    P --> C[Context assembly]
    C --> G[Generator]
    G --> A[Clean answer]
    P -.->|"leak: only 2 of 5 survive"| N[Counts and timing Priya can observe]
    S -.->|"leak: a fallback path skips the filter"| C
```

| Stage | Sees Birch data? | Who might learn from it |
| --- | --- | --- |
| Search and fusion | Yes: index entries, IDs, ranks | Anyone reading returned ranks or scores |
| Reranker | Yes: full text | Whoever runs the reranking service |
| Trace and logs | Yes, if candidates are recorded | Anyone with log access |
| Post-filter | Yes: it must, to remove it | Nobody, if it records nothing |
| Prompt and answer | No, on the main path | Nobody |
| Screen and clock | No text, but traces of its existence | Priya |

#### Abstract: two rules

Let $q$ be the query, $u$ the user, $C$ the whole corpus, and $C_u$ only the part $u$ may read.

**1. The text rule.** Restricted text must not be sent to, or stored in, any place whose audience is not cleared to read it.

**2. The delete test.** Delete everything $u$ may not read and run the request again. Nothing $u$ can observe should change:

$$
\text{observed}(q, u, C) = \text{observed}(q, u, C_u)
$$

"Observed" means more than the answer. It includes result counts, ranks, scores, error messages and response time. Response time is noisy, so compare the typical values over many runs.

Priya's request fails the delete test. Without Birch's files, she would get five Acorn candidates, not two.

---

### First-Principles Mechanism & Misconceptions

A post-filter is a **gate on one road**. Removing a row from a list does not reverse the work already done with that row. A model has already read it, a line may already be on disk, time has already passed, and scores have already been computed.

#### Leak 1: rerankers, logs and traces

- **Reranker.** A cross-encoder scores the query and chunk text *together*, so it must read the chunk. If it is a service run by another company, Birch's text has left your system.
- **Error logs.** A failed or timed-out call is often logged with its full request, which includes every candidate.
- **Traces.** The record you use to tell retrieval failures from generation failures can become a second copy of restricted text. Engineers who may debug the system are not automatically allowed to read Birch's files.

A boundary condition: text passing briefly through your own process's memory tells Priya nothing by itself. It becomes a disclosure when it is sent somewhere, written down for the wrong audience, or changes something observable. Keeping it in memory is still a risk, because one error handler can write it out.

#### Leak 2: side channels

**Counts.** "3 results hidden" is an obvious leak. "Showing 2 results" when the page normally holds 5 says the same thing quietly. By changing the query, a user can learn which words appear in hidden documents.

**Timing (worked example).** Suppose the filter runs *before* the reranker but after top-20 search. The reranker scores survivors one at a time. Here $r$ is the number of restricted candidates, and the time in milliseconds is:

$$
t = 80 + 12 \times (20 - r)
$$

1. Priya sees a typical time of $t = 200$ ms. *Why typical?* Repeating the query and taking the median (p50) reduces noise.
2. Subtract the fixed cost: $200 - 80 = 120$. *Why?* Only the remainder depends on the number of chunks reranked.
3. Divide by the cost per chunk: $120 / 12 = 10$ survivors.
4. So $r = 20 - 10 = 10$. Half of the top 20 matches are hidden from her.

Real timing is messier, especially with batched scoring, but the dependence on hidden data remains.

**Statistics (worked example).** BM25 gives rare words more weight through IDF (inverse document frequency):

$$
\text{IDF} = \ln\!\left(\frac{N - df + 0.5}{df + 0.5} + 1\right)
$$

$N$ is the number of chunks, $df$ is the number containing the word, and $\ln$ is the natural logarithm (base $e \approx 2.718$). In a shared index, both counts include **other tenants' chunks**. A post-filter never touches them.

An attacker at Acorn uploads one short chunk containing "heron", searches for it, and sees the score of their own chunk. Assume the chunk has average length, contains the word once, and uses the BM25 form with $(k_1+1)$ on top. The term-frequency factor is then exactly 1, so **score = IDF**. They know $N = 1000$ and see a score of $3.841$.

1. Undo the logarithm: $e^{3.841} \approx 46.56$. *Why?* This frees the fraction inside.
2. Subtract 1: $45.56 = \dfrac{1000.5 - df}{df + 0.5}$.
3. Multiply out: $45.56\,df + 22.78 = 1000.5 - df$.
4. Solve: $46.56\,df = 977.72$, so $df \approx 21$.
5. Remove their own chunk: **20 other chunks contain "heron"**, although the attacker was shown none of them.

**Now you finish one.**

> [!question] Faded Example  
> The attacker does not know $N$. They upload a chunk with a made-up word, so $df = 1$. Its score is $8.112$, and setting $df = 1$ in the formula gives $e^{\text{score}} = (N+1)/1.5$. Use $e^{8.112} \approx 3334$.
>
> Next, their "heron" chunk scores $6.266$, with $e^{6.266} \approx 526.4$. How many *other* chunks contain "heron"?

> [!check]- Answer & Why  
> **Find $N$:** $N = 1.5 \times 3334 - 1 = 5000$. The made-up word works as a measuring stick because its $df$ is known.
>
> **Find $df$:** $525.4 = \dfrac{5000.5 - df}{df + 0.5}$, so $526.4\,df = 5000.5 - 262.7 = 4737.8$, giving $df \approx 9$.
>
> **Others:** $9 - 1 = 8$. The attacker read no restricted text. A number computed from it was enough.

Hiding raw scores makes this harder but does not necessarily stop it. Result *order* also depends on these statistics. Büttcher and Clarke (2005) analyzed this kind of leak in multi-user file search.

#### Leak 3: one forgotten code path

One authorization rule protects only the paths that **call** it. Here is a realistic bug in plain Python. Each list records what a place received.

```python
def allowed(user, chunk):                      # the one rule from ch07.it01
    return (chunk["tenant"] == user["tenant"]
            and bool(user["groups"] & chunk["acl"]))

def rerank_then_filter(user, cands, reranker_up, seen):
    if not reranker_up:                        # timeout fallback
        return cands[:3]                       # BUG: never calls allowed()
    seen["reranker"] = list(cands)             # reads every candidate
    return [c for c in cands if allowed(user, c)]  # stand-in: no reordering

def run(user, cands, reranker_up=True):
    seen = {"trace": list(cands)}              # what each place received
    seen["prompt"] = rerank_then_filter(user, cands, reranker_up, seen)
    return seen

def audit(user, seen):
    return {place: [c["id"] for c in chunks if not allowed(user, c)]
            for place, chunks in seen.items()}

priya = {"tenant": "acorn", "groups": {"staff"}}
cands = [{"id": i, "tenant": "birch" if i[0] == "B" else "acorn", "acl": {"staff"}}
         for i in ["B1", "A1", "B2", "A2", "B3"]]

print(audit(priya, run(priya, cands)))
print(audit(priya, run(priya, cands, reranker_up=False)))
```

Output:

```plaintext
{'trace': ['B1', 'B2', 'B3'], 'reranker': ['B1', 'B2', 'B3'], 'prompt': []}
{'trace': ['B1', 'B2', 'B3'], 'prompt': ['B1', 'B2']}
```

The normal path gives a clean prompt. The timeout path puts Birch's text **into the prompt**. A test that runs only while the reranker is healthy would never find this.

Moving the filter outside the `if`, so both branches pass through it, fixes the prompt. It does **not** fix the trace or the reranker. The audit also has a limit: it checks only the places you remembered to record, and it cannot see counts, timing or statistics.

Other paths to list for your own system:

- A "related passages" panel
- A link that fetches a chunk directly by ID
- A debugging screen
- An evaluation script that replays real queries
- Parent expansion that fetches text the search itself never returned

#### Misconception: "If the answer omits it, nothing leaked"

> [!question] Predict  
> A teammate says: "I tested 500 queries and no answer contained another tenant's text. Post-filtering is secure." What did the test actually establish?

> [!check]- Answer & Why  
> **Refute:** it established that *those answers*, on *the paths that ran*, showed no restricted text that the tester could detect. It did not inspect the reranker, logs, counts, timing, scores or fallback branches. In the Heron request, the answer was clean while three restricted chunks were reranked and traced.
>
> **Repair:** security is a property of **every flow from restricted data**, not of the final string. List each sink and apply the text rule. Then apply the delete test to everything the user can observe, including under forced timeouts and errors.

---

### Contrasting Cases

All three designs run top-k search over everything first, so all three are post-filtering.

| Leak | A: filter **after** reranking | B: filter **before** text is fetched or reranked | C: design B, plus an unfiltered fallback |
| --- | --- | --- | --- |
| Reranker reads restricted text | Yes | No, on the main path | Not during fallback, since it is skipped |
| Restricted text in prompt | No | No | **Yes**, during fallback |
| IDs in search traces | Possible | Possible | Possible |
| Count changes with hidden matches | Yes | Yes | Depends on the path |
| Timing changes with hidden matches | Little from reranking | **Yes**, fewer chunks to rerank | Depends on the path |
| BM25 statistics include other tenants | Yes | Yes | Yes |

Design B is a real improvement over A, but it swaps a text exposure for a clearer timing signal. Moving a post-filter earlier narrows the leak without closing it.

**Non-example.** Priya's long query takes more time than her short one. Deleting all of Birch's files would not change that difference, so it reveals nothing about them. It passes the delete test.

**A second non-example.** The system replies "I don't have enough evidence." If the reply and everything else she can observe would be identical without restricted files, this abstention leaks nothing.

---

### Exit Check

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Why can a post-filter not remove the influence of restricted chunks on BM25 scores or on reranker logs?

> [!check]- Answer & Why  
> Both happen **before** or **outside** the filter. BM25 statistics summarize the whole indexed corpus, and the reranker has already received the text. The filter edits a candidate list. It does not recompute statistics or erase what another component recorded.

> [!question] 2. Discrimination  
> Which of these leak? Name the rule broken.  
> (a) The screen says "Page 1 of 4", counted before filtering, but Priya can open only one page.  
> (b) An answer is wrong because an Acorn table chunk lost its column headers.  
> (c) A trace readable by all engineers stores Birch chunk text from Priya's request.

> [!check]- Answer & Why  
> **(a) Leak,** delete test: the page count depends on hidden documents.  
> **(b) Not a permission leak.** It is a chunking failure within data she may read.  
> **(c) Leak,** text rule, unless every engineer with access is cleared for Birch's files. Priya seeing nothing is irrelevant.

> [!question] 3. Novel transfer  
> A pipeline removes near-duplicates **before** post-filtering and keeps the higher-ranked copy. Birch's restricted chunk ranks first. Priya's own near-identical chunk ranks second. What happens, and what can she learn?

> [!check]- Answer & Why  
> Deduplication drops *her* copy, then the filter drops Birch's. Text she is allowed to read **disappears**. If she knows her document contains it, its absence suggests that someone else holds a near-identical passage. This fails the delete test: removing Birch's chunk would bring hers back. It is also a retrieval failure that could be mistaken for poor recall or ranking.

> [!question] 4. Spiral link (ch01.it04 and ch07.it02)  
> To cure post-filter recall collapse, a teammate raises the candidate depth from 20 to 200, with the filter still after the reranker. What improves, and what happens to the silent leak you first met in ch01.it04?

> [!check]- Answer & Why  
> More authorized chunks are likely to survive, so recall can improve. It is still not guaranteed when the user may read only a tiny share of the corpus.
>
> The exposure can get **much larger**: the reranker and traces may now receive up to 200 candidates, many of them restricted. Latency rises too. Over-fetching treats the shortage of results, not the flow of restricted data, and a clean answer would still hide it.

---

### Retention Anchors

**Primitives**

- **Text rule:** restricted text goes only where the audience is cleared.
- **Delete test:** removing forbidden documents should change nothing the user observes.
- **Sink:** any place data lands.
- **Side channel:** information revealed by behavior.

**Causal edges**

- Search before filtering → later stages can receive restricted candidates.
- Survivor count depends on hidden matches → result counts and timing can reveal them.
- Shared BM25 statistics → other tenants' words affect your scores.
- A rule that one branch never calls → that branch is unprotected.

**Refuted misconceptions**

- "A clean answer means nothing leaked." The answer is only one of the outputs.
- "Filtering earlier in the post-processing fixes it." It removes some sinks and leaves others.
- "Fetching more candidates makes post-filtering safe." It can expose more.

**Next:** ch07.it04 applies permissions *before* the lexical index chooses its top k. As you read it, check which of the three leak classes that change reaches, and which it does not.
