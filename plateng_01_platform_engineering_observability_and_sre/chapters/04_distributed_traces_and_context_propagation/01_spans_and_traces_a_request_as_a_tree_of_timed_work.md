## Spans and Traces: A Request as a Tree of Timed Work

### Advance Organizer

Your tools so far each answer a different question:

| Tool | Question it answers |
| --- | --- |
| Metrics | *Is* something wrong, and how much? |
| Wide events | *Which* requests are affected, and what do they share? |
| Traces (this chapter) | *Inside one request*, which operation asked for which other operation? |

**Two refreshers.** In *Trace 5: The Missing Span* you saw a request timeline with time that no timed record explained. In *Request IDs* you put one ID on every record and forwarded it in request headers, so you could filter out everything belonging to one request.

A request ID tells you which records belong **together**, but not how they are **connected**. This unit adds that connection. You will rebuild it by hand, then in code (Python).

This is reliability work. Keep excluding sensitive fields as before; hardening belongs to SecEng 04, and attacker timelines to SecEng 05.

> [!question] Entry Prediction  
> All four records below belong to one failed request. Times are milliseconds (ms) since the request arrived.
>
| Operation | Start | End |
| --- | --- | --- |
| A | 0 | 900 |
| B | 10 | 890 |
| C | 20 | 200 |
| D | 300 | 880 |
>
> Which operation called D? Commit to one: **(a)** C, **(b)** B, **(c)** A, **(d)** the records cannot say.

> [!check]- Answer & Why  
> **(d).** C is listed just before D, but C had already finished when D started, so C was not waiting on D. D's time range fits inside both A's and B's, so either could have been waiting for it. Timestamps can make a candidate unlikely, but they do not record who made the call. Something else has to.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a checkout that fails after 2.3 seconds

A customer presses "Pay". The **gateway** (the front-door service that receives customer requests) calls other services. The customer gets an error after 2,300 ms. These records arrive in whatever order the services happened to ship them:

| trace_id | span_id | parent_id | service: operation | start | end | outcome |
| --- | --- | --- | --- | --- | --- | --- |
| t7 | f6 | d4 | payment: call bank | 800 | 1500 | timeout |
| t7 | c3 | b2 | inventory: reserve_stock | 20 | 70 | ok |
| t8 | k2 | k1 | cart: load_cart | 10 | 40 | ok |
| t7 | a1 | *(none)* | gateway: POST /checkout | 0 | 2300 | error |
| t7 | g7 | d4 | payment: call bank | 1510 | 2210 | timeout |
| t7 | d4 | b2 | payment: charge | 80 | 2280 | error |
| t8 | k1 | *(none)* | gateway: GET /cart | 5 | 45 | ok |
| t7 | e5 | d4 | payment: call bank | 90 | 790 | timeout |
| t7 | b2 | a1 | checkout: place_order | 10 | 2290 | error |

Each row is a **span**: a timed record of one operation, carrying its own ID and the ID of the operation that caused it.

- **span_id** names this one operation.
- **parent_id** is the span_id of the operation that asked for this work.
- **trace_id** is shared by every span of one request. It does the grouping job your request ID did.

IDs are shortened here. OpenTelemetry (a vendor-neutral open standard for telemetry) uses a 16-byte trace ID and 8-byte span IDs, usually written as 32 and 16 hexadecimal characters.

#### Worked example: assemble the tree by hand

| Step | Action | Why |
| --- | --- | --- |
| 1 | Keep only trace t7. Set k1 and k2 aside. | Another request's work cannot explain this failure. |
| 2 | Find the span with no parent: **a1**. This is the **root**. | Nothing inside this trace caused it, so the tree starts here. |
| 3 | Find spans whose parent_id is a1: **b2**. Hang it under a1. | The record itself states who asked. No guessing. |
| 4 | Repeat for b2: **c3** and **d4**. | Spans sharing a parent are **siblings**. |
| 5 | Repeat for d4: **e5, f6, g7**. Order siblings by start time. | Start time is only for tidy display. It did not decide the parent. |
| 6 | Check c3, e5, f6, g7: no span names them as parent. | These are **leaves**. All seven t7 spans are placed once. |

#### Representational: the span tree

```mermaid
flowchart TD
    A["a1 · gateway<br/>POST /checkout<br/>2300 ms · error"]
    B["b2 · checkout<br/>place_order<br/>2280 ms · error"]
    C["c3 · inventory<br/>reserve_stock<br/>50 ms · ok"]
    D["d4 · payment<br/>charge<br/>2200 ms · error"]
    E["e5 · payment<br/>call bank<br/>700 ms · timeout"]
    F["f6 · payment<br/>call bank<br/>700 ms · timeout"]
    G["g7 · payment<br/>call bank<br/>700 ms · timeout"]
    A --> B
    B --> C
    B --> D
    D --> E
    D --> F
    D --> G
```

*Arrows point from parent to child. Each duration is end minus start.*

The tree shows what the flat table hid. Inventory succeeded. The error runs down one branch: gateway → checkout → charge → **three** bank calls, each timing out. Three same-named siblings ending in timeout is the shape of a **client retry**.

That is a mechanism hypothesis, not proof. An `attempt` field reading 1, 2, 3 would support it. Three different payment IDs would disconfirm it.

#### Abstract: the invariant

A **span tree** is the structure formed by one trace's spans when each is attached to its parent.

1. All spans in the tree share one trace ID.
2. A complete trace has one root, with no parent ID.
3. Every other span names exactly one parent.
4. **The parent ID defines the shape. Timestamps do not.**

A span is a wide event with three extra things you can rely on: identity, a parent link, and a start and end.

#### Faded example: you assemble it

> [!question] Faded Assembly  
> Draw the tree for trace t4. List anything you cannot attach.
>
| trace_id | span_id | parent_id | service: operation | start | end |
| --- | --- | --- | --- | --- | --- |
| t4 | q5 | m2 | ranking: score_results | 130 | 460 |
| t4 | r1 | *(none)* | gateway: GET /search | 0 | 500 |
| t9 | z9 | *(none)* | gateway: GET /health | 40 | 42 |
| t4 | n3 | m2 | index: lookup | 20 | 120 |
| t4 | m2 | r1 | search: run_query | 10 | 480 |
| t4 | p4 | x8 | features: fetch | 150 | 300 |

> [!check]- Answer & Why
>
> 
>
```
r1 gateway GET /search
└─ m2 search run_query
   ├─ n3 index lookup
   └─ q5 ranking score_results

orphan: p4 features fetch (parent x8 not found)
```
>
> z9 belongs to another trace. p4 is an **orphan**: it names a parent you do not have. Its times fit inside q5, which makes attaching it there tempting. But p4 says its parent is x8, not q5. Perhaps x8 sat between q5 and p4, perhaps elsewhere. Report the break instead of inventing a link.

#### Worked example: the same procedure in code

```python
FIELDS = ["trace_id", "span_id", "parent_id", "name", "start", "end", "outcome"]
rows = [
    ("t7", "f6", "d4", "payment call bank", 800, 1500, "timeout"),
    ("t7", "c3", "b2", "inventory reserve_stock", 20, 70, "ok"),
    ("t8", "k2", "k1", "cart load_cart", 10, 40, "ok"),
    ("t7", "a1", None, "gateway POST /checkout", 0, 2300, "error"),
    ("t7", "g7", "d4", "payment call bank", 1510, 2210, "timeout"),
    ("t7", "d4", "b2", "payment charge", 80, 2280, "error"),
    ("t8", "k1", None, "gateway GET /cart", 5, 45, "ok"),
    ("t7", "e5", "d4", "payment call bank", 90, 790, "timeout"),
    ("t7", "b2", "a1", "checkout place_order", 10, 2290, "error"),
]
# zip pairs each field name with the value in the same position
records = [dict(zip(FIELDS, row)) for row in rows]

def group_by_trace(spans):
    traces = {}                      # trace_id -> list of spans
    for span in spans:
        traces.setdefault(span["trace_id"], []).append(span)
    return traces

def build_tree(spans):
    by_id = {}                       # pass 1: index every span
    for span in spans:
        by_id[span["span_id"]] = span

    roots, orphans = [], []
    children = {}                    # parent span_id -> list of child spans
    for span in spans:               # pass 2: link each span
        parent = span["parent_id"]
        if parent is None:
            roots.append(span)
        elif parent in by_id:
            children.setdefault(parent, []).append(span)
        else:
            orphans.append(span)

    for kids in children.values():   # display order only
        kids.sort(key=lambda s: s["start"])
    return roots, children, orphans

def print_tree(span, children, depth=0):
    ms = span["end"] - span["start"]
    print("  " * depth, span["span_id"], span["name"], ms, "ms", span["outcome"])
    for child in children.get(span["span_id"], []):
        print_tree(child, children, depth + 1)

for trace_id, spans in group_by_trace(records).items():
    print("trace", trace_id)
    roots, children, orphans = build_tree(spans)
    for root in roots:
        print_tree(root, children)
    for span in orphans:
        print("ORPHAN, missing parent", span["parent_id"])
        print_tree(span, children, depth=1)
```

**Reading notes**

- `None` means "no value". Here it marks a root.
- `setdefault(key, [])` returns the list stored under `key`, creating an empty one first if needed.
- `lambda s: s["start"]` is a tiny unnamed function telling `sort` what to sort by.
- `print_tree` uses **recursion**: a function calling itself. It prints one span, then does the same for each child, one level further in. It stops at leaves, which have no children to loop over.

**Why two passes?** A child can arrive before its parent (f6 arrives before d4). If you linked during the first pass, f6 would look like an orphan only because d4 had not been read yet. Index everything first, then link.

Output:

```
trace t7
 a1 gateway POST /checkout 2300 ms error
   b2 checkout place_order 2280 ms error
     c3 inventory reserve_stock 50 ms ok
     d4 payment charge 2200 ms error
       e5 payment call bank 700 ms timeout
       f6 payment call bank 700 ms timeout
       g7 payment call bank 700 ms timeout
trace t8
 k1 gateway GET /cart 40 ms ok
   k2 cart load_cart 30 ms ok
```

#### Faded code: fill one blank

> [!question] Count matching spans  
> This counts spans with a given name, at or below `span`. What goes in the blank?
>
> 
>
```python
def count_named(span, children, name):
    total = 0
    if span["name"] == name:
        total = 1
    for child in children.get(span["span_id"], []):
        total = total + ____________
    return total
```

> [!check]- Answer & Why  
> `count_named(child, children, name)`
>
> Each child reports the count for its whole branch, and the parent adds those reports to its own 0 or 1. Writing just `1` would count every direct child whatever its name, and would never look deeper. Starting from a1 with `"payment call bank"`, the result is 3.

### First-Principles Mechanism & Misconceptions

#### Where the parent ID comes from

Only the caller knows, at the moment of calling, that *this* operation is causing *that* one. So the link must be written down right then:

1. Payment starts `charge` with span ID d4 in trace t7.
2. When it calls another service, it sends `t7` and `d4` in the request headers (the labelled values travelling with a request), just as you forwarded request IDs.
3. The receiver keeps trace ID t7, creates a new span ID for its own work, and stores d4 as that span's parent ID.

Inside a single service the rule is the same: an inner timed operation records the outer operation's span ID as its parent. A span can also time one outgoing call from the caller's side, as the `call bank` spans do.

If the link is not recorded then, sorting and searching later cannot reliably recover it.

#### Misconception: "A trace is just the logs sorted by time"

> [!question] Predict  
> Two different systems each produce these records: X runs 0–100, Y runs 10–90, Z runs 20–80. In system 1, Y called Z. In system 2, X called Z directly while still waiting for Y. Will a time-sorted list look different between them?

> [!check]- Refute & Repair  
> **No.** Both give X, Y, Z with identical times, but the trees differ:
>
| System 1 | System 2 |
| --- | --- |
| X → Y → Z | X → Y and X → Z |
>
> The difference matters during an outage. If Z is failing and retrying, system 1 says to inspect Y's retry rule; system 2 says to inspect X's.
>
> **Repair:** a time-sorted list records *when*. A trace also records *who asked whom*, through parent IDs.

**Clocks make sorting weaker still.** Each machine stamps times with its own clock, and clocks can disagree by several milliseconds or more. A child can then appear to start before its parent. The parent ID is unaffected, so the tree keeps its shape; only the cross-machine time comparison is suspect.

#### Boundary conditions: when the tree misleads

| Damage | What you see | What to do |
| --- | --- | --- |
| A middle span is lost | Its children become orphans | Report the missing parent ID |
| A leaf span is lost | Nothing points to it, so no orphan appears | Suspect it from other evidence, such as unexplained time or a log line with the same trace or request ID |
| The root is lost | No root; its direct children are orphans | Treat the trace as partial |
| Bad data makes two spans each other's parent | Neither is a root or an orphan, so both silently vanish from the output | Compare spans printed with spans received |

A tree that looks tidy is therefore not proof that it is complete. This model also assumes each piece of work has at most one parent; work done once on behalf of many requests does not fit it.

### Contrasting Cases

|  | Case 1: retry | Case 2: loop over cart | Case 3: broken trace | Non-example: request-ID log |
| --- | --- | --- | --- | --- |
| Records | `charge` with three `call bank` children | `place_order` with three `check_item` children | `fetch` naming an absent parent | Lines sharing one request ID, sorted by time |
| Tree shape | One parent, three siblings | One parent, three siblings | Orphan | **None** |
| Telling detail | Same payment, timeouts, `attempt` 1–3 | Three different `item_id` values, all ok | Parent ID matches no span | No parent field |
| Sound conclusion | Retries under `charge` | Ordinary repeated work | Evidence is incomplete | These happened for one request |
| Unsound conclusion | "The bank is the root cause" | "Three siblings means retry" | "Attach it to whatever overlaps" | "Each line caused the next" |

Cases 1 and 2 share a shape, so the fields must tell them apart. In case 1, the tree shows *where* the timeouts happen. It does not show *why* the bank was slow or unreachable.

### Exit Check (Unassisted Production)

Close the material above. Write your answers before opening any of them.

> [!question] 1. Mechanism recall  
> From a blank page: name the three identifiers on a span and what each does. Then write the steps that turn a mixed pile of span records into trees.

> [!check]- Answer & Why
>
> - **Trace ID:** shared across one request; selects which spans belong together.
> - **Span ID:** names one operation, so others can point to it.
> - **Parent ID:** points to the span that caused this one; empty for the root.
>
> Steps: group by trace ID → index all spans by span ID → for each span, mark it as root (no parent), child (parent found) or orphan (parent absent) → order siblings by start for display → print from each root and orphan downward → check that every span was placed.
>
> Indexing comes before linking because arrival order is arbitrary.

> [!question] 2. Discrimination  
> Span P (service `orders`, no parent) runs 1000–1200. Span Q (service `tax`, parent P) runs 985–1100. A colleague says, "Q started first, so Q called P. The parent ID is wrong." What do you conclude?

> [!check]- Answer & Why  
> Keep P as Q's parent. The two times come from different machines, and a 15 ms disagreement between clocks explains the order. The parent ID was copied from the caller's request at the time of the call. Also, if Q had caused P, then P would name Q as its parent, and P names none.

> [!question] 3. Novel transfer: a retry storm  
> A photo upload has one root span. The app server tries `store_photo` up to 3 times. Inside each try, a storage library tries `write_blob` up to 3 times. Every write fails. Assume one span per try. How many `write_blob` spans are there, how many spans in total, and what does this mean for the storage system?

> [!check]- Answer & Why  
> **9** `write_blob` leaves, and 1 + 3 + 9 = **13** spans. The tree is a root with three `store_photo` children, each with three `write_blob` children.
>
> One upload becomes nine writes, because retry layers **multiply**. This is load amplification: a struggling storage system receives more work precisely when it is failing, which can feed the failure. The tree shows both layers, so you know there are two retry rules to examine, not one.

> [!question] 4. Code from scratch  
> Write `path_to_root(start_id, by_id)`. It returns the operation names from one span up to the root. `by_id` maps span ID to span. It must say so if a parent is missing.

> [!check]- Answer & Why
>
> 
>
```python
def path_to_root(start_id, by_id):
    path = []
    current = start_id
    while current is not None:
        if current not in by_id:
            path.append("MISSING " + current)
            break                    # nothing further to follow
        span = by_id[current]
        path.append(span["name"])
        current = span["parent_id"]  # step up one level
    return path
```
>
> For g7 this gives: call bank, charge, place_order, POST /checkout (with service names). Each step follows a recorded link, never a timestamp. A plain loop is enough because each span has at most one parent. Corrupt data with a parent cycle would loop forever; remembering visited IDs and stopping on a repeat prevents that.

> [!question] 5. Spiral link  
> A service fails to send one span. Compare two cases: the lost span had children, and it had none. What could your tree reveal in each? Why would a request-ID log alone reveal less about the first?

> [!check]- Answer & Why  
> **Had children:** they become orphans naming the missing ID, so you know something is absent and what hung below it.
>
> **Had none:** the tree gives no direct sign. You need other evidence, such as unexplained time or a log line.
>
> A request-ID log groups lines but has no parent pointers, so no record can point at something that is not there. You would only notice an absence if you already knew what to expect.

### Retention Anchors

**Primitives**

- **Span:** a timed record of one operation, with its own ID and a parent ID.
- **Trace ID:** which request. **Parent ID:** who asked.
- **Span tree:** one trace's spans joined by parent IDs. Root, siblings, leaves, orphans.

**Causal edges**

- Caller sends trace ID and span ID → callee records the parent → the tree can be rebuilt in any arrival order.
- Lost parent → orphan. Lost leaf → silent.
- Retries at several layers → leaf spans multiply → load amplification.

**Refuted**

- ✗ "A trace is the logs sorted by time." Sorting gives *when*; parent IDs give *who caused what*.
- ✗ "It fits inside that time range, so it is the child." Overlap suggests; only the parent ID states.
- ✗ "The tree printed cleanly, so nothing is missing."

**Next:** *Reading a Waterfall* puts this tree on a time axis to find which operations determine how long the request takes.
