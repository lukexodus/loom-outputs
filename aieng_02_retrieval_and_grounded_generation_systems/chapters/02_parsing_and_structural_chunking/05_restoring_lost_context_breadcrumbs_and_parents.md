## Restoring Lost Context: Breadcrumbs and Parents

### Advance Organizer

**Where you are.** This unit sits in Chapter 2, on turning documents into chunks. Its work spans both the offline ingestion path (preparing documents) and the online query path (answering).

**What you already have.** Structure-first chunking cuts a document at headings, paragraphs, lists, tables, and code boundaries, then packs the pieces up to a token budget.

**The problem.** A clean cut can still lose context. In *Why Fixed-Token Splitting Breaks Meaning*, you saw values severed from their headers and words like "them" severed from what they refer to. Cutting at structural boundaries reduces the damage, but a tidy paragraph can still fail to say *which product, plan, or section* it is about.

You will add two repairs:

1. A **heading-path prefix**, also called a **breadcrumb**: the chain of headings above a chunk, written in front of it, like the "Home > Shoes > Boots" trail on a website. It helps the search *find* the chunk.
2. **Match a child, read its parent**: search small chunks (**children**), then hand the generator the larger section containing each match (its **parent**). It helps the generator *understand* the chunk.

> [!question] Entry Prediction  
> A support handbook has been cut into three clean chunks. You see only the bare text, as the search does.
>
> - **A:** "Items are kept for 90 days. After that, they are removed permanently."
> - **B:** "Items are kept for 7 days. After that, they are removed permanently."
> - **C:** "Links on the free plan expire after 14 days."
>
> The query is *"how long are deleted files kept on the free plan?"* B holds the answer. Score each chunk by counting the query words {long, deleted, files, kept, free, plan} that appear in it. Which chunk ranks first?

> [!check]- Answer & Why  
> **C ranks first**, with 2 shared words (*free*, *plan*). A and B tie at 1 (*kept*).
>
> B holds the answer but never says "free plan" or "deleted files". The author wrote those words once, in the headings above the paragraph, and chunking left them behind.

### Concrete-to-Abstract Model

#### Concrete: put the headings back

In the source, the three chunks sat under these headings:

| Chunk | Heading path | Shared words, bare | Shared words, with path |
| --- | --- | --- | --- |
| A | Enterprise Plan > Data Retention > Deleted Files | 1 | 4 (kept, plan, deleted, files) |
| B | Free Plan > Data Retention > Deleted Files | 1 | **5** (kept, free, plan, deleted, files) |
| C | Free Plan > Sharing > Links | 2 | 2 (free, plan) |

B moves from a losing tie to first place. Nothing about the search method changed. Only the **text being searched** changed.

The same prefixed text also goes to the encoder, so B's vector is computed with "Free Plan" and "Deleted Files" in view. How far that moves the ranking depends on the encoder, so check it with Recall@k on your own gold evidence spans.

#### Concrete: the match is right but too narrow

B is now found. Its full section, however, says more:

> **Free Plan > Data Retention**  
> *Deleted Files:* Items are kept for 7 days. After that, they are removed permanently.  
> *Restoring:* You can restore them yourself from the Trash page.  
> *Exceptions:* If the account is closed, this window does not apply. Items are removed immediately.

A user asks, "I closed my account yesterday. Can I still get my deleted files?" A generator that reads only B can answer "yes, within 7 days". That answer is grounded in the supplied text and still wrong, because the exception sits in a neighboring chunk.

So search the small child, then **read the whole parent section**.

#### Representational: the two paths

```mermaid
flowchart TD
    subgraph OFF["Offline ingestion path"]
        D["Source document"] --> C["Child chunk: body, source offsets, parent ID"]
        C --> I["Search text = heading path + child body"]
        I --> X["Lexical and vector indexes"]
        D --> P["Parent store: parent ID to section text"]
    end
    subgraph ON["Online query path"]
        Q["Query"] --> S["Search children, take top k"]
        S --> U["Map hits to parent IDs, drop repeats"]
        U --> L["Fetch parent text within token budget"]
        L --> G["Generator reads the sections"]
    end
    X --> S
    P --> L
```

Two children often share a parent. **Deduplication** means adding that parent only once, at the position of its best-ranked child.

#### Abstract: the invariant

Each child carries three things that serve three different jobs:

| Job | What is used |
| --- | --- |
| Find it | heading path + child body |
| Understand it | parent section |
| Cite it | the child's source offsets (its start and end positions in the source) |

**Invariant:** every child's body lies inside its parent, and the parent goes into the prompt at most once. The evidence cost is then

$$
\text{evidence tokens} = \sum_{p \,\in\, \text{unique parents}} \text{tokens}(p)
$$

In words: loop over the distinct parents and add up their token counts.

### Worked -> Faded Practice + Misconception Repair

#### Worked example 1: build the records

For this example, each non-heading block becomes one child, and the parent is the section named by the first two headings. In your pipeline, your structural chunker supplies the children; do not let it pack text across a parent boundary.

```python
def build_records(doc_id, blocks, count_tokens):
    children, parents = {}, {}
    path = []  # headings we are currently inside: (level, title)

    for number, block in enumerate(blocks):
        if block["type"] == "heading":
            # Leave any section at the same level or deeper
            while path and path[-1][0] >= block["level"]:
                path.pop()
            path.append((block["level"], block["text"]))
            continue

        titles = [title for level, title in path]
        parent_id = doc_id + " | " + " > ".join(titles[:2])
        child_id = doc_id + "#" + str(number)
        labelled = " > ".join(titles) + "\n" + block["text"]

        children[child_id] = {
            "parent_id": parent_id,
            "text": labelled,  # this is what gets searched
            "tokens": count_tokens(labelled),
            "source_start": block["start"],
            "source_end": block["end"],
        }
        if parent_id not in parents:
            parents[parent_id] = {"parts": []}
        parents[parent_id]["parts"].append(labelled)

    for parent in parents.values():
        parent["text"] = "\n\n".join(parent.pop("parts"))
        parent["tokens"] = count_tokens(parent["text"])

    return children, parents
```

Why each step matters:

1. **Pop before appending.** When "Free Plan" starts, "Enterprise Plan" and everything under it must leave the path. Otherwise chunks get a false label.
2. **Prefix the child.** The search can now match words the author wrote only in headings.
3. **Count tokens after prefixing.** The path takes up room, so it counts against the encoder's limit and your chunk budget.
4. **Keep the offsets from the source.** The added path shifts character positions, so offsets measured on the prefixed text would cite the wrong place.

#### Worked example 2: expand the hits and count the cost

The excerpts above are shortened. Assume these illustrative token counts for the full sections:

| Parent | Its children (tokens) | Parent tokens |
| --- | --- | --- |
| P1: Free Plan > Data Retention | c1 Deleted Files (90), c2 Restoring (110), c3 Exceptions (100) | 300 |
| P2: Free Plan > Sharing | d1 Links (80), d2 Passwords (120) | 200 |

The search returns, best first: **c1, c3, d1**.

| Step | Action | Why | Running total |
| --- | --- | --- | --- |
| 1 | c1 maps to P1. Add P1. | The reader needs the surrounding conditions. | 300 |
| 2 | c3 maps to P1. Skip. | P1 already contains c3. | 300 |
| 3 | d1 maps to P2. Add P2. | New section. | 500 |

Compare the three options:

| What the generator reads | Tokens |
| --- | --- |
| The three children only | 90 + 100 + 80 = **270** |
| A parent for every hit | 300 + 300 + 200 = **800** |
| Each parent once | 300 + 200 = **500** |

Expansion costs 230 extra tokens here. Deduplication saves 300 tokens of repeated text.

#### The same logic in code, with a budget

A context window is finite. This function applies greedy packing to the hits: take the parent if it fits, otherwise fall back to the child alone.

```python
def expand_hits(hit_ids, children, parents, budget):
    added_parents = set()
    pieces, used = [], 0

    for child_id in hit_ids:  # best first
        child = children[child_id]
        parent_id = child["parent_id"]
        if parent_id in added_parents:
            continue  # this child's text is already included

        parent = parents[parent_id]
        if used + parent["tokens"] <= budget:
            pieces.append(parent["text"])
            used += parent["tokens"]
            added_parents.add(parent_id)
        elif used + child["tokens"] <= budget:
            pieces.append(child["text"])
            used += child["tokens"]

    return pieces, used
```

A child added as a fallback is never repeated by its parent later: `used` only grows, so a parent that did not fit once will not fit afterward.

#### Faded step 1: which chunks become findable?

> [!question] Predict before and after  
> Query words: {enterprise, plan, refund, approval}. For each chunk, give the shared-word count without and with its path, and say whether the path repairs it.
>
| Chunk | Heading path | Body |
| --- | --- | --- |
| E | Enterprise Plan > Billing > Refund Approval | "A manager must sign off." |
| F | Appendix > Notes > Miscellaneous | "A manager must sign off." |
| G | Enterprise Plan > Billing > Invoices | "This also applies to credits." |

> [!check]- Answer & Why
>
| Chunk | Bare | With path | Repaired? |
| --- | --- | --- | --- |
| E | 0 | 4 | Yes. The headings name both the plan and the topic. |
| F | 0 | 0 | No. Generic headings add no useful words. |
| G | 0 | 2 | Only partly. It now says which plan, but not what "This" means. |
>
> A breadcrumb can only add what the headings say. It cannot recover a meaning stated in a neighboring paragraph. For G, reading the parent may supply that meaning, provided the earlier paragraph is inside the same parent.

#### Faded step 2: trace the budget

> [!question] Finish the trace  
> Use the P1 and P2 table above. The hits are **d1, c2, d2, c1**, and the budget is **450 tokens**. The first two steps are done:
>
> 1. d1: add P2 (200). Used = 200.
> 2. c2: P1 would make 500, which is too big. Add c2 alone (110). Used = 310.
>
> Finish steps 3 and 4. Then say which important fact the generator never sees.

> [!check]- Answer & Why  
> 3. d2: P2 is already added, so skip it. Used = 310.  
> 4. c1: P1 would make 610, which is too big. Add c1 alone (90). Used = 400.
>
> The generator reads P2, c2, and c1, at 400 tokens. It never sees **c3, the closed-account exception**. The budget blocked P1, and c3 was not among the hits. Record in your per-stage trace whenever a parent is replaced by its child, or this loss is invisible.

#### Misconception repair

> [!warning] "The text you search must be identical to the text the generator reads"  
> It feels natural because a walking-skeleton pipeline usually stores one string per chunk and uses it for both. Nothing requires that.
>
> The **search** needs words and meaning that match the question. The **generator** needs enough surrounding text to answer correctly. In the closed-account case, c1 is a good thing to match and an unsafe thing to read alone. You connect the two with a dictionary lookup: child ID → parent ID → parent text.
>
> The two texts may differ, but both must be derived from the same source of truth. When the source changes, rebuild both, or a fresh child can point to a stale parent.

#### Where did it fail?

With expansion, check your gold evidence span at two places in the trace: the child hits and the final prompt.

| What the trace shows | Where to look |
| --- | --- |
| Gold span is in no child hit and not in the prompt | Search: check the indexed text, its path, and the ranking |
| Gold span is in a child hit but not in the prompt | Expansion or budget code |
| Gold span is in no child hit but is in the prompt | Parent reading rescued a search miss; child Recall@k still counts it as a miss |
| Gold span is in the prompt and the answer is wrong | Generation |

One permission rule applies: expansion must never add text from a document the user may not read. Here the ACL is on the document and each parent stays inside its child's document. A parent that joined text from several documents could carry restricted text into the prompt.

### Exit Check (Production & Transfer)

> [!question] Pump maintenance manual  
> A user asks, *"How do I replace the filter on the P-900?"* The search returns, best first:
>
> 1. Model P-900 > Maintenance > Filter
> 2. Model P-900 > Maintenance > Belt
> 3. Model P-200 > Maintenance > Filter
>
> The parent is the second heading level. "P-900 > Maintenance" is 240 tokens and "P-200 > Maintenance" is 180. A warning, "Shut off power before any maintenance", sits under **Model P-900 > Safety**.
>
> 1. The Filter bodies never name a model. Explain causally how the breadcrumb helps.
> 2. How many evidence tokens are used with and without deduplication?
> 3. The answer omits the power warning. Which side failed, and why did parent reading not help?
> 4. Propose a fix and state its cost.

> [!check]- Answer & Why
>
> 1. The model number appears only in the headings. Prefixing puts "P-900" into the searched text, so word matching has something that separates the P-900 chunk from its P-200 twin. Vector closeness alone can confuse look-alike identifiers, and adding the path does not guarantee it will not.
> 2. Without deduplication: 240 + 240 + 180 = **660**. With it: 240 + 180 = **420**.
> 3. The **retrieval side** failed: the warning never reached the prompt, so the generator could not use it. Its section, Safety, is a sibling of Maintenance. A parent only brings text that is inside it.
> 4. One fix is to use the whole "Model P-900" section as the parent, which includes Safety. It costs more tokens on every P-900 hit and may not fit the budget. Another is to have your ingestion code attach required warnings to each maintenance parent. That adds the warning's tokens and a rule you must maintain. Either way, confirm the warning's gold span now appears in the prompt.
>
> Also note that hit 3 is about the wrong model. Deduplication does not remove irrelevant parents. Its 180 tokens remain, labelled "P-200" so the generator can tell the two apart.

### Retention Anchors

**Core primitives**

- **Heading-path prefix (breadcrumb):** the headings above a chunk, added to its searched text.
- **Child:** the small chunk you match and cite.
- **Parent:** the enclosing section you read.
- **Deduplication:** each shared parent enters the prompt once, in best-hit order.

**Causal edges**

- Words left in headings → the bare chunk cannot be matched on them → the prefix puts them back.
- A narrow match → missing conditions or references → reading the parent can restore them.
- Several children from one section → repeated text → deduplication saves tokens.
- A tight budget → parent replaced by child → context can be lost again.

**Boundary conditions**

- Generic or wrong headings give little help, or mislead.
- A breadcrumb cannot supply what the *query* leaves out. "How long are deleted files kept?" still cannot choose between the Free and Enterprise plans.
- A parent cannot supply text outside its own section.
- Parents keyed by heading path merge two sections with identical paths in one document. Number them if your documents repeat headings.
- Offsets always refer to the source, never to the prefixed text.

**One line to remember:** *search with the label, read with the section, cite the exact span.*
