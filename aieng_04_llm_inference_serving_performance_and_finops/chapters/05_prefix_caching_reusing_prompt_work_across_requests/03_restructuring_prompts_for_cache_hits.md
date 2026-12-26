## Restructuring Prompts for Cache Hits

### Advance Organizer

**Goal.** Audit a prompt template, move changing content later, and predict how many tokens will be cached **before** you test it.

**Refresher.** The server can reuse KV blocks only for an exact token match running from the start of the prompt, and only in whole blocks.

**When to use this.** Use it when many requests share a lot of text (instructions, documents, conversation history) but the server log shows few reused tokens.

**Terms for this unit**

| Term | Plain meaning |
| --- | --- |
| **Template** | The program's fill-in-the-blanks recipe for building a prompt |
| **Rendered prompt** | The final text, or token list, the model actually receives |
| **Volatile content** | Anything that differs between the requests you are comparing |
| **`cached_tokens`** | Log field: prompt tokens reused, so their prefill was skipped (the field name varies by server) |
| **Cache hit** | A block the server already holds and does not recompute |

**A trace to explain.** A support assistant sends two requests two seconds apart. All its instructions and tool definitions (descriptions of the functions the model may call) are identical.

```json
{"req":"A","time":"18:56:07","prompt_tokens":1940,"cached_tokens":0}
{"req":"B","time":"18:56:09","prompt_tokens":1940,"cached_tokens":0}
```

A is the first request, so 0 is expected. B shares 1,800 tokens of instructions and tools with A, yet it also shows 0.

In your workload profile you recorded prompt-length distributions for each workflow class. Length alone does not tell you how much can be reused. You also need to know **how much of each prompt is stable, and where it sits**.

> [!question] Entry Prediction  
> B's prompt starts with a 20-token current-time line. A's and B's time lines match for their first 12 tokens, then differ at the seconds. Blocks hold 16 tokens.
>
> A teammate says: "The timestamp is about 1% of the prompt, so it can cost us about 1% of the reuse."
>
> How many of B's tokens are cached?

> [!check]- Answer & Why  
> **Zero.** Matching stops at token 13. Only 12 tokens match, which does not fill even one 16-token block.
>
> The 1,800 identical tokens come *after* the difference. Each block's hash is chained to everything before it, so none of those later blocks can match.
>
> The teammate measured the timestamp's **size**. The damage depends on its **position**.

---

### Conceptual Why + Worked Example

#### Why order decides everything

The server walks the prompt from token 1 and stops reusing at the first difference. So:

> **A change costs you everything after it, not just its own length.**

Let $L$ be the number of tokens that match from the start, and $B$ the block size. The cached count $C$ is:

$$
C = B \times \left\lfloor \frac{L}{B} \right\rfloor
$$

The brackets $\lfloor\ \rfloor$ mean "round down to a whole number."

This gives the first new idea, **stable-first, variable-last ordering**: put the text shared by the most requests first, and the text that changes most often last.

It is a ranking, not just two bins:

1. Shared by **every** request (system instructions, tool definitions)
2. Shared by **a group** (one customer, one document, one conversation)
3. Unique to **this request** (current time, new question)

#### What breaks a cache

The second new idea is **cache-busting content**: content that changes between requests and so ends the match early.

| Kind | Example | Usual fix |
| --- | --- | --- |
| Timestamps | `Current time: 18:56:07` | Delete, make coarser (date only), or move late |
| IDs | Request ID, trace ID, session ID | Delete if the model does not need it |
| Unstable ordering | Same tools listed in a different order | Sort by a fixed rule |

Unstable ordering is the hardest to spot. Every item is correct, but the token sequence is different.

#### The procedure

```mermaid
flowchart TD
    A["Take two real rendered prompts"] --> B["Split into segments and count tokens"]
    B --> C{"Can the same data render as different text?"}
    C -- Yes --> D["Fix the ordering and formatting"]
    C -- No --> E{"Same for every request?"}
    D --> E
    E -- Yes --> F["Place first"]
    E -- No --> G{"Does the model need it?"}
    G -- No --> H["Delete from prompt, keep in logs"]
    G -- Yes --> I["Place later: group-shared before per-request"]
    F --> J["Predict cached tokens"]
    H --> J
    I --> J
    J --> K["Test against the log"]
    K --> L["Check answer quality"]
```

#### Worked example: the support assistant

**Step 1. Split and label the current template.** *Why: you can only order segments once you know who shares each one.*

| Current position | Segment | Tokens | Shared by |
| --- | --- | --- | --- |
| 1 | Current time | 20 | This request only |
| 2 | Customer name and ID | 30 | One customer |
| 3 | System instructions | 1,200 | Everyone |
| 4 | Tool definitions | 600 | Everyone |
| 5 | Question | 90 | This request only |

The total is 1,940 tokens.

**Step 2. Decide whether each volatile item is needed.** *Why: deleted content can never break a match.* Here the model needs the time (for "is my refund late?"), the customer details, and the question. So we move them and delete nothing.

**Step 3. Reorder by how widely each segment is shared.** *Why: everything before the first difference is reusable, so we push that difference as late as possible.*

The new order is: instructions → tools → customer → time → question.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 760 330" role="img" aria-label="Before restructuring, the first difference falls inside the time line at the start, so nothing is reused. After restructuring, the first difference falls inside the customer line, so 1,792 tokens are reused." font-family="sans-serif" font-size="13">  
<title>Prompt layout before and after restructuring (svg_diagram)</title>  
<rect x="0" y="0" width="760" height="330" fill="`#ffffff`" />  
<text x="20" y="22" fill="`#111111`" font-weight="bold">Before: volatile content first (svg_diagram, widths not to scale)</text>  
<g stroke="`#333333`">  
<rect x="20" y="35" width="90" height="40" fill="`#fed7aa`" />  
<rect x="110" y="35" width="90" height="40" fill="`#fed7aa`" />  
<rect x="200" y="35" width="250" height="40" fill="`#dbeafe`" />  
<rect x="450" y="35" width="170" height="40" fill="`#dbeafe`" />  
<rect x="620" y="35" width="120" height="40" fill="`#fed7aa`" />  
</g>  
<g fill="`#111111`" text-anchor="middle">  
<text x="45" y="60">Time</text>  
<text x="155" y="60">Customer 30</text>  
<text x="325" y="60">Instructions 1,200</text>  
<text x="535" y="60">Tools 600</text>  
<text x="680" y="60">Question 90</text>  
</g>  
<line x1="74" y1="30" x2="74" y2="88" stroke="`#b91c1c`" stroke-width="3" stroke-dasharray="5 3" />  
<text x="82" y="96" fill="`#b91c1c`">first difference: token 13</text>  
<line x1="20" y1="110" x2="740" y2="110" stroke="`#b91c1c`" stroke-width="6" />  
<text x="380" y="131" fill="`#111111`" text-anchor="middle">cached 0, prefill all 1,940</text>  
<text x="20" y="170" fill="`#111111`" font-weight="bold">After: stable first, variable last</text>  
<g stroke="`#333333`">  
<rect x="20" y="183" width="250" height="40" fill="`#dbeafe`" />  
<rect x="270" y="183" width="170" height="40" fill="`#dbeafe`" />  
<rect x="440" y="183" width="90" height="40" fill="`#fed7aa`" />  
<rect x="530" y="183" width="90" height="40" fill="`#fed7aa`" />  
<rect x="620" y="183" width="120" height="40" fill="`#fed7aa`" />  
</g>  
<g fill="`#111111`" text-anchor="middle">  
<text x="145" y="208">Instructions 1,200</text>  
<text x="355" y="208">Tools 600</text>  
<text x="495" y="208">Customer</text>  
<text x="575" y="208">Time 20</text>  
<text x="680" y="208">Question 90</text>  
</g>  
<line x1="452" y1="178" x2="452" y2="236" stroke="`#b91c1c`" stroke-width="3" stroke-dasharray="5 3" />  
<text x="460" y="244" fill="`#b91c1c`">first difference: token 1,805</text>  
<line x1="20" y1="258" x2="436" y2="258" stroke="`#15803d`" stroke-width="6" />  
<line x1="440" y1="258" x2="740" y2="258" stroke="`#b91c1c`" stroke-width="6" />  
<text x="228" y="280" fill="`#111111`" text-anchor="middle">reused 1,792</text>  
<text x="590" y="280" fill="`#111111`" text-anchor="middle">prefill 148</text>  
<text x="20" y="314" fill="`#111111`">Blue: identical for every request. Orange: changes between requests.</text>  
</svg>

**Step 4. Predict.** *Why: a prediction turns "this should help" into something the log can prove wrong.*

B is from a different customer. The customer line starts with a fixed 4-token label, so:

- Matching tokens: $L = 1200 + 600 + 4 = 1804$
- Cached: $C = 16 \times \lfloor 1804 / 16 \rfloor = 16 \times 112 = 1792$
- Still to prefill: $1940 - 1792 = 148$

The predicted change in B's cached tokens is **0 → 1,792**.

Notice that 8 stable tokens are not reused. They share a block with customer text that differs.

#### Order inside the tail matters too

Suppose the **same** customer asks a follow-up. Now the whole customer line matches, plus the first 12 tokens of the time line:

$$
L = 1800 + 30 + 12 = 1842 \qquad C = 16 \times 115 = 1840
$$

If time came *before* customer, matching would stop at $1800 + 12 = 1812$, giving only $C = 1808$. The customer line changes less often than the time, so it goes first.

#### Testing the "position doesn't matter" belief

Here is the same 20-token time line in three places, with B compared against A (different customers).

| Where the time line sits | $L$ | Cached |
| --- | --- | --- |
| Very top | 12 | **0** |
| Between instructions and tools | $1200 + 12 = 1212$ | **1,200** |
| After customer line, before question | 1,804 | **1,792** |

The text is the same size in every row. Only its position changed.

#### Put it in code

```python
import json

def build_prompt(instructions, tools, customer, now, question):
    # lambda is a tiny unnamed function: here it returns a tool's name
    ordered = sorted(tools, key=lambda t: t["name"])   # fixes list order
    tool_text = json.dumps(ordered, sort_keys=True)    # fixes key order
    return "\n".join([instructions, tool_text, customer,
                      "Current time: " + now, question])

def predicted_cached(earlier, later, block=16):
    matched = 0
    for a, b in zip(earlier, later):   # walk two token lists in pairs
        if a != b:
            break                      # stop at the first difference
        matched += 1
    return (matched // block) * block  # // divides and rounds down
```

`json.dumps` turns data into text. Its `sort_keys=True` setting sorts the names *inside* each dictionary, but it does **not** reorder a list. That is why the code also sorts the tool list.

**Step 5. Test.** Send A, then B, and read B's `cached_tokens`. If it is not 1,792, compare the two token lists and find the first mismatch.

**Step 6. Check quality.** You changed what the model reads first. Run a paired comparison on identical inputs, inspect any answers that flip, and keep a rollback condition.

---

### Faded Example

A coding agent (a multi-step workflow) sends one request per step. Its current order is:

| Position | Segment | Step 2 tokens | Step 3 tokens |
| --- | --- | --- | --- |
| 1 | New request ID each time | 12 | 12 |
| 2 | Tool definitions, built from a Python `set` | 900 | 900 |
| 3 | System instructions | 500 | 500 |
| 4 | Conversation history, only ever added to | 2,000 | 2,600 |

A Python `set` is a collection with no promised order. Step 3's history is step 2's 2,000 tokens unchanged, followed by 600 new ones. Blocks hold 16 tokens. Assume the server reuses blocks from earlier prompts only.

> [!question] Fill in the blanks
>
> 1. **Label.** Instructions are shared by everyone. History is shared by ______.
> 2. **Delete or move.** The request ID should be ______, because ______.
> 3. **Stabilize.** The tool list needs ______.
> 4. **Order.** ______ → ______ → ______
> 5. **Predict for step 3.** $L = $ ______; $C = 16 \times \lfloor$ ______ $/ 16 \rfloor = $ ______; tokens to prefill = ______

> [!check]- Answer & Why
>
> 1. **One conversation.** Other conversations have different histories.
> 2. **Deleted from the prompt** (kept in logs), because the model does not need it to do the task.
> 3. **Sorting by tool name.** Otherwise the same tools can produce different token sequences.
> 4. **Instructions → sorted tools → history.** Instructions and sorted tools may swap places, since both are identical for everyone. New history always goes at the end.
> 5. $L = 500 + 900 + 2000 = 3400$; $C = 16 \times 212 = 3392$; step 3's prompt is 4,000 tokens, so prefill $= 4000 - 3392 = 608$.
>
> **Why history is not cache-busting.** It grows, but its earlier tokens never change. A timestamp saved once inside an old message is also safe. A timestamp *regenerated* on every request is not.
>
> **If you removed the ID but left the set:** when the first tool differs, matching stops near token 500, giving only $16 \times 31 = 496$ cached.

---

### Boundary Conditions & Failure Modes

**Your prediction assumes** that prefix caching is on, the model is the same, one server handles both requests, and the earlier blocks are still stored.

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Stable part is shorter than one block | Nothing is reusable | Expect 0; some hosted services also set a longer minimum, so check their documentation |
| Server builds the final prompt | A chat template (the server's rule for joining messages into one token list) may place tools or today's date early | Audit the rendered prompt, not only your source code |
| Whole prompt is identical | Many servers still recompute the last token or block to start the reply | Expect slightly less than the full length |
| Text says "the question above" | Reordering makes the reference wrong | Reword, then check quality |
| Order carries meaning (ranked search results) | Sorting by ID may lower answer quality | Test it on evaluation slices before adopting it |
| Burst of requests arrives together | Some may arrive before the shared blocks are ready | Do not assume every request in a spike reuses them; measure |
| Some servers also keep blocks from replies | The log may show more than you predicted | Check how your server behaves |

Reordering only reduces **prefill** work. The model still generates every output token, so it is not a fix for a decode-heavy bottleneck.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: contract questions  
> Many users ask questions about contracts. The current template, in order:
>
> 1. Session ID line, 10 tokens (first 4 are a fixed label; the model does not need the ID)
> 2. Current date and time, 18 tokens
> 3. User's question, 60 tokens
> 4. Contract text, 5,000 tokens
> 5. Instructions, 300 tokens
>
> The model needs today's **date** to judge expiry, but not the time. A date-only line is 8 tokens. Block size is 16. Different questions, and different contracts, differ from their first token.
>
> (a) What is cached now for a second user's request?  
> (b) Restructure, then predict for a second user asking about the **same** contract on the same day.  
> (c) Predict for a request about a **different** contract.

> [!check]- Answer & Why  
> **(a) 0.** Matching stops right after the 4-token ID label, which is less than one block.
>
> **(b)** Delete the session ID. Shorten the time to a date. Order: instructions (300) → contract (5,000) → date (8) → question (60), for 5,368 tokens.
>
> $L = 300 + 5000 + 8 = 5308$, so $C = 16 \times 331 = 5296$. Prefill is $5368 - 5296 = 72$.
>
> **(c)** Only the instructions match: $L = 300$, so $C = 16 \times 18 = 288$.
>
> **Why this order:** instructions are shared by everyone, and each contract only by the people asking about it. With the contract first, a different contract would have reused nothing.

> [!question] Problem 2: transfer to a diagnosis  
> One model server receives requests from an app running as several separate Python processes. After a code change, the `cached_tokens` histogram has two humps, near **1,200** and near **4,800**.
>
> Each prompt is instructions (1,200 tokens), then tools (3,600 tokens), then the user's message. A code review says, "The prompt text didn't change: same instructions, same tools." The change now builds the tool list by looping over a `set` of tool names.
>
> Explain both humps, give the fix, and predict the result.

> [!check]- Answer & Why  
> **Cause:** unstable ordering. Different Python processes can loop over the same set of names in different orders.
>
> - **4,800 hump:** the request's tool order matches a stored one, so instructions and tools are both reused.
> - **1,200 hump:** the tool order differs from the start of the tool list, so only the instructions are reused.
>
> **Fix:** loop over `sorted(tool_names)`, and serialize each definition with `sort_keys=True`.
>
> **Prediction:** once the cache holds the sorted version, the 1,200 hump should disappear and requests should show about 4,800. If it remains, compare the token lists from two processes.
>
> **Why review missed it:** reviewers checked *which* tools were present. The cache compares *token order*. Two humps told you there were two hidden populations of requests.

---

### Retention Anchors

**Decision triggers**

- Requests share a lot of text but `cached_tokens` is low: find the first differing token.
- Adding anything to a template: ask who shares it unchanged, then place it by that answer.
- `cached_tokens` shows two humps: suspect two versions of the prefix.

**Invariants**

- A change costs everything **after** it.
- $C = B \times \lfloor L / B \rfloor$
- Order: everyone → group → this request.

**Error traps**

| Trap | Correction |
| --- | --- |
| "The timestamp is tiny, so its place doesn't matter" | Position sets the loss, not size |
| "Same content means same prefix" | Order and formatting must give the same tokens |
| "`sort_keys=True` sorts everything" | It does not reorder lists |
| "Anything that grows breaks the cache" | Adding to the end keeps the earlier match |
| "The reorder is free" | Verify both `cached_tokens` and answer quality |

**Next:** turning cached-token counts into hit rate, time to first token, and savings.
