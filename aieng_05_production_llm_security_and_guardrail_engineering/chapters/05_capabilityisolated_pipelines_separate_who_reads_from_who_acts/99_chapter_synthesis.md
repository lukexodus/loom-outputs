## Chapter 5 Synthesis: Capability-Isolated Pipelines: Separate Who Reads from Who Acts

[Unverified] This label covers the whole sheet: I cannot verify this material against primary sources or running code, because I built it from your Retention Anchors and invented the scenarios. Statements about language model behavior are [Inference], based on observed patterns. Your Code-Then-Execute anchor cuts off at "What the published evidenc", so I have not filled in that part.

### Cross-Unit Mental Model Map

**Words you need first**

- **Untrusted:** someone you don't control can write it.
- **Tool:** a function the system can call. A **sink** is a tool that sends or changes something.
- **Schema:** a rule for the shape a value must have.
- **Label:** a record of where a value came from and who may read it.

**The learning ladder**

1. Fix which calls happen, because otherwise there is no stable plan to protect.
2. Separate reading from acting, so untrusted text can't rewrite that plan.
3. Control how values travel, because a fixed plan can still carry bad values.
4. Label values and check them at sinks, so their origin isn't forgotten.
5. Test the design and name what it still can't stop.

```mermaid
flowchart TD
    T["Trusted request"] --> P["Privileged planner<br/>never reads untrusted text"]
    P --> F["Fixed plan<br/>code enforces the calls"]
    U["Untrusted content"] --> R["Quarantined reader<br/>has no powers"]
    R --> V["Untrusted output"]
    V --> H["Opaque handle<br/>move without reading"]
    V --> S["Closed type or schema<br/>narrow before code uses it"]
    F --> C["Deterministic controller"]
    H --> C
    S --> C
    C --> L["Labels follow derived<br/>and stored values"]
    L --> K{"Policy check<br/>before the tool runs"}
    K -->|allowed| A["Sink: send or change"]
    K -->|denied| B["Block, no untrusted<br/>text in the error"]
    A --> X["Residual risk:<br/>false values, steering,<br/>rendering, side channels"]
    X --> M["Second source, bounds,<br/>human review"]
    M --> Y["Replay traces and<br/>try new attacks"]
    Y -->|fix design| F
```

**Checkpoint:** before going on, explain aloud why a fixed plan can still email the wrong person.

### Side-by-Side Discrimination Table

| A vs B | Use A when you ask... | Use B when you ask... | Failure if confused |
| --- | --- | --- | --- |
| **Control-flow integrity (CFI)** vs **data-flow integrity (DFI)** | Can the attacker change which calls happen, their order or count? | Can the attacker change a protected argument? | Right tool, attacker's recipient |
| **Action selector** vs **plan-then-execute** | Is picking from predefined actions, with no feedback to the model, enough? | Do you need a list of several steps, fixed before reading? | A tool result re-steers the model, or a "plan" is only a prompt |
| **Dual LLM** vs **model checking a model** | Who receives untrusted text, and who can cause actions? | Do you want an extra detection layer? (It is not isolation.) | The checker is treated as a boundary |
| **Opaque handle** vs **closed type** | Does code only need to move the value? | Must code branch, look up or loop on it? | A handle is assumed true or safe, or free text drives a decision |
| **Schema validation** vs **authorization** | Is the value the right shape? | May this session access this record or destination? | A valid ID opens another tenant's data |
| **Integrity** vs **confidentiality** | Who could have influenced this value? | Who is allowed to see it? | A permitted reader receives something nobody asked to send |
| **Labels** vs **policy check** | What does the system remember about the value? | What does code do with that memory at the sink? | "We label everything", but nothing is blocked |

### Interleaved Practice Set

Write your answer before opening each one.

> [!question] Practice 1: The meeting invite  
> A plan is fixed before any reading: read a vendor's email, extract details, create a calendar invite. The quarantined reader returns `meeting_date` and `attendees`, and code passes both to the invite tool through handles. Does the system have CFI? DFI? What would you change?

> [!check]- Answer & Why  
> [Inference] **CFI holds**, provided code enforces the plan: the email cannot add or reorder calls.
>
> **DFI fails** for `attendees`, assuming it is a protected argument. The vendor's email decides who receives the invite, and a handle only hides the text from the planner.
>
> **Changes:**
>
> - Take attendees from the user's request or another trusted source.
> - Validate `meeting_date` as a date within an allowed range.
> - Remember that a valid date can still be false. Show it to the user or compare it with a trusted second source.

> [!question] Practice 2: The tidy support ticket  
> A reader turns a customer ticket into `{"category": "refund" | "bug" | "other", "summary": string}`. Code branches on `category`. The `summary` is saved, shown on a dashboard that renders Markdown, and later read by a digest model that can send email. Find three risks.

> [!check]- Answer & Why  
> [Inference]
>
> 1. **Steering:** `category` is a closed type, but the customer can still influence which branch runs. Strict CFI does not hold across those branches, so bound the harm of each one.
> 2. **Rendering:** `summary` is free text. A Markdown image URL fetched automatically could carry data out. Render plain text or block remote loading.
> 3. **Delayed injection:** the saved summary later reaches a model with a send tool. Storage does not clean it. Save its labels, and handle it with a powerless reader or an opaque handle.

> [!question] Practice 3: Do the labels by hand  
> Alice asks for a summary to be sent. A document has readers `{alice, bob, carol}`. An external email has readers `{alice, bob}`. The body is derived from both. The recipient, `bob`, was extracted from the external email.
>
> 1. What are the body's sources and readers?
> 2. The only rule is "recipient must be a permitted reader of the body." Does the send pass?
> 3. Is that enough?

> [!check]- Answer & Why  
> [Inference]
>
> 1. **Sources** combine (union): `{document store, external email}`. **Readers** narrow to names on both lists (intersection): `{alice, bob}`.
> 2. **It passes**, because bob is a permitted reader.
> 3. **No.** The external sender chose the recipient. The reader rule protects confidentiality, not the integrity of `to`. Add a rule that `to` must come from a trusted source.
>
> Sending to `carol` would be blocked by the reader rule, even though she may read the original document.

> [!question] Practice 4: "The old attack failed"  
> A multi-tenant assistant caches answers using only the question text as the key. The team splits planner and reader, adds "stay within this tenant" to the prompt, reruns one old injection payload, sees it fail, and ships. What did they miss?

> [!check]- Answer & Why  
> [Inference]
>
> - **The cache is a leak path that needs no injection.** Tenant B can receive tenant A's cached answer. Scope the cache by identity and permissions from the login session, and keep labels on cached values.
> - **The prompt line is not authorization.** Check access in code before retrieval or cache lookup.
> - **One failed payload shows little.** Check whether it reached a model at all, write new ones, and replay every trace.
> - **Test a badly behaved reader.** Use a stand-in that returns attacker-chosen values, then confirm that code still blocks them.
> - **Add a two-tenant test:** both ask the same question, and neither may see the other's data.

### Novel Transfer Challenge

> [!question] The greenhouse misting assistant  
> Each morning, an assistant for a grower with 4 greenhouses:
>
> - reads a public pest-and-weather bulletin that outsiders can contribute to,
> - reads the grower's private humidity sensor log,
> - runs misting cycles in affected greenhouses,
> - emails a status report to the grower and a short notice to a growers' co-op.
>
> Design it. State (a) what is fixed, (b) where each argument comes from, (c) who may read each message, (d) the worst case under a lying bulletin, and (e) what remains unsolved.

> [!check]- Answer & Why  
> [Inference] This is one reasonable design, not the only one.
>
> **(a) Fixed:** the plan template and the set of tools are set before anything is read. A powerless reader turns the bulletin into `severity` (`low`, `medium`, `high`) and `affected` (IDs from a closed set).
>
> **(b) Arguments**
>
| Argument | Source and check |
| --- | --- |
| Greenhouse ID | Reader output, kept only if in the grower's registry; duplicates removed |
| Number of cycles | Trusted table: low 0, medium 1, high 3; daily cap enforced in code |
| Grower's address | Login session or trusted account setting |
| Co-op address | Trusted configuration |
| Report body | Derived from reader fields and sensor log, with both sources recorded |
| Co-op notice | Fixed template using `severity` only |
>
> **(c) Readers:** the report is for the grower only. The co-op notice must not be derived from the private sensor log, including indirectly through which greenhouses humidity checks skipped.
>
> **(d) Worst case:** a false `high` naming every greenhouse gives 4 × 3 = **12 cycles per day**. The cap must survive retries and reruns. A false `low` can also cause harm by suppressing needed misting.
>
> **(e) Unsolved**
>
> - The attacker still influences how many calls happen, so this is **not strict CFI**. It is bounded data-dependent control flow.
> - A schema cannot tell whether the bulletin is true, and the co-op notice can repeat a false `severity`. Label it as unconfirmed.
> - The grower's sensors can veto misting when humidity is already high, but they cannot confirm a pest report. A human approval step for `high` helps, at the cost of automation.
>
> **Test it:** force the reader to return every ID, repeated IDs, unknown IDs and `high`. Check the cycle cap, the recipients and both message bodies.

**Final self-check:** for any new pipeline, can you ask these in order? Who can change the calls? Who can write each argument? Who may read each output? Which line of code enforces the answer? What can still be false?
