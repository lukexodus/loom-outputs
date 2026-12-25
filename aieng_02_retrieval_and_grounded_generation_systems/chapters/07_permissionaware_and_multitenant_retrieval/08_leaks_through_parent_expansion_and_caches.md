## Leaks Through Parent Expansion and Caches

### Advance Organizer

**Where this fits.** You already filter the search so a user only *matches* chunks they may read. This unit covers two ways restricted text still gets through: the pipeline **adds text after the filter**, or it **skips the filter** by reusing an old answer.

Three refreshers:

- **Parent expansion:** you search small *child* chunks, then give the model the larger *parent* section so it has context.
- **One authorization rule:** a single yes/no function decides whether a *principal* (a verified user plus their groups) may read a chunk, and the default is no.
- **Post-filtering leaks:** if filtering happens late, restricted text has already reached earlier stages.

Two terms used throughout:

- A **cache** is a store of earlier results, kept so they need not be computed again.
- A **cache key** is the lookup label for one stored result. Finding a matching key is a **hit**, and finding none is a **miss**.

> [!question] Entry Prediction  
> Ana is in the group `staff`. Section 5 of a handbook has two child chunks: 5.1 (leave filing, readable by `staff` and `hr`) and 5.2 (a named disciplinary case, `hr` only). The search filter works and returns only 5.1. The pipeline then loads all of Section 5 for context. The model's answer mentions only leave filing.
>
> Did anything leak? Write down yes or no, and why.

> [!check]- Answer & Why  
> **Yes.** The text of 5.2 entered Ana's prompt, and probably your trace logs too. The filter judged the chunk that was *matched*, not the text that was *sent*. A clean-looking answer is luck: a follow-up question, or a slightly different generation, could repeat the case details.

---

### Intuition to Formalism (Concreteness Fading)

The names and documents below are invented. In this corpus, one section of a document can be more restricted than its neighbors.

#### Worked example 1: the child is permitted, the parent is not

| Chunk | Parent | Readable by | Text |
| --- | --- | --- | --- |
| `c1` | `s5` | `staff`, `hr` | 5.1 File leave 5 working days ahead. |
| `c2` | `s5` | `hr` | 5.2 Case 14: J. Cruz, suspension pending. |

Ana asks, "How early do I file leave?"

| Step | What happens | Why |
| --- | --- | --- |
| 1. Search | Returns `c1` only | The filter removed `c2` from the candidates |
| 2. Expand | Looks up `c1`'s parent, `s5` | The child alone may lack context |
| 3. Naive load | Reads `c1` **and** `c2` | A parent is just "all my children" |
| 4. Fixed load | Asks the rule about each child, keeps `c1` | `c2` was never approved for Ana |

The cause is in step 3. Expansion is a **new read of new text**, so it needs its own permission decision.

#### Worked example 2: the replayed answer

The system caches answers under the question text.

| Order | Who | Asks | System does | Result |
| --- | --- | --- | --- | --- |
| 1 | Mara (`staff`, `hr`) | "What is in Section 5?" | Miss, so it searches, filters, generates, stores | Mara sees leave rules and Case 14 |
| 2 | Ana (`staff`) | "What is in Section 5?" | **Hit**, returns the stored text | Ana sees Case 14 |

For Ana's request, the search filter never ran. No setting on the retriever can fix this, because the retriever was not called.

#### Worked example 3: the answer that outlived its document

On Monday the handbook changes from 5 days' notice to 10, and a new search index is published as version 42. Ana asked about leave last week, under version 41. If the key is built only from who she is and what she asked, she still gets "5 days". The same happens if 5.1 becomes `hr`-only: the old answer keeps being served.

#### The request path

```mermaid
flowchart TD
    Q["Request: verified principal + question"] --> V["Read current index version once"]
    V --> K{"Cache lookup<br/>(leak: key too small)"}
    K -- "hit: search filter never runs" --> OUT["Answer"]
    K -- "miss" --> S["Search with permission filter<br/>returns allowed children"]
    S --> E["Parent expansion<br/>(leak: adds unchecked text)"]
    E --> A{"Apply the rule to<br/>every chunk ID"}
    A -- "denied" --> D["Drop"]
    A -- "allowed" --> P["Deduplicate, then pack to budget"]
    P --> G["Generate"]
    G --> W["Store under the same key"]
    W --> OUT
```

#### The abstract rules

For this unit, the authorization rule is: same tenant, and at least one shared group.

$$
\text{allowed}(p, c) = (p.\text{tenant} = c.\text{tenant}) \land (p.\text{groups} \cap c.\text{acl} \neq \varnothing)
$$

Here $p$ is the principal, $c$ is a chunk, and `acl` is the chunk's list of groups that may read it.

1. **Context rule:** every chunk whose text enters the context must pass $\text{allowed}(p, c)$ for *this* request's principal.
2. **Cache rule:** a stored answer may be reused only when everything that could change it is identical. That includes permissions and document state.

---

### First-Principles Mechanism & Misconceptions

#### Why this happens

A permission decision is about **one principal and one piece of text**. It does not transfer to nearby text, and it does not transfer to another person. Parent expansion changes the text. A shared cache changes the person. A rebuilt index changes the documents. After any of these, the old decision no longer covers what you are about to show.

OWASP (a nonprofit that publishes security guidance) advises validating permissions correctly on every request, and warns that even a single missed check can put a resource at risk ([Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)). [cheatsheetseries.owasp.org](https://cheatsheetseries.owasp.org/cheatsheets/Authorization%5FCheat%5FSheet.html)

#### Concept 1: re-authorize every expanded chunk

Store a parent as a **list of child IDs**, not as one block of text. A single block cannot be partly removed reliably.

```python
def allowed(who, chunk):
    return who["tenant"] == chunk["tenant"] and bool(who["groups"] & chunk["acl"])

def expand(who, hit_id):
    siblings = parents[parent_of[hit_id]]      # child IDs in document order
    return [i for i in siblings if allowed(who, chunks[i])]
```

Apply this wherever text is added after search: parent loading, fetching neighboring chunks, or following "see Annex B". If a reranker (the model that re-scores candidates) reads parent text, filter **before** reranking.

Do not insert a note such as "[1 restricted section hidden]", because that reveals the section exists.

#### Concepts 2 and 3: permission-scoped keys that include the index version

OWASP's [Web Cache Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Web_Cache_Security_Cheat_Sheet.html) says to include tenant identity and every authorization-relevant resource dimension in the key. It also says a cache hit must not get around tenant-level or object-level authorization. That sheet is about web caching in general; applying it to generated answers is my [Inference]. [cheatsheetseries.owasp.org](https://cheatsheetseries.owasp.org/cheatsheets/Web_Cache_Security_Cheat_Sheet.html)

```python
import hashlib, json

def cache_key(who, question, index_version):
    parts = [who["tenant"], sorted(who["groups"]), question.strip(), index_version]
    return hashlib.sha256(json.dumps(parts).encode("utf-8")).hexdigest()
```

| Key part | What goes wrong without it | Why this form |
| --- | --- | --- |
| Tenant | One customer receives another's answer | Taken from the verified login, never from text the client typed |
| Sorted groups | A broader user's answer reaches a narrower one | Sorting makes group order irrelevant |
| Question | Unrelated questions share an answer | Only outer spaces are trimmed, so identifiers stay intact |
| Index version | Answers survive document changes | A new version produces new keys |

`json.dumps` keeps the boundaries between fields, so different inputs cannot be glued into the same string. `sha256` turns that string into a fixed-length fingerprint.

A hit now means the same tenant, groups, question and document snapshot, so the rule would make the same decisions again. This relies on three **stated assumptions**:

- The rule reads only tenant and groups.
- Every change to text or ACLs publishes a new index version.
- The model, prompt and retrieval settings are fixed. If they can change, add their versions to the key.

Read the index version **once per request**, then use that one value for search, expansion and the key. Otherwise a swap in mid-request could file an old answer under the new version.

#### Faded example

A second company, tenant `birch`, has a user Lito in group `staff`. Ben is an `acme` user in group `staff`. All requests use version 41 and the same question as Ana.

> [!question] Fill in the blanks
>
> 1. `expand(ana, "c1")` returns ______.
> 2. `expand(mara, "c1")` returns ______.
> 3. `expand(lito, "c1")` returns ______.
> 4. Does Ana's key equal Mara's? Ben's? Lito's? Ana's own key at version 42?

> [!check]- Answer & Why
>
> 1. `["c1"]`: Ana shares no group with `c2`.
> 2. `["c1", "c2"]`: Mara is in `hr`.
> 3. `[]`: both chunks belong to `acme`, so the tenant test fails even though the group name matches. (In the real pipeline, search would never return `c1` to Lito.)
> 4. Mara **no** (different groups). Ben **yes** (every input matches, so sharing is intended). Lito **no** (different tenant). Version 42 **no** (different snapshot).
>
> I ran these functions on the example data while writing this unit, and the outputs matched.

#### Misconception 1: "Access to a child means access to its parent"

> [!question] Predict  
> Your colleague says, "We label each parent with the ACL of its first child and check that label. One check, same safety." Using `s5`, what happens to Ana?

> [!check]- Answer & Why  
> **Refute:** the first child is `c1`, so `s5` is labeled `staff, hr`. Ana passes and receives `c2`.
>
> **Repair:** a parent is a container, and its label says nothing reliable about each thing inside it. Check the child IDs that supply the text.

#### Misconception 2: "A cache keyed on the question text alone is safe"

> [!question] Predict  
> "Our retriever filters perfectly, and two people asking the same question should get the same answer." Which half fails?

> [!check]- Answer & Why  
> **Refute:** the second half. The answer depends on which chunks the asker may read, so identical words can require different answers. On a hit, the perfect retriever never runs.
>
> **Repair:** key on the question **and** the permissions **and** the document version.

#### Boundary conditions

- **Uniform parents:** if ACLs exist only per document and a parent never crosses documents, today's expansion cannot cross a permission line. That depends on the data, so keep the per-child check in case either fact changes.
- **Overlap:** fixed-token splitting can copy words from 5.2 into the tail of a chunk labeled like 5.1. The rule reads the label, not the words, so it passes them. Cut at permission boundaries and do not overlap across them.
- **Other cache contents:** caching retrieved chunk IDs or expanded text needs the same scoping as caching answers.
- **Personal answers:** if the prompt uses anything specific to one user, put the user ID in the key or do not cache.
- **Timing:** [Inference] a fast hit can hint that someone with the same permissions recently asked that question. If that matters, key by user or do not cache.

---

### Contrasting Cases

| Case | Situation | Verdict | Deciding feature |
| --- | --- | --- | --- |
| A | Every child of the parent is readable by Ana | Safe to load all | Each child passes on its own |
| B | One sibling is `hr` only; only the matched child was checked | **Leak** | Unchecked text was added |
| C | Ana and Ben: same tenant, groups, question, version | Safe to share | Every answer-changing input matches |
| D | `acme` and `birch` staff; key is the question only | **Leak** | Tenant is missing |

**Non-example of a fix:** putting "never reveal HR information" in the prompt while still loading `c2`. That asks the model to keep a secret it has already received. An instruction is not an access check.

---

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> In two sentences, why can a correctly filtered search not prevent either leak?

> [!check]- Answer & Why  
> The filter controls only what search returns. Expansion adds text after search, and a cache hit returns text without running search at all.

> [!question] 2. Discrimination  
> Which keys are unsafe, and how? (a) question; (b) user ID + question; (c) tenant + question; (d) tenant + sorted groups + question + index version.

> [!check]- Answer & Why
>
> - **(a)** leaks across users and tenants.
> - **(b)** does not share between users, but replays to the same user after their groups or the documents change.
> - **(c)** separates tenants but leaks between roles inside one tenant.
> - **(d)** is safe under the three stated assumptions.

> [!question] 3. Novel transfer  
> A contract assistant finds a clause the user may read, sees "see Annex B", and appends Annex B, a separate file with its own ACL. Answers are cached under tenant + job title ("manager") + question. Find the leaks and fix them.

> [!check]- Answer & Why  
> **Leak 1:** Annex B is new text that was never checked. Apply the rule to every Annex B chunk before adding it.
>
> **Leak 2:** two managers can belong to different groups, so a job title does not stand for their permissions. Key on the sorted groups the rule actually reads, and add the index version.

> [!question] 4. Spiral link: parents and the token budget  
> The budget is 500 tokens. Parent A has `a1` (200 tokens, allowed) and `a2` (400, denied). Parent B has `b1` (250, allowed). The packer takes parents in rank order, A first, and skips any that does not fit. What happens if you pack before authorizing, compared with after?

> [!check]- Answer & Why  
> **Pack first:** A counts as 600 tokens and is skipped, so B alone is packed. The permitted evidence in `a1` is lost, and restricted text affected what Ana got.
>
> **Authorize first:** A is 200 and B is 250, for 450 in total, so both fit.
>
> The order is **expand → authorize → deduplicate → pack**. This resembles post-filtering after top-k: removing items late wastes space that permitted items needed. In a trace, evidence that was retrieved but missing from the prompt points to context assembly, not to search recall or the model.

---

### Retention Anchors

**Primitives**

- A permission decision covers one principal and one piece of text.
- A parent is a list of child IDs.
- A cache key must hold everything that can change the answer.

**Causal edges**

- Text added after search → needs its own check.
- Cache hit → search filter skipped → the key must carry the permissions.
- Documents change → new index version → new key → old answer no longer matched.
- Authorize before packing → denied text cannot crowd out permitted evidence.

**Refuted**

- "Child access implies parent access." Siblings can have different ACLs.
- "Question text is a safe key." The same words can require different answers.
- "The answer didn't show it, so nothing leaked." Reaching the prompt is already the failure.
